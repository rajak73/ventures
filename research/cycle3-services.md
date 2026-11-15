# Cycle 3 research: services already bought that software can deliver far more cheaply (India, 2026-11-14)

**Angle.** I looked for work that Indian businesses or professionals already pay a provider for (per document, per case, per filing, per month). A solo founder could then either sell the outcome, using a small back office run by software, or sell software to the many small providers who do the work.

**Filter used (from cycles 1–2).** A passing idea needed:
- a money flow or a dated duty;
- a payer who already pays today, shown by public prices;
- a channel that already holds the data;
- a workflow that free AI or free government tools cannot copy;
- no licence-gated activity;
- a build of 4–6 weeks;
- revenue within 3–6 months.

**Excluded by the brief:** GeM/tender desk, RERA QPR, export realisation, EPR, GMP, fire Form B, MSME late payments, 15CB/146/FCRA/PAS-6, clinic queues, coaching fees, wedding invites, elder care, generic invoicing, fleets/inventory, lending/payments.

**Also avoided:** ideas the sibling cycle-3 files already cover or rejected (`cycle3-professionals.md`, `cycle3-incumbents.md`): IEPF recovery, TM docketing, Remit/EO/FEMA/XBRL/TP desks, GST refunds, and others.

**Method and confidence.**
- Every number has a link. "Accessed" dates are 2026-11-14 unless stated.
- **UNVERIFIED** marks a claim from a single secondary or vendor source, or one I could not open.
- Lines marked "assumption" or "my arithmetic" are mine, not data.

---

## Summary

| # | Idea | One line | Model | Verdict |
|---|---|---|---|---|
| 1 | **GST Rescue Desk** | Registration, suspension, cancellation and revocation desk for tax practitioners who look after 20–500 GSTINs | Software to providers, plus an outcome funnel that routes rescue cases to subscribers | **Top pick 1** |
| 2 | **Transfer Desk** | Ownership-transfer and authorised-dealer compliance desk for India's ~50,000 unorganised used-car dealers | Software to the dealer (the payer), with an optional managed transfer through vetted agents | **Top pick 2** (but see the exclusion caveat) |
| 3 | **RA Desk** | Recruitment back office for the ~2,164 MEA-registered recruiting agents (eMigrate) | Software to licensed providers | Strong workflow; 2026 Gulf-war demand shock |
| 4 | **POSH Desk** | Multi-client Internal Committee register, district annual reports and board-report disclosure for POSH providers and CS firms | Software to providers | Dated duty is real, but the market is crowded and easy to copy |
| 5 | **Attestation Desk** | Chain-of-custody tracker for document attestation and apostille agencies | Software to providers | Weakest; the government is digitising the job away |

---

## Part A — Testing the brief's examples (I did not assume them)

| Example in the brief | What I found | Verdict |
|---|---|---|
| GST registration, cancellation and revival | GSTN's own report: 28,65,532 new-registration filings in Jul 2025–Jun 2026 raised 1,58,209 helpdesk tickets (5.52%). GSTR-1 raised 0.05% ([GSTN, 9 Years of GST, data as on 30.06.2026](https://tutorial.gst.gov.in/offlineutilities/gst_statistics/9YearsReport.pdf)). Revocation is sold at ₹2,899+GST ([IndiaFilings](https://www.indiafilings.com/gst-revocation/pricing)). | **Kept → Idea 1** |
| Vehicle / fleet compliance for small operators | Fleets are excluded by the brief, so I did not research fleet apps. The **ownership-transfer** sub-problem for used-car dealers has strong 2026 evidence (EVOI 2026, a MoRTH draft of 21.07.2026). | **Re-scoped → Idea 2** |
| Visa document packs | Crowded with tools sold to agents: PHPTravels visa module with a B2B agent portal ([PHPTravels](https://phptravels.com/features/visas)), Visakix.ai ([Amar Infotech](https://www.amarinfotech.com/future-of-ai-powered-digital-visa-applications.html)), CRMtravel ([Capterra](https://www.capterra.in/software/1110605/CRMtravel-Visa-Management-Software)), and TTK's Schengen automation ([Tribune](https://www.tribuneindia.com/news/business/ttk-visas-bringing-two-decades-of-visa-expertise-to-retail-customers-with-game-changing-automation-for-schengen-applications-2)). Checklists are easy for AI to copy. | Rejected |
| Document attestation / apostille tracking | Paid market is real (₹2,500–15,000 per certificate). But e-Sanad removed the need to send documents to Delhi from Sept 2025 ([Vision IAS, 20.09.2025](https://dce.visionias.in/upsc-daily-news-summary/article/2025-09-20/the-hindu/polity-and-governance/process-to-get-certificates-attested-through-e-sanad-portal-simplified)). | **Kept as Idea 5 (weak)** |
| Background verification for small employers | Crowded and self-serve: SpringVerify from ₹799 per candidate, OnGrid and IDfy volume-priced, SalaryBox Verify pay-per-check ([SalaryBox comparison](https://salarybox.in/blog/5-free-and-paid-employee-background-verification-tools-for-small-businesses-in-india-2026/), vendor source). | Rejected |
| MSME (Udyam) registration services | The government says it is free and warns against sites that charge. A fake site was flagged in 2022 for charging ₹2,700 ([Zee Business](https://zeebiz.com/india/news-msme-alert-udyam-portal-registration-is-free-dont-fall-prey-to-fake-websites-133990); [Udyam portal](https://udyamregistration.gov.in/)). | Rejected |
| Property tax / khata mutation (Bengaluru e-khata) | The official fee is about ₹125 plus a ₹45 service fee. Agents charge ₹5,000+ ([Deccan Herald](https://www.deccanherald.com/amp/story/india%2Fkarnataka%2Fbengaluru%2Fbbmp-launches-doorstep-e-khata-service-via-janasevaka-3568497)). But GBA has enlisted 300 private entrepreneurs and doorstep Janasevaka delivery ([DH](https://www.deccanherald.com/india/karnataka/bengaluru/300-private-entrepreneurs-to-offer-e-khata-services-3611599)). Over 8 lakh e-khatas were issued by Dec 2025 ([Realty Today](https://therealtytoday.com/news/regulatory/over-8-lakh-e-khatas-issued-gba-to-open-passport-style-centres-for-faster-processing/)). The government is doing the job itself, and it is local. | Rejected |
| Legal-notice drafting for recovery (s.138 cheque bounce) | Huge volume: 44.7 lakh pending s.138 cases (July 2025 Lok Sabha reply via [SCC Online](https://www.scconline.com/blog/post/2026/10/13/section-138-cheque-bounce-case-backlog-india-judicial-reforms/)). But it is crowded: Legodesk names Credgenics, DPDzero and Provakil as rivals ([Legodesk](https://legodesk.com/?p=48768)), plus Legals365 ([Tribune](https://www.tribuneindia.com/news/business/legals365-pioneering-faster-and-smarter-cheque-bounce-solutions-in-india)), an eCourts s.138 tracking API ([eCourtsIndia, Apr 2026](https://blogs.ecourtsindia.com/2026/04/24/section-138-cheque-bounce-tracking-api/)) and LawSathi AI. Drafting notices is advocates' work, and it sits next to the excluded MSME-recovery category. | Rejected |
| Trademark / copyright follow-ups | Rejected in cycle 2 and in `cycle3-incumbents.md` (Novipra, IPGO, QuickCompany, Entermark). | Excluded |
| Certificate / licence renewals (FSSAI, restaurants, pollution, groundwater, BIS) | See the table below. | Mostly rejected |

**Other renewal and licence services checked:**

| Candidate | Why it is not in the five |
|---|---|
| FSSAI licences and Form D1 returns | Commoditised: Patron claims 25,000 clients ([Patron](https://www.patronaccounting.com/blog/fssai-returns-patron-accounting-proven-approach-25000-clients)), SetIndiaBiz 18,000+, plus ClearTax. Basic registration is ₹100 ([restaurant cost guide](https://restaurantdaily.vercel.app/blog/restaurant-license-cost-india-2026), UNVERIFIED). |
| Restaurant licence packs | No public package prices. The only figure is an estimated ₹15,000–40,000 in year one for consultants ([same guide](https://restaurantdaily.vercel.app/blog/restaurant-license-cost-india-2026), UNVERIFIED). Rules are city-specific. |
| SPCB consent renewals / Form V | No consultant-fee evidence. States are moving to self-certification (Sikkim, 10.10.2025, [TeamLease RegTech](https://teamleaseregtech.com/updates/article/49609/spcb-notified-regarding-the-self-certification-declaration-form-for-re)) and auto-renewal (Goa, [IndiaLaw](https://www.indialaw.in/blog/environment/goa-simplifies-green-clearances/pdf/)). |
| CGWA groundwater NOC | Official fee ₹10,000 fresh and ₹5,000 renewal ([CGWA portal](https://cgwa-noc.gov.in)). No NOC count. State authorities are fragmented. Parked. |
| BIS CRS consultants | Fees are real: ₹25,000–50,000 per model, with renewal every 2 years ([Professional Utilities](https://professionalutilities.com/bis-crs-registration)). But 14 QCOs were withdrawn on 12.11.2025 ([Business Today](https://www.businesstoday.in/latest/corporate/story/centre-scraps-14-bis-quality-control-norms-big-relief-for-chemical-plastics-textile-sectors-502118-2025-11-13)). There are only a few hundred consultant firms (UNVERIFIED), which is too few for 1,000 users. |
| Telangana licensed surveyors (Bhu Bharati) | About 5,000 recruited, but they complain of "no work or salary" ([Telangana Today](https://telanganatoday.com/licensed-surveyors-meet-ktr-complain-of-no-work-or-salary)). |
| Notaries | The government's Notary Portal handles COP renewal and annual returns ([Taxscan](https://www.taxscan.in/ministry-of-law-justice-launches-notary-portal-application-submission-cop-renewal-and-auxiliary-functions-go-online/502975)). |
| Deed / bond writers (Karnataka) | 4,000+ writers protested Kaveri-3 ([Deccan Herald](https://www.deccanherald.com/amp/story/india%2Fkarnataka%2Fkarnataka-bond-writers-to-protest-at-suvarna-vidhan-soudha-on-december-16-opposing-kaveri-3-3826691); could not open, 403). Landeed already sells deed drafting and registration ([Landeed](https://web.landeed.com/products/karnataka/sale-deed-drafting-registration)). The portal rules are in flux. Parked. |
| GSTAT appeals | About 75,155 e-filed since 24.09.2025 ([CAalley](https://caalley.com/news-updates/indian-news/gstat-filings-cross-75-000-but-only-83-cases-disposed-of-so-far)). This is CA litigation, the backlog deadline has passed (30.06 → 31.07.2026, [TaxGuru](https://taxguru.in/goods-and-service-tax/gstat-appeal-deadlines-clarified-backlog-cases-filed-30-june-2026.html)), and AI drafting tools exist (LawSathi). |
| PM-VBRY employer incentive | No claim workflow: EPFO works out eligibility from ECRs automatically ([K&S](https://ksandk.com/labour-employment/employment-linked-incentive-eli-scheme-pm-viksit-bharat-rozgar-yojana-law-eligibility-and-procedure-for-claiming-benefits/)). |
| IEPF / unclaimed-share recovery | Rejected by the sibling researcher (IEPFA says the process is free; about 9,660 approvals a month). Agents charge 10–12% ([ThePrint, 19.05.2025](https://theprint.in/ground-reports/families-inherit-old-paper-shares-and-get-caught-in-red-tape-nightmare-consultants-step-in/2626867)), but claims take 8–18 months, so revenue would come too late. |

---

## Part B — Five ideas

### Idea 1 — GST Rescue Desk: the registration-to-revival desk for tax practitioners

**What is bought today, by whom, at what price and volume.**

*Volume (official).*
- **28,65,532** new-registration filings in Jul 2025–Jun 2026. They generated **1,58,209** helpdesk tickets, or **5.52%** of filings, against **0.05%** for GSTR-1 and 0.06% for GSTR-3B ([GSTN "9 Years of GST", slide 55, data to 30.06.2026](https://tutorial.gst.gov.in/offlineutilities/gst_statistics/9YearsReport.pdf)). My arithmetic: registration is about **100 times** more trouble-prone than return filing.
- Active base on 30.06.2026: **1,67,14,646** registrations, of which 1,48,70,332 are normal taxpayers and 76.9% are proprietorships (same report, slide 3).
- Cancellations: "over **48.58 lakh** businesses" lost GST registration in three years, per a Rajya Sabha answer of 30.07.2024 as reported ([SAG Infotech](https://blog.saginfotech.com/gstin-3-49l-business-cancelled-hr-pb-hp-ut-chandigarh-3-years); answer PDF [PQ 265](https://rsdebate.nic.in/bitstream/123456789/750055/1/PQ_265_30072024_U868_p326_p328.pdf) would not open, so the total is **UNVERIFIED**). GSTN charts monthly cancellations against new registrations and revocations on a scale up to 4 lakh, but the values cannot be read from the text layer (**UNVERIFIED**).
- Flow: more than 25 lakh new registrations in FY25 and nearly 8 lakh in Jan–Jun 2026 ([BDO / GST portal data](https://www.bdo.in/en-gb/news/2026/nearly-8-lakh-gst-registrations-in-6-months,-up-leads-the-way)).

*Price (public).*
- Revocation: IndiaFilings **₹2,899+GST**, or ₹3,899 for Meghalaya and Bihar ([IndiaFilings pricing](https://www.indiafilings.com/gst-revocation/pricing)).
- Revocation from other sellers: "starting ₹4,999" ([search extract, vendor](https://www.registerkaro.in/gst-cancellation-and-revocation)), and **₹7,999** for e-commerce VPOB revocation ([The GST Co](https://thegstco.com/products/revocation-of-cancellation-of-vpob-gst-of-ecommerce-sellers)).
- Below these online brands, about **1.55 lakh** CAs in full-time practice ([JurisHour](https://www.jurishour.in/columns/india-has-around-4-23-lakh-active-ca/)) and an uncounted mass of accountants and tax practitioners charge per registration and per rescue. Their count is **UNVERIFIED**.

**What is bad about today's providers (evidence).**
- *The process punishes small mistakes on tight clocks:*
  - REG-03 clarifications must be answered in REG-04 within 7 working days ([TaxGuru on Instruction 03/2025](https://taxguru.in/goods-and-service-tax/changes-gst-registration-process-new-instructions.html)).
  - Revocation must be filed within 90 days of the cancellation order (from 01.10.2023, Notification 38/2023), extendable for sufficient cause ([TaxGuru](https://taxguru.in/goods-and-service-tax/revocation-cancelled-gst-registration-section-30.html)).
  - For non-filing cancellations, every pending return must be filed with tax, interest and late fee *before* REG-21, and the gap-period returns within 30 days of revocation ([same](https://taxguru.in/goods-and-service-tax/revocation-cancelled-gst-registration-section-30.html)).
  - Since 2025 the portal **bars returns more than three years past their due date**, moving forward month by month ([Taxmann on the GSTN advisory](https://www.taxmann.com/post/blog/gstn-warns-pending-gst-returns-cannot-be-filed-after-3-years); GSTN report slide 67). A cancelled business that waits can lose the ability to regularise.
- *Officers are erratic, and CBIC says so.* Instruction 03/2025 (17.04.2025) was issued "after multiple complaints regarding delays and arbitrary document demands … often resulting in the rejection of genuine applications" ([TaxGuru](https://taxguru.in/goods-and-service-tax/changes-gst-registration-process-new-instructions.html)). Examples:
  - officers asking for photos of the signboard and the *adjacent shops* ([Taxscan](https://www.taxscan.in/top-stories/upload-site-with-sign-board-and-adjacent-shop-gst-applicant-condemns-depts-photo-demand-for-business-proof-1427123));
  - High Courts quashing cancellations built on "wrong property photos, blank reports" ([Taxscan, Karnataka HC, 2026](https://www.taxscan.in/top-stories/wrong-property-photos-blank-reports-filed-by-dept-karnataka-hc-quashes-gst-registration-cancellations-for-lack-of-reason-to-believe-read-order-1448466); date UNVERIFIED) or ordering fresh inspections ([Delhi HC, Sakshi Trading, July 2025](https://www.taxscan.in/top-stories/gst-registration-restoration-dependent-on-verification-of-new-business-premises-and-documents-delhi-hc-directs-fresh-inspection-1436449)).
- *Online providers get complaints.*
  - IndiaFilings: "my GST registration was rejected … no response or refund" (payment of 15.08.2025, [ConsumerComplaints](https://www.consumercomplaints.in/indiafilings-gst-registration-ice-registration-c3534875)).
  - Trustpilot: repeated document requests without updates ([Trustpilot](https://trustpilot.com/review/www.indiafilings.com?page=2)).
  - RegisterKaro: "failed to provide paid compliance services causing GST penalty" ([Voxya](https://voxya.com/consumer-complaints/registerkaro-failed-to-provide-paid-compliance-services-causing-gst-penalty-and-financial-loss/266383)).
  - All anecdotal.
- *Practitioners have no tool for this.*
  - ARN tracking on the portal is manual, one application at a time ([Mondaq](https://www.mondaq.com/india/sales-taxes-vat-gst/1614244/how-to-check-track-gst-application-status-using-arn)).
  - My search (2026-11-14) found no product that tracks REG-03 clarifications in bulk or warns of suspension or cancellation across a client list.
  - Existing tools cover other things: return-filing status (ClearPro, [ClearTax](https://cleartax.in/s/clearpro)), GSTIN validation (GSTZen, [gstzen.in](https://gstzen.in/)), and notices (KDK, Suvit).

**Model, and why software for providers rather than selling the outcome.**
- The fix needs the taxpayer's OTP and login, and often an officer hearing. The practitioner who already holds the client relationship and credentials is the right operator.
- Selling the outcome directly means fighting IndiaFilings on price at ₹2,899 with no data edge.
- So: the practitioner pays a subscription, for example **₹999 a month for up to 200 watched GSTINs, plus ₹149 per rescue case pack** (assumption, to be tested).
- **Second funnel:** a free public "Is my GSTIN at risk / can it still be revived?" page for businesses and marketplace sellers. It routes cases to subscribing practitioners for a per-lead fee. This sells the outcome without the founder doing the filing.

**Channel to the first 1,000 paying users, and its cost.**
1. **Lead magnet that uses data the practitioner already holds.** A free "client-list risk scan": upload a CSV of client GSTINs and get back status, last return filed, and days left before the suspension, cancellation, revocation or three-year bar. It runs on public taxpayer-search data. Paid tiers add daily watching and the case packs.
2. Practitioner communities and content: TaxGuru, CAclubindia, Telegram and WhatsApp groups. The topics are the three-year bar and Instruction 03/2025.
3. Talks at ICAI and tax-bar branches. The registration and revocation clocks are a ready CPE topic.
4. Tally and Busy resellers, who visit accountants weekly, on a 20–30% revenue share.
5. Marketplace seller ecosystems: VPOB/APOB providers and SPN-style service networks. Amazon sellers need registrations in each FC state ([The GST Co](https://thegstco.com/pages/amazon-vpob-apob)), and their registrations are often cancelled after verification.

Cost (assumption): ₹1,500–3,000 CAC per practitioner, or **₹15–30 lakh for 1,000**. Most of it is content, branch talks and reseller commission.

**What free AI or free tools cannot copy.**
- **Live status across a client list.** Status, filing history, clocks per GSTIN and the three-year bar per pending return. This needs a data feed and a deadline engine, not a chatbot.
- **Revival maths.** Which returns, in what order, the late fee and interest per return, and whether revival is still possible. GSTN's portal shows the pieces but does not plan the rescue.
- **Officer-pattern library.** Which clarifications each jurisdiction raises, which documents clear them, and replies that cite Instruction 03/2025 limits. This improves with every case.
- **What AI can copy:** a REG-04 reply or a cover letter. That part is not the product.

**Build scope (4–6 weeks; Node + SQLite PWA).**
- **Week 1:** GSTIN watchlist with CSV import and a taxpayer-search data feed (see the risk below). Rules engine for suspension (Rule 21A), cancellation (s.29), the 90+180-day revocation clock and the three-year bar.
- **Week 2:** New-registration intake through a client upload link:
  - document checks (PAN–Aadhaar name match, address and PIN, premises proof, consent-letter and NOC templates, geo-tagged photos);
  - a Rule 14A eligibility check (B2B output tax ≤ ₹2.5 lakh a month, Notification 18/2025, [GSTN advisory](https://www.mahagst.gov.in/public/uploads/gstnadvisory/1768890794_381%20Advisory%20for%20Simplified%20GST%20Registration%20Scheme.pdf)).
- **Week 3:** ARN tracker (manual or assisted entry), a REG-03 countdown, REG-04 and REG-17/31 reply builders, and GSK biometric appointment reminders.
- **Week 4:** Revocation planner (pending returns, late fee and interest, order of filing, the REG-21 pack, the post-revocation 30-day returns), and practice billing.
- **Weeks 5–6:** Public risk-check page with lead routing, the reseller programme, and hardening.
- **Never store GST portal passwords.** Actions stay with the practitioner using the client's OTP.

**Biggest risk (including legal).**
1. **Data access.** The scan and watchlist depend on public taxpayer data delivered through a licensed GSP/ASP API. Cost per call and terms are **UNVERIFIED**, and scraping the portal (captcha) is not acceptable.
2. **The government shrinks the pain.**
   - Rule 14A (from 01.11.2025) grants low-risk registrations in 3 working days, often within hours ([TaxGuru](https://taxguru.in/goods-and-service-tax/rule-14a-gst-registration.html)).
   - GSTN could add alerts itself.
   - The wedge must therefore be **cancellation, revival and the three-year bar**, not new registrations.
3. **Willingness to pay** among small accountants is low. The per-case pack (charged only when a rescue fee is earned) is the hedge.
4. **Legal.**
   - No licence is needed to sell the software.
   - The lead page must not represent taxpayers.
   - Taxpayer data falls under the DPDP Act; core duties start 13.05.2027 (cycle-1 fact).

**Revenue within 3–6 months:** yes. The scan is free from week 6. Paid watching and case packs sell in the same session, because the scan shows dated risk.

---

### Idea 2 — Transfer Desk: the ownership-transfer and authorised-dealer desk for used-car dealers

**Exclusion caveat.** The brief says to avoid fleets and inventory. This is not fleet or inventory software. It is the legal transfer of title that every dealer sale triggers. But the e-trip register in the rules is register-like, so a strict panel may treat it as excluded. If it does, swap in Idea 3.

**What is bought today, by whom, at what price and volume.**
- **Everyone uses an agent.** The Ease of Vehicle Ownership Index 2026 (IndiaTech.org + Consumer VOICE, 15 states):
  - "all respondents relied on agents or intermediaries";
  - transfers cost up to **about 10 times** the official fee: **₹13,000–14,000** in Muzaffarpur, **₹7,000–8,000** in Hosur and Krishnagiri against about **₹800** official, and **₹3,000–3,600** in Delhi;
  - 63% could not estimate their total cost ([Autocar India, 05.11.2026](https://www.autocarindia.com/industry/govt-to-examine-simplification-of-used-vehicle-ownership-transfer-441248); [Autocar Pro](https://www.autocarpro.in/news/used-vehicle-transfers-can-cost-10-times-official-fees-finds-study-135728)).
- **Volume.** The used-car market reached about **5.9 million units in FY25** ([IBEF](https://www.ibef.org/news/india-s-used-car-market-hits-5-9-million-units-as-suvs-premium-models-fuel-growth)). About 80% of transactions are unorganised, and the unorganised dealer network is **47,000–52,000 dealers** against 2,500–3,000 branded outlets ([Redseer via Autocar Pro](https://www.autocarpro.in/news/india-used-car-market-to-hit-$70-bn-by-fy31-redseer-report-132625)). An older industry estimate says 30,000 dealers, 45% of them brokers (UNVERIFIED).
- **The dated legal duty.** CMVR Rules 55A–55H have applied since 01.04.2023:
  - dealers need an authorisation certificate (Form 29B): ₹25,000, valid five years;
  - they must keep an electronic trip register;
  - they become responsible for the vehicle from the seller's Form 29C handover until transfer ([Autocar Pro](https://www.autocarpro.in/news-national/morth-tightens-grip-on-used-vehicle-dealers-to-ensure-transparency-113707); [Business Standard, 28.12.2022](https://business-standard.com/article/current-affairs/authorisation-certificates-for-car-dealers-introduced-to-check-malpractices-122122800462_1.html)).
- **New draft rules (21.07.2026).**
  - Form 29CA for every move between dealers.
  - A cap on such moves.
  - **No dealer may hold a car for more than six months from Form 29C without transferring ownership.**
  - Transfers blocked if the RC, insurance or PUC is invalid.
  - Sources: [VahanBazaar](https://vahanbazaar.in/news/used-car-dealer-chain-form-29ca-check-2026) (secondary, **UNVERIFIED** against the gazette); [TeamLease RegTech](https://teamleaseregtech.com/updates/article/58087/draft-central-motor-vehicles-amendment-rules-2026/).

**What is bad about today's providers (evidence).**
- **Slow:** only 9.6% of transfers finished within two weeks, 39.1% took two weeks to six months, and 12.5% took more than six months ([Adda247 on EVOI](https://currentaffairs.adda247.com/ease-of-vehicle-ownership-index-2026-andhra-pradesh-tops-kerala-ranks-second/)).
- **Varies by state:** 7–10 days in Andhra Pradesh with biometric authentication, more than 30 days in Uttar Pradesh (same).
- **Sellers carry the risk.** The registered owner stays liable for challans and accidents until transfer ([NewsMeter explainer](https://newsmeter.in/regional/telangana/explainer-how-incomplete-transfer-of-vehicle-ownership-can-land-previous-owners-in-legal-trouble-758973)). CARS24 cites an industry figure that 1 in 5 cars sold still carries the seller's name ([CARS24](https://www.cars24.com/article/what-happens-if-you-sell-your-car-but-the-rc-is-not-transferred/), UNVERIFIED).
- **The minister admits it:** "there is no doubt" the process has problems. MoRTH will study the EVOI suggestions (05.11.2026, Autocar India above).

**Model, and why.**
- Sell to the **dealer**, who pays the agent today and carries the six-month clock.
- **Software-led transfer** where the state allows Aadhaar-based faceless transfer:
  - MoRTH's 58 contactless services ([Tribune, 2021](https://www.tribuneindia.com/news/nation/ministry-of-road-transport-and-highways-makes-58-rto-services-online-based-on-aadhaar-authentication-432653));
  - Maharashtra's faceless transfer for loan-free private vehicles ([FPJ](https://www.freepressjournal.in/mumbai/maharashtra-now-sit-at-home-and-change-ownership-of-your-vehicle)).
  - Here dealer staff file directly, with no agent. This is the "far cheaper with software" case.
- **Managed transfer** elsewhere, through vetted city agents paid per job, with SLA scoring and a fixed price shown to the dealer before the sale.
- Pricing (assumption): **₹299 per software-led transfer**, or a **managed transfer at a fixed ₹1,499 plus government fee**. Both are well under the EVOI ranges outside Delhi.

**Channel to the first 1,000 paying users, and its cost.**
1. Dense dealer clusters in one state first, ideally Maharashtra or Delhi where faceless transfer exists: Karol Bagh and Mayapuri in Delhi, used-car belts in Pune and Mumbai.
   - Plan: door-to-door demos plus dealer WhatsApp groups.
   - Offer a "seller shield" link that the dealer sends to every seller, showing transfer status. That turns each seller into proof for the dealer.
2. Used-car dealer associations: city-level trade bodies (names and reach **UNVERIFIED**).
3. Partners that already touch dealers:
   - insurers and PUC centres (transfers are blocked without valid insurance and PUC under the draft);
   - used-car finance DSAs (lending-adjacent, so referral only).

Cost (assumption): field sales at ₹3,000–5,000 per dealer, or **₹30–50 lakh for 1,000 dealers**. Sales cycles are short because the cost being replaced is visible per car.

**What free AI or free tools cannot copy.**
- A **state-by-state rule library**: fees, documents, faceless availability, and NOC and hypothecation steps that differ by RTO.
- A **live per-car clock**: Form 29C date, the six-month cap, insurance and PUC validity.
- An **agent network with SLA history**.
- A seller-facing status trail.
- What already exists:
  - Vahan is the filing system, not a dealer workflow.
  - Dealer management systems do exist: MotorIQ (inventory, GST, "compliance tracking", [Capterra](https://www.capterra.com/p/10041776/MotorIQ/)), Kenro (purchase to RC handover, [SoftwareSuggest](https://www.softwaresuggest.com/kenro-dealership)), AutoSherpa (RC-transfer workflow), VehicleERP and the CarDekho dealer app. They are general systems where RC transfer is one module. None that I found publishes per-RTO cost or SLA data (**UNVERIFIED**).

**Build scope (4–6 weeks).**
- **Week 1:** Car intake (seller KYC, RC, insurance, PUC, hypothecation status) and Form 29B status for the dealer.
- **Week 2:** Form 29C, 29CA and 30 packs, the e-trip register, and the six-month and validity clocks.
- **Week 3:** Transfer tracker with seller and buyer status links, plus a WhatsApp reminder template. Meta charges for utility messages from 01.10.2026 (cycle-1 fact).
- **Week 4:** Rule library for one state, and the agent marketplace (job, price, SLA, rating).
- **Weeks 5–6:** Billing and a second state.
- No scraping of Vahan. Status is entered by staff or the agent.

**Biggest risk (including legal).**
1. **The government fixes it.** EVOI recommends under-24-hour transfers, and MoRTH says it will examine them. A VAHAN 4.0 Aadhaar e-KYC workflow is reported from April 2026 ([VahanBazaar](https://vahanbazaar.in/news/faceless-rto-aadhaar-ekyc-what-still-needs-visit-2026), UNVERIFIED). A good fix shrinks the managed-transfer revenue, but raises the value of the six-month compliance clock.
2. **The informal cost.** Part of the 10× premium is informal payments at RTOs, which software cannot remove. Managed transfer only works where agents can be held to a price.
3. **Platforms.** CARS24 (Seller Kavach) and Spinny (60–90-day tracked transfers, [Spinny](https://www.spinny.com/sell-used-car/?article=NavBar)) solve this for their own cars and could offer it to dealers.
4. **Legal.**
   - Using third-party RC and challan lookup APIs is legally grey. My understanding is that MoRTH withdrew its 2019 bulk-data-sharing policy (**UNVERIFIED**).
   - Some states restrict agents at RTOs (**UNVERIFIED**).
   - Use data the dealer enters plus the dealer's own Vahan login.
5. The exclusion caveat above.

**Revenue within 3–6 months:** yes. It is charged per transfer from the first dealer.

---

### Idea 3 — RA Desk: the recruitment back office for MEA-registered recruiting agents

**What is bought today, by whom, at what price and volume.**
- **Providers.** **2,164** registered recruiting agents on eMigrate (Lok Sabha, 13.12.2024, [eparlib](https://eparlib.sansad.in/bitstream/123456789/2985940/1/AS265_nTgKWl.pdf)). Another reply counted 2,144 active RAs and about 2.8 lakh foreign employers ([ETV Bharat](https://etvbharat.com/en/!international/emigrate-portal-ensuring-safety-and-security-of-indian-blue-collar-workers-enn24101405549)).
  - 44% of agents sit in Delhi and Mumbai.
  - UP and Bihar have 5% of agents but 55% of emigration clearances ([Scroll, 28.03.2026](https://scroll.in/article/1090558/most-indians-in-gulf-states-are-staying-put-as-war-continues-can-a-new-bill-protect-their-rights)).
- **Volume.** Emigration clearances:
  - **3,98,170** (2023), **3,87,071** (2024) and **4,02,787** (2025, to 23 November), per an MEA reply of 04.12.2025 (as returned by search; the [PDF](https://www.mea.gov.in/Images/CPV/553-en-04-12-2025.pdf) now gives 404, so **UNVERIFIED**);
  - **4,49,110** in the MEA Annual Report 2025 ([The Policy Edge](https://www.policyedge.in/p/india-issued-nearly-89-lakh-e-passports-in-2025-as-overseas-worker-services-went-digital)).
- **Price (statutory).**
  - A worker may be charged at most **₹30,000 + 18% GST (₹35,400)**, collected digitally or by bank draft, with a receipt ([Emigration (Amendment) Rules 2017](https://www.legitquest.com/act/emigration-amendment-rules-2017/945B); [MEA advisory](https://www.eoibaghdad.gov.in/docs/1703165439Advisory%20circular.pdf)).
  - My arithmetic: 3.87 lakh ECs × ₹35,400 gives an **upper bound of about ₹1,370 crore a year** in lawful service charges.
  - Foreign-employer fees come on top (**UNVERIFIED**).

**What is bad about today's providers (evidence).**
- Workers often pay "up to five times" the cap (Scroll, above).
- 3,281 illegal agents had been notified on eMigrate by February 2025 ([Lok Sabha via eparlib](https://eparlib.sansad.in/bitstream/123456789/3010977/1/AU5592_WQzqGs.pdf), per search extract, UNVERIFIED).
- MEA runs a standing complaints channel against RAs ([MEA](https://www.mea.gov.in/complaints-against-recruiting-agents)).
- Operations involve many expiring documents for each worker: passport, certificates, Gulf medical, visa, contract, PDOS, and PBBY insurance (₹275 for 2 years / ₹375 for 3 years; [MEA overview, 21.04.2026](https://www.mea.gov.in/images/pdf/01-Overview-of-work-of-Overseas-Employment-21-04-2026.pdf)).
- I found almost no tooling for RAs: Workforce360 ([site](https://workforce360-website.pages.dev/faq)) and Gulf-side ERPs ([Mahad](https://mahadmanpower.ae/)).

**Model, and why.** Recruiting needs an RA licence (s.10, Emigration Act), so the founder sells **software to the licensed provider** only.
- Pricing (assumption): ₹4,999 a month per RA (3 seats) plus ₹49 per deployed worker.
- A **compliant service-charge receipt** and a cap check are built in. They protect the RA during inspections.

**Channel to the first 1,000 paying users, and its cost.**
- MEA publishes the **active RA list with addresses** ([MEA RAs](https://www.mea.gov.in/ras)). That is a free, complete target list.
- Visit clusters around the 16 Protector of Emigrants offices: Mumbai, Delhi, Kochi, Hyderabad, Lucknow, Patna and others.
- Work with the industry associations (FIMCA is active on the Bill, [Tribune](https://www.tribuneindia.com/news/business/fimca-calls-for-strengthened-and-inclusive-overseas-mobility-bill-2025)).
- "1,000 paying users" here means **about 250–330 RAs × 3–4 seats** (assumption).
- Cost: calls and visits at ₹5,000–10,000 per RA, or about **₹15–30 lakh** (assumption).

**What free AI or free tools cannot copy.**
- Per-country, per-trade workflows: Saudi, UAE, Kuwait and others.
- Expiry clocks across 8–10 documents per worker.
- Data packs that match eMigrate's fields.
- Worker-facing status in Hindi or Bhojpuri.
- An audit trail ready for the coming Overseas Placement Agency regime.
- eMigrate already covers the step from employer to clearance as a "fully digitized B-2-B platform" (MEA overview). The gap is everything *before* clearance.

**Build scope (4–6 weeks).**
- Job orders and demand letters.
- Candidate pipeline and document vault with expiry clocks.
- Medical, visa and trade-test scheduling.
- eMigrate data pack, PDOS/PBBY checks and deployment log.
- Receipts within the cap.
- WhatsApp status for workers.

**Biggest risk (including legal).**
1. **The 2026 Gulf demand shock.**
   - The US-Israel-Iran war disrupted recruitment, with over 3 lakh placements at risk of delay ([Business Standard, 08.03.2026](https://www.business-standard.com/world-news/west-asia-conflict-clouds-cast-shadow-on-india-gulf-labour-corridor-126030800901_1.html)).
   - The World Bank expects Gulf growth of 1.3% in 2026, down from 4.4% ([Dawn/Reuters](https://www.dawn.com/news/2002214)).
   - Workers are diverting to Russia, Greece and Japan ([ThePrint, 16.08.2026](https://theprint.in/ground-reports/indian-workers-are-heading-to-russia-greece-japan-gulf-losing-its-shine/2772424/)).
2. **Small N.** About 2,164 RAs caps the market; my arithmetic gives roughly ₹10–25 crore a year even at full penetration.
3. **Regulatory change.** The draft Overseas Mobility (Facilitation and Welfare) Bill 2025 replaces RAs with licensed Overseas Placement Agencies ([Vision IAS, 11.10.2025](https://visionias.in/current-affairs/news-today/2025-10-11/international-relations/ministry-of-external-affairs-invites-comments-on-draft-overseas-mobility-facilitation-and-welfare-bill-2025)). It is still a draft as of 28.03.2026 (Scroll).
4. **Reputation.** The sector is known for overcharging.
5. **Privacy.** Passport-level personal data falls under the DPDP Act.

---

### Idea 4 — POSH Desk: the multi-client Internal Committee desk for POSH providers and CS firms

**What is bought today, by whom, at what price and volume.**

*Price (public).*

| Provider | Offer |
|---|---|
| Ebizfiling | **₹2,999** (Essential) and **₹7,999** (Enhanced), all-inclusive with annual return ([Ebizfiling](https://ebizfiling.com/service/posh-compliance-services/)) |
| Patron | IC setup ₹10,000–25,000; training ₹8,000–20,000 a session; annual compliance ₹5,000–12,000 a year; claims "10,000+ businesses" ([Patron](https://www.patronaccounting.com/posh-compliance-services/gurugram)) |
| Lexlevel | External-member service **₹25,000 a year** ([IndiaMART](https://m.indiamart.com/lexlevel-services/corporate-services.html)) |
| eLearnPOSH external-member profile | **₹60,000 a year** including inquiries ([eLearnPOSH](https://elearnposh.com/em-directory/profile1?id=L2osWn)) |

*The dated duties.*
- **Board report.** From 14.07.2025, every company's board report must state the number of sexual-harassment complaints received, disposed of and pending, even if zero, plus a Maternity Benefit Act compliance statement (Companies (Accounts) Second Amendment Rules 2025, [Khaitan & Co](https://khaitanco.com/sites/default/files/2025-06/Ergo%20-%20Amendment%20to%20Companies%20Accounts%20Rules%20-%2010%20June%202025.pdf)).
- **District annual report.** For example, Gurugram required the CY2024 report by **28.02.2025** ([Mondaq](https://webiis08.mondaq.com/india/constitutional-administrative-law/1710244/gurugram-district-officers-notification-on-submission-of-posh-annual-report)).
- **SHe-Box registration orders:**
  - Mumbai by **15.05.2025**, with a ₹50,000 penalty under s.26 ([Mondaq](https://webiis08.mondaq.com/india/health-safety/1625696/mumbais-posh-alert-icc-registration-deadline-on-she-box-is-15-may));
  - Rajasthan by **01.07.2025** ([Lexplosion](https://lexplosion.in/private-establishments-employing-more-than-10-employees-in-rajasthan-mandated-to-register-themselves-on-the-she-box-portal-by-1st-july-2025/));
  - Delhi from June 2025 (search extract, **UNVERIFIED**).

*Volume.* **27.05 lakh** active companies and LLPs in July 2026 ([Probe42](https://resources.probe42.in/industry-insights/newsletter/the-probe42-newsletter-july-2026/)). The board-report line applies to every company. The number of establishments with 10 or more employees (which must have an IC) is **UNVERIFIED**.

**What is bad about today's providers (evidence).**
- Prices run from ₹2,999 to ₹60,000 for nominally the same compliance. That suggests paper compliance at the low end (an inference, not data).
- District officers had to issue registration orders one by one, which is evidence of low baseline compliance (the notices above).
- Each district sets its own deadline and format ([K&S calendar](https://ksandk.com/labour-employment/posh-compliance-calendar-in-india/)).
- I found no independent survey of provider quality. **The case for bad incumbents is weak.**

**Model.**
- Software for POSH providers: external members, HR-law boutiques and compliance firms that serve 20–300 companies each.
- A white-label **"board-report POSH certificate"** for CS and CA firms, who now need the complaint numbers for every client's board report.
- Pricing (assumption): ₹1,999 a month per provider for 50 client companies, or ₹199 per company per year through CS firms.

**Channel to the first 1,000 paying users, and its cost.**
- ICSI chapters and CS WhatsApp groups. The board-report season runs through September, and annual-report season peaks in January and February.
- External-member and trainer communities, such as eLearnPOSH's directory.
- LinkedIn.
- Cost (assumption): ₹1,000–2,000 CAC, or **₹10–20 lakh**.

**What free AI or free tools cannot copy.**
- A confidential multi-client case register with statutory clocks (90-day inquiry; report and action timelines).
- District-specific annual-report formats and deadlines.
- An evidence trail of training and IC tenure.
- **What AI copies easily:** policies, posters and training content. Most competitors sell exactly these.

**Build scope (3–4 weeks).** Client and IC register, external-member roster, training log, complaint case timeline (encrypted), district report generator, SHe-Box checklist, board-report certificate, and reminders.

**Biggest risk.**
- **Crowded and easy to copy.** Patron, Ebizfiling, Lexlevel, eLearnPOSH and many others; the register itself is simple software.
- Complaint records are highly sensitive (DPDP, defamation exposure).
- The product is not licence-gated, but an external member's independence must not be compromised by the software vendor.

---

### Idea 5 — Attestation Desk: a chain-of-custody tracker for attestation and apostille agencies (weak)

**What is bought today.**
- MEA does not accept documents directly. Submissions go through outsourced centres, and BLS International renewed that MEA contract ([report, Dec 2025](https://www.aviation-defence-universe.com/bls-international-secures-renewal-of-attestation-apostille-services-contract-with-the-ministry-of-external-affairs-mea-government-of-india)).
- The MEA fee is ₹50 per apostille plus agency charges per document ([MEA](https://www.mea.gov.in/Apostille-menu.htm)).
- Private agents charge about **₹2,500–7,000 per certificate** ([OnlineAttestation](https://onlineattestation.com/degree-certificate-attestation-in-uae-process-documents-2026-guide), vendor). UAE embassy fees alone are ₹3,000–6,000 ([Arnifi](https://arnifi.com/blog/uae-embassy-attestation-fee/), vendor).
- The latest volume I found is **2015**: about 3.54 lakh general and 1.75 lakh commercial documents attested, plus 4.37 lakh apostilled and 34,724 at branch secretariats. My sum is **about 10 lakh documents a year** ([Embassy of India, Seoul](https://indembassyseoul.gov.in/advisory-apostille)). There is no current figure (**UNVERIFIED**).

**What is bad.**
- Jobseekers travel to India to avoid "long delays" from local agents ([Khaleej Times](https://khaleejtimes.com/gulf/world/cumbersome-attestation-procedures-annoy-indian-expatriates?amp=1)).
- An agency admits originals can be misplaced (agency page, via search, UNVERIFIED).

**Model and channel.** Software for agencies: document stages from HRD/SDM to MEA to embassy to MOFA, courier AWBs, and customer WhatsApp status. Pricing would be ₹999 a month (assumption). Agencies are found through Google Maps and Justdial listings in Kerala, Hyderabad, Mumbai and Delhi.

**Copy-resistance and build.** Low to medium. This is a tracker, buildable in 3 weeks.

**Biggest risk: the job is being digitised away.**
- e-Sanad removed the Delhi step from Sept 2025 and is adding universities institution by institution (Vision IAS, above).
- UAE embassy and MOFA steps are claimed to be fully digital within India since Sept 2025 (vendor claim, **UNVERIFIED**).
- If that holds, agencies shrink.

---

## Part C — Ranking and the top 2

| Criterion (from rounds 1–2) | 1 GST Rescue | 2 Transfer | 3 RA | 4 POSH | 5 Attestation |
|---|---|---|---|---|---|
| Money flow or dated duty | **Strong**: 7-day / 90-day / 3-year clocks; a cancelled GSTIN stops B2B sales | **Strong**: every sale; 6-month cap (draft); seller liability | Strong: ₹35,400 lawful charge per worker | Dated (board report, district report), no money flow | Weak |
| Proof the payer pays (public prices) | **Strong** (₹2,899–7,999 price lists; CA fees) | **Strong** (EVOI: all use agents; ₹3,000–14,000) | Strong (statutory cap); software spend unproven | Strong (₹2,999–60,000) | Medium (vendor prices) |
| Official volume | **Strong** (28.65 lakh filings, 5.52% tickets, GSTN) | Medium (5.9M cars; 47–52k dealers, Redseer) | Strong (about 4 lakh ECs a year, MEA) | Medium (27 lakh entities, Probe42) | Old (2015) |
| Channel already holds the data | **Yes**: practitioners hold client GSTINs | Dealer is the user and holds the car file | Yes, plus a public RA list | Yes: CS firms and providers | Agencies |
| Free AI / free tools cannot copy | Medium-high (live clocks, revival maths) | High (state rules, per-car clocks, agent SLA) | High | **Low** (policies, training) | Low |
| Competition | None found for bulk registration and rescue tracking | DMS modules, platforms | Almost none | **Crowded** | Some |
| Revenue in 3–6 months | Yes | Yes | Slow (war) | Yes (Jan–Feb season) | Yes, but shrinking |
| Legal / licence risk | Low (data access via GSP to verify) | Medium (data APIs, agent rules) | Medium (sector reputation, DPDP) | Medium (sensitive data) | Low |
| Fit with exclusions | Clean | **Borderline** (inventory) | Clean | Clean | Clean |

**Top pick 1 — GST Rescue Desk.**
- It has the strongest *official* proof that the job is painful: GSTN's own 5.52% ticket rate, about 100 times that of return filing.
- It has public per-case prices, a channel that already holds the data (1.55 lakh practising CAs plus accountants), hard statutory clocks, and no direct competitor in bulk registration and rescue tracking.
- **The wedge is revival before the three-year bar**, not new registrations, which Rule 14A has made easy.
- **Weak spot:** the data feed (GSP public-search API terms and cost) must be confirmed in week 1, before any build.

**Top pick 2 — Transfer Desk.**
- It has the freshest independent evidence of a bad, already-paid service: EVOI 2026, with all respondents using agents, costs up to 10×, and 51.6% waiting more than two weeks (my sum of 39.1% + 12.5%).
- It has a dated push for dealers (the six-month holding cap in the draft of 21.07.2026) and a real "cheaper with software" path where faceless Aadhaar transfer is live.
- **Weak spots:**
  - the panel may read it as inventory (excluded);
  - government reform and informal RTO costs both cap the managed-transfer margin.
- **If the panel applies the exclusion strictly, use RA Desk as pick 2.** It has the deepest moat and the least competition, but carries the 2026 Gulf demand risk.

POSH Desk is the safe fallback for quick revenue, but it fails the "free AI cannot copy" test. Attestation Desk should not go to the panel.

---

## Part D — Open items to verify before the panel (week 1)

1. **GST data feed:** which GSPs/ASPs sell taxpayer-search and return-track APIs to third-party apps, at what price per call, and under what terms. Without this, Idea 1 shrinks to manual entry.
2. **GST cancellation and revocation counts per month:** read the values behind GSTN slide 7 (ask GSTN, or read the PDF chart) and confirm the 48.58 lakh figure against the Rajya Sabha PQ 265 PDF.
3. **The GST three-year bar for cancelled GSTINs:** confirm with two practitioners how revival works when some pending returns are already barred. A writ to the High Court seems to be the only route; this decides how urgent the product is.
4. **Practitioner willingness to pay:** 10 interviews (accountants with 50–300 GSTINs). Pass bar: 6 of 10 would pay ₹999 a month after seeing their own client-list scan.
5. **Transfer Desk:** gazette text of the 21.07.2026 draft (six-month cap, 29CA); which states have live faceless transfer for dealer sales; dealer interviews in one cluster (pass bar: 8 of 15 would move transfers to a fixed-price desk).
6. **Transfer Desk legality:** state rules on RTO agents, and whether RC and challan lookup APIs are lawful to use.
7. **RA Desk:** the 2026 monthly EC trend (MEA or indiastat), and 5 RA interviews on software spend.
8. **POSH:** count of establishments with 10+ employees; count of practising CSs.
