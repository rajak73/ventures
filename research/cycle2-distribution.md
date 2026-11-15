# Cycle 2 research: distribution-first ideas (India, as of 2026-11-14)

**Angle:** ideas where a solo founder can reach paying customers cheaply through a channel they can control: an association, a profession that already sells to the buyer, a marketplace's seller base, built-in visibility where every use is seen by future buyers, or a community.

**Lessons from cycle 1, applied here**
- Every idea below was checked for free tools, AI-built clones and cheap rivals before it was kept. The clones I found are named. A rival existing is not a veto, but the moat then has to come from the channel and the data, not from the app.
- Each idea rests on a **dated legal obligation** (a fixed filing or certificate cycle with penalties) and, where possible, a **money flow** (the payer earns or saves money each time the product is used).
- Excluded: live auctions, B2B wholesale, GeM/tender tools, generic invoicing/khata, clinic queues, coaching fees, wedding invites, elder-care calls, MSME late-payment chasing, consumer AI apps, thin wrappers, care/community apps, lending/payments, fleets/inventory. None of the five ideas touches these.
- No licence-gated activity. Payments always go to the customer's own UPI or bank account; the product never holds money.

**Method:** about 60 web searches and page fetches on 2026-11-14, plus two official PDFs downloaded and parsed (the Maharashtra Fire Services licensed-agency list and the Form B guidelines). Every claim has a URL and a date where the source shows one. **"Unverified"** means I could not confirm it from a primary source. Numbers marked "my count" or "calc" are my own arithmetic.

---

## Summary table

| # | Idea | Who pays | Channel the founder controls | Legal or money trigger | Price | Score /10 |
|---|------|----------|------------------------------|------------------------|-------|-----------|
| 1 | **Form B Desk**: digital Form B + QR asset records for licensed fire-safety agencies (Maharashtra) | Licensed fire agencies (847 on the state list) | A public list with each agency's phone and email; QR tags and the digital Form B are seen by every society committee and fire officer | Form B every January and July (Maharashtra Fire Act 2006); notices, water and power cut-offs | ₹999–3,999 per month per agency | **7.3** |
| 2 | **QPR Desk**: RERA quarterly-compliance desk for CA firms and RERA consultants (Maharashtra first) | CA firms and RERA consultants; developers direct | CAs sign Form 3 for every project; architect and engineer invites spread it; ICAI WIRC events | Quarterly QPR; 8,212 show-cause notices in May 2026; ₹50k fine, account freeze | ₹399 per project per quarter | **6.6** |
| 3 | **Surya Seva Desk**: after-sales, 5-year CMC and complaint desk for PM Surya Ghar vendors | Rooftop-solar vendors | 34,219 registered vendors listed by DISCOM; every homeowner page carries a referral | 5-year free maintenance duty; MNRE complaint procedure (8+7+15 days, then deactivation) | ₹499–1,499 per month | **5.9** |
| 4 | **Title Desk**: title-search-report builder for bank-panel advocates | Panel advocates | Bar and panel-advocate groups; every report lands on a bank legal desk | Supreme Court 2025 order; RBI framework under consultation (July 2026) | ₹249 per report | **5.0** |
| 5 | **Disclosure Desk**: CBSE mandatory-disclosure and certificate tracker | CBSE schools | 250+ Sahodaya school clusters; a public disclosure page on every school website | CBSE circular, deadline 15 Feb 2026; affiliation extension every 5 years | ₹4,999 per school per year | **5.0** |

**Top 2: Form B Desk (#1) and QPR Desk (#2).** The reasoning is in the ranking section at the end.

---

## Idea 1: Form B Desk (fire-safety compliance records for licensed agencies, Maharashtra)

### One-line pitch
A phone-first workspace for Maharashtra's licensed fire-safety agencies. It turns each building's twice-yearly Form B into a checklist-driven, photo-evidenced and dual-signed digital pack, with a QR tag on every extinguisher, hydrant and pump that shows anyone who scans it when the item was last serviced and by whom.

### Target user (who, where, how many)
- **Payer:** fire-safety agencies licensed by the Directorate of Maharashtra Fire Services. The Directorate's official PDF, *"List of Approved Licensed Agencies Valid Up to 03.07.2028"* ([mahafireservice.gov.in PDF](https://mahafireservice.gov.in/license-services/List%20of%20Approved%20Licensed%20Agencies%20Valid%20Up%20to%2003.07.2028.pdf), downloaded 2026-11-14), has **847 numbered entries**. The list gives each agency's address, mobile number and email, and its licence class for hydrants/sprinklers, detection/alarm and passive protection. *My count from the PDF:* about 696 unique email addresses and about 787 unique mobile numbers. The city names that appear most often are Mumbai (about 232 mentions), Pune (about 144), Thane (66), Navi Mumbai (51) and Nagpur (28). Many licences were renewed with 2026 numbers.
- **End customers (who see the product):** buildings that must file Form B. A Propscience report, quoting data from the state fire directorate, says Maharashtra has **1.20 lakh registered co-operative housing societies and about 80,000 apartments**, and that only **about 40,000 housing complexes** had submitted fire-system maintenance reports ([Propscience](https://www.propscience.com/stories_detail/2392/only-40-000-maharashtra-housing-complexes-submit-reports-on-fire-system-maintenance); undated, and the page returned 404 when fetched, so these figures come from the search snippet only: *unverified*). Commercial buildings, hospitals, hotels and MIDC industrial plots also file Form B ([MIDC EoDB fire NOC page](https://eodb.midcindia.org/FireNoc.aspx)).

### The painful problem, with evidence
- **A twice-yearly legal deadline:** under Section 3(3) of the Maharashtra Fire Prevention and Life Safety Measures Act, 2006 and Rule 4(2), owners or occupiers must file a Form B, issued by a licensed agency, in **January and July** every year ([Directorate, *Guidelines to issue Form B*](https://mahafireservice.gov.in/circular/Guidelines%20to%20issue%20Form%20B.pdf); the current version cites IS 2190:2024 and IS 9457:2025, so it dates from 2025 or later, but the extracted text shows no exact date).
- **A heavy document pack:** the guidelines require a covering letter on the owner's letterhead, an appendix for each system, a copy of the AMC order (without the price), service and test reports **signed by both parties on the day of testing**, a site-inspection report **digitally signed by both parties**, dated photographs (pump pressure gauges with the top-floor hydrant open, alarm-panel tests, egress routes, switchover to backup power), mock-drill attendance, and the agency's licence. The certificate **must carry the same digital signature as the agency's licence**, and "there should not be any addition or deletion of any word(s)" in Form B. The guidelines explicitly allow letterheads, digital signatures and a **barcode system** (same PDF, clauses 6–9). Today this is mostly paper, WhatsApp photos and Word files (*assumption, to confirm in interviews*).
- **Low compliance and rising enforcement:**
  - Pune's fire chief said only **10–15% of housing societies** had completed Form B ([Security Today, 5 Feb 2023](https://securitytoday.in/pune-only-15-25-housing-societies-have-completed-fire-safety-examination)).
  - The Mumbai Fire Brigade served notices on **about 2,700 buildings** and took legal action against 64. Societies get 120 days to fix faults, after which electricity and water can be cut and prosecution started ([Lokmat Times, 8 Mar 2025](https://www.lokmattimes.com/mumbai/mumbai-2700-buildings-served-notices-for-fire-safety-violations-a507); seen via the search result, the page returned 403 when fetched).
  - **39% of high-rises** were found to have non-operational fire-fighting systems ([Free Press Journal, 14 Apr 2023](https://www.freepressjournal.in/amp/mumbai/mumbai-fire-safety-week-begins-form-b-mandatory-for-all-structures)).
  - The BMC asked the Fire Director for powers to levy fire-safety fines through **property-tax bills** ([Free Press Journal, 9 Jan 2025](https://www.freepressjournal.in/mumbai/mumbai-non-operational-fire-safety-systems-in-high-rises-endanger-lives-bmc-proposes-fines-through-property-tax-for-non-compliance)).

### Competitors (including free tools, clones and shutdowns)
- **No Form-B-specific product found** in four targeted searches (2026-11-14).
- **Generic AMC and field-service software:** EbizIndia AMC SaaS, which does not list fire safety ([ebizindia.com](https://www.ebizindia.com/amc-management-software.php)). Global extinguisher-inspection apps (myosh, GoCodes, InspectExtinguishers) are built for US NFPA rules, and a Capterra India review of "Life Safety Inspector" from an Indian extinguisher-servicing startup calls it "nothing but a nuisance" since go-live ([Capterra](https://www.capterra.in/software/123700/life-safety-inspector)).
- **AI-built clones already exist:** "We4Work fire safety service software" on a Lovable subdomain ([we4work-elevate.lovable.app](https://we4work-elevate.lovable.app/fire-safety-service-software)) and a Vercel-hosted fire-AMC site ([technofire.vercel.app](https://technofire.vercel.app/)). The software itself is easy to copy, so the moat must be the channel and the accumulated data.
- **Society apps:** ADDA publishes a free fire-safety audit checklist ([ADDA blog](https://blog.ind.adda.io/?p=20349)) and NoBrokerHood a maintenance checklist ([NoBrokerHood blog](https://www.nobrokerhood.com/blog/fire-extinguisher-maintenance-checklist/)). No Form B workflow was found, but they could add one.
- **IoT monitoring vendors:** the Maharashtra Fire Prevention and Life Safety Measures (Amendment) Rules, 2025 brought in an **automated continuous monitoring system (ACMS)**, certified by the licensed agency ([Lexplosion, 26 Jun 2025](https://lexplosion.in/maharashtra-fire-prevention-and-life-safety-measures-rules-2009-gets-amended-introduces-implementation-of-automated-continuous-monitoring-system-for-fire-fighting-system-in-a-building/)). Hardware sellers such as EazyIoT ([eazyiot](https://eazyiot-site.pages.dev/solutions/acms)) could bundle software. For now this is a complement: the agency still has to certify.
- **Free status quo:** paper registers, Word templates and the BMC upload page.

### Why now
- The 2025 rule amendment added the ACMS certificate and a **licensed fire and life-safety auditor** certificate, and allows **online submission** ([Lexplosion, 26 Jun 2025](https://lexplosion.in/maharashtra-fire-prevention-and-life-safety-measures-rules-2009-gets-amended-introduces-implementation-of-automated-continuous-monitoring-system-for-fire-fighting-system-in-a-building/)). The paperwork is moving online while agencies are still on paper.
- Online filing is spreading: Mumbai takes Form B on the BMC website ([FPJ, 14 Apr 2023](https://www.freepressjournal.in/amp/mumbai/mumbai-fire-safety-week-begins-form-b-mandatory-for-all-structures)), MIDC opens online windows (1 Jan–31 Mar and 1 Jul–30 Sep) ([MIDC EoDB](https://eodb.midcindia.org/FireNoc.aspx)), and Pune has announced online submission ([MyPunePulse](https://www.mypunepulse.com/?p=91203), undated).
- **The next cycle is January 2027**, about 7 weeks away: enough time to build and sell before it, and July 2027 follows.
- The state licensing process is active: a new agency-application form is dated 11.07.26 ([Form M checklist](https://mahafireservice.gov.in/license-services/Application%20for%20Fire%20License%20Agency-Form-M%20&%20Checklist%2011.07.26.pdf)).

### Willingness to pay and price
- **Where the agency's money comes from:** AMC contracts and refills. Seller-posted IndiaMART listings show fire AMC at about ₹5,000 per year and ABC refilling at about ₹50 per kg ([IndiaMART](https://m.indiamart.com/impcat/fire-extinguisher-servicing.html); *unverified*). The product protects and grows that revenue: renewal reminders ahead of the January and July deadlines, quotes for defects with the 30- and 120-day timers, and refill and hydro-test due lists.
- **Direct evidence that agencies pay for software: none found (unverified).** This is the main thing to test in week 1.
- **Proposed price:** free for up to 5 buildings; **₹999 per month for up to 50 buildings, ₹1,999 for up to 150, ₹3,999 unlimited**. Annual plans cost 10 months. The society portal is free. Optional later: a society-paid "fire passport" at ₹499 per year.
- *Calc:* 100 agencies at an average of ₹1,999 is about ₹2 lakh of monthly recurring revenue (MRR). If about 40,000 buildings file and there are 847 agencies, the average agency serves roughly 50 buildings (an assumption, since buildings may sit with a few large agencies).

### The distribution channel, in detail
- **Who exactly:** the 847 agencies on the official list, about 60% of them in Mumbai, Thane, Navi Mumbai and Pune (my count). They are small firms, often run by the owner, clustered in a few suburbs (Borivali, Bhayandar, Chembur, Kalina, Ghansoli in the list). The list is complete, public and comes with contact details. That is rare in Indian SMB markets.
- **First 100 paying agencies (December 2026 to February 2027):**
  1. Send personal emails to the about 696 listed addresses with a free tool: "Build your January Form B pack in 10 minutes", which produces the exact Form B wording, the covering letter and the clause-9 checklist as a PDF. Cost: ₹0.
  2. Visit the agency clusters in Mumbai and Thane, 2 days a week for 6 weeks. Cost: about ₹15–25k in travel (estimate).
  3. Present at the Mumbai and Pune chapters of the Fire & Security Association of India (FSAI). FSAI has 25 chapters, and its Mumbai chapter has worked with Maharashtra Fire Services on licensing ([Safe Secure Magazine, Jan 2022](https://issuu.com/safesecuremagazine/docs/january_2022_974fa4de0134eb/67); [IFSJ](https://internationalfireandsafetyjournal.com/?p=84073)).
  4. Use WhatsApp only after a reply or opt-in. Avoid bulk cold calls, and check the TRAI commercial-communication rules first (not verified here).
  - *Target:* 30% trial conversion from about 300 conversations, and a 33% trial-to-paid rate, gives 100 paying agencies.
- **Built-in visibility:** every extinguisher, hydrant, pump room and alarm panel gets a QR sticker. Scanning it shows the last service date, next due date and the agency's name and phone. Every committee member and resident who scans it, and every visiting fire officer, sees the product. The digital Form B link goes to the society committee. When a society changes agency (the guidelines require an NOC from the previous agency, clause 4), it asks the new agency to keep the same digital record, which pulls new agencies onto the product.
- **The association route to societies:** the state fire service already reaches societies "through the housing societies federation" ([Security Today, 5 Feb 2023](https://securitytoday.in/pune-only-15-25-housing-societies-have-completed-fire-safety-examination)). Co-host January and July workshops with district housing federations: "Is your Form B valid?"
- **From 100 to 1,000 paying accounts:**
  - About 300 Maharashtra agencies.
  - Paid society upgrades.
  - A second state: Gujarat's private Fire Safety Officers must run **six-monthly building inspections and mock drills** and renew certificates every 2 years ([Gujarat FSO portal](https://fso.gujfiresafetycop.in/); [GIDM](https://gidm.gujarat.gov.in/en/gujarat-fire-safety-compliance-portal)). The count of FSOs is not found.
  - Adjacent certificate makers in Maharashtra: the new licensed fire auditors (2025 amendment) and, later, competent persons for lifting machines and pressure vessels once the state rules under the OSH Code settle ([OSH Central Rules 2026, SCC Online, 13 May 2026](https://www.scconline.com/blog/post/2026/05/13/osh-central-rules-2026-key-highlights-and-compliance-guide/)).
- **Total channel cost to the first 100:** under ₹1 lakh, mostly founder time.
- **Evidence the channel works:** the list is official and complete; regulators keep pushing compliance (notices, fines through property tax, online filing); the guidelines invite digital signatures and barcodes. **Not yet proven:** how fast agencies adopt software. Treat it as the main risk.

### What free AI and tools cannot copy
- The **per-asset service history** (refill dates, hydro-test dates, pump readings) that builds up cycle after cycle and moves with the building.
- The **two-party sign-off** (agency and society, on the testing day) with photo, time and GPS proof. This is the evidence an owner needs, since false information in Form B attracts criminal action under Section 36 ([Guidelines, clause 7](https://mahafireservice.gov.in/circular/Guidelines%20to%20issue%20Form%20B.pdf)).
- The **network** of buildings, agencies and committees, with the record of hand-overs between agencies.
- Being first to the 847 agencies before the January 2027 cycle.
- Honest caveat: a Form B template generator alone is easy to copy (the Lovable clones above prove it). Sell the record and the workflow, not the template.

### Build scope (4–6 weeks; Node + SQLite PWA, WhatsApp later)
1. Agencies, technicians, buildings and assets (extinguisher, hydrant, pump, alarm and so on), with QR sticker PDFs and a public scan page.
2. An offline-capable PWA checklist that follows the guideline's clause-9 system checklist and clause-8 maintenance tasks for each IS standard, with time-stamped and geo-tagged photos.
3. A Form B pack generator with the exact wording, appendix per system, covering letter on society letterhead, AMC order copy, service report and site-inspection report.
4. Signing: the society signs on screen with OTP; the agency applies its DSC (digital signature certificate) through an export-sign-upload flow, or through an eSign API provider in version 2.
5. Defect tracker with the 30- and 120-day timers, a quote, and an invoice paid to the agency's own UPI QR. Due lists for refills and hydro tests. Reminders for the January and July cycles.
6. A free society portal (status, pack download, mock-drill attendance capture) and the admin and billing screens.

### Biggest risk
Agencies are small, price-sensitive and not used to software, so they may not pay. The state or BMC could also build an official e-Form B flow, IoT monitoring vendors could bundle software with hardware, or society apps could add the feature. And Maharashtra alone is a small market.
- **Mitigation:** win the January 2027 cycle with a free pack generator, then charge for the recurring record, reminders and renewals. Validate willingness to pay with 20 agency calls before writing code.

---

## Idea 2: QPR Desk (RERA quarterly-compliance desk for CA firms and RERA consultants)

### One-line pitch
One workspace where the CA or RERA consultant runs every client project's quarterly progress report (QPR): bookings and receipts, the designated-account reconciliation, the architect, engineer and CA certificates (Forms 1, 2 and 3) with their signatures, deadlines and penalties. The result is a pack ready to type into the portal, plus history for any later scrutiny.

### Target user
- **Payer:** CA firms that certify Form 3 and file QPRs for small and mid developers, and RERA compliance consultants. Developers with 1–3 projects can also buy directly. The number of CAs and consultants doing RERA work was **not found (unverified)**. Every project needs a CA for Form 3, which ties withdrawals from the 70% designated account to development cost, alongside the architect's Form 1 and the engineer's Form 2 ([TaxGuru, 22 Jun 2026](https://taxguru.in/corporate-law/rera-tech-audit-reality-surviving-crackdown-forensic-reconciliation.html)).
- **Market size:** **33,029 registered housing projects** in Maharashtra ([Outlook Money, 4 May 2026](https://www.outlookmoney.com/invest/maharera-flags-8212-projects-for-missing-qpr-deadline-gives-regulatory-warning)). In FY26 MahaRERA approved 10,379 applications, including **4,204 new registrations** ([Free Press Journal, Apr 2026](https://www.freepressjournal.in/mumbai/maharera-approves-10379-housing-projects-during-the-financial-year-2025-26); [Construction World](https://www.constructionworld.in/latest-construction-news/real-estate-news/maharera-approves-10379-projects-in-fy26-nearly-half-in-mmr/90627)).

### The painful problem, with evidence
- **May 2026:** MahaRERA issued show-cause notices to **8,212 projects** that missed the January–March 2026 QPR (due 20 April 2026). By region: MMR 4,644, Pune 2,311, Thane 1,475, Mumbai Suburban 1,263. Developers got 60 days, with threats of **cancellation or suspension, frozen bank and escrow accounts, curbs on sales and advertising, and a ₹50,000 penalty**. Chairman Manoj Saunik said MahaRERA "will not hesitate to cancel or keep such project's registration in abeyance" ([Outlook Money, 4 May 2026](https://www.outlookmoney.com/invest/maharera-flags-8212-projects-for-missing-qpr-deadline-gives-regulatory-warning)). One consultant cites more than 9,177 notices in the same drive ([TaxGuru, 22 Jun 2026](https://taxguru.in/corporate-law/rera-tech-audit-reality-surviving-crackdown-forensic-reconciliation.html)); the figures conflict.
- **Precedent for real penalties:** on 9 January 2025 MahaRERA suspended **1,905 lapsed projects**, froze their bank accounts and told the registration department to stop flat sales; action began on 3,499 more ([Construction World, Jan 2025](https://www.constructionworld.in/latest-construction-news/real-estate-news/maharera-suspends-1905-housing-projects-for-non-compliance/67980)). That action was about status updates, not QPRs, but it shows the regulator acts.
- **The work itself:** a QPR covers units sold, money received, spending, plan changes and construction progress, even in a quarter with no sales ([Outlook Money](https://www.outlookmoney.com/invest/maharera-flags-8212-projects-for-missing-qpr-deadline-gives-regulatory-warning)). Forms 1, 2 and 3 must agree with each other and with designated-account withdrawals. Mismatches are what scrutiny looks for, per a consultant writing on TaxGuru (*the claim that MahaRERA uses algorithms is unverified*).

### Competitors (including clones and free tools)
- **ReraDesk** ([reradesk.pages.dev/pricing](https://reradesk.pages.dev/pricing), read 2026-11-14) offers ₹2,999 per QPR, ₹29,999 per project per year, ₹44,999 per project per year (Professional), and a **CA bundle at ₹2,00,000 per 10 projects**, with white-label and ₹1,000 referral credits. It is labelled "Early Access, Beta 2026", discloses **no customers**, is hosted on Cloudflare Pages, and lists an individual as the bank-account holder. It looks like a recent AI-built entrant, which confirms both the price points and the clone risk.
- **Umber Ghar** offers quarterly RERA returns per a SaaS listing ([saascounter](https://www.saascounter.com/products/umber-ghar)).
- **Service firms:** for example Patron Accounting's real-estate compliance packages from ₹14,999 per year ([Patron](https://www.patronaccounting.com/corporate-compliance-for-construction-and-real-estate)). Consultants also sell "forensic reconciliation" services ([TaxGuru](https://taxguru.in/corporate-law/rera-tech-audit-reality-surviving-crackdown-forensic-reconciliation.html)).
- **Free:** the MahaRERA portal, Excel and WhatsApp.

### Why now
- The May 2026 enforcement drive. The next QPR (October–December 2026) falls due about 20 January 2027 (*assumption, using the same 20-day rule as April 2026*).
- Registrations keep rising: MahaRERA approved 7,740 applications in April–October 2026, including 2,491 new projects, per a [Free Press Journal report of 435 Dussehra registrations](https://www.freepressjournal.in/business/maharera-registers-record-435-housing-projects-for-dussehra-23719-crore-investment-expected) (read via the search summary). Every new project adds four QPRs a year for 3–5 years.

### Willingness to pay and price
- Developers already pay consultants (₹14,999 per year packages), and ReraDesk asks ₹29,999 per project per year. The ₹50,000 penalty, account freezes and sales halts are the reason to pay.
- **Proposed price:** **₹399 per project per quarter** (₹1,596 a year) for CA firms, with a minimum of ₹3,990 per quarter (10 projects). Developers buying direct pay ₹999 per QPR. This deliberately undercuts ReraDesk so that CAs can keep a margin.
- *Calc:* 33,029 projects × ₹1,596 is about ₹5.3 crore a year at full Maharashtra coverage. 5% of projects is about ₹26 lakh a year.

### The distribution channel, in detail
- **Who exactly:** practising CAs in Pune, Thane and MMR who sign Form 3. Those regions had about 80% of the notices.
- **Finding them:** MahaRERA's public project search needs no login and shows uploaded Form 1, 2 and 3 documents for each project ([open-exam-prep MahaRERA portal guide](https://open-exam-prep.com/study-guides/in-maharera-agent-coc/maharera-rules-portal/maharera-online-portal); secondary). Whether CA names are readable on the page is *unverified*. If they are, a manual sample of 300 projects in Pune yields the CAs with the most projects. Check MahaRERA's terms before any automated collection.
- **First 100 paying firms:**
  1. ICAI's Western India Regional Council (WIRC) publishes regular MahaRERA law updates for members ([WIRC July 2022 update](https://old.wirc-icai.org/images/law-updates/maharera-july-2022.pdf); [Sept 2021](https://old.wirc-icai.org/images/law-updates/Maharera-Sept-2021.pdf)). Offer a free CPE session to Pune, Thane and Mumbai study circles: "QPR after the 8,212 notices". Cost: about ₹0–25k per session (*unverified*).
  2. A free "QPR health check": enter a project number and get the QPR deadline calendar plus a Form 1/2/3 consistency checklist. Spread it in CA WhatsApp groups.
  3. Direct demos to 300 CAs.
- **Built-in spread across professions:** each QPR needs three professionals. When a CA invites the project's architect and engineer to sign inside the tool, those two (who work with other CAs and developers) see it. The same happens in reverse, so every project exposes the tool to two more potential buyers.
- **From 100 to 1,000:** extend to other state RERAs (Karnataka, Gujarat, Tamil Nadu); ReraDesk's state pages show demand in those states. Add referral credit for CAs. Sell to CREDAI-MCHI and CREDAI Pune members through compliance workshops (*the association route is not yet tested*).
- **Evidence the channel works:** a competitor already built a "CA bundle" with white-label branding (ReraDesk); WIRC keeps running RERA content for its members; Form 3 legally needs a CA on every project.

### What free AI and tools cannot copy
- The multi-party, versioned sign-off for each quarter (architect, engineer, CA).
- The designated-account reconciliation history built from bank statements, plus deadline and penalty tracking across many projects for one firm. That history is the evidence a firm needs if MahaRERA questions a past quarter.
- AI can fill fields. It cannot hold three professionals' signatures and the history of a project. ReraDesk shows the app can be copied, so the race is about CA relationships.

### Build scope (5–6 weeks)
Project register by MahaRERA number; a quarterly data workbook (inventory, bookings, receipts, expenses, construction stages); Form 1, 2 and 3 templates with sign-requests to each professional; bank-statement CSV import and reconciliation of withdrawals against costs; field summary for copy-paste into the portal; deadline calendar with WhatsApp and email reminders; a multi-client firm dashboard and client billing (paid to the firm's own UPI). There is no MahaRERA API, so portal entry stays manual.

### Biggest risk
MahaRERA could change its portal or add a filing utility, which would make the tool redundant. CAs may decide Excel is enough. ReraDesk and other clones compete on price. And CAs carry the certification liability. Note that the April 2026 QPR deadline has already passed, so the next test is January 2027.

---

## Idea 3: Surya Seva Desk (after-sales desk for PM Surya Ghar rooftop-solar vendors)

### One-line pitch
A service desk for rooftop-solar vendors covering their 5-year free maintenance duty. It schedules cleaning and health checks, logs and closes complaints inside MNRE's response windows, and gives every homeowner a "my solar" page that shows generation and service history and carries the vendor's referral link to neighbours.

### Target user
- **34,219 registered vendor firms, of which 29,469 are active**, under PM Surya Ghar, which reached **50.06 lakh households** by 4 August 2026 ([Outlook Business](https://www.outlookbusiness.com/news/pm-surya-ghar-scheme-crosses-50-lakh-rooftop-solar-installations); [Energetica, Aug 2026](https://www.energetica-india.net/news/pm-surya-ghar-scheme-crosses-50-lakh-rooftop-solar-installations-14-8-gw-capacity-commissioned)).
- The vendor base is long-tail. In Uttar Pradesh, 1,737 vendors were rated by redeemed subsidies: only 6 had more than 500 installations, and 470 had none ([SaurEnergy, 30 Dec 2024](https://www.saurenergy.com/solar-energy-news/pm-surya-ghar-6-out-of-1736-vendors-in-up-rated-a)).

### The painful problem, with evidence
- **The duty:** the MNRE model consumer–vendor agreement includes "Five (5) years Comprehensive Operation and Maintenance" ([Annex 2 agreement](https://pmsg-production-public.s3.ap-south-1.amazonaws.com/download/Annex_2_Agreement_between_Consumer_Vendor.pdf)). REC's vendor framework requires at least 5 years of free repair and maintenance, with de-registration possible ([Renewable Watch, 28 Nov 2024](https://renewablewatch.in/2024/11/28/rec-releases-guidelines-for-vendor-operations-under-pm-surya-ghar/)).
- **Enforcement:** MNRE's procedure dated 22 June 2026 gives vendors 8 days to respond to a complaint, a 7-day reminder, then a 15-day show-cause notice, then **one month of portal deactivation**, with names displayed publicly ([SolarQuarter, 25 Jun 2026](https://solarquarter.com/2026/06/25/mnre-introduces-strict-sop-to-address-consumer-complaints-against-solar-vendors-under-pm-surya-ghar-scheme/)). The covered issues include delays in maintenance complaints under the maintenance contract ([Power Peak Digest](https://powerpeakdigest.com/mnre-sop-pm-surya-ghar-vendor-complaints/)). On 24 August 2026 MNRE deactivated 66 vendors for hoarding applications ([Indian PSU, 27 Aug 2026](https://indianpsu.com/mnre-deactivates-66-pm-surya-ghar-vendors-pending-solar-applications/)).
- **Service quality is uneven:** CEEW reports that vendors know the 5-year mandate, but the service they actually deliver "varies significantly" ([CEEW](https://www.ceew.in/publications/how-big-is-india-residential-rooftop-solar-maintenance-market); snippet only, the page returned 403). Consumer complaints are covered in [Mongabay, Aug 2025](https://india.mongabay.com/2025/08/rooftop-solar-dreams-turn-sour-for-consumers/) (headline only).

### Competitors
- **Solar CRMs, mostly pre-sale:** QuickEstimate (Surat; a free plan; ₹6,999 per user per year, though its pages are inconsistent) ([quickestimate.co](https://quickestimate.co/best-solar-crm/india)), SurgePV, Solar Ladder ([heavengreenenergy comparison](https://www.heavengreenenergy.com/blog/solar-ladder-alternative)), Sunbase, Fuzen ([fuzen.io](https://www.fuzen.io/apps/solar-crm)), and Frappe-based builds ([Frappe story](https://frappe.io/stories/Sree%20Arka%20Greentech)). Whether they have strong service modules is *unverified*.
- **Free:** inverter brands' monitoring apps, and WhatsApp.

### Why now
- About 50 lakh systems already installed, each with 5 years of free maintenance owed. That installed base stays even if new installations slow.
- The complaint procedure (June 2026) and the deactivations (August 2026) make response time measurable and punished.
- **Counter-signal:** the scheme is due to expire in **March 2027**, and the government is weighing proposals for a next phase ([Business Standard, Aug 2026](https://www.business-standard.com/india-news/govt-weighs-industry-proposals-for-next-phase-of-rooftop-solar-scheme-126080501770_1.html); via search summary).

### Willingness to pay and price
- **₹499 per month for up to 200 installed systems, ₹1,499 for up to 1,000.** The homeowner page is free.
- The value is fewer wasted service visits (visits routed by locality), proof of response times if a complaint is disputed, and referral leads.
- **Weak spot:** free maintenance is a cost to the vendor, not a revenue line. Willingness to pay is *unverified*.

### The distribution channel, in detail
- **Who:** vendors in the large states.
- **Targeting:** DISCOM and state-agency vendor lists, for example Puducherry's downloadable list ([electricity.py.gov.in](https://electricity.py.gov.in/list-vendors-registered-national-portal-implementation-pm-surya-ghar)) and UPNEDA's rating list. The national portal shows the vendor list by DISCOM after a consumer login (secondary source). Vendor WhatsApp groups and MNRE and REC trainings are further routes; MNRE reports 2.32 lakh people trained (same Outlook Business report).
- **First 100:** vendors rated C or C- (1–49 installs) are too small to pay. Target the about 15% with 50–500 installs in Gujarat, Uttar Pradesh and Maharashtra (*the share is an assumption*).
- **Built-in visibility:** every homeowner gets a WhatsApp link to their system page with a "get solar from <vendor>" referral. Rooftops are visible to neighbours. The homeowner is not the buyer, but the referrals bring the vendor money.

### What free AI and tools cannot copy
The installed-base history and the record of complaint response times. This moat is weak, because CRMs can add both.

### Build scope (4 weeks)
Installed-system register imported from CSV; visit planner grouped by locality; complaint inbox with 8- and 15-day clocks; photo proof; homeowner page (meter-reading photo upload, service history, complaint button, referral); paid post-maintenance AMC quote at the end of year 5.

### Biggest risk
The scheme ending in March 2027, vendor churn, low willingness to pay for a cost centre, and crowded CRMs adding service modules.

---

## Idea 4: Title Desk (title-search-report builder for bank-panel advocates)

### One-line pitch
Upload the deeds, encumbrance certificates and revenue extracts for a property. Title Desk builds a page-cited chain of title, runs a bank-format checklist (to be aligned with RBI's coming standard) and produces a signed title search report (TSR) that the bank legal desk can check by scanning a QR code.

### Target user
Advocates empanelled by banks and housing-finance companies who write title search reports for home loans, loans against property and MSME mortgages. The number of panel advocates is **not found**. As a scale indicator, there were 15.89 million housing-loan accounts at scheduled commercial banks in March 2025 ([Ken Research](https://www.kenresearch.com/india-housing-finance-market); secondary, and that is the stock of loans, not yearly volume).

### The painful problem, with evidence
- **The Supreme Court (January 2025)** flagged loans sanctioned without proper title search reports and asked RBI to standardise the method and costs and to fix officials' liability ([LiveLaw](https://www.livelaw.in/supreme-court/banks-giving-loans-without-proper-title-search-reports-supreme-court-flags-issue-to-rbi-says-officials-who-approved-loan-be-made-liable-281727); [Taxscan](https://www.taxscan.in/supreme-court-directs-rbi-to-standardize-modus-and-costs-for-property-title-search-report-and-loan-sanctioning-officers-liability/483919)).
- **RBI has sought banks' feedback** on a framework with a minimum search period (practice varies from 10 to 30+ years), the documents to verify, and uniform report standards ([KNN India, 8 Jul 2026](https://knnindia.co.in/news/newsdetails/sectors//rbi-to-standardise-property-title-searches-before-loan-sanctions)).
- **Fees:** Bandhan Bank caps search-report and TCC charges at ₹5,000 per property ([schedule of charges, 11 Nov 2025](https://bandhan.bank.in/sites/default/files/2025-11/Schedule-of-Charges-of-home-loan-and-LAP-11112025.pdf)). An aggregator puts the range at ₹2,500–10,000 (secondary).

### Competitors
- **Landeed:** raised $5M in January 2025 for AI title search ([Entrepreneur India, 23 Jan 2025](https://india.entrepreneur.com/news-and-trends/property-title-search-innovator-landeed-raises-usd-5-mn/485979)) and sells legal opinions directly in Telangana and Karnataka ([landeed.com](https://web.landeed.com/products/telangana/legal-opinion)).
- **Bank-side systems:** Union Bank won a 2025 Finacle innovation award for "End to End Property Valuation & Title Search Reporting" ([Qorus](https://www.qorusglobal.com/innovations/30171-integrated-digital-property-management-end-to-end-property-valuation-title-search-reporting)).
- **Free:** ChatGPT can summarise deeds.

### Why now
RBI's framework is pending. Once it is issued, every panel advocate must meet a common standard (timing unknown).

### Willingness to pay and price
₹249 per report, or ₹2,499 per month for 15 reports. That is 3–10% of a ₹2,500–10,000 fee (*unverified*).

### The distribution channel
Bar-association and panel-advocate WhatsApp groups (*unverified*). Every report reaches a bank legal officer who manages many panel advocates, and a single legal head can recommend a format. **The weakness:** panel lists are mostly not public, and the top-down route is an enterprise sale, so the founder does not control this channel.

### What free AI and tools cannot copy
State-specific document types (7/12 extracts, khata, patta, jamabandi), a search log for each report, the RBI-standard checklist and the signed output. AI can still do much of the extraction, so this moat is partial.

### Build scope (6 weeks, one state)
OCR of regional-language scans plus AI extraction, a chain-of-title table, bank format templates, PDF with page citations and DSC signing. Regional-language OCR is the hard part.

### Biggest risk
The rule is not final; banks may centralise the work with funded vendors; accuracy on scanned regional-language deeds; professional liability.

---

## Idea 5: Disclosure Desk (CBSE mandatory-disclosure and certificate tracker)

### One-line pitch
A hosted, CBSE-format mandatory-disclosure page for each school, linked to a document vault that tracks the validity of fire, building-safety, water and sanitation certificates and prepares the affiliation-extension pack.

### Target user
**30,415 CBSE-affiliated schools** as of 13 December 2024 ([Rajya Sabha reply, 18 Dec 2024](https://rsdebate.nic.in/bitstream/123456789/752865/1/PQ_266_18122024_U2573_p95_p100.pdf)). They are organised in **250+ Sahodaya school clusters** ([CBSE circular 40/2022](https://www.cbseacademic.nic.in/web_material/Circulars/2022/40_Circular_2022.pdf)).

### The painful problem, with evidence
- CBSE told all schools to upload their disclosures (fees, results, staff and qualifications, and self-attested building, fire-safety, water and sanitation certificates) by **15 February 2026**. Missing the deadline counts as a violation of affiliation conditions ([Careers360, 13 Jan 2026](https://news.careers360.com/cbse-schools-class-10-12-results-fees-student-teacher-details-online-by-february-15-2026-affiliation-rules-public-disclosures)).
- An RTI reply in 2022 found disclosures for only about 9,000 of 26,000+ schools, and only 40% of those were complete ([Careers360, 21 Mar 2022](https://news.careers360.com/how-many-schools-violate-cbse-regulations-on-mandatory-disclosures)).
- Affiliation is extended in 5-year cycles through the SARAS portal ([Careers360 on SARAS 7.0](https://news.careers360.com/cbse-extends-saras-7-0-application-deadline-for-2027-28-affiliation-session-till-september-30-inspections-compliance-submissions/amp)).

### Competitors
School ERPs and website agencies (not checked one by one in this round). Consultants charge ₹3–6 lakh in professional fees for affiliation work ([Raysolute](https://www.raysolute.com/cost-of-cbse-affiliation-india.html); a vendor). Free: WordPress or Google Sites.

### Willingness to pay and price
₹4,999 per school per year; ₹2,999 for cluster bulk deals.

### The distribution channel
Sahodaya clusters of 10–50 schools: win one principal and the whole cluster may follow. Each school's public disclosure page carries "powered by", and parents and rival schools see it. Fire certificates link to Idea 1's agencies for a cross-sell.
**Caveat:** CBSE's SARAS manual warns schools against "consultants/agents" ([SARAS manual 2024](https://saras.cbse.gov.in/SARAS/manuals/saras_affiliation_manual2024.pdf)), so the consultant route is weak.

### What free AI and tools cannot copy
Certificate-expiry tracking and updates when CBSE changes the format. The moat is weak.

### Build scope (3 weeks)
Page builder in the CBSE Appendix IX format, a vault with expiry reminders, an extension checklist.

### Biggest risk
Enforcement has historically been weak; CBSE may publish the data itself from its own portal (OASIS/SARAS); ERPs bundle the feature for free.

---

## Ranking

Scores are my judgement on six criteria, each out of 10: control of the channel, strength of the reason to pay, resistance to clones and free tools, fit for a 4–6 week build, speed to first revenue, and market size. Weights are 25/20/15/15/15/10.

| Idea | Channel | Reason to pay | Clone resistance | Build fit | Speed | Market | **Weighted** |
|------|---------|---------------|------------------|-----------|-------|--------|--------------|
| 1 Form B Desk | 9 | 7 | 6 | 9 | 8 | 4 | **7.3** |
| 2 QPR Desk | 7 | 8 | 5 | 7 | 7 | 5 | **6.6** |
| 3 Surya Seva Desk | 7 | 5 | 4 | 8 | 6 | 7 | **5.9** |
| 4 Title Desk | 4 | 6 | 4 | 5 | 4 | 7 | **5.0** |
| 5 Disclosure Desk | 6 | 4 | 3 | 9 | 5 | 4 | **5.0** |

### Top pick 1: Form B Desk
- It has the most controllable channel I found in India this round: an official, complete list of 847 licensed agencies with phones and emails, concentrated in two metros.
- It has a hard January/July legal cycle with visible enforcement (notices, water and power cut-offs, fines through property tax).
- It has built-in visibility through QR tags and the digital Form B seen by every committee and fire officer.
- No Form-B-specific product was found.
- The next deadline (January 2027) arrives right after a 4–6 week build.
- **Weak points:** Maharashtra alone is small, and agencies' willingness to pay is unproven. Expansion paths are Gujarat's Fire Safety Officers, the new licensed fire auditors, and certificate-issuing competent persons under the OSH Code.

### Top pick 2: QPR Desk
- It has the strongest reason to pay (8,212 show-cause notices in May 2026, ₹50,000 fines, account freezes and sales halts) and proven price points (₹2,999 per QPR to ₹29,999 per project per year).
- Every project needs a CA, which gives a professional channel.
- The three-signature workflow spreads the product to architects and engineers.
- **Weak points:** an AI-built rival (ReraDesk) and service firms already exist, and MahaRERA's portal stays the system of record. The edge must come from being cheaper for CAs than ReraDesk and from owning the CA relationships.

**Both top picks share a pattern:** a licensed professional who already sells to the buyer issues a statutory certificate on a fixed calendar. That fits the cycle-1 lesson (a dated legal duty, with distribution through someone who already sells to the buyer) and is harder for free AI to displace than a document reader.

---

## Considered and rejected (and why)

| Candidate | Why rejected |
|-----------|--------------|
| Packing-video and returns-claim tool for Meesho/Flipkart sellers | Crowded: UniCapture ([Unicommerce](https://unicommerce.com/products/unicapture-video-management-solution/)), EasyEcom VMS ([vms.easyecom.io](https://vms.easyecom.io)), DispatchO ([Techjockey](https://www.techjockey.com/detail/dispatcho)). Meesho is also reworking its claim process ([meesho.io blog](https://www.meesho.io/blog/when-the-wrong-thing-comes-back-how-meesho-stopped-putting-the-burden-on-sellers)). |
| Broker co-broking and inventory network | BroEx (about 45k brokers, self-reported; [YourStory 2015](https://yourstory.com/2015/06/broex)), RealZent ([Decipher](https://decipherconsultancy.in/product-realzent.html)), PropAI ([Peerlist](https://peerlist.io/vishalojha_me/project/propai-live)), Brongo. |
| NGO 80G receipts / Form 10BD / 10BE | Free NGO software ([Eklavya](https://donate.eklavyaindia.org/features)); DanaMojo has auto-generated 10BD since 2022 ([Daily Pioneer](https://www.dailypioneer.com/2022/state-editions/danamojo-introduces-auto-generated-form-10bd.html)). |
| Year-end balance confirmations (built-in B2B spread) | The ICAI–IBA bank confirmation platform ([StudyCafe](https://studycafe.in/icai-and-public-sector-banks-to-set-up-common-platform-for-balance-confirmations-227480.html)), Firmway, and modules in ICAI's AI use-case list ([ai.icai.org](https://ai.icai.org/usecases_details.php?id=316)). |
| PF/ESI consultant multi-client desk | CalcGuru ([calcguru.in](https://calcguru.in/?p=688)), INDPayroll ([CA firms page](https://www.indpayroll.com/solutions/ca-firms)). |
| Job-work challans / ITC-04 (B2B spread) | VastraApp ([YourStory](https://yourstory.com/smbstory/vastraapp-manages-textile-industry-supply-chain-saas-solution)), Relaso, an Odoo add-on, Busy's free Excel template. It is also inventory-like. |
| Pollution-board consent tracker | EHSSaral ([Techjockey](https://www.techjockey.com/detail/ehssaral)), Simpliance, TSC Enviro. |
| Security-agency (PSARA) desk | Canticle, INDPayroll, Saralweb ([Business Standard 2017](https://business-standard.com/article/pti-stories/saralweb-launches-erp-solution-for-security-services-industry-117121700430_1.html)), Guard360. |
| Trademark journal watch | Iolite ([iolitesoftwares.com](https://iolitesoftwares.com/trademark-watch-tool.html)), QuickCompany, Intepat. |
| E-commerce GST/TCS reconciliation | TaxBuddy, Patron, Evanik ([evanik.ai](https://www.evanik.ai/blog/tcs-tds-marketplace-sellers-complete-guide-2026)). |
| Pre-sale solar CRM | QuickEstimate (free plan), SurgePV, Solar Ladder, Sunbase, Fuzen. Reworked into Idea 3 (after-sales). |
| PUC-renewal reminders (Delhi "No PUC, No Fuel" now year-round) | A real trigger ([Outlook Business](https://www.outlookbusiness.com/news/delhi-no-puc-no-fuel-rule-year-round-grap-iv-lifted); [Deccan Herald, 2026](https://www.deccanherald.com/india/delhi/delhi-govt-tightens-no-puc-no-fuel-rule-data-shows-over-15k-vehicles-denied-fuel-in-four-days-3987456)), but a small base (about 400 pumps with PUC centres in Delhi; [NewsDrum](https://www.newsdrum.in/national/delhi-sees-nearly-76-pc-spike-in-puc-issuance-ahead-of-no-puc-no-fuel-rule-enforcement-10921449)) and very low revenue per customer. |
| Ganesh mandal / Durga Puja committee desk | Seasonal and community-like. BMC (Aug 2026) and PMC (Sep 2026) launched single-window permission portals ([FPJ](https://www.freepressjournal.in/mumbai/ganeshotsav-2026-bmc-launches-online-single-window-system-for-ganpati-mandal-permissions-and-police-nocs); [Punekar News](https://www.punekarnews.in/?p=244308)). West Bengal grants are political ([FPJ, 2025](https://www.freepressjournal.in/india/west-bengal-cm-mamata-banerjee-announces-110-lakh-grant-for-40000-durga-puja-committees-ahead-of-polls)). |
| Bank stock-audit report desk | Bank-specific policies (for example TMB at a ₹3 crore threshold; [TMB policy](https://www.tmb.bank.in/themes/custom/tmb/doc/policy/Stock%20Audit%20Policy%202022%20-%202023.pdf)); no volume data found. |
| Valuer report tool | Valocity already serves lenders ([valocityglobal.com/india](https://valocityglobal.com/india)). |
| Insolvency-professional claims desk | The IBC Amendment Act 2026 sets up a government electronic insolvency portal ([SCC Online](https://www.scconline.com/blog/?p=380335)). |
| CA peer-review readiness | Phase IV deferred to 31 Dec 2026 ([FPJ](https://www.freepressjournal.in/education/icai-defers-phase-iv-peer-review-mandate-by-one-year-new-date-december-2026)); SQM 1 deferred ([Taxscan](https://www.taxscan.in/top-stories/icai-postpones-implementation-of-sqm-1-sqm-2-sqc-1-remains-in-effect-until-further-notice-1444471)). |
| Housing-society statutory-audit desk (Maharashtra panel auditors) | The state's eSahakar system already handles uploads ([WIRC steps](https://old.wirc-icai.org/images/material/Steps-approach-coopsoc-audit-30062018.pdf)); the panel was about 1,400 auditors in 2016 ([Indian Cooperative](https://www.indiancooperative.com/co-op-news-snippets/audit-compliance-by-chs-cas-up-in-arms/)). Better as a later module of Idea 1, since the buildings are the same. |
| CBAM, EUDR, plastic EPR | Free EU templates, many consultants, shifting dates. Covered in the separate legal-deadlines file (`cycle2-legal-deadlines.md`). |

---

## Week-1 validation before any build

**Form B Desk**
- Call 20 agencies from the official list (10 in Mumbai/Thane, 10 in Pune). Ask:
  - How many buildings do you file Form B for?
  - How do you assemble the pack today, and how many hours does it take?
  - Who signs, and with which DSC tool?
  - Would you pay ₹999–1,999 per month before the January cycle?
- Ask 5 society secretaries whether a QR-tagged service record would make them prefer an agency.
- Check with BMC and the Pune Fire Brigade whether an e-Form B format or API is planned.
- Pass bar: 6 of 20 agencies agree to a paid pilot.

**QPR Desk**
- Interview 10 Pune and Thane CAs who sign Form 3. Ask:
  - How many projects do you handle?
  - How many hours does each QPR take?
  - What happened with the May 2026 notices?
  - Would you pay ₹399 per project per quarter?
- Check whether CA names are visible on MahaRERA project pages.
- Confirm the October–December 2026 QPR due date from a MahaRERA order.
- Pass bar: 4 of 10 firms agree to a paid pilot covering at least 10 projects.

**Open items:** the exact date of the Form B guidelines; the current Propscience figures (page down); whether MahaRERA publishes the list of projects that received notices; Solar CRM service modules; the number of panel advocates.
