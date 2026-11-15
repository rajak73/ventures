# Cycle 5 research: public-document workflows for professionals

Researcher brief: find two ideas shaped like Nivida. That means public input documents, heavy reading of long and messy PDFs, a professional who serves many clients and is paid per unit, money that moves on the outcome, and no deep incumbent. Searched 2026-11-15. Figures marked *(unverified)* still need a primary check.

---

## Idea 1: FER Desk (top pick)

**Pitch.** A response desk for Indian patent First Examination Reports (FERs). It reads the FER, the published specification and every cited prior-art document. It drafts the reply, the amended claims, the Section 8 foreign-filing table and a reporting letter for the client.

**Payer.** Registered patent agents and IP firms. Each one handles FERs for many applicants. Firms that act for foreign applicants are the best payers, because they bill in euros or dollars.

**Public documents, and how to get them lawfully**
- **The FER itself.** The Patent Office emails it to the agent, who forwards the PDF. This is one file per job, not a monthly upload.
- **The weekly Patent Office Journal.** It lists the application numbers that received an FER that week, the date, and the email the FER went to ([BananaIP, Oct 2017](https://www.bananaip.com/intellepedia/?p=40827); check it is still published). This is a lawful lead list and docket feed.
- **Specifications and the agent register.** Both are public on IP India: [agent register](https://iprsearch.ipindia.gov.in/AgentRegister). The IP India search pages use a captcha, so we do not scrape them. Agents attach the specification, or we fetch it from official PDF links.
- **Cited prior art.** Most cited documents are WO, US, EP or CN publications. We get them from free official patent-office services. That route is *(unverified)*: check that the terms allow it.

**Unit volume per year**
- **Filings:** 1,10,375 in FY25 ([Cyril Amarchand blog, Jan 2026](https://corporate.cyrilamarchandblogs.com/2026/01/indias-intellectual-property-ecosystem-a-record-breaking-year-insights-from-the-annual-report-2024-25-published-by-the-patent-office/)). They hit a record 1,43,729 in FY26 ([StartupFeed](https://startupfeed.in/india-files-1-43-lakh-patents-in-fy26/)).
- **Examinations collapsed:** from 73,165 in FY21 to 15,726 in FY25, while new examiners trained (same Cyril Amarchand source). A secondary count gives FERs falling from 71,138 to 14,756 ([Inc42](https://inc42.com/?p=555376)).
- **New examiners are joining.** The office recruited 550 examiners ([S.S. Rana](https://ssrana.in/?p=47134)). Training returns are expected from the second half of FY26 *(secondary)*.
- **Planning range:** 15,000 FERs a year at the trough, and 60,000–80,000 if the office recovers to FY21 levels *(projection, unverified)*. The backlog is said to be about 2.5 lakh *(unverified)*.

**What is paid today for this exact job**
- **Professional fees per FER.** An FER response costs about €550–750 in attorney fees. A hearing costs €600–800. Filing the corresponding-application details costs €200–250 ([EU India IP SME Helpdesk](https://intellectual-property-helpdesk.ec.europa.eu/regional-helpdesks/india-ip-sme-helpdesk/patent-protection-cost-country-india_en)).
- **Domestic packages.** Examination support starts at ₹15,000 plus government fees ([Intepat](https://www.intepat.com/ip-services/patents/examination-and-opposition)). The floor is about $170 per FER on Fiverr ([listing](https://fiverr.com/geetavats1490/do-fer-response-and-office-actions)).
- **Indian firms already pay for software.** Khurana & Khurana, which serves 4,500+ corporations, deployed Solve Intelligence across its offices ([Solve blog](https://solveintelligence.com/blog/post/khurana-khurana-adopts-solve-intelligence-to-scale-patent-practice)). That source is the vendor's own announcement.

**Existing tools, and why they are beatable**
- **The incumbents are funded.** Solve Intelligence raised a $12M Series A ([TechCrunch](https://techcrunch.com/2025/04/09/microsoft-backs-solve-intelligence-in-12m-series-a-funding/)). Patlytics raised a $40M Series B ([TamRadar](https://www.tamradar.com/funding-rounds/patlytics-series-b-40m)) and DeepIP a $25M Series B ([ai2.work](https://ai2.work/blog/deepip-s-25m-raise-and-the-ai-revolution-in-corporate-patent-strategy)). PatentReplyAI covers USPTO office actions only ([Capterra](https://www.capterra.in/software/1201923/PatentReplyAI)).
- **They are built for the US and Europe.** They price per seat in dollars for large firms. None was found that handles Indian-specific FER content, such as the Section 3(k)/3(d) case law, the Section 8 table and Indian hearing practice.
- **The gap is the long tail.** Thousands of small Indian agents need rupee pricing per FER.

**Free and government tools (kill check).** The IP India e-register shows status only. Free patent search engines find documents but do not draft replies. No free government tool drafts responses. **Pass.**

**The workflow free AI cannot copy**
- It runs a weekly docket straight from the Journal, with countdowns to the reply deadline. The deadline is six months from the FER, extendable by three months ([Intepat FER guide](https://www.intepat.com/blog/patent/first-examination-report-fer/)). Check this against the Patent Rules.
- It builds a feature-by-feature claim chart against D1 to Dn, with paragraph citations. That means hundreds of pages per FER, beyond what a chatbot handles reliably.
- It fills the Section 8 table from patent-family data.
- It checks that each amendment is supported by the original disclosure.
- It cites only Indian case law from a checked library.
- It produces the reporting letter and the hearing pack.
- **Confidentiality as a selling point.** India's CGPDTM has warned against putting unpublished application content into public AI tools ([S.S. Rana, 2026](https://ssrana.in/articles/ai-in-patent-examination-inside-indias-new-guidelines-from-the-cgpdtm/)). A private, India-hosted desk turns that warning into an advantage.

**Price**
- ₹2,999 per FER for domestic files.
- ₹4,999 per FER for foreign-client files. That is under 10% of the €550 fee.
- ₹1,999 per hearing pack.
- Packs of 25 FERs at ₹59,999.

**First 100 paying buyers**
1. Take the email domains from the weekly FER list and match them to firms in the agent register.
2. Send each firm a free, finished draft of one of its own FERs on a published application. This is the Nivida "demo on real data" move.
3. Work through IP groups on LinkedIn and SpicyIP readers.
4. Use patent-agent exam coaching alumni.
5. Target firms that handle the 42,174 foreign filings a year ([S.S. Rana](https://ssrana.in/?p=47144)).

**Top 3 risks**
1. FER volume stays low if examiner output does not recover.
2. Solve or Patlytics adds an India module, or large firms standardise on them.
3. A wrong prior-art reading costs the client the patent. We need strict citations, and the agent stays the signer.

**Growth path.** Trademark examination replies come later: 5,52,190 trademark filings in FY25 (Cyril Amarchand source above). They are not a standalone idea (see the rejects below).

---

## Idea 2: EC Desk

**Pitch.** A precedent and response desk for Environmental Clearance (EC) consultants. For a new proposal, it shows which "Additional Details Sought" (ADS) questions and specific conditions the expert committees gave to similar past projects. It drafts the ADS reply pack and turns the final EC letter into a compliance matrix, one row per condition.

**Payer.** EIA consultant organisations accredited by QCI-NABET. Accreditation has been mandatory since a March 2016 gazette notification ([NABET list](https://eia.nabet.qci.org.in/Accredited_EIA_Consultant.aspx)). Each organisation runs many projects a year. About 170 were accredited around 2017 ([INFLIBNET text](https://ebooks.inflibnet.ac.in/esp12/?p=376)); today's count is *(unverified)*. The second buyer is project developers' environment teams.

**Public documents, and how to get them lawfully**
- **Committee agendas and minutes.** These are official PDFs on the environment ministry portal, for example [EAC agenda no. 238](https://environmentclearance.nic.in/writereaddata/FormB/agenda/2202202548307834AgendaNo238.pdf).
- **Signed EC letters.** These are public on PARIVESH, for example this [state-level mining EC](https://parivesh.nic.in/certificates/Siyaram/246/65916626/V_0_SIA_CG_MIN_471832_2024_65916627_-signed.pdf).
- **How we collect them.** We download politely only after checking PARIVESH's terms and robots file. The fallbacks are RTI requests or files uploaded by the consultant, who downloads them anyway.

**Unit volume per year**
- 12,496 clearances of all four types (environment, forest, wildlife and coastal) were granted in 2022, up 21 times from 2018 ([CarbonCopy, citing the ministry](https://carboncopy.info/more-than-12000-projects-for-green-nods-last-year-reveals-indias-environment-ministry); [PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=1911130)).
- The EC-only share and the 2024–25 counts are *(unverified)*. Planning number: about 6,000–8,000 EC, ToR and amendment proposals a year.

**What is paid today for this exact job**
- Public tenders for EIA and EC consultancy are large. A Karnataka irrigation EIA tender is valued at ₹23.7 lakh. A Maharashtra Maritime Board EC tender is about ₹50 lakh, estimated from its earnest-money deposit ([Infralens listing](https://tenders.infralens.in/tender/appointment-of-nabet-accredited-environmental-consultant-for-obtaining-2026-mmb-1295969-1); aggregator, secondary).
- SECI also tenders ESIA studies ([SECI](https://www.seci.co.in/Upload/Tender/SECI000075-4672735-TenderforESIAStudyLADAKH_finalcopy.pdf)).
- No software spend for this job was found.

**Existing tools, and why they are beatable.** EHS compliance trackers such as EHSSaral and Simpliance track consents (cycle 2). They do not mine committee minutes. No precedent tool was found, but the search was limited.

**Free and government tools (kill check).** PARIVESH handles filing and tracking. It does not do precedent search across minutes, as far as we know *(unverified)*. **Likely pass.**

**The workflow free AI cannot copy**
- A structured archive of thousands of minutes from more than 20 sector committees and more than 30 state authorities, sorted by sector, capacity and location.
- Precedent matching with page citations.
- A 90-day ADS countdown. Proposals are reported to be auto-delisted after 90 days ([SEIAA Puducherry OMs](https://dste.py.gov.in/SEIAA/OM.html); verify the exact office memorandum).
- A condition-by-condition matrix for the six-monthly compliance reports.

**Price.** ₹14,999 per proposal, which is under 1% of a ₹23.7 lakh study. Or ₹2.5 lakh a year for 25 proposals. The compliance matrix costs ₹2,999 per EC per half-year.

**First 100 paying buyers**
1. Use the public NABET list, which has names and contacts.
2. For each consultant, build a free report on their own last five projects. Show the questions the committee raised and what we would have predicted.
3. Work through CII and FICCI environment committees.
4. Reach the consultant panels of state authorities *(unverified)*.

**Top 3 risks**
1. A small pool: about 200–300 buyers, and roughly ₹10–25 Cr a year *(unverified)*.
2. Portal terms or format changes could block bulk access.
3. Rule changes, such as exemptions, could cut the number of proposals, and consultants sell on relationships.

---

## Considered and rejected

| Candidate | Why rejected |
|---|---|
| Trademark objection reply desk | Volume is large (5.52 lakh filings), but the replies are short and formulaic. A free reply generator already exists ([CalcGuru](https://calcguru.in/reply-to-trademark-objection/)). Cheap services are everywhere ([LegalWiz](https://www.legalwiz.in/trademark-objection-reply), [Corpseed](https://www.corpseed.com/service/trademark-objection-reply)). Cycles 2–3 found watch and docketing tools crowded. |
| Title search reports for lender panels | Landeed now sells AI or lawyer-signed title search reports to banks and NBFCs ([Landeed](https://www.landeed.com/banks-and-nbfcs)) and plans ₹30 Cr of AI spend in FY27 ([Propnewstime](https://propnewstime.com/latestnewsstories/MzI4Mzk=/landeed-to-invest-inr-30-crore-in-ai-product-development-and-business-expansion-during-fy27)). Others are [verified.realestate](https://corporate.verified.realestate/industries/bfsi-banks-and-nbfcs) and [Nirnai](https://www.nirnaitech.ai/services). RBI's framework is still pending ([KNN](https://knnindia.co.in/news/newsdetails/sectors/financefintech/rbi-to-standardise-property-title-searches-before-loan-sanctions)). |
| IBBI claims desk | A government electronic insolvency portal is coming under the 2026 amendment (cycle 2). |
| Customs broker notification desk | The documents for each shipment are private, and the official customs tariff tools are free. |
| GSTAT and ITAT appeals | The key input (the order under appeal) is private. Legal research is crowded (cycle 2). |
| Central and state works tenders (CPPP, NIC eProcure) | The shape is right and volume is large, but this is a works module for Nivida, not a new venture. The same bid consultants file these tenders. Recommend adding it to Nivida. |

---

## Ranking

1. **FER Desk.** It has a clear per-unit price, published in euros. Indian IP firms already pay for AI software (the Khurana & Khurana adoption). The official weekly FER list doubles as a lead list. The buyer base is far larger than the EC Desk's, and an examiner hiring wave arrives in 2026–27. Its weak point is the funded global players at the top of the market. The answer is to own the small and mid-size agent tail with rupee pricing per FER and India-specific depth.
2. **EC Desk.** It is the best fit for "free AI can't copy", and no incumbent was found. But the buyer base is small and the volume is unverified, so it risks the "pool too small" veto from cycles 2–4.
