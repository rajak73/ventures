# Nivida — build spec (cycle 1 winner, 2026-11-14)

**Nivida** (निविदा = "tender") is the bid desk for government-tender consultants in India. A consultant firm runs its whole practice on it: each seller client's document vault, every bid's requirement checklist (page-cited, including the buyer's added terms), re-checks when a corrigendum arrives, deadlines, post-award payment tracking and the firm's own billing to clients.

Panel verdict: 7.00 average (redteam 6, vc 7, growth 7, user 7, cfo 8 conditional on metering, legal 7), no veto. Panel files: ventures/panel/cycle1-*.md ("Round 2 (pivot)" sections).

## Non-negotiables from the panel
| # | Requirement | From |
|---|---|---|
| N1 | Built for the consultant firm. Client-facing output carries only the firm's brand ("Prepared by <firm>"). No direct seller plan that competes with consultants. | user, redteam, growth |
| N2 | One bid upload checks **every client** of the firm: go / no-go / check, with a "missing: X, Y" list and the exact upload checklist. | redteam, user, vc |
| N3 | Every requirement is **page-cited** (page number + clause number + quoted text), including the buyer-added ATC. "Verify before you submit" banner. Liability capped at fees in terms. | vc, legal, user |
| N4 | Corrigendum / new version: show what changed and re-check every client on that bid. | redteam, vc, user |
| N5 | Certificate-expiry tracker with alerts, and **bulk import** of client document metadata (CSV). | growth, user |
| N6 | **Seller consent on the seller's own phone by OTP**: vault storage (incl. bank documents), WhatsApp opt-in, price-memory opt-in. No message to anyone who has not opted in. | legal |
| N7 | Never store GeM passwords or OTPs (no field for them; reject text that looks like one in notes). Mask Aadhaar numbers everywhere (text fields, and warn on uploads). | legal, redteam |
| N8 | **Same-bid conflict flag**: if one firm prepares two or more clients for the same bid, show a warning and record an acknowledgement (Competition Act s.3(3) hub-and-spoke risk). | legal |
| N9 | No "GeM" name or logo in our branding. Refer to "Government e-Marketplace (GeM) bid documents" descriptively only. | legal |
| N10 | Payment-delay pack is a GeM incident / CPGRAMS complaint draft, **not** an MSEFC/ODR legal claim. | legal |
| N11 | Metering: Starter ₹2,999/mo (25 clients, 100 analyses), Pro ₹5,999/mo (75 clients, 250 analyses), then ₹49 per analysis. An *analysis* = a new bid document processed by the firm; checking more clients against an already-processed bid is free. 30-day free trial. | cfo |
| N12 | Fixed bid sections are parsed **by code**. Only the buyer-added ATC text may go to an AI model, and only when configured. Cache extraction by document SHA-256 (public documents), shared across clients and firms. Target ≤₹8 AI cost per new bid. | cfo |
| N13 | Consultant billing to clients uses the **consultant's own UPI ID** (QR + upi:// link). Money never touches us. | cfo, legal |
| N14 | Upload-only. No scraping of the portal from the product. | legal |
| N15 | Accuracy gate: back-test harness on ≥50 real public bids; report agreement on fields and requirements; target ≥95% before charging. | vc, user |
| N16 | White-label client report (print/PDF + WhatsApp text) and a firm referral code. | growth |
| N17 | Languages: UI English + Hindi; client report English / Hindi / Gujarati. | user |

## Modules (full system)
1. **Accounts**: firm signup (owner), staff invites, roles owner/staff, platform admin. Email+password (scrypt), sessions (hashed tokens), CSRF, login throttling, password reset via email outbox.
2. **Clients**: seller company profile (legal name, GSTIN validated, PAN masked, Udyam number, MSE class micro/small/medium/none, type manufacturer/service provider/trader, DPIIT startup number, state, contact, language), turnover by FY, past orders/experience.
3. **Consent**: firm sends a consent link; seller opens it on their phone, gets an OTP by SMS, accepts per purpose (vault, WhatsApp, price memory). Stored with text version, time, IP, phone. Withdraw any time (public link). Until vault consent, the firm can keep only the profile, not documents.
4. **Vault**: per-client documents with a type taxonomy (GST, PAN, Udyam, DPIIT, ISO 9001/14001/27001/45001, BIS, OEM authorisation (OEM + products), CA turnover certificate, balance sheets/ITR, experience/PO/completion certificates, MII/local-content declaration, EPF, ESIC, labour licence, PSARA, trade licence, shops & establishment, bank (cancelled cheque/mandate), non-blacklisting declaration, power of attorney, test reports (NABL), other). Issue/expiry dates. Private file storage (outside the web root, served only to the firm). Bulk CSV import of metadata. Expiry dashboard + reminders.
5. **Bids**: upload bid PDF → text by page (pdf.js) → deterministic parser for both GeM layouts (English-first 2024 and Hindi-first 2026 labels) → structured fields + ATC clauses → requirement list with citations. Cache by SHA-256.
6. **Checks**: requirement → document types / profile facts; per client: met / missing / expired / expiring / exempt / review / info; go / no-go / check. MSE exemption for turnover+experience when the bid allows it and the client is a micro/small enterprise with a Udyam document; EMD exemption for MSE manufacturers and service providers (not traders) and DPIIT startups; turnover average vs minimum; experience years. Manual override per item with note and audit.
7. **Corrigenda**: upload a new version; field diff + ATC clause diff (added/removed/changed); re-check all clients; notify.
8. **Deadlines**: bid end, bid opening, pre-bid, representation window (4 days from publication per the bid's own text), hard-copy EMD delivery (N days after bid end when the ATC says so), 48-hour representation after technical rejection; reminders T-7d, T-3d, T-1d, T-6h to firm users and opted-in clients.
9. **Post-award**: orders/contracts with delivery due, CRAC date, invoice, payment due (configurable days after CRAC; default 10, verify against current GeM GTC), ageing, and a GeM incident / CPGRAMS complaint draft (N10).
10. **Billing (consultant → client)**: the firm's GST invoices for its fees, UPI QR with the firm's own VPA, mark paid, receipts, statement per client.
11. **Outcomes & price memory**: result per client per bid (won / lost / disqualified + reason, rank, L1 price, own price) — prices only for clients with price-memory consent; per-category history inside the firm.
12. **Reports**: white-label checklist report per client per bid (print CSS; English/Hindi/Gujarati), WhatsApp share text.
13. **Plans & metering**: trial, Starter, Pro, overage, usage meter, our GST invoices to firms, payment by Razorpay payment link (adapter) or bank transfer marked by admin; read-only mode when unpaid.
14. **Referral**: firm referral code → one free month for both.
15. **Admin**: firms, usage, invoices, outbox, audit, extraction-feedback queue ("missed / wrong requirement" reported by users).
16. **Feedback loop**: users can flag a missed or wrong requirement on a bid; it goes to the admin queue and the back-test set.
17. **Ops**: outbox (WhatsApp Cloud API templates, email via Resend/webhook, SMS OTP via MSG91/2Factor; log adapter in dev), daily jobs, backups, preflight, release tarball, deploy kit (systemd + Caddy), GO-LIVE.md, data export/delete per client (DPDP).

## Tech
- Node 22 + node:sqlite, server-rendered HTML, one runtime dependency: pdfjs-dist 6.4.299 (PDF text). Async request handler.
- Libraries reused from Thokly: html, auth, ratelimit, multipart, qr, csv, csvparse, dates, gstin, money.
- Tests: node:test, in-process requests (sandbox blocks port binding). Fixtures: real public bid PDFs in test/fixtures.
- Corpus for back-test: ~/nivida-corpus (not shipped).

## Build order
1. Parser + requirements engine + back-test harness (the core; must be right).
2. Accounts, clients, consent, vault, bids, checks, reports (the sellable core, N1–N8).
3. Corrigenda, deadlines + outbox, plans/metering, billing, post-award, outcomes, referral, admin.
4. Independent label agents for the accuracy gate; review/bug-hunt agents; go-live kit; README.
