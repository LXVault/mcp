---
name: Server Axum References
description: References to the backend follow its rewrite in Rust and its new repository name, server-axum.
tags: [agents/history]
date: 2026-12-23
---

# Server Axum References

**Goal.** The backend was rewritten in Rust, and the owner is renaming its repository from
`server-expressjs` to `server-axum`. This repository should name and link the new one.

**Objective.** No current file names `server-expressjs` or calls the backend Express.

**Detail.** Comments and documentation only. The API is unchanged, so no code changes. History,
task records and released changelogs keep the old name, because it was true when they were
written.

## Plan

| # | Title | Scope | Branch | PR |
|---|---|---|---|---|
| 1 | Backend references | Links, comments and docs | `docs/server-axum` | #19 |

The links work once the owner has renamed the repository, so this waits for that. A patch
release is proposed as `2.0.2` and is not approved yet.

## Landed

### Task 1: `docs/server-axum`

Every reference now says `server-axum`, or just "the backend" where the framework did not
matter.

## Added later: post-quantum note

`wiki/environments/setup.md` names the Node.js versions (22.20 and 24.5) that offer a
post-quantum key exchange by default, according to Cloudflare's support list. The minimum in
`package.json` stays 18, so no user is locked out.
