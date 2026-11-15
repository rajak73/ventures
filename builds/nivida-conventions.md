# Nivida code conventions (for builder agents)

Project: /Users/rajakumar/nivida — Node 22 (`export PATH=$HOME/.nvm/versions/node/v22.23.1/bin:$PATH`), node:sqlite,
server-rendered HTML, one dependency (pdfjs-dist). Spec: /Users/rajakumar/ventures/builds/nivida-spec.md.

Read before writing code: src/app.js (route patterns), src/web/framework.js (Router, ctx helpers), src/views/ui.js
(components; html`` auto-escapes), src/views/bids.js and src/views/clients.js (example views), src/services/bids.js and
src/services/vault.js (example services), src/db.js (schema), src/services/plans.js, src/services/outbox.js,
src/services/deadlines.js, test/helpers.js and test/flow.test.js (test style).

Rules
- Routes: export `registerX(r, db, { page, file, actor })` from src/routes/x.js. `r.get/post(path, { auth: 'firm'|'owner'|'admin'|'any', multipart }, handler)`.
  Handlers get `(ctx, params)` and return `page(ctx, activeNavKey, title, body)` or `ctx.ok(url, msg)` / `ctx.fail(url, msg)` /
  `{ status, headers, body }` for downloads. Throw AppError/invalid/notFound from src/services/errors.js; POST errors become a
  flash + redirect back automatically. Every form needs CSRF: build forms with `form(ctx, action, body)` from views/ui.js.
- Firm scoping: every query for firm data must filter by `actor.firm.id` (a row of another firm is "not found", never "forbidden").
- Money is integer paise (src/lib/money.js: inr, toPaise, lineTax, roundDiv). Dates "YYYY-MM-DD" (IST); timestamps ISO UTC
  (src/lib/dates.js: clock, nowIso, istDateInput, fmtDate, fmtDateTime, addDays, financialYear).
- Use tx(db, fn) from src/db.js for multi-step writes; audit(db, actor, 'thing.action', 'entity', id, meta) for every change.
- Strict CSP: no inline <script>, no style="" attributes, no inline event handlers. Add CSS classes to public/styles.css (append
  a clearly marked section); behaviour (if any) goes in public/app.js (append; progressive enhancement only).
- Messages: enqueue(db, {channel:'email'|'whatsapp'|'sms', recipient, template, payload, firmId, dedupeKey}) from
  src/services/outbox.js; add a template to TEMPLATES there if needed (append only). WhatsApp only to opted-in people.
- Daily jobs: register with onDaily(fn) from src/services/jobs.js (fn(db), idempotent).
- QR codes: qrSvg(text, { label, px }) from src/lib/qr.js returns an SVG string (wrap with raw()).
- Tests: node:test files in test/*.test.js using test/helpers.js (makeApp, Browser, signup, giveConsent, fixture). No network,
  no ports (the sandbox blocks binding); everything in-process. Run one file:
  `node --disable-warning=ExperimentalWarning --test test/<file>.test.js`; full suite: `npm test`.
- Do not edit files owned by someone else unless the brief says so. Keep every existing test green.
