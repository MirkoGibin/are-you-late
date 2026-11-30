---
status: accepted
date: 2026-10-26
issue: "#4"
---

# 0002. The route is configuration kept out of the repository

Recorded on 2026-11-30 from the original design spec.

## Context

The repository is public, and the owner does not want it to reveal which trains and stations they use. The code must still be testable and reviewable in public.

## Considered options

1. A private repository.
2. A public repository with the route in code, obfuscated.
3. A public repository where everything route-specific is data, kept outside it.

## Decision outcome

Chosen option: "everything route-specific is data, kept outside", because the code can stay public and reviewable while the route never enters git.

- The route is one JSON document, `ROUTE_CONFIG`: train numbers, station codes, labels shown on the page, scheduled times and thresholds. It is validated strictly before use.
- The repository holds only `worker/route-config.example.json`, with fictional values. Tests and fixtures use fictional values too.
- Real values live only in gitignored local files and in the production secret store (see the design document).
- No station names, station codes, train numbers or real timetables in any tracked file, commit message, issue or pull request. A test fails when a tracked file holds a value of the local configuration, and a pull request check looks for private terms in pull request text.

## Consequences

- Good: the route can change without a code change.
- Bad: test data must be invented with care, so that it does not mirror the real timetable.
- Bad: the leak test runs only where the real configuration is present, which is not CI.
