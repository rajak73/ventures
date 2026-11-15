# Cycle 4 research: per-unit volume (2026-11-15)

Angle: large unit volume, software already paid per unit or per month today, and a 2026 rule or a weak incumbent
that gives a new entrant a way in. I used 14 web searches and 5 page reads. Where I could not verify a number, I say so.
Several price sources are vendor blogs. They are marked.

**Screened out (short):**
- Jeweller HUID stock: big volume (2.37 lakh BIS jewellers, 65 crore HUID pieces ([PIB summary](https://superkalam.com/current-affairs/06-11-2026/bureau-of-indian-standards-hallmarking-875e59d6-9769-45e9-8d02-9aa35692c399))). But HUID support is already in cheap tools: from Rs 250/month ([Solitaire ERP](https://solitaire-erp.com/FAQ)) and myBillBook from Rs 999/yr ([vendor blog](https://codingclave.com/guides/best-jewelry-shop-software-india-2026)). Crowded, and the incumbent is not worse.
- PCPNDT Form F: crores of forms, but states run free online Form F portals ([Delhi](https://medicaldialogues.in/news/health/delhi-govt-launches-digital-portal-to-keep-check-on-illegal-sex-determination-145326)).
- Payslips: left to the labour-codes researcher. Pharmacy billing: not checked in depth. Marg-type incumbents are deeply rooted.

---

## Idea 1. Surya Seva Desk: the after-sale compliance desk for rooftop solar vendors

**Pitch:** one place where a registered rooftop vendor clears the 60-day backlog, answers inspection defects inside
15 days with portal-ready proof, and runs the 5-year free maintenance it owes every home.

**Payer:** the registered rooftop solar vendor (installer). MNRE counted 34,219 registered vendors, 29,469 of them
active, in Aug 2026 ([pv magazine](https://www.pv-magazine-india.com/2026/08/04/pm-surya-ghar-rooftop-solar-scheme-surpasses-5-million-households/)).
A later report says over 37,000 ([Republic](https://www.republicworld.com/india/exclusive-pm-surya-ghar-scheme-emerges-as-green-jobs-engine-over-37000-vendors-join-network-2026-10-15-138977), secondary).

**Unit volume:**
- Over 50 lakh homes have systems under the scheme. July 2026 was the best month ever at about 5.06 lakh homes
  ([pv magazine](https://www.pv-magazine-india.com/2026/08/04/pm-surya-ghar-rooftop-solar-scheme-surpasses-5-million-households/);
  [Mercom](https://mercomindia.com/pm-surya-ghar-powers-5-million-homes-total-capacity-hits-15-gw)).
  That is a run rate near 60 lakh installs a year.
- Every one of those homes carries a 5-year duty on the vendor. The official model agreement says the vendor gives
  "five (5) years Comprehensive Operation and Maintenance"
  ([Annex 2 model agreement](https://pmsg-production-public.s3.ap-south-1.amazonaws.com/download/Annex_2_Agreement_between_Consumer_Vendor.pdf);
  [REC framework](https://renewablewatch.in/2024/11/28/rec-releases-guidelines-for-vendor-operations-under-pm-surya-ghar/)).
  So the service base is 50 lakh+ systems and growing until about 2031.

**Software pool (my estimate):** 29,469 active vendors x Rs 1,500/month average = about **Rs 53 Cr a year**. Per unit it
is similar: Rs 2 per system per month on 50 lakh systems is Rs 12 Cr, plus Rs 49 per new install file on 60 lakh
installs is Rs 29 Cr. Realistic ceiling: Rs 40-60 Cr a year at 100% share. This is 5x the pools the panel rejected.

**Proof that software is already paid for this job:**
- Indian solar CRMs cost Rs 500-1,500 per user per month ([SurgePV](https://www.surgepv.com/compare/solar-crm-india-vs-global), vendor page).
- Quickest sells at Rs 6,999 per user a year, 3-user minimum ([Quickest](https://quickestimate.co/crm), vendor page).
- Vendors already buy PM Surya Ghar subsidy tracking: a Frappe customer story ([Sree Arka Greentech](https://frappe.io/stories/Sree%20Arka%20Greentech))
  and Fuzen's subsidy tracker ([Fuzen](https://www.fuzen.io/posts/solarflow_subsidy_tracker)).
- Gap in the proof: I found **no customer counts or revenue** for any of these. Spend is proven by price lists, not by
  revenue. The panel should treat this as medium proof.

**Why the incumbents are beatable:**
- They are sales tools (design, quotes, leads). The pain moved to after the sale in 2026:
  - Aug 2026: MNRE switched off 66 vendors for a month for "artificial hoarding" of applications. It repeated its advice
    that no application should sit over 60 days without reason ([SolarQuarter](https://solarquarter.com/2026/08/27/mnre-deactivates-66-pm-surya-ghar-vendors-over-rooftop-solar-application-backlog/)).
  - Oct 2026: new proof rules for inspection (FQI) defects. Vendors get 15 days. Photos must be geo-tagged and
    time-stamped. A consumer-signed undertaking on letterhead is needed. Files must be PDFs with strict names
    ([Construction World](https://www.constructionworld.in/energy-infrastructure/power-and-renewable-energy/pm-surya-ghar-tightens-proof-rules-for-solar-defect-rectification/98625)).
  - Vendor ratings decide who consumers see. In UP only 6 of 1,736 vendors were rated A ([Saur Energy](https://www.saurenergy.com/solar-energy-news/pm-surya-ghar-6-out-of-1736-vendors-in-up-rated-a)).
- Generic CRMs need custom setup for portal and DISCOM stages ([Sunbase](https://www.sunbasedata.com/blog/best-solar-crm-for-indian-epcs-in-2026-features-that-actually-matter), vendor blog).
- CEEW found the 5-year maintenance scope and visit frequency are not clearly defined ([CEEW](https://www.ceew.in/publications/how-big-is-india-residential-rooftop-solar-maintenance-market); page blocked my reader, taken from the search summary).
- The next phase may add a "Digital Solar Passport" per system and stricter service rules. This is a proposal, not a rule
  ([Business Standard via Vision IAS](https://dce.visionias.in/upsc-daily-news-summary/article/2026-08-06/business-standard/schemes-in-news/govt-weighs-industry-proposals-for-next-phase-of-rooftop-solar-scheme);
  [Quickest blog](https://quickestimate.co/blog/pm-surya-ghar-next-phase)).

**Kill check (free tools):** the national portal is free and is the system of record. Vendors see stages and the FQI defect
section there. But it does not run their field team, timers, photo capture, undertakings or a 5-year service calendar.
WhatsApp and Excel are the real free rival.

**What a free AI chatbot cannot copy:** a live register of every installed system (serials, warranty, visits); 15-day and
60-day clocks per file; field photos stamped with GPS, time and inverter serial; a pre-filled undertaking that the
consumer signs; output files that pass the portal's naming rules; a QR sticker on each inverter so the home owner can raise
a complaint.

**Approvals:** none for the software. No public portal API, so the vendor uploads by hand (we prepare the files). Do not ask
for vendors' portal passwords. Do not use the scheme name or emblem as the brand. Avoid storing Aadhaar or bank numbers.
WhatsApp API needs Meta approval (easy, but messages cost money).

**Price:** Rs 999/month (up to 30 open installs, 500 service systems); Rs 2,499 (150 installs, 3,000 systems, 5 field
users); Rs 4,999 (multi-DISCOM). Extra systems at Rs 1/month.

**First 100 paying vendors:**
1. The portal lists vendors per DISCOM with rank. Start with the lower-ranked vendors in big states.
2. A free "FQI proof pack" tool (photo + undertaking + file names) as the hook, then a 30-day trial.
3. Module and inverter distributors who sell to these vendors; state solar associations; Hindi, Gujarati and Marathi
   YouTube how-tos on clearing defects.

**Top 3 risks:**
1. The subsidy ends in March 2027 and the next phase is not yet decided. New-install revenue could fall sharply. The
   5-year service duty is the hedge.
2. MNRE may build a vendor app, or change portal screens often.
3. Small vendors are price-sensitive, and the solar CRMs' real customer numbers are unknown.

---

## Idea 2. Society Khata: Maharashtra housing-society books under the 2026 Rules

**Pitch:** maintenance bills, the 12% interest cap, sinking and repair funds, Form J and nomination registers, and ready
Y-4 / Y-5 / Y-6 packs for Maharashtra co-op housing societies. Sold through the society accountants who already keep the books.

**Payer:** the society (managing committee), at a per-flat price. Second plan for accountants who run many societies.

**Unit volume:** about 1.25 lakh co-operative housing societies in Maharashtra, 70% in the Mumbai region
([Housing.com](https://housing.com/news/maharashtra-proposes-new-rules-for-cooperative-housing-societies-draft-shared-for-feedback);
[FPJ](https://www.freepressjournal.in/pune/maharashtras-draft-co-operative-housing-society-rules-to-be-cleared-after-diwali-says-minister-babasaheb-patil)).
That is more than 1 lakh paying units. The flat count is **unverified**. At an assumed 40 flats average it is about 50 lakh
flats and 6 crore bills a year.

**Software pool:** 1.25 lakh societies x Rs 500/month = **Rs 75 Cr a year in Maharashtra alone**. Other states would add
to this later.

**Proof that software is already paid for this job (strong):**
- MyGate's FY25 operating revenue was Rs 173.5 Cr, up 80% ([Inc42](https://inc42.com/buzz/mygate-trims-fy25-loss-by-61-to-%E2%82%B915-4-cr/)),
  from about 25,000 societies and 40-50 lakh homes ([StartupTalky](https://startuptalky.com/news/mygate-turns-ebitda-positive)).
  That is roughly Rs 30 per home per month (my maths; it includes non-software revenue).
- NoBrokerHood's own FAQ puts society software at Rs 15-30 per flat per month for a 100-flat complex
  ([NoBrokerHood](https://www.nobrokerhood.com/blog/faqs-on-society-erp/)). Comparison blogs list Rs 3-15 per flat
  ([vendor blog](https://codingclave.com/blog/best-society-management-app-india-2026)). ADDA publishes plans ([SoftwareSuggest](https://www.softwaresuggest.com/adda/pricing)).

**Why the incumbents are beatable:**
- MyGate's 25,000 societies cover all of India. Maharashtra alone has 1.25 lakh. Most small, old, non-gated buildings
  are not on these apps (my inference from the numbers). Incumbents lead with gate security. One blog calls MyGate's
  accounting "basic" ([vendor blog](https://codingclave.com/blog/best-society-management-app-india-2026)).
- **The 2026 rule.** The Maharashtra Co-operative Societies (Amendment) Rules, 2026 were notified on 18 June 2026. They add a
  housing chapter, XI-B ([TaxGuru](https://taxguru.in/corporate-law/maharashtra-overhauls-co-operative-housing-society-rules.html);
  [FPJ](https://www.freepressjournal.in/mumbai/maharashtra-notifies-new-co-operative-housing-society-rules-bringing-dedicated-legal-framework)).
  Every society must now change how it works:
  - Interest on dues is capped at 12% simple a year. Many societies charged up to 21%
    ([Realty Today, draft](https://therealtytoday.com/news/regulatory/maharashtra-proposes-changes-to-housing-society-rules-interest-cap-redevelopment-loan-limits-and-voting-rights-for-nominees/)).
    Every defaulter ledger has to be worked out again.
  - Sinking fund of at least 0.25% and repair fund of at least 0.75% of each flat's construction cost every year.
  - Video general meetings must record attendance with date and time.
  - Form J member list and nomination register.
  - Form Y-4 provisional membership, Form Y-5 heir transfer with newspaper notices, and Form Y-6 recovery. Y-6 needs a
    certified ledger and resolutions.
  - New model bye-laws, to be adopted within 3 months of publication.
- Incumbents are already writing about it ([ADDA blog](https://blog.ind.adda.io/?p=22568)). So the window is real but contested.

**Kill check (free tools):** Excel and the accountant's own Tally. There is no free government tool for society books
(not found). A free chatbot can draft a notice. It cannot keep a per-flat ledger, work out 12% interest by day, or print a
certified Y-6 ledger.

**Workflow a chatbot can't copy:** ledgers per flat; bills with interest worked out by the bye-law rule; UPI receipts matched
to bank lines; fund schedules per flat; Form J, nomination and share registers with history; Y-4/Y-5/Y-6 packs; an
audit-ready trial balance for the panel auditor; a video-meeting attendance log.

**Approvals:** none. Use the society's own bank and UPI QR, so we never hold money (no payment-aggregator licence). The audit
itself stays with the panel auditor. Forms are templates, not legal advice.

**Price:** Rs 8 per flat per month, minimum Rs 399, paid yearly. Accountant plan Rs 2,999/month for up to 15 societies.

**First 100 paying buyers:**
1. Society accountants in Mumbai, Thane and Pune. Each is said to run many societies (**unverified**; check in 10 calls).
2. A free "12% interest re-calculator + Y-6 recovery pack" as the hook, in Marathi and English.
3. Secretaries' WhatsApp groups, housing federation training days, and local Marathi papers' rule explainers.

**Top 3 risks:**
1. Crowded. ADDA, MyGate and NoBrokerHood can add the Maharashtra rules quickly.
2. Committee sales are slow. Small old societies pay little.
3. Accountants may resist a tool that cuts their billable hours. Moving data out of Tally is painful.

---

## Ranking

**1. Surya Seva Desk.** The pain has deadlines and penalties: 15 days for defect proof, the 60-day backlog rule, and
switch-offs that have already happened. The buyers are businesses on a public list, so the first 100 are reachable. Unit
volume is the largest (60 lakh installs a year, 50 lakh+ systems under a 5-year duty). Its weak points: software spend is
proven only by price lists, and the subsidy cliff in March 2027. The panel should test both. If the next phase is
announced with a service-record rule, this idea gets stronger.

**2. Society Khata.** Better proof of software spend (MyGate's Rs 173.5 Cr), a lasting market and a real 2026 rule. But it is
crowded, sales are slow, and the rule is a "nice to fix", not a penalty clock. It is the safer, slower choice. It moves
up if 10 accountant interviews show they will pay for a multi-society plan.
