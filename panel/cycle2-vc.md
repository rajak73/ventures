# Cycle 2 panel: VC review (seed-stage partner lens)

**Reviewer:** partner at an Indian seed fund (Bharat consumer + SMB SaaS). **Date:** 2026-11-14.
**Lens:** reachable market, why now, defensibility, can it become large, and would I write a ₹1–2 Cr pre-seed cheque after 3 months of traction.
**Method:** read /Users/rajakumar/ventures/research/cycle2-shortlist.md and every named source section. Ran 13 web searches on the claims that move a venture verdict: the rule texts, the competitors that are actually funded, the channel counts, and platform risk. I scored each idea fresh, without reference to the researchers' ranking or to cycle 1.

## How I read this cycle

- **Not every dated legal duty is a venture market.** A, C and D are cleaner dated duties than anything in cycle 1. But each one, done perfectly, is a ₹2–30 Cr revenue market. The researchers' own maths admits it: for QPR, full Maharashtra coverage is ₹5.3 Cr a year; for Form B, 847 agencies is the entire channel.
- **Two of the five are venture-shaped.**
  - **B** sits on the largest money flow in this cycle: export proceeds, IGST refunds and RoDTEP. Its category is attracting seed capital right now.
  - **E** has the highest contract value and the strongest switching costs (it holds a regulated unit's system of record).
  - Each has one unproven link that keeps it below 7.
- **Investor backdrop is unchanged.** Seed money is scarce, so the bar is paid repeat usage through a channel the founder does not personally run.
- **Export tech is being funded.** Xportel (seed, co-led by Rukam Sitara and Flipkart Ventures) and TreZix ($1.2M seed) both raised (sources under B). That helps B's follow-on story and also means B is not alone.

---

## A. Import EPR Desk — **Score 4/10**

**Why 4.**
- *Market.* 52,935 registered importers, each paying consultants about ₹5–10k per stream. That caps the plastic stream at about ₹30–50 Cr a year even at 100% capture, and importers are only 9% of packaging placed on the market. Their environmental compensation (EC) exposure is tiny, so willingness to pay for a *recurring* ledger is weak.
- *Why now.* Weaker than claimed (see the first claim below).
- *Defensibility.* The bill-of-entry → SKU packaging master is real work, but CPCB could compute obligations from ICEGATE itself.
- *Large?* Only if it becomes the broader **importer compliance desk sold through customs brokers** (EPR + BIS quality-control orders + Legal Metrology + e-waste/battery). That is a much bigger idea than the pitch.

**Claims wrong or overstated.**
- **Instruction 15/2026-Customs is mis-described.** It does not create a new clearance gate. The mandatory registration check came from Instruction 21/2025. Instruction 15/2026 is a *facilitation* order: customs must accept one-year EPR certificates as valid proof, the registration is treated as one-time, and the renewal condition is dropped ([TeamLease RegTech](https://teamleaseregtech.com/updates/article/59405/cbic-issued-a-notification-regarding-instructions-on-the-summary-of-ep/); [World Trade Scanner, "Renewal condition for EPR certificates dropped"](https://worldtradescanner.com/15-CBIC%20Instruction-09.09.2026.htm); [TaxClue](https://www.taxclue.in/news/customs-to-accept-one-year-epr-certificates-of-plastic-packaging-importers-as-one-time)). Customs therefore enforces a **one-time registration**, which consultants already sell for about ₹10k. The recurring part (annual returns, certificates) is exactly what customs does not check, and its deadlines slip every year.
- **The channel size is unverified and may be overstated.** The claim is 4,000–6,500 customs brokers. Commercial directories list only about 1,200–1,400 ([poidata](https://poidata.io/report/customs-broker/india); [Ken Research](https://www.kenresearch.com/india-customs-brokerage-market)). Directories undercount, but no official CBIC licence count was found. The "50 brokers × 20 importers" plan needs that number pinned down.
- **"Enterprise platforms don't chase small importers" is true today but fragile.** Recykal already markets reminders and auto-fill templates for quarterly and annual filings across all plastic categories ([Recykal EPR Plastic](https://www.recykal.com/epr-plastic)). A self-serve tier from them is one decision away.

**Veto:** No. It is legal, cheap and useful. It is a services-replacement micro-market, not a reason not to build.

**Must-have for MVP:** for a broker's 20 importers, take **bill-of-entry lines → packaging weights → category obligation**, computed correctly and exported in the CPCB bulk-upload format, white-labelled for the broker.

**30-day evidence.**
- *Raises the score:* 5 brokers sign the white-label plan and push it to ≥20 importers each; importers pay the ₹5,999 *annual* ledger rather than only the one-off return pack; the founder validates a wider "importer compliance desk" (BIS/Legal Metrology demand from the same brokers).
- *Lowers the score:* brokers treat EPR as a one-time registration job; buyers only want the ₹2,999 return pack; CPCB extends the 31.12.2026 deadline again.

---

## B. Niryat Ledger — **Score 6/10** (joint highest)

**Why 6.**
- *Market.* The largest money flow on this list: export proceeds, IGST refunds (one secondary source says ₹1.28 lakh Cr in FY26; unverified) and RoDTEP (₹18,233 Cr outlay). About 1.73 lakh exporting MSMEs at ₹10k a year is about ₹170 Cr of revenue headroom on the exporter side alone. Later revenue could come from working-capital and FX referrals through licensed partners.
- *Why now.* A genuinely fresh, dated change. The **FEMA (Export and Import) Regulations 2026 apply from 1 Oct 2026 with a 9-month realisation period (12 months for INR exports)** ([SCC Online, 29 Sep 2026](https://www.scconline.com/blog/post/2026/09/29/rbi-amends-fema-export-import-goods-services-regulations-2026/); [KS&K](https://ksandk.com/newsletter/rbi-amends-fema-export-and-import-regulations-2026-export-proceeds-realisation-period-reduced-to-nine-months/)). Quarterly EDPMS declarations and CGST Rule 96B add more. Public guides contradicting the rule is a real gap a free checker can fill.
- *Defensibility.* A persistent per-bill ledger joining four government streams is real work, but it depends on uploads (no ICEGATE or EDPMS API).
- *Large?* Yes, if it becomes the exporter's "money stuck" operating system. Payment companies (Skydo, Xflow) or banks are natural acquirers.

**Claims wrong or overstated.**
- **The 9-month clock is confirmed.** The shortlist is right, and Skydo's "15 months" guide is wrong.
- **"No one is built for this" is overstated.**
  - **Xportel** raised seed funding co-led by Rukam Sitara and Flipkart Ventures, with Venture Catalysts, for an export platform covering "compliance, documentation, logistics and post-shipment tracking" ([Entrepreneur India](https://india.entrepreneur.com/news-and-trends/rukam-sitara-and-flipkart-ventures-back-xportel/493479); [StartupTalky](https://startuptalky.com/news/xportel-seed-funding-rukam-sitara-flipkart-ventures/)).
  - **TreZix** raised a $1.2M seed for import/export operations SaaS ([Inc42](https://inc42.com/buzz/saas-startup-trezix-raises-funding-to-help-importers-exporters-digitise-operations/?login=1)).
  - **Impactsure** launched **SureMatch EDF, a realisation-management product for banks**, timed to the 1 Oct date ([CXOToday](https://cxotoday.com/media-coverage/impactsure-technologies-launches-surematch-edf-for-banks-in-india-ahead-of-rbis-oct-1-date-at-gff-2026/)). Banks are getting tooling, and a free bank-side exporter view is the most likely substitute.
- **The payer logic is the weak link.** A customs broker's job and liability end at shipment clearance (LEO). Realisation, eBRC and refunds belong to the exporter, its CA and its AD bank. "CHA as payer" is an assumption. Export-focused CAs, who already get paid for eBRC work, are the more natural payer.
- **The CHA count (~6,500 per FFFAI) is unverified.** Commercial directories show about 1,200–1,400 (see A).

**Veto:** No.

**Must-have for MVP:** **zero-retyping ingest.** A CA or CHA uploads the exports it already has (CHA-software job export or shipping-bill PDFs, plus bank IRM/FIRA statements). For every bill it gets the correct realisation deadline under the rule version that applies to that bill, an IRM↔SB match suggestion and Rule 96B exposure, rolled into a branded "money stuck" report per exporter.

**30-day evidence.**
- *Raises the score (to 7–8):* of 10 interviews (5 CHAs, 5 export CAs), ≥3 pay for a desk; the free deadline checker is used on ≥500 exporters' bills through association or WhatsApp sharing; one desk uploads its month-2 data without being chased; the report surfaces a concrete ₹ figure stuck per exporter.
- *Lowers the score:* CHAs say post-shipment isn't their business *and* CAs say the bank's EDPMS list is enough; uploads need manual cleanup; an AD bank or Skydo ships a free multi-bill realisation view.

---

## C. Form B Desk — **Score 3/10**

**Why 3.**
- *Market.* The entire paying channel is **847 agencies in one state**. At the proposed ₹999–3,999 a month, 100% penetration is roughly ₹1.5–2.5 Cr ARR. Other states have different regimes (Gujarat's FSO system), so expansion means rebuilding.
- *Willingness to pay.* No evidence that agencies pay for software. The free generator is the part that spreads, and it is the part clones already copy.
- *Defensibility.* Per-asset QR history is a nice wedge.
- *Platform risk.* Official online filing already exists in pieces (below).
- *Large?* Only as a national fire/life-safety field-service platform, which is a different and harder company.

**Claims wrong or overstated.**
- **The state is already moving filing online.** MIDC runs online Form B windows (1 Jan–31 Mar and 1 Jul–30 Sep), Pune has announced online submission, and the Directorate runs an e-Fire portal ([Legality Simplified on MIDC](https://legalitysimplified.com/?p=60814); [MyPunePulse](https://www.mypunepulse.com/?p=91203); [Maharashtra e-Fire](https://mahafireservice.gov.in/e-fire.php)). The window between "agencies still on paper" and "an official e-Form B with DSC login" may be short. The pack generator is what an official portal replaces first.
- The 1.2 lakh societies / 40,000 filers figures come from a 404 page (the researcher flagged this). The 10–15% Pune compliance figure is from 2023.
- The MIDC window running to March and September conflicts with the "January and July" framing. The real deadline pressure is softer than stated.

**Veto:** No. It is a fine bootstrapped tool, but not fundable at this size.

**Must-have for MVP:** an offline phone checklist that produces the **exact-wording, dual-signed Form B pack with dated, geo-tagged photos**, which a fire authority accepts in the January 2027 cycle.

**30-day evidence.**
- *Raises the score:* 20 agencies pay before the January cycle, averaging ≥30 buildings each; societies scan the QR tags; one agency switch pulls a new agency onto the product.
- *Lowers the score:* agencies use only the free pack generator; "₹999 is too much" from owner-run firms; any Directorate signal of an official e-Form B.

---

## D. QPR Desk — **Score 4/10**

**Why 4.**
- *Why now.* The dated duty is real and the regulator has teeth: the 8,212 show-cause notices are confirmed across outlets ([Free Press Journal](https://www.freepressjournal.in/business/maharera-cracks-down-on-8212-defaulting-builders-show-cause-notices-issued-for-failing-to-update-quarterly-progress-reports); [Outlook Money](https://www.outlookmoney.com/invest/maharera-flags-8212-projects-for-missing-qpr-deadline-gives-regulatory-warning); [Punekar News](https://www.punekarnews.in/?p=234421)), and 1,905 projects were suspended in 2025.
- *Market.* At ₹399 per project per quarter, full Maharashtra coverage is ₹5.3 Cr a year (the researchers' own maths). Pricing nearer the consultants' ₹15k-a-year anchor would lift the ceiling, but then the CA, who carries the certification liability, has to see more value than Excel.
- *Defensibility.* Three-party sign-off (architect, engineer, CA) gives a small cross-profession spread, but a clone (ReraDesk) already exists.
- *Large?* National RERA expansion is state-by-state rebuilding.

**Claims wrong or overstated.**
- **The 8,212 non-filers are the wrong proxy for demand.** My inference: missed QPRs skew toward stalled, lapsed or tiny projects, which are the least likely to pay. Active developers who file are already served by their CA's Excel.
- **States are digitising the certificate step themselves.** UP-RERA made digital, CA-submitted project certificates mandatory from the September 2026 quarter ([Realty Today](https://therealtytoday.com/news/news/up-rera-makes-digital-project-certificates-mandatory-from-september-2026-what-does-this-mean-for-developers-and-homebuyers/)). If MahaRERA follows, the "pack ready to type into the portal" value shrinks.
- **The "~20 Jan 2027" due date is unverified.** Vendor guides say 15 Jan 2027 ([ReraDesk guide](https://reradesk.pages.dev/maharera-qpr-filing.html)), and the researchers assumed 20 days.

**Veto:** No.

**Must-have for MVP:** a multi-project CA dashboard that **checks Form 1/2/3 consistency against the designated-account bank statement** and collects the three signatures, ready for the January 2027 QPR.

**30-day evidence.**
- *Raises the score:* 10 CA firms with ≥10 projects each pay for the January QPR; architects and engineers invited through sign-off sign up on their own; CAs accept a price above ₹1,000 per project per quarter.
- *Lowers the score:* "Excel is enough"; ReraDesk or others undercut; any MahaRERA filing-utility announcement.

---

## E. GMP Register — **Score 6/10** (joint highest)

**Why 6.**
- *Market and stickiness.* The highest contract value on the list (about ₹96k a year per site plus ₹25k onboarding) and the strongest switching costs. Once a unit's SOPs, training, deviations and CAPAs live in a system an inspector audits, it doesn't leave.
- *Why now.* The duty is in force and biting. The MSME deadline passed on 31.12.2025, a DCGI letter ordered inspections, and in Himachal only 10 of ~90 inspected units were fully compliant ([Medical Dialogues](https://medicaldialogues.in/amp/news/industry/pharma/schedule-m-shock-in-himachal-only-11-pharma-units-fully-gmp-compliant-162892); [YourStory](https://yourstory.com/smbstory/msme-drumsme-drugmakers-under-dcgi-lens-over-compliance)).
- *Large?* There is a credible expansion path to medical-device makers (ISO 13485 QMS), nutraceuticals and cosmetics, and to export GMP (WHO-GMP, PIC/S). Regulated-manufacturing vertical SaaS is a category funds understand.
- *Why not higher:*
  - The base may shrink: 4,000–5,000 closures were forecast, and capex (HVAC, water, cleanrooms), not software, is what fails most units.
  - The buyers are conservative.
  - The solo founder has **no pharma QA background**, which is a founder-market-fit gap I would weigh heavily at pre-seed.

**Claims wrong or overstated.**
- **"The system an inspector expects" overstates the mandate.** Revised Schedule M requires a quality system and *validated* computerised systems *if used*. A well-run **paper QMS is still compliant**. Moving to software adds a validation burden (URS/IQ/OQ, audit-trail review) for the unit. That makes the validation pack a cost of sale, not a feature, and lowers willingness to pay among the cheapest units.
- **Competition is closer than "enterprise eQMS plus global tools".** Qualcy sells at about the same price point ($99/month). India-focused vendors already market Schedule M packs: CannyMinds' CannyPQMS ([CannyMinds](https://www.cannymindstech.com/product/cannypqms)) and iFactory's Schedule M workflow ([iFactory](https://ifactoryapp.com/industries/pharmaceuticals/schedule-m-revised-india-pharma-gmp-rules)). Consultants sell self-audit kits ([Laafon](https://laafon.com/?p=9002)).
- **The unit count conflicts.** Figures range from 6,500 to 8,500, with about 26% having filed upgrade plans ([Outlook Business](https://www.outlookbusiness.com/corporate/over-60-per-cent-of-small-pharma-units-may-face-closure-over-new-compliance-norms)). I found no national tally of actual closures in 2026.

**Veto:** No. It is conditional on a named pharma QA advisor before launch and a vendor-supplied validation pack. Without both, I would not let it in front of an inspector.

**Must-have for MVP:** **document control plus deviation → CAPA with an append-only audit trail and re-authenticated e-signatures, shipped with a ready URS/IQ/OQ validation pack**, which a state drug inspector reviews without a data-integrity objection.

**30-day evidence.**
- *Raises the score (to 7):* 3 GMP consultants each commit ≥10 units; 5 units sign at ₹7,999/month plus onboarding; one unit's records pass a real or mock inspection.
- *Lowers the score:* units say "the consultant's paper SOP set is enough"; consultants refuse because software makes them dispensable; buyers balk at the validation work; the closure wave hits the target clusters.

---

## Overall view

B (Niryat Ledger) and E (GMP Register) are the only venture-shaped ideas this cycle. B sits on the biggest money flow and has a fresh, confirmed rule change. E has the highest contract value and stickiness. Neither reaches 7 until its weak link is proven: **who pays for B** (CHA vs export CA, against free bank-side tools) and **whether units will adopt validated software over paper for E** (plus a QA advisor). A, C and D are real dated duties in micro-markets: good bootstrapped products, not pre-seed bets.

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Import EPR Desk | 4 | No | Bill of entry → packaging weight → category obligation, correct and in CPCB bulk-upload format, white-labelled for brokers | Customs only checks a one-time registration (Instr. 15/2026 relaxed renewals), so will importers pay every year for the part nobody enforces? |
| B. Niryat Ledger | 6 | No | Zero-retyping ingest of existing CHA/bank exports → per-bill deadline under the right rule version, IRM↔SB match, Rule 96B exposure, branded "money stuck" report | Who actually pays: CHAs, whose job ends at shipment, or export CAs, and before banks (Impactsure EDF) or funded Xportel give exporters a free view? |
| C. Form B Desk | 3 | No | Offline checklist → exact-wording, dual-signed Form B pack with dated geo-tagged photos, accepted in the Jan 2027 cycle | Will owner-run agencies pay at all, and does an official e-Form B arrive before the per-asset record becomes a moat in an 847-agency market? |
| D. QPR Desk | 4 | No | Multi-project CA dashboard checking Form 1/2/3 against the designated-account statement, with three-party sign-off | Are non-filers (8,212) mostly stalled projects that won't pay, and will CAs pay more than Excel costs before MahaRERA digitises certificates as UP-RERA did? |
| E. GMP Register | 6 | No (conditional on QA advisor + validation pack) | Validated document control + deviation/CAPA with audit trail and e-signatures that an inspector accepts | Will cost-squeezed MSME units choose validated software over a consultant's paper QMS, and can a founder without pharma QA background earn that trust? |

### Sources I added (accessed 2026-11-14)
- CBIC Instruction 15/2026: [TeamLease RegTech](https://teamleaseregtech.com/updates/article/59405/cbic-issued-a-notification-regarding-instructions-on-the-summary-of-ep/), [World Trade Scanner](https://worldtradescanner.com/15-CBIC%20Instruction-09.09.2026.htm), [TaxClue](https://www.taxclue.in/news/customs-to-accept-one-year-epr-certificates-of-plastic-packaging-importers-as-one-time), [VATupdate](https://www.vatupdate.com/2026/09/10/cbic-clarifies-epr-registration-verification-for-importers-of-plastic-packaging/)
- Recykal EPR: [recykal.com](https://www.recykal.com/epr-plastic)
- Customs broker counts: [poidata](https://poidata.io/report/customs-broker/india), [Ken Research](https://www.kenresearch.com/india-customs-brokerage-market)
- FEMA 2026 realisation period: [SCC Online](https://www.scconline.com/blog/post/2026/09/29/rbi-amends-fema-export-import-goods-services-regulations-2026/), [KS&K](https://ksandk.com/newsletter/rbi-amends-fema-export-and-import-regulations-2026-export-proceeds-realisation-period-reduced-to-nine-months/), [Taxmann](https://www.taxmann.com/post/blog/rbi-restores-export-proceeds-realisation-period-to-9-months/)
- Export-tech competitors: [Entrepreneur India: Xportel](https://india.entrepreneur.com/news-and-trends/rukam-sitara-and-flipkart-ventures-back-xportel/493479), [StartupTalky: Xportel](https://startuptalky.com/news/xportel-seed-funding-rukam-sitara-flipkart-ventures/), [Inc42: TreZix](https://inc42.com/buzz/saas-startup-trezix-raises-funding-to-help-importers-exporters-digitise-operations/?login=1), [CXOToday: Impactsure SureMatch EDF](https://cxotoday.com/media-coverage/impactsure-technologies-launches-surematch-edf-for-banks-in-india-ahead-of-rbis-oct-1-date-at-gff-2026/)
- Maharashtra online fire filing: [Legality Simplified (MIDC)](https://legalitysimplified.com/?p=60814), [MyPunePulse](https://www.mypunepulse.com/?p=91203), [Maharashtra e-Fire](https://mahafireservice.gov.in/e-fire.php)
- MahaRERA notices and RERA digitisation: [Free Press Journal](https://www.freepressjournal.in/business/maharera-cracks-down-on-8212-defaulting-builders-show-cause-notices-issued-for-failing-to-update-quarterly-progress-reports), [Outlook Money](https://www.outlookmoney.com/invest/maharera-flags-8212-projects-for-missing-qpr-deadline-gives-regulatory-warning), [Punekar News](https://www.punekarnews.in/?p=234421), [Realty Today: UP-RERA](https://therealtytoday.com/news/news/up-rera-makes-digital-project-certificates-mandatory-from-september-2026-what-does-this-mean-for-developers-and-homebuyers/), [ReraDesk guide](https://reradesk.pages.dev/maharera-qpr-filing.html)
- Schedule M: [Medical Dialogues](https://medicaldialogues.in/amp/news/industry/pharma/schedule-m-shock-in-himachal-only-11-pharma-units-fully-gmp-compliant-162892), [YourStory](https://yourstory.com/smbstory/msme-drumsme-drugmakers-under-dcgi-lens-over-compliance), [Outlook Business](https://www.outlookbusiness.com/corporate/over-60-per-cent-of-small-pharma-units-may-face-closure-over-new-compliance-norms), [CannyMinds](https://www.cannymindstech.com/product/cannypqms), [iFactory](https://ifactoryapp.com/industries/pharmaceuticals/schedule-m-revised-india-pharma-gmp-rules), [Laafon](https://laafon.com/?p=9002)

---

## Round 2 (pivot)

Same persona and lens as round 1. I read /Users/rajakumar/ventures/research/cycle2-pivot.md and used 3 of the 4 permitted searches. A change gets credit only if it fixes an objection I actually raised.

### B2. Export Realisation Desk (export CA firms pay; customs brokers refer) — **Score 7/10** (was 6)

**What improved, and it is real:**
- **My biggest open question is answered by structure.** The payer is now the export CA firm. It already receives the exporter's bank statements, shipping bills and GSTR data every month and is already paid for refund and eBRC work. The customs broker, whose job ends at clearance (LEO), becomes a referral channel. This is the change I asked for.
- **Zero-retyping ingest now fits an existing monthly routine.** The import runs on files the CA already handles, which answers "will anyone upload monthly?". That was the stale-ledger risk.
- **Pricing per *active* exporter** (a shipping bill in the last 90 days) stops paying for dormant clients, which helps net revenue retention.
- **Legal guardrails** (never mark a bill realised without a linked remittance; declarations stay the exporter's) remove the one liability that could sink a CA channel.
- **The wedge against bank tools is partly right.** A bank sees only its own EDPMS list and not the GST refund side. The weaker half of the argument: many small exporters use only one AD bank, so "across banks" matters less than "joins GST refunds with realisation".

**What is still wrong:**
- **New: there is a competitor in exactly this channel.** **RefundIQ**, featured on ICAI's own AI use-case page, is a multi-tenant GST-refund SaaS for CA firms. Its roadmap includes ICEGATE shipping-bill reconciliation for Rule 96 refunds ([ICAI AI use cases: RefundIQ](https://ai.icai.org/usecases_details.php?id=325)). EXIM Shift (FnShift) already advertises AI matching of shipping bills, ICEGATE, ERP and bank realisations for larger exporters ([FnShift](https://www.fnshiftsolutions.com/exim-shift)). The CA's existing GST stack (Masters India, IRIS, Tally) is the natural home for an EDPMS/eBRC module. The risk is no longer "no one will pay" but "a module inside the CA's GST tool".
- **The number of export-focused CA firms is still unmeasured.** At about ₹3,500 blended per firm, 2,000 firms is roughly ₹8 Cr ARR. Getting past ₹50 Cr needs the exporter self-serve tier or later referrals for working capital and FX through licensed partners, and a CA channel tends to guard the exporter relationship.
- **Rule churn is a permanent maintenance cost.** It is also the reason to buy.

**Veto:** No.

**One change that would raise it further:** **own the CA's paid monthly refund job, not just the alert.** Add IGST refund reconciliation (Rule 96: shipping bill ↔ GSTR-1 6A ↔ 3B, fixing SB00x errors) and working papers for refunds under LUT (RFD-01) to the same ledger. The CA then does its *billable* work inside the desk, which gives daily use and is the best defence against RefundIQ and the GST incumbents. Pre-sell 10 export CA firms in Tiruppur, Surat, Moradabad and Mumbai before building it.

**30-day evidence.** It goes to 8 if ≥3 of 10 export CA firms prepay, upload month-2 files unprompted, and the report surfaces a concrete ₹ amount stuck per exporter. It drops to 5 if CAs say "our GST software will add this", or if most target exporters already get eBRC and FIRA mapping free through Skydo or Xflow.

### D2. RERA Desk (CA firms' quarterly-compliance practice tool) — **Score 5/10** (was 4)

**What improved:**
- **My "the 8,212 non-filers are stalled projects" objection is fixed.** The concept now targets and bills only *active* projects (bookings in the last 2 quarters), and lapsed projects aren't billed.
- **Contract value is up about 2.5×.** At ₹999 per active project per quarter (about ₹4k a year), billed in advance, a CA firm with 20 projects is worth about ₹80k a year.
- **The Form 3 working papers are real CA work,** not form-filling: designated-account statement → withdrawals vs cost and completion → over-withdrawal flags, plus Form 1/2/3 consistency against the last quarter.
- **The architect/engineer "next project free" loop** is a credible low-cost spread mechanism across professions.
- **The legal design is clean:** each professional signs their own form, UDIN is recorded, there is a Form 3 / Form 5 conflict block, and nobody logs into the portal on anyone's behalf.

**What is still wrong:**
- **The ceiling is still small, and this is my main objection.** Full Maharashtra coverage is roughly 33,029 projects × ~60% active × ₹4k ≈ **₹8 Cr a year**. At a realistic 10–15% share that is ₹1 Cr or less. Other states mean rebuilding per state. Revenue does not touch the money flow (the 70% account), so there is no expansion lever beyond seats.
- **The "CA working papers" wedge is already claimed.** ReraDesk targets CAs explicitly and lists escrow reconciliation against the 70% rule, a Tally reconciler and a TNRERA 3-account monitor, at about ₹29,999 per project per year ([ReraDesk about](https://reradesk.pages.dev/about.html); [pricing](https://reradesk.pages.dev/pricing)). Terra Insight sells RERA/GST reconciliation to developers ([Terra Insight](https://www.terra-insight.com/real-estate-reconciliation-software-india/)). Being "pre-launch" is no moat when the copy time is weeks.
- **The pain is being absorbed by existing tools.** All QPRs have been filed on MahaCRITI since 5 May 2025 ([FPJ on MahaCRITI](https://www.freepressjournal.in/amp/mumbai/mumbai-mahareras-new-portal-mahacriti-sees-over-2700-users-featuring-updates-new-registrations-and-complaints)). One report says project-update compliance jumped from 0.02% to 62% under enforcement ([Rentu](https://rentu.in/property-news/maharera-compliance-project-updates-leap-from-0-02-to-62-amid-stringent-measure/1414)). Most active developers' CAs are coping with Excel, which caps the urgency to switch.
- **Deadlines still conflict** (15th vs 20th of the month after the quarter), as do the CA-registration rules. These are minor, but they must be right on day one.

**Veto:** No. It is legal, useful and cheap to test, but small.

**One change that would raise it further:** **price and sell the certificate pack per withdrawal from the 70% account, not only per quarter.** Forms 1/2/3 are needed each time money is drawn from the designated account. Charging per withdrawal pack puts revenue on the money flow and raises usage frequency. Paired with launching Maharashtra plus one more state (Karnataka or Tamil Nadu) together, it makes the ceiling a multi-state ₹20–30 Cr story rather than a single-state ₹8 Cr one.

**30-day evidence.** It rises if 10 CA firms with ≥10 active projects each prepay for the January 2027 QPR, and invited architects or engineers start their own workspaces. It falls if CAs say "Excel plus ReraDesk at ₹0 trial is enough" or won't pay ₹999 per project.

### Round 2 table

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| B2. Export Realisation Desk | 7 | No | Zero-retyping import of the CA's existing monthly files → per-bill realisation + IGST refund ledger, every "realised" linked to a remittance, plus a CA-branded "money stuck" report | How many export CA firms exist, and will 10 prepay ₹2,499/month before RefundIQ or their GST software (Masters India, IRIS, Tally) adds EDPMS/eBRC? |
| D2. RERA Desk | 5 | No | Form 3 working papers: designated-account statement → withdrawals vs cost/completion with over-withdrawal flags and Form 1/2/3 consistency, plus no-login sign links for architect and engineer | Will CAs pay ₹999 per active project per quarter over Excel and ReraDesk, and can it outgrow a ~₹8 Cr Maharashtra ceiling? |

**Round 2 view:** B2 is now fundable in shape and depends on 10 export-CA pre-sales and beating RefundIQ and the GST incumbents to the CA's desk. D2 is a sound product in a small market.

### Round 2 sources (new, accessed 2026-11-14)
- [ICAI AI use cases: RefundIQ](https://ai.icai.org/usecases_details.php?id=325), [FnShift EXIM Shift](https://www.fnshiftsolutions.com/exim-shift)
- [ReraDesk about](https://reradesk.pages.dev/about.html), [ReraDesk pricing](https://reradesk.pages.dev/pricing), [Terra Insight](https://www.terra-insight.com/real-estate-reconciliation-software-india/)
- [FPJ: MahaCRITI portal](https://www.freepressjournal.in/amp/mumbai/mumbai-mahareras-new-portal-mahacriti-sees-over-2700-users-featuring-updates-new-registrations-and-complaints), [Rentu: compliance 0.02% → 62%](https://rentu.in/property-news/maharera-compliance-project-updates-leap-from-0-02-to-62-amid-stringent-measure/1414)
