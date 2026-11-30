---
status: accepted
date: 2026-11-30
issue: "#1"
---

# 0005. A failed read keeps the last good data and says why it is old

## Context

When one read from the data source failed, the poller pushed an error status that replaced the last good one, so for a minute the page said "Dati non disponibili" in the middle of a trip (#1). A page opened in that minute had nothing to fall back on. Showing old data as if it were current would be worse: the user might believe the train is where the page last saw it.

## Considered options

1. Keep pushing the error and let it replace the good status.
2. The poller pushes nothing on a failed read; the page dims old data after a while.
3. The poller still reports the failure, and the Worker keeps the good status of the day and marks it as old because the reads are failing.

## Decision outcome

Chosen option: "keep the good status and mark it", because the page can then say at once, and truthfully, that the data is old and why.

- The poller still pushes an error status when a read fails, logs the reason as a category (never a URL or route data) and exits with an error.
- The Worker keeps a good status from the same Rome day, records when the reads started failing, and serves that time as `refresh_failed_at`.
- The page dims the data at once and shows a note that the data source is not answering.

## Consequences

- Good: no false "not available" during a trip, and no old data shown as current.
- Bad: the stored record is more complex than a plain status.
