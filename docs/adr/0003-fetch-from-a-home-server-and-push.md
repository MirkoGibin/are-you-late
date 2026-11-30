---
status: accepted
date: 2026-10-26
issue: "#4"
---

# 0003. Read the train from a home server and push the status to the Worker

Recorded on 2026-11-30 from the original design spec. Supersedes the first design, in which the Cloudflare Worker read the data source itself.

## Context

The data source, ViaggiaTreno, answers HTTP 403 to requests from cloud hosts (verified from Cloudflare Workers and Deno Deploy, with and without a browser User-Agent). Requests from a home connection work. No public open data in real time exists for the line.

## Considered options

1. Get around the block (proxies, other headers). Rejected: the block is deliberate, and getting around it is not acceptable.
2. Another data source. None exists.
3. A program on a home server reads the train and pushes a ready status to the Worker, which only stores and serves it.
4. A bot on a home server, with no web page. Kept as a later option.

## Decision outcome

Chosen option: "read from home and push", because it respects the block and keeps the page and its public endpoint on Cloudflare, where they are protected and always reachable.

- A poller runs every minute in the travel hours on the home k3s cluster, reads the current leg, computes the status and sends `POST /push` with a bearer token.
- The Worker validates the pushed status, stores it in KV and serves it on `GET /status`. It no longer knows the route.

## Consequences

- Good: one request per minute to the data source, from an address it accepts.
- Bad: the page depends on the home server and its connection; when they are down the page shows old data, dimmed.
- Bad: KV is eventually consistent, so the page may lag reality by about two minutes. Accepted: the checkpoint alarm gives more warning than that.
