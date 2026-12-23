---
name: Code Optimization
description: The responsibility audit of the MCP server, the refactor that followed it, and what was left alone.
tags: [agents/history]
date: 2026-12-23
---

# Code Optimization

**Goal.** One responsibility per unit and one home for each fact.

**Objective.** `npm run typecheck` and `npm test` pass, and every tool returns the same result
for the same call, on success and on failure.

**Detail.** The owner asked for the audit on 2026-12-23. No tool name, description or schema
changes. Part of a coordinated change with `server-expressjs` and `client-reactjs`.

## Findings

| Finding | Evidence | Cost |
|---|---|---|
| Eight copies of one `try`/`catch` | Every handler in `src/tools.ts` | A new tool that forgets it throws, against the rule in `.agents/rules/repository.md` |

## Plan

| # | Title | Scope | Branch | PR |
|---|---|---|---|---|
| 1 | One shared tool handler | `src/tools.ts` | `refactor/tool-handler` | #17 |
| 2 | Release 2.0.1 | Version, changelog, closing entry | `release/2.0.1` | #18 |

The owner approved merging and version `2.0.1` on 2026-12-23.

## Not changing

* `src/index.ts`, `src/apiClient.ts` and `src/config.ts` each hold one concern.
* The registrations stay in one file: the descriptions are read together, and the surface
  check reads them through one function.

## Landed

### Task 1: `refactor/tool-handler`

`resultOf` in `src/tools.ts` holds the one `try`/`catch`, and each handler is a single call
through it.

Verified on 2026-12-23: typecheck and build pass, `npm test` reports 65 passed, and every tool
called before and after against a stub backend gives identical output when the backend answers,
refuses with 403, returns something that is not JSON, or cannot be reached.

### Task 2: `release/2.0.1`

Patch release: no interface changed. The changelog is `wiki/logs/2/0/1/CHANGELOG.md`.
