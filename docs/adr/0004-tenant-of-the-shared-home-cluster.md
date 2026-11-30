---
status: accepted
date: 2026-11-02
issue: "#4"
---

# 0004. Run the poller as a tenant of the shared home cluster

Recorded on 2026-11-30 from the original design spec.

## Context

The home k3s cluster now hosts several independent systems and is managed from its own repository, which provides one isolated namespace per system and publishes the rules for tenants. The poller needs a secret (the route and the push token) on the cluster.

## Considered options

1. This repository configures the node and the cluster for itself.
2. This repository is a tenant: it owns everything inside its namespace and nothing outside it.

## Decision outcome

Chosen option: "tenant", because each repository then describes only its own system, and the cluster's rules stay in one place.

- The namespace `are-you-late` is provided by the cluster's repository. This repository never creates it and never creates cluster-scoped objects.
- The deploy runs from the workstation through `kubectl` only: no SSH, no files on the server.
- No secret is stored in any repository, not even encrypted. The values live in a file in the owner's home directory, readable only by them, and reach Kubernetes only through stdin, with server-side apply so they never appear in an annotation, and never in command arguments, Ansible variables or logs.

## Consequences

- Good: the cluster can host other systems without this repository knowing them.
- Bad: the secrets file exists only on the workstation; it must also be kept in a password manager.
