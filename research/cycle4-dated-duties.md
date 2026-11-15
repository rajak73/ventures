# Cycle 4 research: big dated duties of 2026–27 that need software

Date: 2026-11-15. Angle: the four Labour Codes and the DPDP Act and Rules. 15 web searches. "Unverified" marks any number I could not confirm from a source.

## What changed in 2026 (the triggers)

- The four Labour Codes came into force on 21 Nov 2025 ([HSF Kramer](https://www.hsfkramer.com/ru/notes/employment/2025-posts/india-labour-codes-implemented-a-landmark-reform)).
- The central rules for all four Codes were notified on 8 May 2026, after draft rules in Dec 2025 ([DMD Law](https://www.dmd.law/publications/labour-codes-central-rules-2026-key-changes-from-draft-to-final/); [Legal500](https://www.legal500.com/developments/thought-leadership/central-rules-under-the-labour-codes-operationalizing-indias-labour-law-reform/)).
- Many states were still at the draft stage, per one tracker ([LKS tracker](https://employmentlaw.lkslaw.com/rules)).
- The DPDP Rules were notified on 13 Nov 2025. The main duties start on 13 May 2027 ([PIB](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf); [India Data Law tracker](https://indiadatalaw.org/deadlines/)).
- Consent-manager registration opened on 13 Nov 2026 ([LegalLab](https://www.legallab.co.in/reports/dpdp-consent-manager-framework-november-2026)).

---

## Idea A (rank 1): Theka Desk, monthly contractor-compliance checks for principal employers

**Pitch.** Each month every contractor uploads wage, bank, PF, ESIC and licence proof. Theka Desk checks it against the site's own attendance. It tells accounts "release" or "hold ₹X" before the contractor's invoice is paid. In February it builds the annual contract-labour return from the year's evidence.

**Payer.** Plant HR and admin heads at mid-size principal employers, the companies that hire contract workers through contractors. Examples are factories, warehouses, hospitals, hotels, and facility-managed campuses.

**Buyer count.**
- There were 2,60,061 factories in ASI 2023-24, of which 2,12,990 were operating ([Vision IAS on ASI 2023-24](https://visionias.in/current-affairs/news-today/2025-08-28/economy/annual-survey-of-industries-asi-results-for-2023-24-released)).
- Contract workers are about 42% of organised manufacturing workers, a record high ([The Wire](https://thewire.in/labour/contract-labour-share-in-organised-manufacturing-sector-hits-record-high-asi-report)).
- Persons engaged reached 2.10 crore in 2024-25 ([MoSPI ASI 2024-25 note](https://www.mospi.gov.in/uploads/latestReleases/latest_release_1790768522303_b1ee6ba9-c9d3-481a-b30e-45a24c7f3729_PIB_Note_ASI_2024-25_English.pdf)).
- How many factories use contractors is **unverified**. If one in four operating factories does, the pool is about 50,000 sites, before counting hospitals, warehouses and offices. That figure is my estimate.

**Proof of spend today, on the same job.**
- AGNI HR sells contract-labour compliance software at ₹7,999 a month, or ₹6,666 a month billed yearly. The price follows headcount and includes statutory forms and principal-employer documents ([AGNI HR](https://www.agnihr.com/)).
- myBuro charges ₹1,500 a month including 30 labour licences, plus ₹25–45 per extra labourer. Its higher tier is ₹3,500 a month ([myBuro](https://myburohrms.com/contract-labor-management-solution/)).
- An IndiaMART listing prices contract-labour software at ₹44,500 a year for 500 contract workers ([IndiaMART](https://www.indiamart.com/proddetail/contract-labor-management-software-5835413548.html)).
- Tempus sells tiered contract-labour plans priced by workers and sites ([Tempus](https://tempuscentral.com/blog/best-contract-labour-management-system-india/)).
- TeamLease RegTech reported ₹45.7 Cr revenue in FY25 and says it serves 1,557 legal entities. This covers labour compliance broadly, not only contractor checks, and the figures are company-stated ([Inc42](https://inc42.com/company/teamlease-regtech/)).
- Complinity starts at ₹15,000 a month. LexComply's vendor and contractor module is quote-only ([Intellosync comparison](https://intellosync.com/compare/best-compliance-management-software-india)).

**The dated duty (OSH Central Rules 2026, per [TaxGuru](https://taxguru.in/corporate-law/contract-labour-osh-rules-2026-key-compliance-guide.html)).**
- **Rule 93:** contractors must pay wages by bank by the 7th day after the wage period. They must enrol workers in EPF and ESIC and send the principal employer an electronic copy of the wage notice. Contract workers doing the same work as direct staff must get the same hours and conditions.
- **Rule 98(8):** if a contractor misses the wage date, the principal employer must pay the full wages within 15 days. It can then recover the money from the contractor's bills or security deposit. This is real money at risk every month.
- **Rule 94:** contractors must report each work order on Shram Suvidha within 15 days.
- **Rules 85 and 90:** a licence is needed from 50 contract workers, and a single five-year licence can cover several states.
- **Annual return (Form XVII Part III):** the principal employer files it electronically by the last day of February. It lists each contractor, wage bills, EPF, ESIC and bonus amounts, and any wages it paid directly. The first such return is likely due on 28 Feb 2027 for calendar year 2026 (**unverified**). States may set their own dates for establishments under state rules.
- **Penalty:** the general penalty is ₹2–3 lakh, plus up to ₹2,000 a day if the breach continues ([IndiaLaw, secondary source](https://www.indialaw.in/blog/osh-code-2020/)).

**Incumbents and their gaps.**
- Enterprise suites (TeamLease RegTech, LexComply, Complinity) are quote-led or cost ₹15k+ a month. They are built for large groups.
- Contract-labour tools (AGNI HR, myBuro, Tempus) mainly sell attendance and payroll for contract workers.
- On their public pages, none shows a monthly check that compares contractor PF and ESIC challans with the site's own gate headcount, linked to holding the invoice. None shows Form XVII Part III built from a year of evidence. Both gaps should be confirmed in demos.
- Payroll suites (greytHR, Keka, Zoho Payroll from ₹40 per employee ([G2](https://www.g2.com/products/zoho-payroll/pricing))) cover direct employees, not contractors' workers.

**Kill check: free government tools.**
- EPFO's principal-employer facility is free. A principal employer can add contractors, see whether ECRs were filed and paid, and compare the wages PF was paid on ([EPFO](https://epfindia.gov.in/site_en/Principal_Employer.php); [TaxGuru circular](https://taxguru.in/corporate-law/deployment-electronic-facility-employer-interface-epfos-unified-portal.html)).
  - It covers EPF only. It has no ESIC, wages actually paid, bank proof, licence or work-order tracking, and no annual return.
  - **We import it rather than compete with it.**
- Shram Suvidha handles licences, work-order reports and return filing. It files forms. It does not collect or check monthly evidence.
- Verdict: partial overlap, not a kill. The risk is the government merging EPFO, ESIC and Shram Suvidha data into one dashboard.

**What free AI chatbots can't copy.**
- A contractor upload portal, with WhatsApp later.
- Parsing of ECRs, ESIC challans, wage registers and bank files.
- Three-way matching of gate attendance, UAN count and ESIC IP count.
- Checks against state minimum wages and the 50% wage rule.
- A per-contractor score with a hold or release decision for each invoice.
- Licence-expiry alerts (renewal falls 90 to 30 days before expiry).
- An inspection-ready evidence vault and a year-end return pack.
- All of this needs stored records across 12 months and many parties. A chat window can't hold that.

**Price.** ₹499 per contractor per month, with a minimum of ₹2,999 per site. February return pack: ₹9,999 per site. This sits below AGNI HR and below myBuro's per-labourer pricing at scale.

**First 100 paying buyers.**
1. PF/ESIC and labour-law consultants who already audit contractors for factories, through a white-label partner plan.
2. Industrial-cluster associations running labour-code sessions in Chakan, Manesar, Sriperumbudur and GIDC estates.
3. Contractors themselves. Each contractor serves several principal employers, so once one site demands uploads, the contractor brings the next site.
4. Hook: a free "Form XVII Part III readiness check" from December 2026 to February 2027.

**Top 3 risks.**
1. TeamLease RegTech or payroll suites ship the same module at a bundled price.
2. State rules differ and keep changing ([LKS tracker](https://employmentlaw.lkslaw.com/rules)).
3. Contractors resist uploading, and soft inspections reduce urgency. The Rule 98(8) wage liability is the counter-argument.

---

## Idea B (rank 2): Suchna, DPDP legacy-notice and consent ledger

**Pitch.** A business uploads its existing customer list. Suchna sends the DPDP notice that is owed to people who gave data before the Act, by WhatsApp, SMS or email, in their language. Each person gets a page to set preferences, withdraw consent or file a rights request. Every step is logged with a timestamp as proof.

**Payer.** Mid-size consumer businesses holding 10,000 to 10 lakh legacy records. Examples are NBFCs and microfinance lenders, insurance brokers, hospital and diagnostic chains, coaching and edtech firms, D2C brands, and auto and jewellery retailers.

**Buyer count.** About 21.17 lakh companies are active out of 31.4 lakh registered, as of 31 May 2026 ([InstaFinancials](https://blog.instafinancials.com/2026/06/30/india_corporate_landscape_2026/)). How many hold large consumer lists is **unverified**. This is the weakest number in the report.

**Proof of spend today, on the same job.**
- Consently publishes per-consent tiers: ₹25,000 a year for 5,000 DPDP consents, up to ₹1,20,000 a year for 50,000. That is about ₹2.4–5 per consent, a per-unit fee software already charges. The source is vendor comparison pages, so check it with Consently ([DPDPActIndia](https://dpdpactindia.in/blog/best-dpdp-consent-management-tools/); [Complynz](https://complynz.com/blog/best-dpdp-compliance-tools-software-india-2026)).
- ConsentOS starts at ₹2,999 a month ([ConsentOS](https://consentos.in/pricing/)).
- Consently charges SMEs ₹3–8 lakh a year, per a vendor-sourced post ([DEV](https://dev.to/mr_manushukla/dpdp-compliance-costs-for-indian-startups-what-to-budget-before-13-may-2027-fi8)).
- Cross Identity's ongoing support costs about ₹12.5 lakh. EY sizes compliance-as-a-service at ₹10,000 Cr over three years ([Inc42](https://inc42.com/?p=555194)).
- Digio's CoTrust and consent.in already market legacy-notice workflows ([Digio](https://www.digio.in/blog/legacy-notice-collecting-legacy-content-under-dpdpa/); [consent.in](https://www.consent.in/blog/dpdps-silent-clause-one-time-notice-for-past-consents)).
- DPDP-specific customer counts: **not found**.

**The dated duty.**
- **Section 5(2):** for consent given before commencement, the business must send a notice "as soon as it is reasonably practicable". It can keep processing until the person withdraws ([DPDPA text](https://dpdpa.com/dpdpa2023/chapter-2/section5.html)).
- **Section 5(3):** the notice must be available in English or any Eighth Schedule language. DSCI suggests sending it by email, in-app or other effective channels ([DSCI](https://www.dsci.in/files/content/documents/2025/notice-management-v2.pdf)).
- **Section 6(10):** the business must prove that it gave notice and got consent ([DPDP Wiki](https://dpdp.myndsolution.com/wiki/faq/consent-and-notice/)).
- **Start date:** 13 May 2027.
- **Penalty:** up to ₹250 Cr for the worst breaches ([Tribune](https://www.tribuneindia.com/news/business/96-of-indian-websites-collect-user-data-without-consent-reveals-largest-dpdp-compliance-study/)). The ₹50 Cr residual cap for other breaches is **not re-checked**.

**Licence check.** A registered Consent Manager needs ₹2 Cr net worth ([Anantam](https://anantamias.com/current-affairs/dpdp-rules-data-protection-framework-2025/?pdf=1)), and joining one is not compulsory ([LegalLab](https://www.legallab.co.in/reports/dpdp-consent-manager-framework-november-2026)). Suchna is a processor tool for the business, the same as Consently or Leegality. **No registration is needed. Avoid becoming a Consent Manager.**

**Incumbents and their gaps.**
- Cookie and consent banners (CookieYes, Consently, Leegality Consentin) capture new web consents. Customers who came in by walk-in, phone, agent or WhatsApp never see a banner.
- Enterprise suites (Privy by IDfy, Digio, Redacto) are BFSI-first and cost lakhs.
- WhatsApp providers and SMS aggregators send messages but keep no ledger linking notice version, person, choice and the suppression list. This gap should be confirmed.

**Kill check.**
- No government tool sends notices.
- Free AI drafts notice text.
- Leegality offers 3,000 free consents a month (per [DPDPActIndia](https://dpdpactindia.in/blog/best-dpdp-consent-management-tools/)), aimed at new consents.
- Verdict: no kill, but the market is crowded.

**What free AI chatbots can't copy.**
- Importing and de-duplicating lists from CSV, Tally, Shopify or a loan system, and mapping each source to a purpose.
- Language by state, with a version-controlled notice.
- Sending through the business's own DLT SMS sender or WhatsApp provider.
- A hash-chained ledger: sent, delivered, opened, choice.
- Webhooks that push suppressions back to the CRM.
- A rights-request queue with timers, an erasure log, and a Section 6(10) evidence export.

**Price.** ₹0.50 per record notified, with message cost passed through. The ledger and rights inbox cost ₹1,999 a month up to 50,000 records. A 1-lakh-customer lender pays about ₹50,000 once plus ₹1,999 a month, well below Consently's per-consent rate.

**First 100 paying buyers.**
1. NBFC and microfinance lenders, through associations and DPDP law firms that draft notices but can't send them. Use a referral fee and keep legal text with the firm.
2. WhatsApp providers and SMS aggregators as resellers.
3. A Shopify app for D2C brands.

**Top 3 risks.**
1. "As soon as reasonably practicable" has no hard date, and Board staffing was still being recruited in mid-2026 ([India Data Law](https://indiadatalaw.org/deadlines/)). Buyers may wait for the first penalty.
2. A crowded market with free tiers and funded players. Legacy notice may become a feature in their products.
3. Message costs, TRAI DLT rules and spam complaints. There is also liability if the notice text is wrong, so use law-firm-reviewed templates.

---

## Considered and dropped

Gig and platform aggregator compliance was considered and dropped. Aggregators must register new gig workers within 45 days and report exits daily, and they pay a "contribution" ([DMD Law](https://www.dmd.law/publications/labour-codes-central-rules-2026-key-changes-from-draft-to-final/)). But the buyer pool is small, e-Shram is the free rail, and there is no proof of software spend.

## Ranking

**1. Theka Desk.** It has proven per-unit software spend for the same job: ₹25–45 per labourer, ₹7,999 a month, and TeamLease RegTech at ₹45.7 Cr. The pool is large and countable (2.6 lakh factories, 42% contract labour), and money is at risk every month under Rule 98(8). There is a dated February return, and the only free tool covers PF alone. It is used monthly and spreads through contractors.

**2. Suchna.** It has a real dated duty and a per-consent price already charged by software. But the market is crowded with free tiers, the notice duty has no hard date, enforcement is unproven, and the target buyer count is unverified.
