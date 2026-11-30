# are-you-late: design

How the system works today. Why it works this way is in the decision records in [`adr/`](adr/); how it came to be is in the issues and in git.

## 1. Goal

A commuter walks to a regional train stop. In the morning they board a fixed **outbound** train, and in the early afternoon a fixed **return** train at another stop. The page tells them at a glance whether the train has left the previous stations and how late it is, so they can decide whether to leave home, hurry or wait.

Success: on a phone, the page answers "has it left? how late? do I go now?" within two seconds.

Out of scope: other trains, notifications, "leave in X minutes" based on walking time.

The repository is public and does not reveal the route ([ADR-0002](adr/0002-route-configuration-out-of-the-repository.md)).

## 2. Data source: ViaggiaTreno

Unofficial and undocumented. Base URL: `https://www.viaggiatreno.it/infomobilita/resteasy/viaggiatreno`.

- `andamentoTreno/{originCode}/{trainNumber}/{midnightMs}` returns the train's stops with scheduled (`programmata`) and actual (`effettiva`) times and the current delay (`ritardo`). HTTP 204 means the train does not run that day, or the day is not loaded yet.
- No CORS headers, so a browser cannot call it. It refuses cloud hosts, so it is read from a home connection ([ADR-0003](adr/0003-fetch-from-a-home-server-and-push.md)). Reads often take several seconds.
- On the target line only a few stations report actual times:
  - **outbound:** the origin and one intermediate station, the **checkpoint**, a few minutes before the user's stop;
  - **return:** only the return origin, well before the user's stop.
- The user's outbound stop is not listed, so it is modelled as the checkpoint plus a configured offset.
- Cancellations: a partial one has `tipoTreno "PP"` and `actualFermataType 3` on the skipped stops; a full one is expected as `tipoTreno "ST"` or `provvedimento 1`, not observed yet. A cancelled origin alone is not a cancellation for the user: the train starts further down the line.

## 3. Route configuration

Everything route-specific is one JSON document, `ROUTE_CONFIG` ([ADR-0002](adr/0002-route-configuration-out-of-the-repository.md)). Fictional example, also in `worker/route-config.example.json`:

```jsonc
{
  "switchTime": "12:00",              // before: outbound, from: return (Europe/Rome)
  "outbound": {
    "train": "00000",
    "origin":     { "code": "S00000", "label": "Partenza" },
    "checkpoint": { "code": "S00001", "label": "Checkpoint" },
    "userStop":   { "label": "La tua fermata", "offsetMin": 5, "scheduled": "07:50" }
  },
  "return": {
    "train": "00001",
    "origin":   { "code": "S00002", "label": "Partenza ritorno" },
    "userStop": { "code": "S00003", "label": "Fermata ritorno", "scheduled": "13:00" }
  },
  "thresholds": { "passedGraceMin": 3, "returnYellowDelayMin": 5 }
}
```

- Labels are shown on the page as they are, so the owner decides how much they reveal.
- Validation: codes `^S\d{5}$`, train numbers `^\d{1,6}$`, times `HH:MM`, labels non-empty and at most 40 characters, `offsetMin` 0–30. An invalid configuration stops the poller with `config error`; nothing is pushed.
- Where it lives: see section 9.

## 4. Architecture

```
k3s CronJob "poller" on the home server, every minute 05:00–08:59 and 12:00–14:59 Europe/Rome
   │  parse ROUTE_CONFIG → pick the leg by switchTime → read the train → compute the status
   │  POST /push { leg, status }   Authorization: Bearer PUSH_TOKEN
   ▼
Cloudflare Worker   validates, stores one record per leg in KV
   │  GET /status, GET /status?dir=outbound|return
   ▼
Static page on GitHub Pages   renders the status, refreshes every minute
```

All logic is in the poller. The Worker does not know the route. The page decides nothing except how to show old data ([ADR-0001](adr/0001-static-page-and-server-side-status.md)).

## 5. Components

### Poller (`worker/src/poller.ts`, `poller-main.ts`)

- Bundled with esbuild into `worker/dist/poller.mjs` (not committed) and run with the official `node:24-alpine` image, so no custom image or registry is needed.
- One read of the current leg per run: 20 s timeout, body at most 1 MB, validated field by field. Then one push: 10 s timeout. Both fit the Job's 50 s deadline.
- A failed read still pushes an error status for the leg, which tells the Worker the poller is alive but cannot read the train ([ADR-0005](adr/0005-failed-read-keeps-good-data.md)), and the run exits with code 1.
- Log lines hold no secrets, no route data and no raw error messages:
  - `push ok leg=<leg> color=<color> upstream_ms=<n>`
  - `upstream failed reason=<status-NNN|timeout|network|too_large|invalid|stops_missing> upstream_ms=<n>`
  - `push failed status=<code>`, `push failed network`, `config error`

### Worker (`worker/src/index.ts`)

- `POST /push`: rate-limited, then the bearer token is compared in constant time with `PUSH_TOKEN`; a missing or wrong token gets 401 before the body is read. The body is at most 8 KB (declared and actually read; larger gets 413), and is validated field by field: `leg` in `outbound|return`, `status` against the schema of section 6 (closed sets, strings at most 80 characters, at most 5 stops, `delay_min` an integer within −60…600). Invalid gets 400; success gets 204. No CORS.
- KV holds one record per leg, `status:outbound` and `status:return`: `{ status, failed_at? }` (a plain status is read as `{ status }`).

  | Pushed | Stored before | Stored after |
  |---|---|---|
  | `ok: true` | anything | `{ status }` |
  | `ok: false` | an `ok: true` status from the same Rome day | the old status, `failed_at` = pushed `updated_at` |
  | `ok: false` | nothing, an error, or a good status from an earlier day | `{ status: pushed }` |

- `GET /status`: serves the stored status, plus `refresh_failed_at` when `failed_at` is set. Without `dir`, it serves the leg with the latest activity (the later of `updated_at` and `failed_at`); with `dir`, that leg. A missing or corrupt record gives the error status. Any other method gets 405, any other path 404, any other `dir` 400.

### Page (`web/`)

- Plain HTML, CSS and JavaScript, no build step. It contains no route data.
- Layout, phone first: header with leg and delay; a vertical line of stops (detected: solid dot, estimate: hollow dot, train icon after `moving_after`); a large card with the light, title and subtitle; the age of the data; a note when the data is old for a known reason.
- Refresh every 60 s, when the page becomes visible again and when it is restored from the cache. A fetch is abandoned after 8 s.
- Age is measured from `updated_at`, the time of the last good read.
- Old data stays on screen, dimmed, never replaced by an error:
  - `refresh_failed_at` present: dimmed at once, with "ViaggiaTreno non risponde: il treno potrebbe essere più avanti di così.";
  - the phone cannot reach the Worker: dimmed, with "Impossibile aggiornare i dati: controlla la connessione.";
  - no fresh data for 3 minutes (the poller stopped): dimmed, "non aggiornato da N min".
  The age line and the note are never dimmed.
- Light and dark mode; installable on the home screen. Footer: "Dati ViaggiaTreno · sito non ufficiale · nessun cookie".

## 6. Status contract

Example response (fictional labels):

```json
{
  "ok": true,
  "direction": "outbound",
  "delay_min": 23,
  "light": { "color": "yellow", "title": "Partito da Partenza", "subtitle": "esci adesso" },
  "stops": [
    { "name": "Partenza", "time": "07:54", "kind": "detected", "state": "passed" },
    { "name": "Checkpoint", "time": "08:08", "kind": "estimate", "state": "next" },
    { "name": "La tua fermata", "time": "08:13", "kind": "estimate", "state": "target", "scheduled": "07:50" }
  ],
  "moving_after": "Partenza",
  "updated_at": "2026-10-27T06:55:03.000Z"
}
```

- `light.color` ∈ `grey | yellow | red | green`; `stops[].kind` ∈ `detected | estimate | scheduled`; `stops[].state` ∈ `passed | next | target | pending`.
- `moving_after`: label of the last passed stop, after which the train icon is drawn, or `null`.
- `refresh_failed_at` (ISO), added by the Worker only: the latest reads failed after `updated_at`.
- The error status, HTTP 200 so the page can render it: `{ "ok": false, "light": { "color": "grey", "title": "Dati non disponibili al momento", "subtitle": "" }, "updated_at": … }`.
- Field names are English; fixed user-facing strings are Italian; station names come only from the configuration labels. The train number is never returned.

## 7. State logic (`worker/src/status.ts`)

Pure function of the train, the time and the configuration. Times are Europe/Rome; `{origin}` and similar are configuration labels.

### Outbound: the user's stop is the checkpoint plus `offsetMin`

| Condition | Light | Title · subtitle |
|---|---|---|
| no actual time at the origin | grey | "Non ancora partito" · "previsto HH:MM" |
| actual time at the origin | yellow | "Partito da {origin}" · "esci adesso" |
| actual time at the checkpoint | red | "Lasciato {checkpoint}" · "corri" |
| now > estimate at the user's stop + `passedGraceMin` | green | "Treno passato alle HH:MM" |

Before departure the user's stop shows its scheduled time. After departure the estimate is the checkpoint's actual time plus `offsetMin` once the checkpoint is detected, and before that the scheduled time at the user's stop plus the train's current delay. `delay_min` is the delay at the user's stop.

### Return: the user boards at `return.userStop`

| Condition | Light | Title · subtitle |
|---|---|---|
| no actual time at the return origin | grey | "Non ancora partito da {origin}" · "previsto HH:MM" |
| left the origin, delay ≤ `returnYellowDelayMin` | green | "In arrivo verso le HH:MM" · "stima dal ritardo a {origin}" |
| left the origin, delay > `returnYellowDelayMin` | yellow | "In ritardo, verso le HH:MM" · "stima dal ritardo a {origin}" |
| now > estimate + `passedGraceMin` | grey | "Probabilmente passato" |

The estimate is the scheduled time at the user's stop plus the delay measured at the return origin (not the train's current delay, which changes later), always labelled as an estimate. `delay_min` is that delay.

### Special cases

| Case | Light | Title |
|---|---|---|
| the train, the checkpoint or the return stop is cancelled (a cancelled origin alone is not) | red | "Treno soppresso" |
| empty answer before 05:00 (day not loaded yet) | grey | as "not departed" for the leg, with the scheduled time |
| empty answer from 05:00 | grey | "Oggi questo treno non circola" |
| read failed, invalid data, configured stops missing | grey | "Dati non disponibili al momento" (`ok: false`) |

## 8. Security

The page is public and anonymous, so the Worker is built to be harmless whoever calls it.

- **Small surface:** `GET /status`, `OPTIONS` and `POST /push` only; `GET` never reads the body; only `dir` is read from the query, against a closed list.
- **Push:** bearer token checked in constant time before the body is read; size limit; field-by-field validation; a freshly built object is stored.
- **Abuse:** Cloudflare's DDoS protection; a rate limit of 30 requests per minute per IP on both endpoints, above which the answer is 429; `GET /status` answers are cacheable for 30 s. On the free plan, exhaustion means downtime, not a bill.
- **CORS:** `GET /status` allows only the Pages origin. This is not access control against scripts.
- **Upstream data** is validated and never passed through: real station names from the data source never reach the page, only configuration labels. No client input reaches an upstream URL.
- **Page:** renders with `textContent` only; colours map to a closed set of CSS classes; no third-party scripts; a strict Content-Security-Policy (own script only, `connect-src` the Worker origin); no cookies, analytics or tracking; `noindex`.
- **Pod:** non-root (uid 1000), read-only root filesystem, no privilege escalation, all capabilities dropped, CPU and memory limits, no service account token.

## 9. Secrets

| Value | Where | Never in |
|---|---|---|
| `ROUTE_CONFIG` | Kubernetes Secret `are-you-late`; local `worker/.dev.vars` | the repository, Cloudflare |
| `PUSH_TOKEN` | Cloudflare Worker secret; Kubernetes Secret `are-you-late`; local `worker/.dev.vars` | the repository, manifests, logs |
| `PUSH_URL` | Kubernetes Secret `are-you-late` | the repository |

The Kubernetes Secret is created from `~/.config/are-you-late/poller.env` on the workstation, readable only by the owner, through stdin and server-side apply ([ADR-0004](adr/0004-tenant-of-the-shared-home-cluster.md)). Keep a copy of the values in a password manager.

The pull request text check of the repository uses its own secret, `PRIVATE_PATTERNS`.

## 10. Deploy

| Component | How |
|---|---|
| Poller | `npm --prefix worker run build:poller`, then `ansible-playbook -i localhost, deploy/site.yml`, from the workstation. See [`deploy/README.md`](../deploy/README.md) |
| Worker | `npx wrangler deploy` in `worker/`, by hand. KV namespace `STATUS` is bound in `wrangler.toml` |
| Page | automatic: the Pages workflow publishes `web/` on every push to `main` |

The CronJob runs in namespace `are-you-late`, provided by the cluster's own repository ([ADR-0004](adr/0004-tenant-of-the-shared-home-cluster.md)): `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 30`, `activeDeadlineSeconds: 50`, `backoffLimit: 0` (a failed run is not retried, so the data source gets at most one request per minute), `ttlSecondsAfterFinished: 600`, history of 1 successful and 3 failed Jobs.

When the Worker and the poller both change, deploy the Worker first if it must accept something new from the poller.

## 11. Repository layout

```
are-you-late/
├─ CLAUDE.md · README.md
├─ CLAUDE.local.md              real route details (gitignored)
├─ docs/design.md               this document
├─ docs/adr/                    decision records
├─ .github/workflows/           Pages publish, tests, pull request text check
├─ deploy/                      poller deploy: playbook, CronJob, example env file
├─ web/                         index.html · style.css · app.js · manifest.webmanifest · icon.png
└─ worker/
   ├─ src/index.ts              Worker: routing, push, KV records, status
   ├─ src/poller.ts             poller: one run
   ├─ src/poller-main.ts        poller entry point
   ├─ src/config.ts             parse and validate ROUTE_CONFIG
   ├─ src/viaggiatreno.ts       read and validate the train
   ├─ src/status.ts             state logic
   ├─ src/schema.ts             validation of pushed status
   ├─ src/time.ts               Europe/Rome clock
   ├─ test/                     Vitest tests and an invented fixture
   ├─ route-config.example.json fictional values
   ├─ .dev.vars                 real values for local development (gitignored)
   └─ wrangler.toml · package.json · tsconfig.json
```

## 12. Testing

- **Unit tests (Vitest)** for the state logic of both legs, configuration and upstream validation, the push schema, the Worker's routes and records, and the poller (including log lines and timeouts).
- **Fictional data only.** The fixture is invented, not derived from real responses. A leak test fails when a tracked file holds a value of `worker/.dev.vars`; it runs only where that file exists, so on the workstation, not in CI.
- **CI** runs the tests and the type check on every pull request; a second check looks for private terms in pull request text. Both are required to merge.
- **Manual:** `wrangler dev` with `.dev.vars` and the page in a local browser; `?dir=` forces a leg. After a deploy: a manual Job (`kubectl create job --from=cronjob/poller`) and `GET /status`.

## 13. Open points

- The flags of a fully cancelled train, not observed yet.
- The offset of the user's stop, to tune with use.
- A bot on the home server instead of the page, and an automatic Worker deploy: later, separate work.
