# 2.0.1

Released 2026-12-23.

The eight tools share one handler for turning a backend answer into a result.

**What you need to do: rebuild.** Run `npm run build` after updating. No tool name, description,
argument or setting changed, so client configuration stays as it is.

## Changed

* `src/tools.ts` handles success and failure in one place instead of once per tool.
