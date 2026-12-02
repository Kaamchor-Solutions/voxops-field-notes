---
title: "Turbopack bundled PDFKit into a /ROOT font path, so every PDF export failed in production"
date: 2026-10-25
category: workflow-issues
module: command-dashboard
problem_type: integration_issue
component: tooling
symptoms:
  - "Export to PDF on AI Reports always showed \"PDF export failed. Try again.\""
  - "GET /api/reports/ai/{id}/pdf answered 500 {\"error\":\"Request failed\"} and the server logged nothing"
  - "Every PDF unit test passed, and PDFKit's .afm font files were present in the standalone output"
root_cause: config_error
resolution_type: config_change
severity: high
related_components:
  - api_layer
  - observability
  - testing_framework
tags:
  - turbopack
  - nextjs-standalone
  - server-external-packages
  - pdfkit
  - bundling
  - dirname
  - ai-reports
  - reproduce-before-fixing
---

# Turbopack bundled PDFKit into a /ROOT font path, so every PDF export failed in production

## Problem

AI Reports' **Export to PDF** failed on every attempt in production. The Next.js production build
bundled PDFKit into a server chunk. That rewrote PDFKit's `__dirname`-relative reads of its font
metric files into a literal `/ROOT/node_modules/...` path, which exists on no server.

## Symptoms

- The dashboard showed "PDF export failed. Try again." on desktop as well as on iPhone.
- `GET /api/reports/ai/{id}/pdf` answered `500 {"error":"Request failed"}`, and nothing was logged.
  The route's catch calls `dashboardError` (`app/api/instructions/route.ts`), which maps any
  unrecognized error to that bare 500. When queried during the investigation, production Log
  Analytics held only Easy Auth middleware lines.
- `tests/ai-report-pdf.test.ts` passed, because Vitest imports PDFKit unbundled from
  `node_modules`, where `__dirname` is real.
- The font files were present at `.next/standalone/node_modules/pdfkit/js/data/Helvetica.afm`.
  Output file tracing had copied them, so "are the fonts deployed?" checked out and pointed away
  from the cause.

## What Didn't Work

- **Guessing from the symptom.** The first report came from an iPhone, so PR #87 changed the export
  to delay `URL.revokeObjectURL`: iOS Safari cancels a blob download whose URL is revoked
  synchronously after `click()`. That is a real iOS behavior and the change stays, but it was never
  this bug. The request failed on the server before any blob existed. The guess shipped because the
  failure was not reproduced first.
- **Reading production logs.** There was nothing to read. The bare 500 carried no error name, and
  the route had no log line of its own.
- **Unit tests and a source-level PDF render.** Both exercise unbundled PDFKit, so both passed
  against the broken build.

## Solution

The fix shipped in PR #88.

1. **Keep PDFKit out of the server bundle** (`next.config.ts`):

   ```ts
   const nextConfig: NextConfig = {
     output: "standalone",
     turbopack: { root: fileURLToPath(new URL(".", import.meta.url)) },
     serverExternalPackages: ["pdfkit"],
   };
   ```

   The server then loads PDFKit at runtime through Next's external alias, a hashed
   `require("pdfkit-…")` whose symlink resolves into `node_modules`. PDFKit therefore sees its real
   `__dirname`, and the standalone output already carries its `js/data/*.afm` files.

2. **Make the next server failure explain itself.** On any 5xx, the PDF route logs
   `{"event":"ai_report_pdf_failed","error":<name>,"code":<code>}` — the error name and Node error
   code only, never content (`app/api/reports/ai/[id]/pdf/route.ts`).

3. **Test the built output, not the source.** `tests/rendered-html.test.mjs`,
   "ships PDFKit unbundled with the font data it reads at render time", does two things after
   `npm run build`:
   - it scans every `.js` file under `.next/standalone/.next/server/chunks/` and fails on
     `/ROOT/node_modules/pdfkit/`;
   - it loads PDFKit through `createRequire` rooted at the standalone `server.js` and renders
     Helvetica text to a `%PDF-` buffer.

   The test failed against the previous build and passes against the fixed one.

## Why This Works

When Turbopack inlines a `node_modules` package into a server chunk, the package's `__dirname`
no longer names a directory on the running machine. The broken chunk contained, verbatim:

```js
Helvetica:()=>eq.default.readFileSync("/ROOT/node_modules/pdfkit/js/data/Helvetica.afm","utf8")
```

`/ROOT` is the build's placeholder for the project root. Nothing maps it back at runtime, so the
first `document.font(...)` throws ENOENT. Listing the package in `serverExternalPackages` leaves the
`require` in place, and PDFKit resolves its data directory from its real install path.

The general shape: any dependency that reads its own files relative to `__dirname` (fonts, ICC
profiles, templates, WASM, native binaries) breaks the same way once bundled. Output file tracing
does not protect it. Tracing copies the files, but the bundled code no longer looks where they
were copied.

## Prevention

- **Reproduce a production-only failure on the standalone build before changing code.** This
  repo can do that locally in about a minute, without Azure:
  1. Start `postgres:16-alpine` in Docker, then run `npx drizzle-kit migrate` with `DATABASE_URL`
     pointing at it.
  2. Seed a `voice_demo_sessions` row, plus whatever rows the route reads. For AI Reports, that is a
     `complete` `ai_report_snapshots` row: `display_document_json` and `completed_at` set, and
     `frozen_input_json`, `claim_token`, `claim_expires_at`, and `failure_code` null, to satisfy the
     lifecycle CHECK.
  3. Run `node server.js` in `.next/standalone/` with `DATABASE_URL`, `DATABASE_SSL=disable`, and
     placeholder values for every key `parseVoiceDemoConfig` / `parseNodeRuntimeConfig` require.
     Use a syntactically valid storage connection string; the client does not connect at
     construction.
  4. Authenticate with an `x-ms-client-principal` header: base64 of
     `{"auth_typ":"aad","claims":[{"typ":"email","val":"<a VOICE_DEMO_VIEWER_EMAILS address>"}]}`.
     That is the same header `tests/rendered-html.test.mjs` uses.
- **After adding a server dependency that ships data files, check the build for `/ROOT`:**

  ```bash
  grep -rhoE '"/ROOT/[^"]{0,90}"' .next/standalone/.next/server/chunks \
    | sed -E 's#(/ROOT/node_modules/[^/]+).*#\1#' | sort | uniq -c
  ```

  On this repo's build, `next/dist` also appears there. That is Next's own code, and this
  investigation did not examine it. Any other third-party package in the list is a candidate for
  `serverExternalPackages`.
- **A route's bare 500 must log a category before it is returned.** `dashboardError` is shared and
  logs nothing for unknown errors. A route whose failures matter in production adds its own
  name-and-code line, as the PDF route now does.
- **Keep the rendered-suite test.** Removing `serverExternalPackages`, or a Next/Turbopack upgrade
  that changes how externals are emitted, fails it at `npm run test:rendered`, which `npm test`
  runs.

## Related Issues

- [green-test-gates-do-not-prove-a-feature-is-reachable.md](green-test-gates-do-not-prove-a-feature-is-reachable.md)
  covers the infra side of the same gap: a green suite that never exercised what production runs.
- [all-or-nothing-model-output-validation-failed-every-ai-report.md](../architecture-patterns/all-or-nothing-model-output-validation-failed-every-ai-report.md)
  is the AI Reports fix this followed. That PR (#87) also carried the iOS blob-URL change, which was
  a guess at this bug.
- [day-close-retried-forever-without-a-session-row.md](day-close-retried-forever-without-a-session-row.md)
  is the same observability shape: a bare failure code with no reason, answered by a
  category-only log line.
- [strict-mode-leaves-mounted-ref-permanently-false.md](../ui-bugs/strict-mode-leaves-mounted-ref-permanently-false.md)
  is the mirror case, where the failure appears in dev and not in production. The lesson is the
  same: when one runtime fails and another works, find what the failing runtime does differently,
  and make a test run there.
- `docs/AI_REPORTS_IMPLEMENTATION.md` (PDF export section) records the constraint as product
  behavior.
