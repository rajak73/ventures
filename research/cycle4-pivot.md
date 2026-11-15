# Cycle 4, round 2: two reworked concepts for re-scoring (2026-11-15)

Round 1 (6 panelists): no idea reached 7.0. Averages: **A Theka Desk 6.00** (vc 6, cfo 7, user 7, redteam 5, growth 4,
legal 7), **C Surya Seva 5.50** (vc 4, cfo 5, user 6, redteam 4, growth 7, legal 7), B Naya TDS 4.83, D Society Khata 4.50,
E Suchna 4.00. No vetoes. B, D, E are dropped. Each change below is tagged with the panelist who asked for it. Unresolved
objections are listed at the end. Re-score on merits; do not raise a score just because a change was made.

Facts checked since round 1:
- **The wage duty is in the Code, not only the Central Rules.** OSH Code s.55(3) makes the principal employer answerable
  for unpaid contract-labour wages when the contractor defaults, with recovery from the contractor; Central Rule 98(8)
  sets the 7-day + 15-day timing ([TaxGuru](https://taxguru.in/?p=1072788); [Corporate Professionals](https://www.corporateprofessionals.com/articles/contractor-principal-employer-duties-obligations-and-vicarious-liabilities-under-labour-codes/)).
  So the liability applies under state rules too; only the timing and return dates may differ by state (Karnataka
  final rules still awaited) [legal].
- **Invoice-gating exists in enterprise tools:** eSparsh CLMS lists PF/ESI verification plus invoice verification and
  matching ([eSparsh](https://www.esparsh.in/innovations/contract-labour-management-system-clms/)); a Simpliance case study
  describes "invoice clearance based on compliance certificate for each vendor" ([Aparajitha](https://www.aparajitha.com/services/vendor-compliance-services/)).
  Both are site-centric: each principal employer makes each contractor upload into its own system [vc, redteam].
- **PM Surya Ghar:** still set to end in March 2027; an MNRE joint secretary said a second phase "would probably commence
  in March next year"; a 3–4 month extension is reported as under consideration, not announced
  ([Business Standard, Aug 2026](https://www.business-standard.com/india-news/govt-weighs-industry-proposals-for-next-phase-of-rooftop-solar-scheme-126080501770_1.html);
  [Energetica](https://www.energetica-india.net/news/mnre-plans-second-phase-of-pm-surya-ghar-by-march-2027)).

---

## A2. Theka Passport — one monthly compliance file per contractor, reused by every site it serves

**The change:** from a site tool to a **contractor-side network** [redteam's must-have]. A labour contractor typically
serves several principal employers, and today uploads the same ECR, ESIC challan and wage proof into each client's portal
or email. In A2 the contractor keeps **one monthly passport**; each client site it serves gets its **own** verified view
and its own release/hold decision for its own workers. Each new site brings contractors who already have passports;
each contractor brings its next site.

**Payers and price** [cfo, growth]
- **Principal employer:** ₹499 per active contractor per month (contractor with workers at the site that month), minimum
  ₹2,999 per site; February annual-return pack ₹9,999 per site, billed separately.
- **PF/ESIC and labour-law consultants (white label)** [growth]: the consultant's brand and their client sites; ₹299 per
  active contractor per month at wholesale; the consultant sets their own fee.
- **Contractors are free** (their passport, their history, a shareable "verified" badge for new clients).

**Product**
1. **Contractor phone link in Hindi, Marathi, Tamil, Gujarati, Kannada** with WhatsApp reminders on the 5th and 8th [growth].
   Upload ECR text file, ESIC challan, wage register, bank transfer file/statement, licence and work orders. Files must be
   the ones downloaded from EPFO/ESIC portals; no portal logins stored or used [legal].
2. **Automatic reading** of the EPFO ECR file (UAN-wise wages and contributions), ESIC challan/contribution PDFs and bank
   files, so support stays ≤₹100 per contractor [cfo]. UAN and bank account numbers are masked after matching; no Aadhaar
   numbers or biometrics are collected [legal].
3. **Per-site variance sheet** [user, vc]: for each site and month — gate headcount (CSV from the site's attendance or
   biometric system, or a manual count) vs UANs with contributions vs ESIC IPs vs wages paid by bank vs state minimum wage
   and the 50% wage rule. Each gap is explained in one line.
4. **Release / hold ₹X** [vc, user, legal]: the hold amount is capped at the site's legal exposure (unpaid wages and
   contributions for that site's workers), cites the contract's set-off clause or the wages the site actually paid, and
   warns when holding a small-enterprise (Udyam) contractor's payment past 45 days triggers MSMED interest. Accounts
   records release/hold; the decision is the principal employer's.
5. **Wage-default clock:** when a contractor misses the wage date, the site sees the 15-day (or state-rule) clock to pay
   directly, the amount, and a recovery note against the next bill or security deposit.
6. **Licence and work-order tracker:** contractor licence (50+ workers) expiry alerts; work-order reports due within 15
   days on Shram Suvidha (we prepare, the user files).
7. **Annual return pack:** the principal employer's contract-labour annual return (Form XVII Part III under the Central
   Rules; the state form where state rules apply) built from the year's evidence; the user files it.
8. **Inspection vault:** every month's evidence per contractor and site, exportable as one PDF.
9. **Rules engine per state** [legal]: Central Rules or the state's rules for each establishment, versioned as states notify.
10. **Practice layer** (reused from Nivida): firm/site accounts and roles, consent and processor terms, vault with
    retention, outbox, billing, audit log, backups, deploy kit.

**Answers to round-1 objections**
- *"AmpleTrails, Digiliance, eSparsh, Simpliance, TeamLease already check challans / gate invoices"* [vc, redteam, growth]:
  they are site-centric and enterprise-priced (quote-led or ₹15k+/month). The contractor re-uploads into each. A2's unit is
  the contractor, shared across its clients, priced per active contractor for mid-size plants.
- *"Will contractors upload monthly?"* [vc, user, cfo]: one upload serves all their clients (less work than today), the
  site's release depends on it, and the passport is a selling point for new work.
- *"Will finance actually hold invoices?"* [cfo, user]: the hold is capped and cited, so it is defensible; s.55(3) puts the
  wage risk on the plant regardless of state.
- *"Slow enterprise sales"* [growth]: sell through PF/ESIC consultants who already audit contractors for many plants, and
  industrial-cluster associations; contractors spread it between sites.

**Unresolved**
- Whether contractors will keep a shared passport (some serve only one site).
- A big suite could add a contractor-side portal; the moat is the network of contractors and their history.
- State rules are not final everywhere; return formats may differ.

---

## C2. Surya Seva — the rooftop installer's file desk: every application, defect and visit on a clock

**The change:** from "after-sale suite" to the **per-file clock** that installers already lose money on [user, vc], with a
free phone tool as the hook [growth], and pricing per file so revenue follows volume [cfo].

**Payer and price** [cfo]
- The installer (vendor). **₹49 per install file** (charged when a file is opened), **₹2 per service system per month**
  for the maintenance register; no monthly minimum for the first 3 months, then ₹499/month minimum.
- Free offline phone tool: the defect-proof pack for any single defect [growth].

**Product**
1. **Application tracker with stage clocks** [user]: each install file from application to subsidy release, with the
   60-day guidance clock and each DISCOM stage (feasibility, net meter, inspection). **DISCOM delays are logged with dates**
   as evidence that a slow file is not the vendor's hoarding (the ground for the Aug 2026 deactivations).
2. **Defect-proof pack inside the 15-day window** [user, redteam, legal]: photos taken **only in the app's own camera**
   (server time, GPS and device data kept; no gallery uploads; no stamped overlays), inverter/meter serial captured, the
   consumer countersigns personally (OTP on their own phone or a wet-ink signature photo), PDFs named and sized to the
   portal's rules. Hindi, Gujarati, Marathi, Tamil, Telugu.
3. **5-year maintenance register** [cfo]: every installed system with serials and warranty, a visit calendar, visit
   records with photos, a QR sticker for the household to raise a complaint, and a renewal list for paid AMC after the
   free period.
4. **Escalation letters** to the DISCOM grievance cell for stuck files (the vendor sends them).
5. **No portal login, no scraping, no scheme name, PM photo or emblem in the brand** [legal]. Aadhaar and bank numbers
   are not stored.
6. **Not tied to the subsidy** [vc, cfo, redteam]: the same file clocks apply to non-subsidy rooftop installs (every
   grid-connected rooftop still needs DISCOM feasibility, net metering and inspection) and to the next phase if it starts.

**Answers to round-1 objections**
- *"The subsidy ends 31 Mar 2027"* [vc, cfo, redteam, user]: MNRE says phase 2 will probably start in March 2027 and a
  3–4 month extension is under consideration; neither is announced. Per-file pricing means revenue falls with volume
  rather than locking vendors into a plan, and non-subsidy and C&I rooftop files use the same clocks.
- *"Unpaid, unenforced 5-year maintenance"* [vc, redteam]: the maintenance register is an add-on, priced per system;
  the core is the per-file clock and the defect pack.
- *"Stamped photo overlays get flagged as edited"* [redteam]: in-app native capture only.

**Unresolved**
- Phase 2 terms and timing; a gap between phases would cut new files.
- MNRE could add a vendor app or change portal screens.
- Small installers are price-sensitive.
