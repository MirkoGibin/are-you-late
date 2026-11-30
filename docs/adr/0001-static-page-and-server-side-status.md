---
status: accepted
date: 2026-10-26
issue: "#4"
---

# 0001. A static page that only renders a status computed on the server

Recorded on 2026-11-30 from the original design spec.

## Context

The page is opened on a phone, often in a hurry, to answer "has it left? how late? do I go now?" within two seconds. The data source sends no CORS headers, so a browser cannot call it, and its responses need interpreting: which stations report times, how to estimate the user's stop, how to detect a cancellation.

## Considered options

1. A browser app that calls the data source through a proxy and computes the status itself.
2. A static page that fetches a ready-to-render status, with all logic on the server.

## Decision outcome

Chosen option: "a static page that only renders", because all the logic stays in one tested place, the page holds no route data, and it can be plain HTML, CSS and JavaScript with no build step.

The page fetches `GET /status`, renders it with `textContent` only, and decides nothing except how to show data that is old. The server returns a closed set of colours, states and Italian strings.

## Consequences

- Good: the page is small and hard to break; changing the logic never needs a page release.
- Good: no route data reaches the browser except the labels the owner chooses.
- Bad: every change to what is shown, even a wording, is a server change.
