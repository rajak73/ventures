# Cycle 2, round 2: two reworked concepts for re-scoring (2026-11-14)

Round 1 (6 panelists): no idea reached 7.0. Averages: B Niryat Ledger 5.83, D QPR Desk 5.83, C Form B 4.83, A Import EPR 4.67, E GMP 4.00 (two vetoes). A, C, E are dropped. Each change below is tagged with the panelist who asked for it; unresolved objections are listed at the end of each concept. Re-score on merits.

---

## D2. RERA Desk — the quarterly-compliance practice tool for CA firms (Maharashtra first)

**Payer:** CA firms that certify Form 3 for several developers (and RERA consultants). Developers with 1–3 projects can buy directly but are not the target.
**Price:** ₹999 per *active* project per quarter, billed quarterly in advance [cfo]; free for the first 2 projects for one quarter; projects marked lapsed/stalled are not billed. Target segment = projects that are selling (bookings in the last 2 quarters), not the stalled non-filers [vc].

**Product**
1. **Multi-project CA dashboard:** every client project's QPR due date, status of each input and each signature, penalties at risk [vc, redteam].
2. **No-login collection link** to the developer's accounts person (bookings, receipts, spend, plan changes) and to the **architect and engineer**, who sign *their own* Forms 1 and 2 with their own DSC/Aadhaar eSign inside the link [user, legal, growth]. Each professional signs only their own form; we never sign for anyone [legal].
3. **Form 3 working papers:** import the designated (70%) account bank statement (CSV/PDF), match withdrawals to cost incurred and completion %, flag over-withdrawal; check Form 1/2/3 consistency against each other and the last quarter; keep the sign-off and version history [redteam, vc]. The CA records the UDIN; the tool blocks the same CA signing both Form 3 and the annual Form 5 audit for a project [legal].
4. **QPR pack:** a field-by-field sheet matching the MahaRERA (MahaCRITI) portal form, plus PDFs of the signed certificates, so the CA's staff can enter it in minutes. Upload-only; we never log in to the portal for anyone [legal].
5. **Spread loop:** an architect/engineer who signs in one CA's project gets their own free workspace ("next project free") [growth].
6. Later states: K-RERA, GujRERA, TNRERA (same pattern, different forms).

**Answers to round-1 objections**
- *"MahaRERA may digitise certificates (UP-RERA did; MahaCRITI is the new portal)"* [vc, redteam]: a portal that accepts certificates does not prepare them — the bank-to-cost reconciliation, consistency checks and three-party collection stay outside the portal. If the portal adds e-sign intake, our pack feeds it.
- *"Clones exist (ReraDesk, RERA Easy)"* [redteam]: ReraDesk is pre-launch (pages.dev, "early access"); RERA Easy targets developers. The wedge here is the CA's multi-project working papers, not the developer's filing form.
- *"How many CAs certify 10+ projects?"* [redteam, cfo]: unverified — the first test is 10 CA interviews in Pune/Thane/MMR through the ICAI WIRC RERA study group [growth].

**Unresolved**
- CA count and willingness to prepay are unproven.
- Whether Form 3 must be signed by a MahaRERA-registered CA [legal] (affects the target list, not the product).
- Easy to copy; the moat is the CA network and the working-paper history.

---

## B2. Export Realisation Desk — for export-focused CA firms (customs brokers as a referral channel)

**Payer changed:** export-focused CA firms, which already file exporters' GST refunds and handle eBRC, and therefore already receive the exporter's bank statements, shipping bills and GSTR data every month [vc, redteam, user, growth]. Customs brokers become a referral channel, not the payer.
**Price:** ₹2,499/month for up to 20 *active* exporters (a shipping bill in the last 90 days), then ₹99 per extra active exporter [cfo]; exporter self-serve ₹799/month.

**Product**
1. **Zero-retyping import** of the files the CA already gets: ICEGATE shipping-bill exports or CHA-software Excel, the AD bank's EDPMS/pending-export statement, DGFT IRM/eBRC Excel, bank FIRA/IRM statements, GSTR-1 Table 6A [vc, cfo, user].
2. **Per-shipping-bill ledger:** realisation deadline under the right rule version (shipment date → 9/15/9-month rule), days left, Rule 96B (IGST refund clawback) exposure, IGST refund status codes with the fix, RoDTEP/drawback status.
3. **IRM ↔ shipping-bill matching** (amount, currency, invoice, buyer) with suggestions; **no bill is ever marked "realised" without a linked bank remittance record** [legal].
4. **Outputs:** DGFT eBRC bulk-mapping sheet; the quarterly EDPMS exporter declaration (≤₹10 lakh bills) drafted in the exporter's name for the exporter to sign [legal]; a monthly "money stuck" report per exporter, branded with the CA firm.
5. **Alerts** at 180/240/270 days to the CA and (opted-in) exporter.

**Answers to round-1 objections**
- *"Who holds the bank remittance data? CHAs don't"* [redteam]: export CA firms do — it is the same data they use for GST refund claims.
- *"ExportEase, Seasaw, Xportel, bank tools"* [redteam, vc]: these are exporter-side or bank-side single-company tools; the CA's multi-exporter ledger across banks is the wedge. A bank can show its own EDPMS list, not the exporter's other banks or the GST side.
- *"Will anyone upload monthly?"* [growth, cfo]: the CA already handles these files for monthly GST work; the import is a step in that routine.

**Unresolved**
- Number of export-focused CA firms and their willingness to pay are unverified (10 interviews needed).
- Liability if a declaration is false (FEMA penalty up to 3×): terms cap liability at fees; declarations stay the exporter's [legal].
- Rule churn is both the reason to buy and a maintenance cost.
