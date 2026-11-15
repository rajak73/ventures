# Cycle 2 red-team review (2026-11-14)

**Panelist:** redteam (ex-founder whose Indian startup failed, now a competitive analyst).
**Method:** I read /Users/rajakumar/ventures/research/cycle2-shortlist.md and the five source sections. I treated every claim as unverified and ran 12 web searches plus one fetch of a government page. Vendor pages are labelled as vendor claims. I did not use the researchers' ranking.

**Cross-cutting finding:** cycle 2 learned the right lessons (a dated duty, sold through professionals). It also brought in a new failure mode: **the channel professional often doesn't hold the data the product needs.** Customs brokers don't hold importers' packaging weights (A) or exporters' bank remittance records (B). Fire agencies don't want evidence trails that raise their own liability (C). Check this for each idea before trusting "sold through X".

---

## A. Import EPR Desk: plastic, e-waste and battery EPR for small importers, through customs brokers

**Score: 3/10. Veto: no (borderline).**

### Competitors and failures the brief missed or under-weighted
- **The consultant layer is large and already sells the annual return.** GreenSutra (https://greensutra.in/services/plastic-packaging-epr/), SetIndiaBiz, which says it has 18,000+ customers and sells annual-return filing for PIBOs (https://www.setindiabiz.com/epr-annual-return-compliance-india), Corpbiz, with "3,500+ expert advisors" for EPR post-compliance (https://corpbiz.io/epr-post-compliance-plastic-waste), Afleo, an EXIM consultancy that bundles EPR for importers (https://afleo.com/epr-for-plastic/), and Treelife (https://treelife.in/compliance/epr-registration-for-plastic-packaging/). Gravita, a listed recycler, publishes EPR compliance content to win business on certificates: https://www.gravitaindia.com/blogs/epr-for-plastics-in-india-rules-penalties-compliance
- **EPR software already exists:** the Aufait Technologies "EPR Management System" (https://aufaittechnologies.com/epr-management-system/ ; https://aufaittechnologies.com/blog/epr-compliance-india-digitization-guide/), plus Recykal (https://www.recykal.com/epr-plastic) and EcoEx for enterprises. Marketplaces earn on certificates, so they have reason to give small importers a free compliance view.
- **The customs check is a PDF upload.** Customs standing orders tell importers to attach the EPR registration in **e-Sanchit** when filing the bill of entry. Where a registration is still pending, proof of the CPCB application is enough, and the consignment is put under monitoring (Jawahar Customs SO 11/2023 and SO 04/2023: https://jawaharcustoms.gov.in/pdf/SO-2023/SO-11-2023.pdf ; https://jawaharcustoms.gov.in/pdf/SO-2023/SO-04-2023.pdf). Brokers already do this in seconds. "Registration proof in the form customs checks" is not a product.
- **No shutdowns found.** The category is young.

### Top 3 kill risks
1. **The trigger is a one-time job, and the yearly job is cheap and keeps slipping.** Customs checks *registration*, a one-time consultant job at about ₹9,999. The annual return is extended almost every year, and environmental compensation on a small importer's few tonnes is small. It competes with a ₹4,999 human who files the return for you, against ₹5,999 a year for software the importer has to operate.
   *Mitigation:* sell it as a production tool to EPR consultants, who file for hundreds of importers, not to importers or brokers. That is a different channel from the one pitched.
2. **The bill of entry doesn't hold the data.** A bill of entry describes goods and their value. It does not give **plastic-packaging weight by category (I–IV)**. That figure has to come from the importer, SKU by SKU, and the broker never sees it. Pre-filled "templates by product type" become estimates on a statutory return, which is a misdeclaration risk while CPCB is chasing fake certificates.
   *Mitigation:* a per-SKU packaging master the importer fills in once, with the consultant checking it. This is real work that a broker channel can't do.
3. **The money is in certificates, and the pitch avoids it.** Consultants and PWPs earn their margin on certificate procurement. The desk refuses certificate brokering (correctly, until PRO rules are checked), so the incumbents keep their best revenue and can give the compliance part away free. Other risks: CPCB could pre-compute obligations from ICEGATE data, and portal churn (the plastic portal closed on 28.06.2026 and moved to the Common EPR portal) breaks bulk-upload formats.
   *Mitigation:* none at launch. Later, a certificate referral only after legal clears the PRO question.

### What would have to be true
EPR consultants would find that a bulk-upload file accepted on the first try for 50+ importers saves real staff time, and pay for it every year even when the deadline slips.

**Must-have for the MVP:** an annual-return bulk-upload file that the **Common EPR portal accepts on the first try**, generated from a per-SKU packaging master for many clients and sold to EPR consultants.

---

## B. Niryat Ledger: shipment-to-money desk for customs brokers and export CA firms

**Score: 5/10. Veto: no.**

### Competitors and failures the brief missed or under-weighted
- **ExportEase** already checks IGST refund, drawback and RoDTEP status and "counts down the FEMA realisation window on every shipment", which is the core pitch (vendor listing): https://www.saasworthy.com/product/exportease
- **Seasaw AI** is backed by F4 and automates export compliance, including EDPMS and eBRC, with "a single view of all compliance statuses" for e-commerce and D2C exporters: https://f4.fund/startups/seasaw ; https://peerlist.io/seasaw/project/seasaw-ai
- **CHA and forwarder software is moving in.** Shipmnts offers customs status tracking through ICEGATE, shipping-bill and bill-of-entry document management and an analytics dashboard (https://shipmnts.com/products/customs). Kale Logistics has a Canopus customs-clearance product (https://kalelogistics.com/global-logistics-solutions/canopus-customs-clearance). Live IMPEX now markets "filing and finance" for brokers (https://www.liveimpex.in/post/simplify-filing-and-finance-with-live-impex-pro-built-for-brokers-backed-by-trust). One integration guide says ICEGATE offers **IGST-refund APIs to approved CHA software** (https://www.ivldsp.com/blog/connecting-erp-systems-with-government-portals-in-india-a-practical-guide-for-exporters-importers). The CHA software vendors own the broker's daily workflow and can add a refund-status tab easily.
- **ERP and add-on tools:** OptiEXIM tracks "incentives from Duty Drawback to RoDTEP" (https://www.ivldsp.com/products/optiexim), EXIM Shift (https://fnshiftsolutions.com/exim-shift), Cygnet (https://www.cygnet.one/topic/challenges-in-tracking-shipping-bills-across-idpms-and-edpms-systems/), and an AI-built customs-automation preview (https://xemi-preview-9n7.pages.dev/platform/customsautomation/).
- **Payment companies give this away.** Razorpay, PayGlocal, Skydo and Xflow publish EDPMS and eBRC help, and handle closure free for money that flows through them: https://razorpay.com/blog/edpms-and-idpms-compliance-guide/ ; https://payglocal.in/blog/how-to-get-ebrc-exporters
- **The government is building the rails.** An eBRC generated on DGFT is shared automatically with GSTN, ICEGATE and EDPMS. One vendor blog says DGFT offers eBRC APIs that fetch bank remittance records in bulk, and DGFT's Trade Connect e-Platform (trade.gov.in) added open APIs in Sep 2026 (for certificates of origin first): https://www.taxtmi.com/tmi_blog_details?id=900750 . Each step automated upstream shrinks the "what is stuck" gap.

### Top 3 kill risks
1. **The CHA holds the wrong half of the data.** A CHA holds shipping bills. The ledger also needs the **exporter's bank inward-remittance records (FIRA/IRM)**, DGFT eBRC data and GSTR-1, all on the exporter's side. EDPMS has **no public API**, only bank host-to-host links (ivldsp guide above). The CHA's job ends at shipment, and it can't keep the ledger current without the exporter's bank data each month.
   *Mitigation:* make export-focused CA firms the payer (they already hold GST and bank access), with CHAs only referring clients. This is partly a different product.
2. **Funded and free competitors on both sides.** Payment companies take small exporters' remittance flows and close eBRCs for free. ExportEase and Seasaw target the exporter directly. CHA software vendors can add refund status through approved ICEGATE APIs. A solo founder's "partner with the CHA software vendor" plan is a request, not a moat.
   *Mitigation:* specialise in goods exporters paid through their **own AD bank** (outside the payment companies), and own the **quarterly EDPMS declaration of bills up to ₹10 lakh**, the newest dated duty.
3. **The ledger goes stale.** It runs on uploads with no API. If any one of four streams lags, the "stuck" report is wrong, and a wrong report about a FEMA deadline is worse than no report.
   *Mitigation:* tie uploads to the quarterly declaration and the monthly GSTR-1 cycle the CA already runs, and show how fresh each data stream is on every report.

### What would have to be true
At least 5 of 10 CA or CHA interviews would confirm they already receive clients' bank remittance statements every month, and would pay ₹2,499 a month to turn them into declarations and alerts.

**Must-have for the MVP:** import the bank's remittance statement, auto-match it to shipping bills, and produce the **quarterly EDPMS declaration (bills up to ₹10 lakh) in a format at least two AD banks accept**. That is a dated duty and a filed output, not just a dashboard.

---

## C. Form B Desk: fire-safety compliance records for Maharashtra's licensed fire agencies

**Score: 4/10. Veto: no.**

### Competitors and failures the brief missed or under-weighted
- **FETS by OneCraft** lists its office in **Nashik, Maharashtra**. It does QR-scan extinguisher inspections, keeps inspection and maintenance history and takes service requests. The listing is on an odd domain, so verify it, but this is a local rival the brief said didn't exist: https://freedom251.com/apps/fets/
- **Other Indian and global QR fire-asset tools:** Firecek, QR-based equipment, inspection and alert records (https://webcatalog.io/en/apps/firecek); "Digitize Fire" by Soft Designers, India (https://www.softdesigners.co.in/?p=31425); We4Work's AI-built page for Surat, with AMC contract tracking and digital field checklists (https://we4work-elevate.lovable.app/surat/fire-safety-service-software); Revitag, QR inspections on iOS (https://apps.apple.com/app/id6832480812); ecesis barcode extinguisher inspection (https://ecesis.net/Fire-Extinguisher-Barcode-Inspection-Software.aspx); Lumiform, GoCodes, myosh, Fulcrum and GoAudits (https://goaudits.com/blog/best-fire-extinguisher-apps/).
- **Government portals are taking the filing.** MIDC already accepts Form B online in its Jan–Mar and Jul–Sep windows (https://eodb.midcindia.org/FireNoc.aspx ; https://legalitysimplified.com/?p=60814). MCGM publishes its fire checklists (https://portal.mcgm.gov.in/irj/portal/anonymous/qlChecklistFNc), and Pune is moving online (https://www.mypunepulse.com/?p=170501). The state's e-fire page currently offers only online provisional approval, not e-Form B: https://mahafireservice.gov.in/e-fire.php . With the 2025 amendment allowing online submission, an e-Form B with agency login is a plausible next step, and it would set the format.

### Top 3 kill risks
1. **Adverse selection: the agencies most in need are least likely to buy.** Compliance is 10–15% in Pune and 39% of high-rises have non-working systems. That suggests many Form Bs are issued with little real testing. A product built on photo, GPS and dual-signed evidence adds work and **creates a record that can be used against the agency** (false Form B is a criminal matter under Section 36). The agencies happy to sell paper certificates won't adopt it, and the honest ones are a minority of 847.
   *Mitigation:* create pull from the demand side. Get housing federations or MIDC to ask for "verified digital Form B", so societies demand it from their agency. Slow and unproven.
2. **The market is tiny and in one state.** At ₹5,000 AMCs and about 50 buildings per agency, ₹999–1,999 a month equals 3–5 AMC contracts for the agency. 100 paying agencies is about ₹24 lakh a year, and the ceiling in Maharashtra is around ₹1 Cr. Gujarat's rules for private fire safety officers are a different product.
   *Mitigation:* none inside the constraints. Accept a lifestyle-business ceiling.
3. **Timing and copying.** The January 2027 cycle is about 7 weeks away. A 4–6 week build leaves almost no selling time, in the agencies' busiest month, so the real test is July 2027. FETS, Firecek and AI-built clones already exist, and a state e-Form B could make the PDF pack redundant.
   *Mitigation:* release only the free pack generator before January, and build the per-asset history (the only real moat) over 2–3 cycles.

### What would have to be true
At least 20 of 100 agencies contacted would pay after a free January cycle, and municipal or MIDC portals would accept the tool's DSC-signed pack as it is.

**Must-have for the MVP:** a Form B pack, signed with the agency's own DSC, that **uploads without rejection on the MCGM, PMC and MIDC portals**. Acceptance by the regulator's own portal is the only proof that matters to an agency.

---

## D. QPR Desk: RERA quarterly-progress-report desk for CA firms (Maharashtra first)

**Score: 5/10. Veto: no.**

### Competitors and failures the brief missed or under-weighted
- **RERA Easy**, a Maharashtra compliance service, claims **"over 5,000 developers across Maharashtra"** (promotional press release, syndicated June 2025): https://www.tribuneindia.com/news/business/simplifying-real-estate-compliance-how-rera-easy-is-changing-maharashtras-property-market ; https://theprint.in/ani-press-releases/simplifying-real-estate-compliance-how-rera-easy-is-changing-maharashtras-property-market/2674939 . This is a services incumbent with developer relationships, the same buyers a CA channel would need.
- **ReraDesk** is more developed than the brief suggests. It has a CA page, state pages, QPR guides updated in Mar 2026, a "3-A/C Banking Monitor", and "Beta Access Open, 20 Firms Only". It is an SEO content machine aimed at the same CA channel: https://reradesk.pages.dev/ca.html ; https://reradesk.pages.dev/maharera-qpr-filing.html ; https://reradesk.pages.dev/pricing
- **The regulator's own platform is changing.** MahaRERA Order 65A/2026 **decommissioned the legacy portal from 11 May 2026**, and all applications now go only through **MahaCRITI** (portal 2.0): https://www.mondaq.com/india/real-estate/1789146/maharera-order-no-65a2026-decommissioning-the-legacy-portal-and-mandating-migration-to-mahacriti ; https://www.freepressjournal.in/amp/mumbai/mumbai-mahareras-new-portal-mahacriti-sees-over-2700-users-featuring-updates-new-registrations-and-complaints . A new portal is where structured QPR forms, validation and bank-account checks would appear, which is the job the tool proposes to do.
- Umber Ghar and Patron Accounting are already in the brief. Real-estate ERPs with RERA reports were not verified in this session.

### Top 3 kill risks
1. **The 8,212 notices may hit people who won't buy.** Projects that missed the QPR are mostly stalled, lapsed or neglected developers who ignore notices. Active developers already file through their CA. The headline pain may sit mostly with non-buyers.
   *Mitigation:* sample 100 of the noticed projects on MahaCRITI and count how many are active and still selling. Price the plan for active projects only.
2. **The regulator's portal can do the job.** MahaCRITI is new and will keep changing. With no API, the tool's output is a "pack to type into the portal", which is double entry that breaks whenever the portal's UI changes. If MahaRERA links the three designated bank accounts or adds form validation, the reconciliation module becomes redundant.
   *Mitigation:* anchor on what the portal will never hold: the CA's **Form 3 working papers** (withdrawal-to-cost reconciliation, evidence and sign-off history), which protect the CA's liability under scrutiny.
3. **A small, crowded niche.** The researchers' own TAM is about ₹5.3 Cr a year at full Maharashtra coverage. RERA Easy owns services relationships, ReraDesk targets the same CA channel with white-label and referral credits, and the number of CAs signing Form 3 for 10+ projects is unknown.
   *Mitigation:* win the CA study-circle route (WIRC) before ReraDesk does, and expand to Karnataka and Gujarat quickly. Partial.

### What would have to be true
At least 50 Pune, Thane and MMR CA firms would each certify Form 3 for 10+ active projects and pay ₹399 per project per quarter for a reconciliation file that protects their signature.

**Must-have for the MVP:** a Form 3 working-paper pack. Bank-statement CSV, then withdrawals checked against cost, a Form 1, 2 and 3 consistency check, and a versioned sign-off trail. This is the CA's liability shield, not a portal-entry helper.

---

## E. GMP Register: revised Schedule M quality records for small drug makers, through GMP consultants

**Score: 2/10. Veto: YES.**

### Competitors and failures the brief missed or under-weighted
- **CannyPQMS** (CannyMinds) is built for **CDSCO Schedule M** and other frameworks, with immutable audit-trail records and multi-level approvals. It is on-premise: https://www.cannymindstech.com/product/cannypqms
- **AmpleLogic** (Hyderabad) offers a cloud eQMS. G2 lists **about 8 months of implementation**, which shows how heavy a validated rollout is: https://g2.com/products/amplelogic-electronic-quality-management-system-eqms/pricing ; https://www.getapp.com/operations-management-software/a/electronic-quality-management
- **Laafon** sells a revised Schedule M self-audit instrument and a "CDSCO Schedule M compliance dashboard" ("Enforcement phase, no extension in force"). It is a cheap consultant-style product already in the channel: https://laafon.com/?p=9002 ; https://laafon.com/cdsco-schedule-m-compliance-dashboard/
- Caliber, Sarjen QEdge, Qualcy ($99/month), SimplerQMS, Qualio and QT9 were already in the brief.
- **The market is in a closure wave.** "Over 60% of small pharma units may face closure" (https://www.outlookbusiness.com/corporate/over-60-per-cent-of-small-pharma-units-may-face-closure-over-new-compliance-norms). The deadline (31.12.2025) has passed with no confirmed extension, and industry asked for more time to Apr 2027 (https://www.tribuneindia.com/news/himachal/pharma-msmes-seek-2-yr-extension-to-meet-revised-schedule-m-norms ; https://www.business-standard.com/industry/news/schedule-m-extension-for-msme-pharma-firms-unlikely-125122901058_1.html). GlobalData calls it a "fault line between regulators and MSMEs": https://www.globaldata.com/media/pharma/new-gmp-standards-in-india-expose-fault-line-between-regulators-and-msmes-says-globaldata/

### Top 3 kill risks
1. **Unvalidated software is a liability, not a fix.** Revised Schedule M expects validated computerised systems. A 5–6 week build by a solo founder with no pharma QA background has no GAMP-style validation, no supplier quality system and no audit history. An inspector who finds an unvalidated eQMS holding GMP records has found a data-integrity failure, which is worse than controlled paper. **Paper is still legally acceptable** if it is controlled.
   *Mitigation:* none within the builder constraints. This needs a QA co-founder and months of validation work.
2. **The buyers are cash-starved and leaving.** The binding cost is capex (HVAC, water, cleanrooms: ₹50 lakh–2.5 Cr per plant). Units that will survive have already hired consultants. The rest are closing or lobbying for extensions. A ₹96k-a-year subscription plus ₹25k onboarding is a hard sell to a plant facing closure.
   *Mitigation:* none. RPTUAS subsidy eligibility for software is unverified.
3. **The consultant channel is conflicted and the sales cycle is long.** GMP consultants earn on paper SOP sets and documentation days, which software would replace. Pharma buyers are conservative, and implementations take months (AmpleLogic about 8 months), which breaks the "revenue in 3–6 months" rule. Cheap self-audit products (Laafon) already fill the consultant price point.
   *Mitigation:* white-label for a consultant who brings validation expertise. That turns this into a services business.

**Veto reason:** regulated GxP software needs validation and domain credibility that a solo non-QA founder can't supply in 6 weeks. Paper stays legal. The buyers are in a capex-driven closure wave, and sales cycles exceed the 3–6 month revenue window. The likely outcome is no sales, or worse, a client cited for relying on unvalidated software.

**Must-have for the MVP (only if it is revived with a QA partner):** a full computerised-system validation dossier (URS, IQ, OQ, PQ, supplier audit pack and data-integrity controls) that a GMP consultant will sign off before any client goes live.

---

## Summary

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Import EPR Desk | 3 | no (borderline): customs checks only a registration PDF in e-Sanchit; the bill of entry has no packaging weights; returns are a ₹4,999 consultant job whose deadline keeps slipping | Annual-return bulk-upload file the Common EPR portal accepts first time, from a per-SKU packaging master, sold to EPR consultants | Will EPR consultants (not brokers) pay yearly for a production tool when the deadlines slip and environmental compensation is small? |
| B. Niryat Ledger | 5 | no | Bank remittance (IRM) import, auto-match to shipping bills, and a quarterly EDPMS declaration (≤₹10 lakh) at least two AD banks accept | Who actually holds exporters' monthly bank remittance data: CHAs, CA firms or nobody? |
| C. Form B Desk | 4 | no | DSC-signed Form B pack that uploads without rejection on MCGM, PMC and MIDC portals | Will agencies that sell Form B pay ₹999+/month for evidence trails that add work and liability? (FETS, Nashik, already exists) |
| D. QPR Desk | 5 | no | Form 3 working-paper pack: bank CSV checked against cost, Form 1/2/3 consistency check, versioned sign-offs | How many CA firms sign Form 3 for 10+ active projects, and are the 8,212 noticed projects buyers or dormant? (RERA Easy and MahaCRITI) |
| E. GMP Register | 2 | **yes**: needs validated GxP software and QA credibility a solo founder lacks; paper is legal; buyers are in a closure wave; sales cycles of about 8 months | Validation dossier signed off by a GMP consultant (only with a QA partner) | Would an inspector accept a startup eQMS without full validation? |

**Overall:** no cycle-2 idea survives the attack. B and D are the least bad, at 5, and both depend on a data-access question only interviews can answer. Kill E. Re-scope A to sell to EPR consultants or drop it.

---

## Round 2 (pivot)

**Method:** I read /Users/rajakumar/ventures/research/cycle2-pivot.md and ran 4 new searches: CA practice-management suites, GST-refund tools for CAs, DGFT's remittance-record (IRM) repository, and MahaCRITI with Forms 1–3. I give credit only where a change actually fixes an objection. My round-1 scores were B 5 and D 5.

### D2. RERA Desk: quarterly-compliance practice tool for CA firms (Maharashtra first)

**Score: 6/10 (up from 5). Veto: no.**

**Competitor check**
- **CA practice suites don't cover this.** Jamku is office, task and client management with Excel export (https://www.techjockey.com/detail/jamku-ca-office-management-software ; https://zoftwarehub.com/en-bh/products/jamku/features). Suvit automates accounting data entry into Tally and Vyapar (https://www.suvit.io/post/top-accounting-practice-management-software). CompuOffice is a CA office dashboard, with refunds only in the separate CompuTax income-tax product (https://www.computaxonline.com/product.htm?id=pro4). None mentions RERA certificates. The gap in CA tooling is real.
- **MahaCRITI** is now the only filing route (Order 65A/2026, from 11 May 2026). The QPR includes uploading Forms 1, 2 and 3. **24,817 of 33,029 projects did update their QPR for Jan–Mar 2026.** About 75% already file, so the buyers are CAs who already do this work in Excel, not rescue cases: https://www.constructionworld.in/amp/latest-construction-news/real-estate-news/maharera-issues-notices-to-8212-projects-for-missing-qprs/91176 ; https://www.punekarnews.in/?p=234421 . I found nothing showing MahaCRITI prepares reconciliations or checks the forms against each other.
- **ReraDesk** still pitches the same CA wedge: a CA page, white-label and a "3-A/C Banking Monitor". The "UDIN on Form 3" detail also comes from vendor guides (https://reradesk.pages.dev/guides/qpr-maharashtra.html ; https://taxguru.in/?p=1052924). Being pre-launch doesn't make it irrelevant. It is building SEO for exactly this buyer.

**What improved (real fixes)**
- **Billing only active projects** fixes my round-1 risk 1 (the 8,212 non-filers are mostly non-buyers). The target is now the roughly 25k projects that do file.
- **The Form 3 working papers** were my must-have, and they are in. The **data access is legally guaranteed**: a CA can't certify designated-account withdrawals without the bank statement, so this channel really does hold the data. That is better than B2.
- **Three-party collection by link**, where the architect and engineer sign their own forms with their own eSign or DSC, plus the "next project free" loop. That is real spread across professions, and the legal boundary is right (never signing for anyone, the Form 3 and Form 5 block, UDIN logged).

**What is still wrong**
1. **This is a time-saver for CAs, not a rescue.** Three in four projects already file, so the pitch is "save my articles' hours", and a CA's article clerks are cheap. ₹999 per project per quarter (₹3,996 a year) could be a large share of a small project's Form 3 fee, which is unverified. The CA has to pass it on or absorb it.
2. **The bottleneck is people, not software.** QPRs are late because the developer's accounts person and the architect respond slowly. A link speeds up collection but doesn't make people answer. If the "inputs status" board turns red every quarter for the same clients, the CA blames the tool.
3. **Small niche, easy to copy.** About 25k filing projects, so roughly ₹10 Cr a year at full Maharashtra coverage. ReraDesk is already aiming at this. Other states need different forms. The number of CAs certifying 10+ projects is still not counted.

**The one change that would raise it further:** **before the Jan 2027 QPR, get 10 Pune, Thane and MMR CA firms (each with 10+ active projects) to prepay that cycle.** In the product, make the designated-account reconciliation read statement PDFs from the 5 banks that hold most RERA accounts correctly, so the first run works on real data. Prepayment plus correct parsing makes it a 7.

**Must-have for the MVP:** Form 3 working papers from the real designated-account statement: withdrawals checked against cost and completion, a Form 1/2/3 consistency check, and a versioned sign-off with UDIN.

---

### B2. Export Realisation Desk: for export-focused CA firms, with customs brokers as referrers

**Score: 6/10 (up from 5). Veto: no.**

**Competitor check**
- **CA practice suites don't cover export realisation.** Jamku, Suvit and CompuOffice have nothing on eBRC, EDPMS or realisation (links above). Suvit only covers export sales in GSTR-1 (https://www.suvit.io/post/export-sales-zero-rated-supplies-gstr1).
- **RefundIQ**, listed on **ICAI's own AI use-cases page**, is a GST refund automation platform for CAs. It reconciles books against GSTR-1, 2B and 3B before drafting the RFD-01 refund form, with **ICEGATE shipping-bill reconciliation and a client portal listed as planned**. It goes after the same buyer through the CA institute itself: https://ai.icai.org/usecases_details.php?id=325
- **Multi-client GST suites CAs already pay for** could add this: KDK Spectrum Cloud (https://www.kdksoftware.com/spectrum-cloud-for-ca/gst/), IncorpX's multi-GSTIN practice dashboard (https://www.incorpx.io/gst-software-accountants), and Masters India (https://www.mastersindia.co/blog/gst-refunds-export-inputs-2025-cfo-compliance-playbook/).
- **Two of the pivot's arguments are weaker than stated:**
  - *"A bank can't show the exporter's other banks."* That's true, but **DGFT's IRM repository already gathers remittance records pushed by every AD bank for one IEC**, and only the IEC holder can see them. The per-exporter view across banks is free on DGFT. What is left as the wedge is the view across many exporters and the joining of the four streams (https://www.vjmglobal.com/blog/ebrc-system-revamped-by-dgft ; https://www.skydo.com/blog/e-brc-update ; https://taxguru.in/?p=1022439).
  - *"CAs already file exporters' GST refunds."* Only partly. For goods exported on payment of IGST, the **shipping bill itself is the refund claim**, with no RFD-01. The CA's role there is matching GSTR-1 Table 6A, not handling bank papers. RFD-01 work is mainly the LUT (ITC refund) route: https://tallysolutions.com/gst/igst-refund-exports-claim-without-bond/ ; https://tallysolutions.com/gst/gst-refund-for-exporters-application-process/

**What improved (real fixes)**
- **The payer moved from CHA to export CA firm**, which was my main round-1 objection. CAs who keep clients' books do get bank statements every month, so FIRA and IRM data is plausible.
- **The quarterly declaration for EDPMS bills up to ₹10 lakh, drafted in the exporter's name**, was my must-have. It is a dated duty with a filed output.
- **"Never mark a bill realised without a linked remittance record"** plus active-exporter pricing removes the stale-ledger liability and the cost of dead accounts.

**What is still wrong**
1. **The CA holds only part of the data.** Bank statements and GSTR data, yes. The **DGFT IRM repository is visible only to the IEC holder**, so the CA needs the client's DGFT login (credential sharing, a security and DPDP risk) or a monthly export from the client. The **AD bank's EDPMS outstanding statement** usually has to be requested from the bank by the exporter. "Zero retyping" therefore depends on the exporter fetching 2 of the 5 files every month.
2. **Competitors are converging from the CA side.** RefundIQ has ICAI visibility, and GST suites CAs already pay for can add the shipping-bill side. ExportEase and Seasaw cover the exporter side, and payment companies close eBRCs free for their own flows.
3. **Unknown market, plus liability and rule churn.** The number of export-focused CA firms with 20+ active exporters is not counted. ₹2,499 a month is about ₹125 per exporter, which the CA must pass on. The realisation rule changed four times in 12 months, so the rule engine needs ongoing upkeep, and one wrong deadline on a FEMA matter costs the CA's reputation.

**The one change that would raise it further:** **add D2's no-login collection link.** Each month the exporter gets a request to upload the DGFT IRM export and the AD bank's EDPMS statement, so the CA never needs the client's DGFT login. Then run **one real CA firm's month (20 exporters)** through it and measure how many of the 5 streams arrive without chasing. If 4 of 5 arrive, this is a 7.

**Must-have for the MVP:** the monthly no-login collection link (DGFT IRM Excel plus the bank's EDPMS statement), feeding remittance-to-shipping-bill matching and the quarterly declaration for EDPMS bills up to ₹10 lakh.

---

### Round 2 summary

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| D2. RERA Desk | 6 | no | Form 3 working papers from the real designated-account statement (top-5 bank formats): withdrawals vs cost, Form 1/2/3 consistency, versioned sign-off with UDIN | Will 10 CA firms with 10+ active projects each prepay ₹999 per project for the Jan 2027 QPR, when 75% of projects already file using Excel? |
| B2. Export Realisation Desk | 6 | no | Monthly no-login collection link (DGFT IRM export plus the AD bank's EDPMS statement) feeding remittance matching and the quarterly declaration for EDPMS bills up to ₹10 lakh | Without the client's DGFT login, how many of the 5 data streams does an export CA actually receive each month? |

**Round 2 view:** both concepts now survive as credible niche tools for CA firms. CA practice suites (Jamku, Suvit, CompuOffice) don't cover either job. D2 has the stronger data access, because the CA must see the account statement to sign Form 3. B2 has the bigger money at stake but depends on the exporter sending files. Neither reaches 7 until a paid pilot or a real month of data proves it.
