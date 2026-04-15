# Bug: `@vercel/otel` fetch wrapper stripped after HMR in dev mode

## Summary

`propagateContextUrls` in `@vercel/otel` stops propagating trace context (`traceparent` / `tracestate` headers) to outgoing `fetch()` requests after any HMR event in `next dev`. Manual `propagation.inject()` continues to work, confirming OTel context is active — only the automatic fetch instrumentation is broken.

## Steps to reproduce

```bash
npm install
```

**Terminal 1** — start the downstream server (logs incoming headers):

```bash
npm run downstream
```

**Terminal 2** — start Next.js dev server:

```bash
npm run dev
```

1. Open http://localhost:3000 — the page shows whether `traceparent` was received downstream
2. Check Terminal 1 — you should see `✅ traceparent: 00-...` (works on cold start)
3. Edit `app/page.tsx` — change the comment on line 1 (e.g., `v1` → `v2`) to trigger HMR
4. Refresh http://localhost:3000
5. Check Terminal 1 — `❌ traceparent: MISSING`

### Expected

`traceparent` header should be present on every request, including after HMR.

### Actual

`traceparent` is present on the first request after `next dev` cold start, but disappears after any HMR event and never comes back until the dev server is restarted.

## Root cause

In `packages/next/src/server/lib/router-server.ts`, `originalFetch` is captured **before** `@vercel/otel` instruments `globalThis.fetch`:

```
Timeline:
1. router-server.ts:139    → originalFetch = globalThis.fetch  (raw fetch, saved in closure)
2. ensureInstrumentationRegistered() → registerOTel() → globalThis.fetch = otelWrapper
3. patchFetch()             → wraps otelWrapper with Next.js cache layer
   Call chain: user code → Next.js → OTel → real fetch  ✅
```

On every HMR event, `resetFetch()` is called by the hot reloader (`hot-reloader-turbopack.ts:643`):

```typescript
// router-server.ts:155-158
const resetFetch = () => {
  globalThis.fetch = originalFetch   // ← raw fetch from step 1, OTel wrapper gone!
  ;(globalThis as Record<symbol, unknown>)[NEXT_PATCH_SYMBOL] = false
}
```

Then `patchFetch()` re-wraps on the next request, but now it wraps the **raw** fetch:

```
After HMR:
4. resetFetch()             → globalThis.fetch = raw fetch (pre-OTel)
5. patchFetch()             → wraps raw fetch with Next.js cache layer
   Call chain: user code → Next.js → real fetch  ❌  (OTel wrapper lost)
```

## Suggested fix

`resetFetch()` should restore to the fetch as it was **after** instrumentation, not before. Either:

- Re-capture `originalFetch` after `ensureInstrumentationRegistered()` completes
- Or have `resetFetch()` only strip the Next.js `patchFetch` layer while preserving any userland wrappers (like `@vercel/otel`)

## Relevant source locations

- `packages/next/src/server/lib/router-server.ts:139` — `originalFetch` captured too early
- `packages/next/src/server/lib/router-server.ts:155-158` — `resetFetch()` restores pre-OTel fetch
- `packages/next/src/server/dev/hot-reloader-turbopack.ts:643` — HMR calls `resetFetch()`
- `packages/next/src/server/dev/hot-reloader-turbopack.ts:1865` — HMR calls `resetFetch()`
- `packages/next/src/server/dev/hot-reloader-webpack.ts:1553` — HMR calls `resetFetch()`
- `@vercel/otel` `packages/otel/src/instrumentations/fetch.ts:469-577` — `instrumentFetch()` wraps `globalThis.fetch`

## Environment

- Next.js: canary
- `@vercel/otel`: ^2.1.2
- Node.js: 22+
