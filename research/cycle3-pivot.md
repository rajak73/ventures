# Cycle 3, round 2: reworked Remit Desk (A2) for re-scoring (2026-11-15)

Round 1 (6 panelists): no idea reached 7.0. Averages: **A Remit Desk 6.67** (vc 6, redteam 6, cfo 6, user 7, growth 7,
legal 8), B EO Desk 5.33, C GST Rescue 5.33, D FCRA 4.67, E Transfer Desk 3.67 (vetoes: redteam, user, legal on managed
transfers). B–E are dropped. Every change below is tagged with the panelist who asked for it. Unresolved objections are
listed at the end. Re-score on merits; do not raise a score just because a change was made.

New fact checked since round 1 (answers vc's "is a portal file possible?"): the Income Tax Department enabled the
**offline utility for Forms 145 and 146 from 15 Apr 2026**; Form 146 can be filed "Online Mode – through e-Filing portal;
Offline Mode – through Income Tax Department's Offline Utility", with an "Offline/Bulk upload" step that takes the
utility-generated file and a DSC ([ITD Form 146 FAQ](https://www.incometaxindia.gov.in/documents/d/guest/form-146-faqs);
[Taxscan](https://www.taxscan.in/top-stories/income-tax-dept-enables-offline-utility-for-forms-145-146-on-e-filing-portal-1444987);
[e-Filing offline utility help](https://www.incometax.gov.in/iec/foportal/help/offline-utility-statutory-forms)).
One CA blog (casahuja) says bulk upload was discontinued; the official pages say otherwise. Whether the utility's JSON
schema is public is still unknown, so the field sheet (below) is the baseline output and the utility file is a bonus.
Also checked: lower/nil deduction certificates for NRI property sales are now **Form 128 under s.395** (was Form 13 /
s.197), and the buyer's withholding duty is **s.393(2)** (was s.195) ([ClearTax](https://cleartax.in/s/form-128-income-tax)).

---

## A2. Remit Desk — the cross-border diligence desk for CA firms

**One line:** every foreign remittance a CA certifies gets a defensible working-paper file in under 20 minutes (repeat
payees in about 2), with the Form 146 data ready for the portal; the same desk handles the CA's other non-resident work
(quarterly non-resident TDS tie-out and NRI property-sale lower-deduction packs).

**Sold on diligence, not throughput** [vc, redteam, legal]. The pitch after CBDT's August 2026 drive and its caution to
CAs to "exercise due care, diligence and professional judgment" is: "if the department asks about a certificate, you
hand over one PDF". It is not "certify more, faster".

### Payer and price [cfo, user, redteam]
- **Payer:** the CA firm. The CA can pass the cost to the remitter (₹99 against a ₹1,500–5,000 fee).
- **₹99 per certificate**, or prepaid packs: 30 for ₹1,999 (₹67 each), 100 for ₹4,999 (₹50 each). Packs do not expire for
  12 months. **No unlimited plan. No monthly free tier: 3 free certificates once per firm.**
- **Repeat certificate** (same payee, same nature of payment, within 12 months): same price; the value is the time saved.
- **Form 128 (NRI lower-deduction) pack:** ₹299 per application. **Quarterly non-resident TDS tie-out:** free for firms
  that bought ≥10 certificates in the quarter, else ₹499 per remitter per quarter.
- A light certifier (4–7 a month, the median per cfo) pays ₹400–700 a month — about 4% of the fees they earn on those
  certificates — so the product does not depend on the heavy issuers CBDT is investigating [redteam, cfo].

### Product
1. **Remitter link, not payee link** [user]. The client (remitter) gets an expiring, OTP-gated link (no account) and
   uploads the invoice/agreement and the payee's papers (TRC, Form 41, no-PE and beneficial-ownership declarations).
   The link has a ready email the remitter forwards to the foreign vendor, with plain-English instructions and an
   editable declaration template. Optional direct vendor link if the remitter wants it.
2. **Payee master and copy-forward** [user, vc]. Each payee is stored once per remitter: country, TRC period, Form 41
   period, PE status, past natures of payment and rates. A repeat payment copies everything forward and **re-checks**
   validity: TRC expired, Form 41 for a different year, a new nature of payment, a bigger amount, a new bank account.
3. **Nature of payment and section** — suggested from the invoice text (AI optional) with the Income-tax Act 2025
   section, the RBI purpose code and the Form 146 category; **the CA confirms** [legal].
4. **Rate engine with sources** [legal, vc, redteam]. Act rate + surcharge + cess; DTAA rate for the top 25 treaties
   with the **stored article paragraph** shown next to the suggestion; MLI/PPT, beneficial ownership, PE and the
   "make available" test as **checklists the CA answers**, not conclusions; grossing-up when the remitter bears the tax.
   The CA picks the rate; the choice, user and time are logged. Treaty tables are reviewed by a practising
   international-tax CA before launch and at each change (cost in cfo's fixed cost) [legal, cfo].
5. **CBDT red-flag screen** [redteam, legal, vc]. The published flags (remittance large against the remitter's turnover,
   new or recently incorporated remitter, new payee, purpose drift from past payments, payee in a land-border country,
   many remitters paying the same payee through this firm). Each flag is **disclosed** and needs a CA note; flags are
   never "cleared" and the tool gives no advice on restructuring a payment to avoid a flag. A **"declined to certify"**
   record is a first-class outcome (an honest CA's evidence).
6. **Outputs.** (a) The **diligence working paper PDF**: documents received with validity, Act vs DTAA analysis with
   cited sources, checklists answered, red flags with notes, the CA's decision log. (b) The **Form 146 field sheet in the
   portal's panel order** with copy buttons, plus the offline-utility file if its schema is public. (c) The **Form 145
   Part C data sheet** for the remitter. (d) A **bank pack** (signed Form 146 PDF + acknowledgement + UDIN + covering
   note). (e) The **UDIN register** — the CA records and verifies the UDIN; we never generate it, never log in to the
   portal, never file [legal].
7. **Quarterly non-resident TDS tie-out** [vc]. Certificates vs tax actually deducted vs challans vs the quarterly
   non-resident TDS return data, per remitter; differences listed before the return is filed.
8. **NRI property-sale desk** [vc, widening]. For an NRI seller: capital-gain working, the Form 128 lower-deduction
   application pack, the buyer's s.393(2) TDS sheet, and the Form 145/146 pair when the sale proceeds are repatriated.
9. **Free public check** [growth]: "Form 146 rate & red-flag check" — no login; nature of payment, section, DTAA rate
   with the paragraph, grossing-up, TRC/Form 41 validity, red flags. The PDF carries the CA's name only after the CA
   signs up. **No routing of remitters to subscribing CAs and no paid leads** [legal].
10. **Practice layer** (reused from Nivida): firm accounts, roles, client records, DPDP consent and processor terms,
    document vault with retention, outbox (email/WhatsApp), invoices to clients, subscription billing, audit log,
    backups, deploy kit.

### Answers to round-1 objections
- *"Small software pool (₹5–12 Cr at 100% share)"* [vc]: true for certificates alone. The non-resident TDS tie-out and
  NRI property work raise revenue per firm; the cfo's ₹1 Cr needs ~1 lakh certificates a year at ₹99 (8.4% share), or
  fewer with the add-ons. This is a ₹10–30 Cr-a-year business if it works, not a venture-scale one on its own; the
  larger path is the cross-border tax desk (FEMA reporting is held in reserve).
- *"Gen TDS costs ₹3,500/year"* [vc, cfo, growth, user]: Gen TDS fills the form; it does not collect documents, keep a
  payee master, cite treaty paragraphs, screen CBDT flags or produce a working paper. Per-certificate pricing keeps the
  comparison to the ₹2,500 fee, not to the suite.
- *"Heavy users are the ones under investigation"* [redteam, vc]: per-certificate pricing means revenue comes from the
  many light-to-medium certifiers; the red-flag screen and decline record suit careful CAs and deter reckless ones.
- *"Foreign payees won't click"* [user]: the link goes to the remitter.
- *"Online-only filing removes the time saved"* [vc]: the official offline/bulk path exists; and the time saved is in
  document chasing, the analysis and repeat payees, not in typing.
- *"Incumbents can add a treaty table"* [vc, redteam]: likely over time. The moat is the payee master, the working-paper
  history (switching cost grows each month) and the CA network in study circles.

### Launch plan (from growth, kept)
Free check + 20 long-tail treaty pages (weeks 1–2) → TaxGuru/CAclubindia webinar and ICAI branch study circles
(weeks 3–4) → paid desk with 20 design partners (weeks 5–6) → Q4 (Jan–Mar) remittance peak → fintech referral deals
(revenue share to us only for software, never per-lead fees to CAs).

### Unresolved
- **CA volume distribution and willingness to pay per certificate are unverified** (cfo: proof that ≥300 firms issue
  ≥20 a month; vc: 10 firms prepaying). The first 30 days after launch test this with design partners.
- Part C share of the 12 lakh certificates is unknown.
- Offline-utility JSON schema: public or not.
- Treaty-table liability: contractual only, capped at 12 months' fees, plus PI insurance [legal].
- Regime simplification by CBDT would shrink the market (no sign of it; the drive points the other way).
