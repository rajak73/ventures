# Cycle 3 research: people already pay for a bad solution (India, 2026-11-14)

**Angle.** Indian businesses and professionals already pay recurring or per-job fees today for something slow, opaque or manual. A software product could take that spend. Following the round-1/2 lessons, every idea here is sold to a **professional who serves many clients and already holds the data**. Each one sits on a **money flow**, and each has **public, per-unit prices** that the end client already pays.

**Evidence tags.** [page] = I opened the page. [snippet] = from a search result; the page itself was not opened or returned 403. [vendor] = a seller's own claim. [unverified] = my estimate or an inference. All web access was on 2026-11-14 unless a date is shown.

**Method limits.** The search tool blocks reddit.com, so this file has no Reddit evidence. Several government PDFs returned 403 or did not resolve (Commerce Ministry, CBDT FAQ, eparlib). Figures from those documents come from search snippets and are tagged that way.

---

## Summary table

| # | Idea | Who pays today, and how much | What is bad today | Data already with the channel? | Free AI or tool copy risk | Rank |
|---|------|-------------------------------|-------------------|--------------------------------|---------------------------|------|
| 1 | **Remit Desk**: Form 145/146 + Form 41 + 27Q desk for CA firms | Remitters pay CAs **from ₹2,499 per remittance** (Patron); about **44–45 lakh Form 15CA/145 filed per year** (CBDT figure) | Each foreign payment waits for a CA; new 2026 forms; Form 41 now needed for treaty rates; forms cannot be edited | Yes: the CA already gets the invoice, agreement and PAN | Medium: Gen TDS does 15CA/CB XML for ₹3,500 a year; there is an ICAI Excel-VBA filler | **1** |
| 2 | **EO Desk**: EPCG / Advance Authorisation export-obligation and EODC desk for DGFT consultants and export CAs | Exporters pay DGFT consultants per service (**₹5,000–25,000**, one IndiaMART listing; most quote on request). On default they pay duty plus interest | CAG: **1,08,798 EPCG authorisations unredeemed after EO expiry** (March 2021); EO monitoring "deficient"; CESTAT 2026 demands | Mostly: consultants hold the licence copies and DGFT logins; shipping bills sit on DGFT/ICEGATE | Low: only enterprise tools (BDO E-Customs, EXIM Shift with 30+ firms, OptiEXIM) | **2** |
| 3 | **FEMA Desk**: FDI/ODI reporting desk for CS/CA firms (FC-GPR, FC-TRS, FLA, APR, ECB-2, LSF) | FC-GPR **from ₹4,999**; FLA **₹10,000–25,000**; compounding legal fees **₹1.5–5 lakh** | Rejections for FIRC/valuation/entity-master mismatches; 1–2 weeks lost inside a 30-day clock; LSF and compounding | Yes: the CS holds allotment records, the valuation report and financials | Low to medium: free LSF calculators exist; no multi-client tool found | 3 |
| 4 | **XBRL Desk**: in-house AOC-4 XBRL for small CA/CS firms | **₹4,999–24,999 per filing** outsourced; software ₹10,000–60,000 a year | Taxonomy-version rejections; 14 July 2025 form changes | Yes | High: many cheap tools (Gen XBRL ₹10,000 a year, IRIS, KDK, Webtel, Taxmann) | 4 |
| 5 | **TP Desk**: transfer-pricing benchmarking on free listed-company data, plus the new Form 48 | TP study **₹1.5–5 lakh**; databases **₹1–10 lakh a year** (vendor estimates) | Costly, opaque databases; small firms outsource; Form 48 needs transaction-level ALP | Partly: client data yes; comparables we must build | Medium: AI TP platforms exist (ArmsLength AI, Exactera, Commenda) | 5 |

**Top 2: (1) Remit Desk and (2) EO Desk.** The reasons are at the end of the file.

---

## Idea 1 — Remit Desk: the foreign-remittance certificate desk for CA firms

### One-line pitch
Today each CA-certified foreign payment means a 1–2 day email chase and a ₹2,500–5,000 fee. Remit Desk turns it into a 20-minute pack the bank will accept. The payee's TRC and Form 41 come in through a no-login link. The rules engine works out taxability, the DTAA article and rate, and grossing-up. The tool produces the Form 146 data in portal order, the Form 145 Part C data and the bank pack. The same records then feed the quarterly non-resident TDS return (27Q, now renumbered).

### Who pays today, how much, to whom
- **Remitters pay CAs per remittance.** Patron Accounting charges "from INR 2,499 per remittance (excl. GST)". Retainers for regular remitters are "quoted on a monthly basis". Turnaround is "1 to 2 business days", and same-day for simple cases ([Patron](https://www.patronaccounting.com/foreign-remittance-certificate-15ca-15cb) [page][vendor]). Another provider lists ₹4,999 [snippet]. Lower-TDS certificates for NRIs selling property, a related job, cost ₹16,949 at TaxBuddy ([TaxBuddy](https://taxbuddy.com/lower-deduction-certificate) [snippet][vendor]).
- **Volume.** "With over 44 – 45 lakh original Form No. 15CA filed annually" ([TaxGuru, 13 Aug 2026](https://taxguru.in/?p=1068649) [page]). The same figure is attributed to a CBDT document ([incometaxindia fn-145](https://www.incometaxindia.gov.in/documents/d/guest/fn-145) [snippet; 403 on fetch]). **Only Part C needs a CA certificate**: taxable payments above ₹5 lakh in the tax year, with no AO order ([calcguru part list](https://calcguru.in/form-15ca-15cb/) [page]). **The Part C share is unknown [unverified].** If it were even 15–20%, that is about 7–9 lakh certificates a year, or roughly ₹170–225 Cr of CA fees at ₹2,500 each [unverified estimate].
- **CAs already pay for tooling.** Gen TDS (SAG Infotech) includes Form 15CA/15CB XML generation for ₹6,000 to install plus ₹3,500 a year ([Techjockey](https://www.techjockey.com/detail/gen-e-tds), [Gartner listing](https://www.gartner.com/reviews/market/tax-software/vendor/sag-infotech/product/gen-tds-software) [snippet]; [SAG blog on bulk 15CB XML](https://blog.saginfotech.com/e-filing-15ca-15cb-forms-gen-tds-software) [snippet]).

### What is bad about the incumbent (evidence)
- **The money cannot leave until the paperwork is done.** "Your authorised dealer bank cannot release the remittance until the Form 145 acknowledgement reaches them." Form 145 "cannot be edited after submission" and can only be withdrawn "within 7 days". A treaty rate cannot be claimed "on assertion" without Form 41 and a TRC ([Eximpe, 3 Sep 2026](https://eximpe.com/blog/payments/form-15ca-15cb-form-145-146) [page]).
- **New forms since 1 April 2026.** 15CA became Form 145 and 15CB became Form 146 ([SetIndiaBiz](https://www.setindiabiz.com/blog/form-145-form-146-foreign-remittances), [SBNRI](https://sbnri.com/blog/nri-income-tax/form-15ca-cb-is-now-form-145-146-what-nris-need-to-know) [snippet]). **Form 41 replaces Form 10F** for DTAA claims ([CBDT fn-41](https://www.incometaxindia.gov.in/documents/d/guest/fn-41), [Taxmann opinion](https://www.taxmann.com/post/blog/opinion-old-vs-new-tax-rules-the-mandatory-filing-of-form-41-for-dtaa-benefits/) [snippet]).
- **The CA must collect a lot of data.** The Form 146 online flow has seven panels: remitter, remittee, remittance (including purpose code and sub-code), taxability under the Act, taxability under the DTAA (including capital-gains detail), TDS, and verification. The CA must be assigned the form by the taxpayer and must sign with a DSC. The UDIN field is "currently optional" ([Form 146 user manual](https://www.incometax.gov.in/iec/foportal/newformpage/forms/form146-UM) [page]).
- **Penalties.** Up to ₹1 lakh for inaccurate filing ([Eximpe](https://eximpe.com/blog/payments/form-15ca-15cb-form-145-146) [page]). Another source says ₹10,000 per certificate ([carajput](https://carajput.com/learn/practical-challenges-in-foreign-remittance-w-e-f-1-april-2026.html) [page]). The two figures conflict and need a check.
- **Today's tools only fill the form.** Gen TDS and the ICAI-listed Excel VBA tool, which "uses SendKeys" to drive the utility ([ai.icai.org #120](https://ai.icai.org/usecases_details.php?id=120) [snippet]), do not collect the payee's documents, check TRC/Form 41 validity, keep payee memory or link to the 27Q return.

### Target user count (sourced)
- **1,54,552 CAs in full-time practice** plus 7,013 in part-time practice (ICAI data as on 1 April 2025, [Jurishour](https://www.jurishour.in/columns/india-has-around-4-23-lakh-active-ca/) [snippet]).
- The share that issues Form 146 regularly is unknown. My guess is 15,000–25,000 firms [unverified].
- Secondary segment: CAs who serve NRIs on property-sale repatriation (lower-TDS certificate, then Form 146).

### Channel to the first 1,000 paying users, and its cost
1. **ICAI branch CPE study circles and the international-taxation committees** (WIRC/SIRC), with the session "Forms 145/146 + Form 41 under the 2025 Act". These sessions are free or cheap to address [unverified cost].
2. **A free "Form 146 readiness check"** posted in CA WhatsApp/Telegram groups and on TaxGuru/CAclubindia. It checks purpose code against nature of payment, TRC/Form 41 validity, the ₹5 lakh aggregation and grossing-up. Each run leads to a trial.
3. **Referral partners who see stuck remittances**: forex and cross-border payment platforms, and AD bank trade desks.
- Cost estimate: ₹8–15 lakh founder-led to reach 1,000 paying firms, or a CAC of about ₹1,000–1,500 [unverified].
- **Does the channel hold the data?** Yes. The CA already gets the invoice, agreement and remitter PAN. Only the payee's documents are missing, and the payee link closes that gap.

### What free AI or tools cannot copy
A chatbot can quote a DTAA rate. It cannot:
- keep a maintained treaty table (articles, MLI/PPT notes, the lower of DTAA rate and Act rate) mapped to the new 2025-Act sections;
- keep a purpose-code ↔ nature-of-remittance map that matches what the bank checks;
- track document validity per payee (TRC period, Form 41 filed);
- remember payees, so the second payment to the same vendor takes about two minutes;
- keep a certificate register with UDIN for peer review;
- carry the challan → 27Q return chain.

### Build scope (4–6 weeks; Node + SQLite PWA)
- Masters for clients (remitters) and payees, with a document vault and expiry alerts.
- A no-login payee upload link for the TRC, Form 41 acknowledgement, no-PE declaration and invoice.
- A remittance wizard and rules engine covering:
  - payment types: royalty, FTS, business profits/PE, interest, dividend, capital gains and the Rule 37BB-style exempt list;
  - the top 25 treaties first;
  - surcharge, cess and grossing-up.
  AI extracts the invoice fields and suggests a nature code with citations.
- Outputs: a Form 146 field sheet in portal panel order (plus an offline-utility file if the schema is published), Form 145 Part C data, and a bank pack (A2 + 145 acknowledgement + 146).
- Certificate register with UDIN, per-certificate billing to the remitter, a 27Q (renumbered) data export, and a multi-CA firm dashboard.

### Price, switching cost, biggest risk
- **Price:** ₹99 per certificate, or ₹1,999 a month for 30 [unverified]. Against a CA fee of ₹2,500+ per certificate, that is about 4%.
- **Switching cost:** low at first. It rises with payee memory and the register.
- **Biggest risk:** the product could be seen as a thin layer over a cheap form filler (Gen TDS at ₹3,500 a year; the free offline utility). It must save visible time on documents, rules and the 27Q.
- **Other risks:**
  - The Part C volume is unknown.
  - CBDT could simplify the regime. So far the thresholds "remain broadly similar" ([SBNRI](https://sbnri.com/blog/nri-income-tax/form-15ca-cb-is-now-form-145-146-what-nris-need-to-know) [snippet]).
  - Wrong-rate liability stays with the signing CA, so the terms must cap ours.

---

## Idea 2 — EO Desk: export-obligation and EODC desk for EPCG and Advance Authorisation holders

### One-line pitch
One register for every client's EPCG and Advance Authorisation. It shows the obligation left in value and quantity, block-wise and average EO, and the days left. It flags extension, clubbing or regularisation choices before a duty demand arrives. It builds the EODC pack. It is sold to DGFT consultants and export CA firms, priced per active authorisation.

### Who pays today, how much, to whom
- **Exporters pay DGFT consultants per service.** On IndiaMART, Raja Trade (Mumbai) lists "Rs. 5000-25000/Service" for Advance Licence/DFIA work. Every other listing there is "Get Best Quote" ([IndiaMART category](https://m.indiamart.com/impcat/advance-licensing-services.html) [page][vendor]). Consultancies such as Afleo, Corpseed, Legal Suvidha and Kireeti sell EODC and redemption services with prices on request ([Corpseed EODC](https://www.corpseed.com/service/export-obligation-discharge-certificate-eodc) [page]; [Afleo](https://afleo.com/epcg-license-redemption-procedure/) [snippet]). **Per-licence fees are mostly opaque [unverified]. This is the first thing to verify.**
- **Exporters pay duty plus interest when they fail.** CESTAT held that EPCG default "attracts customs duty and interest under Section 28AA" ([Taxscan](https://www.taxscan.in/top-stories/failure-to-fulfil-epcg-export-obligation-attracts-customs-duty-demand-and-interest-us-28aa-of-customs-act-cestat-read-order-1451672) [snippet]). In a June 2026 order the duty and interest were kept and the penalty set aside ([SupremeToday, 6 Jun 2026](https://supremetoday.ai/cestat-rules-against-interest-penalties-in-epcg-default-case-20260606113) [snippet]). DGFT Pune issued a 2026 show-cause notice to listed SM Auto Stamping ([Whalesbook](https://www.whalesbook.com/corporate-news/English/industrial-goodsservices/SM-Auto-Stamping-Receives-DGFT-Show-Cause-Notice-for-EPCG-License/69c3a93b49d6b264f25b37a9) [snippet]). The interest rate is set by a separate Revenue notification [unverified].
- **Larger exporters buy enterprise tools.** EXIM Shift says "Trusted by 30+ export-oriented enterprises" and gives custom pricing. It does not mention EODC, SION or multi-client use ([fnshiftsolutions](https://fnshiftsolutions.com/exim-shift) [page]). BDO E-Customs offers a licence repository ([BDO PDF](https://bdo.in/getmedia/1853e1f4-01cc-42ed-b60d-ad14a4048514/E-Customs_BDO-India_1.pdf?ext=.pdf) [snippet]). OptiEXIM is an SAP add-on ([ivldsp](https://www.ivldsp.com/products/optiexim) [snippet]).

### What is bad about the incumbent (evidence)
- **CAG Performance Audit No. 17 of 2024** (tabled 17 Dec 2024):
  - "1,08,798 authorizations whose Export Obligation Period (EOP) expired remained unredeemed till the end of March 2021".
  - Duty foregone of ₹42,714 Cr on authorisations issued in 2018-19 to 2020-21.
  - The "control environment for monitoring of Export Obligation and process of issuing EODC" is "deficient".
  - Revenue implications of ₹479.81 Cr.
  ([CAG report](https://cag.gov.in/uploads/download_audit_report/2024/CAG's-Audit-Report-No.17-of-2024-EPCG-Scheme-(Customs)-English-067615d0bd22ae8.22524622.pdf), [Business Standard 17 Dec 2024](https://business-standard.com/industry/news/govt-needs-to-properly-monitor-export-promotion-scheme-epcg-cag-report-124121701326_1.html), [KNN](https://knnindia.co.in/news/newsdetails/sectors/exportimports/cag-identifies-rs-479-crore-revenue-risks-in-export-promotion-capital-goods-scheme) [snippet].)
- **A missed procedural filing counts as a default.** A 2026 tribunal decision held that a missed ANF-5B filing is a default "even if the export obligation was otherwise fulfilled" [snippet; case not pinned, verify]. EODC "shields" the exporter once issued ([TaxTMI summary](https://www.taxtmi.com/tmi_blog_details?id=904754) [snippet]).
- **Rules keep changing (this is the why-now):**
  - PN 51/2025-26 (6 Mar 2026) gave an automatic EO extension **only until 31 Aug 2026**, which has now passed ([BusinessToday, 7 Mar 2026](https://www.businesstoday.in/india/story/global-trade-challenges-dgft-eases-export-obligation-deadline-until-august-2026-519598-2026-03-07) [snippet]).
  - An EODC "special drive" ran to 31 May 2026 to cut the backlog ([India Briefing](https://www.india-briefing.com/news/india-export-obligation-extension-epcg-advance-authorization-2026-43269.html/) [snippet]).
  - TN 15/2026-27 (5 Aug 2026): only duty payments pulled from ICEGATE count for EODC closure ([Maritime Gateway](https://www.maritimegateway.com/dgft-removes-physical-challans-eodc/) [snippet]).
  - Policy Circular 07/2025-26 covers Rule 96(10) redemptions.
  - Average-EO relief for 2024-25 under PC 10/2025-26 ([Taxscan](https://www.taxscan.in/dgft-announces-epcg-relief-for-exporters-as-450-product-groups-see-over-5-export-decline/501226) [snippet]).
- **The 2023 one-time amnesty for EO defaults** (PN 2/2023) shows how large the default stock was ([BDO](https://www.bdo.in/en-gb/insights/alerts-updates/foreign-trade-policy-amnesty-scheme) [snippet]).

### Target user count (sourced)
- **New authorisations each month:** 2,212 Advance Authorisations and 2,076 EPCG in Sep 2025; 2,475 AA and 2,298 EPCG in Jul 2025 ([Commerce Ministry, Major Achievements Sep 2025](https://www.commerce.gov.in/wp-content/uploads/2025/10/Major-Achievements-September-2025.pdf), [Jul 2025](https://www.commerce.gov.in/wp-content/uploads/2025/08/Major-Achievement-for-July-2025-2.pdf) [snippet; 403]). That is roughly **50,000–57,000 a year** [my extrapolation].
- EPCG obligations run 6 years (6× duty saved), so there are well over 1 lakh active authorisations [unverified]. Add the CAG backlog.
- Exporter pool: EEPC India alone has "around 13000" members ([EEPC FAQ](https://www.eepcindia.org/backend/frequently-asked-questions) [snippet]).
- **The number of DGFT consultants is unknown [unverified].**

### Channel to the first 1,000 paying users, and its cost
- **Users:** about 150–250 consultants or CA firms (paying per authorisation), plus about 750 exporters buying direct.
- **How to reach them:**
  - The consultants advertise themselves (the IndiaMART "DGFT consultant" category and consultancy sites), so there is a findable outbound list.
  - EPC webinars (EEPC, CHEMEXCIL, TEXPROCIL, PLEXCONCIL).
  - CHAs who already do DGFT work.
  - A free "EO health check": upload an authorisation PDF and get the EO left, the deadline and the extension fee.
- Cost: ₹10–20 lakh (webinars, outbound, two industrial-cluster roadshows) [unverified].
- **Does the channel hold the data?** Mostly yes. Consultants file on DGFT with the exporter's login, keep the authorisation copies and have the shipping-bill and duty data that DGFT/ICEGATE show.

### What free AI or tools cannot copy
- EO arithmetic: value and quantity, 6× duty saved, 50% by year 4, average EO by product group, and the 5% specific-EO condonation ([Afleo explainer](https://afleo.com/?p=11377) [snippet]).
- SION and norms lookup, clubbing rules, and extension fees. One source gives ₹10,000 per authorisation plus ₹5,000 per year past six years [snippet; unverified].
- Rule 96(10) and IGST traps.
- Duty-plus-interest regularisation maths.
- The EODC application data pack and multi-client deadline alerts.
- None of this is in a chat window, and the enterprise tools do not serve consultants or MSMEs.

### Build scope (4–6 weeks)
- An authorisation parser (DGFT PDF): number, date, duty saved, EO value and quantity, items.
- Imports of shipping-bill and eBRC exports (DGFT/ICEGATE CSV) and BE licence debits.
- An EO engine for EPCG and AA, with alerts at 6, 3 and 1 months.
- Helpers for extension, clubbing and regularisation, with the interest rate configurable.
- EODC pack: ANF-5B-type data, statements, and a CA-certificate draft for the CA to sign.
- A client portal, per-authorisation billing, and AI to read the authorisation and shipping-bill PDFs.

### Price, switching cost, biggest risk
- **Price:** ₹1,500 per active authorisation per year to consultants; ₹4,999 a year for up to 5 for exporters [unverified]. Duty saved per EPCG is usually lakhs, so the price is a small fraction of what is at stake.
- **Switching cost:** medium to high once the licence history and shipments are loaded.
- **Biggest risk:** **proof that consultants will pay per licence** is thin. Fees are "on request". This is the same failure mode as the round-2 export-CA near-miss.
- **Other risks:**
  - DGFT keeps automating (ICEGATE data mapping, EODC drives).
  - The consultant pool may be small.
  - Exporters may expect it free from their consultant.

---

## Idea 3 — FEMA Desk: FDI/ODI reporting desk for CS and CA firms

### One-line pitch
A multi-client register of every foreign-investment event: allotments, transfers, ODI remittances and ECB drawdowns. It runs the 30-day, 60-day, 31 December and 15 July clocks. It builds each FIRMS form (FC-GPR, FC-TRS) and the FLA, APR and ECB-2 returns from data the CS already holds, and it reconciles them with each other. It also computes the LSF before a delay turns into compounding.

### Who pays today, how much, to whom
- **FC-GPR:** "minimum rate of Rs.4,999" ([Bizfoc](https://bizfoc.com/filing-of-fc-gpr-fdi-reporting) [snippet][vendor]).
- **FLA:** "Rs 10,000 – Rs 25,000" ([Patron Pune](https://www.patronaccounting.com/fla-returns/pune) [snippet][vendor]). Another provider starts at ₹2,500 + GST [snippet]. FEMA bundles start at ₹9,999 [snippet].
- **Late filing.** The LSF is "7500 + (0.025% × A × n)" ([calcguru LSF](https://calcguru.in/?p=7190) [snippet]). Compounding legal fees are "INR 1,50,000 to INR 5,00,000" plus a CA certificate at ₹25,000–75,000 ([BeaconFiling](https://beaconfiling.com/blog/200k-mistake-missing-fc-gpr-deadline) [snippet][vendor]).

### What is bad about the incumbent (evidence)
- **Common rejection causes:** a FIRC that does not match the FC-GPR, valuation outside FEMA pricing rules, wrong instrument class, and shareholding that does not match the Entity Master. The AD bank checks line by line ([TaxGuru FC-GPR errors](https://taxguru.in/rbi/fc-gpr-reporting-common-fema-errors-resubmission-solutions.html) [snippet]).
- **Lost time:** teams "lose one to two weeks" in FIRMS onboarding while the 30-day clock runs ([calcguru FIRMS guide](https://calcguru.in/?p=3730) [snippet]).
- **Cross-checks:** RBI cross-checks FLA against FC-GPR, FC-TRS, ODI and ECB, and any mismatch triggers a query ([Compliance Calendar](https://www.compliancecalendar.in/learn/fc-gpr-and-fla-return-filing-rules-and-penalties) [snippet]).
- **Next deadline:** the APR for every foreign entity is due **31 Dec**, six weeks from today ([Razorpay](https://razorpay.com/blog/annual-performance-report-apr-filing-guide/) [snippet]).
- **No dedicated tool:** I found no multi-client FEMA tool, only services and free calculators [search result; absence unverified].

### Target user count (sourced)
- **41,517 entities reported FDI and/or ODI** in the 2024-25 FLA census. 45,702 responded and 7,880 were new reporters. Released 29 Oct 2025 ([HelloBanker summary](https://hellobanker.in/rbi-census-on-foreign-liabilities-and-assets-of-indian-direct-investment-entities-for-2024-25) [page], which links [RBI prid=61524](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=61524)).
- The number of CS in practice is not published as a total. ICSI only publishes monthly certificate-of-practice lists ([ICSI COP list](https://www.icsi.edu/media/webmodules/CERTIFICATE_OF_PRACTICE_ISSUED_DURING_THE_MONTH_OF_August_2025.pdf) [snippet]).

### Channel and cost
- **Where to sell:** ICSI chapter study circles in December, ahead of the APR deadline, and in June/July, ahead of the FLA. Also CA firms with startup clients.
- **Free hook:** a "FEMA status check" that turns one client's cap table into a list of missed or upcoming filings and the LSF due.
- Cost to reach 1,000 firms: ₹8–12 lakh [unverified].
- **Does the channel hold the data?** Yes. The CS keeps PAS-3, the register of members, valuation reports and the audited financials; the client provides the FIRC.

### What free AI or tools cannot copy
- An event ledger tied to forms.
- FLA prefill from audited financials, reconciled with FC-GPR.
- Downstream-investment and pricing-rule checks.
- APR from the foreign entity's accounts.
- Multi-client deadlines.
- The free calculators cover only the LSF formula.

### Build scope (4–6 weeks)
- Entity master and a ledger of investors and instruments (equity, CCPS, CCD, partly paid).
- Event capture with a due-date engine.
- Form data packs in FIRMS/FLAIR field order, with consistency checks.
- LSF calculator, document vault, client reminders.

### Switching cost and biggest risk
- **Switching cost:** medium once the cap tables are in.
- **Biggest risk:** **low event frequency.** One to three events per client per year limits willingness to pay.
- **Other risks:**
  - Cap-table platforms (Equitylist, Qapita) are adding filing services ([Equitylist FLA](https://www.equitylist.co/secretarial-compliance/fla-filing) [snippet]).
  - RBI keeps improving the FIRMS portal.

---

## Idea 4 — XBRL Desk: in-house AOC-4 XBRL for small CA and CS firms

### One-line pitch
Map the trial balance to Schedule III once. The tool then generates and validates the AOC-4 XBRL instance in-house in about 30 minutes, instead of paying an outsourcing shop ₹5,000–25,000 and waiting 5–7 days.

### Who pays today
- **Outsourced filings:** IncorpX charges "₹4,999" with "5 to 7 Working Days" ([IncorpX](https://www.incorpx.io/xbrl-filing) [snippet][vendor]). EbizFiling starts at ₹24,999 ([EbizFiling](https://ebizfiling.com/service/company-annual-filing-in-xbrl-filing-mode-in-india/) [snippet]).
- **Software:** IRIS about ₹20,000–60,000 a year ([Microvista blog](https://microvistatech.com/blog/?p=333) [snippet]); Gen XBRL ₹10,000 a year ([G2](https://g2.com/products/gen-xbrl-software/pricing) [snippet]); SAG Gen CompLaw with XBRL ₹20,000 ([Techjockey](https://www.techjockey.com/detail/gen-comp-law-with-xbrl) [snippet]).
- **Volume:** "71,663 valid e-form AOC-4 XBRL" filed in 2022-23 (Lok Sabha answer on eparlib.nic.in [snippet; the exact PDF did not resolve]).

### What is bad
- Validation errors from taxonomy versions ([CS Mysore forum, Jul 2025](https://groups.google.com/g/csmysore/c/yuI8ArMsZWw) [snippet]).
- From 14 July 2025, a signed PDF and CSR disclosure are mandatory ([casahuja](https://www.casahuja.com/2025/06/mca-mandates-csr-disclosure-signed.html) [snippet]).
- The instance must be submitted on the same day it is validated ([DataTracks](https://datatracks.com/in/blog/file-your-aoc-xbrl-with-mca-successfully/) [snippet]).
- The ROC has imposed penalties for incorrect XBRL disclosure ([StudyCafe](https://studycafe.in/roc-imposes-penalty-for-incorrect-disclosure-in-aoc-4-xbrl-form-421272.html) [snippet]).

### Users, channel, data
- **Users:** CA and CS firms.
- **Channel:** the same as Ideas 1 and 3.
- **Data:** the firm already prepares the financial statements, so the data is held.
- **Seasonal:** the peak is October. The FY 2025-26 deadline had no extension as of mid-October 2026 ([CompuTax, 16 Oct 2026](https://www.computaxonline.com/blog/post/2026/10/16/mca-annual-filing-fy-2025-26) [snippet]). So the next real season is Sep–Nov 2027.

### Copy risk, build, risk
- **Copy risk:** AI cannot produce a valid instance against the MCA taxonomy. But several cheap desktop tools already can.
- **Build:** TB → Schedule III mapper, Indian-GAAP standalone instance generation (Arelle validation), and an MCA-tool checklist.
- **Biggest risk:** a crowded, cheap and seasonal market, so revenue within 3–6 months is unlikely.

---

## Idea 5 — TP Desk: transfer-pricing benchmarking for small and mid CA firms

### One-line pitch
A comparables search built on free listed-company filings (BSE/NSE XBRL results and annual reports), with AI functional screening. It produces the PLI and the arm's-length range, and a Form 48 transaction sheet. It is priced per study, against today's ₹1–10 lakh database subscriptions.

### Who pays today
- **TP study:** "about INR 1,50,000 - 5,00,000". Form 3CEB certification costs ₹50,000–1,50,000.
- **Databases:** Prowess IQ ₹2–5 lakh a year, Capitaline ₹1.5–4 lakh, Ace TP ₹1–3 lakh, TP Catalyst ₹5–10 lakh.
- Source for both: ([BeaconFiling guide](https://beaconfiling.com/blog/transfer-pricing-benchmarking-guide), [BeaconFiling TP](https://beaconfiling.com/services/transfer-pricing) [snippet][vendor]).

### What is bad and why now
- Small firms cannot afford the databases and buy studies from others [unverified].
- **Form 48 replaces 3CEB** ([BusinessToday, 11 Mar 2026](https://www.businesstoday.in/amp/personal-finance/tax/story/income-tax-rules-2026-govt-renumbers-key-forms-tax-audit-now-form-26-pan-tds-itr-forms-changed-519996-2026-03-11) [page]). It integrates ALP at transaction level, "a structural departure from Form 3CEB" ([Taxmann, 8 Apr 2026](https://www.taxmann.com/post/blog/opinion-dissecting-new-tp-reporting-form-48-under-rule-85-of-the-income-tax-rules/) [page]).

### Users, channel, copy risk, risk
- **Users:** the number of 3CEB filers is not published [unverified].
- **Channel:** CA firms with an international-tax practice. They hold the client data; we must build the comparables data.
- **Competition:** ArmsLength AI ([G2](https://www.g2.com/products/armslength-ai/discuss)), Exactera from $15,400 a year ([SoftwareOne](https://platform.softwareone.com/product/exactera-transfer-pricing/PCP-2278-9597)), and Commenda (AI TP for Tally Prime) ([Commenda](https://www.commenda.io/integrations/tally-prime/transfer-pricing-software-for-tally-prime)) [snippet]. ICAI was also reported to be planning help for small firms ([ITR](https://www.internationaltaxreview.com/article/b1fyg1xn57fzp6/icai-to-subsidise-transfer-pricing-software-for-members) [snippet; date unknown]).
- **Biggest risk:** tax officers may not accept a dataset of listed companies only. The work is also seasonal (August–November), and the data ingestion pushes past 6 weeks.

---

## Ranking and top 2

| Criterion (from rounds 1–2) | 1 Remit | 2 EO | 3 FEMA | 4 XBRL | 5 TP |
|---|---|---|---|---|---|
| Sits on a money flow | **Strong** (remittance blocked until filed) | **Strong** (duty saved vs. duty + interest) | Medium (FDI inflow, LSF) | Weak | Weak |
| Proven per-unit spend (public prices) | **Strong** (₹2,499+, 44–45 lakh forms a year) | Partial (₹5–25k on one listing; others on request) | Strong (₹4,999 / ₹10–25k) | Strong | Strong (vendor estimates) |
| Channel holds the data | Yes | Mostly | Yes | Yes | Partly |
| Heavy workflow that free AI cannot copy | Medium | **Strong** | Medium | Strong, but tools exist | Strong, but AI TP tools exist |
| Evidence the incumbent is bad | Medium (delays, new forms) | **Strong** (CAG, CESTAT) | Medium | Weak | Weak |
| Revenue within 3–6 months | **Yes** (daily flow) | Yes (post-August EO wave, EODCs) | Yes (APR due 31 Dec) | No (season over) | No (seasonal) |
| Free or cheap clone exists | Gen TDS ₹3,500/yr, ICAI VBA | Enterprise only | Calculators only | Many | Several |

**Top pick 1: Remit Desk.**
- It has the cleanest proof that payers pay: public per-remittance prices, the 44–45 lakh annual form volume, and CAs already buying Gen TDS.
- It has the largest professional channel (1.55 lakh practising CAs) holding the data.
- The bank cannot release the money until the forms are filed, so demand never stops.
- It has a dated why-now: new forms 145/146/41 from 1 April 2026.
- **Weak spot:** the cheap form fillers. The product must win on the document, rules and 27Q chain, not on filling the form.

**Top pick 2: EO Desk.**
- It has the deepest moat and the best-documented incumbent failure: the CAG's 1.09 lakh unredeemed authorisations and CESTAT duty-plus-interest orders.
- It has a dated why-now: the EO extension ended 31 Aug 2026, an EODC drive ran in 2026, and ICEGATE-only duty proof applies from August 2026.
- It matches the Nivida shape the panel passed: consultants paid per job, a government portal, heavy rules.
- **Weak spot:** per-licence consultant fees are opaque. This must be proven before a panel, because it is the same objection that sank the round-2 export idea.

If the panel weights moat above payment proof, swap the order.

---

## Considered and rejected (with the reason)

| Candidate | Why rejected |
|---|---|
| GST refund desk (inverted duty / exports) | CA-built tools are already listed on ICAI's AI site ([RefundIQ](https://ai.icai.org/usecases_details.php?id=325)). GSTN's mandatory Annexure-B offline utility from May 2026 ([The Munim](https://themunim.com/?p=48886)). No per-claim fee evidence. 90% provisional refunds since Oct 2025 ([Taxmann](https://www.taxmann.com/post/blog/cbic-introduces-risk-based-system-for-90-provisional-gst-refunds)). |
| Zomato/Swiggy payout reconciliation | Crowded: Petpooja, UrbanPiper, TRACKER (300+ beta), Retained, TransactIG ([Petpooja](https://www.petpooja.com/online-order-reconciliation), [Tribune](https://www.tribuneindia.com/news/business/inside-the-box-launches-tracker-indias-first-reconciliation-software-for-restaurants)). |
| Mutual-fund distributor back office | Entrenched and cheap: Investwell ~₹100/user, WealthERP ₹15,000/yr, REDVision ([Capterra](https://www.capterra.com/p/164558/InvestWell/), [Software Advice](https://www.softwareadvice.com/product/526894-WealthERP)). |
| IEPF unclaimed-share recovery agents | IEPFA says the process is "FREE OF COST", with no middlemen ([iepf.gov.in](https://iepf.gov.in/)). About 9,660 approvals a month after the 2025 portal revamp ([EAC-PM case study](https://eacpm.gov.in/wp-content/uploads/2026/05/Case-study-on-IEPFA.pdf)). |
| RSU / Schedule FA desk for CAs | Many free calculators (calcguru, paasa, fincalculator); consumer-led. NUDGE phase 1 had 24,678 disclosures ([Taxmann](https://www.taxmann.com/post/blog/cbdt-launches-second-nudge-campaign-for-foreign-asset-compliance)). |
| Customs-broker (CHA) filing software | CHA360 from ₹1,500/month ([cha360.in](https://cha360.in)); Royal IMPEX claims 5,000 installs; NIC's RES is free. |
| Trademark-agent docketing | Novipra, IPGO (1,000+ users, vendor), Iolite, QuickCompany ₹1,999/month, Entermark ([Capterra](https://www.capterra.in/software/1105417/Novipra), [IPGO](https://app.primacyinfotech.com/ip-attorney-erp)). |
| Insurance surveyor report tool | Insurers build their own tools (Universal Sompo, HDFC ERGO) ([Autocar Pro](https://www.autocarpro.in/news/universal-sompo-introduces-ai-powered-tools-for-faster-motor-claim-settlements-121347)); SurveyorAI exists. |
| Hospital cashless-claim desk | Real pain (AHPI deduction disputes, [Outlook Money](https://www.outlookmoney.com/insurance/bajaj-allianz-cashless-claim-ahpi-ends-stand-off-with-bajaj-allianz-cashless-cover-back)). No proof that hospitals pay a third party per claim; cycle 2 already looked at it. |
| Replacing online compliance firms (Zolvit/Vakilsearch) | Complaints are real ([Trustpilot](https://uk.trustpilot.com/review/vakilsearch.com), [Voxya](https://voxya.com/company/vakilsearch-complaints/1223319)). But AOC-4 and 146-type filings need a professional's signature, so software alone cannot take that spend. |
| State MSME subsidy-claim consultants | No fee evidence; every state has different rules ([Gujarat I&M](https://ic.gujarat.gov.in/documents/commondoc/2023/Draft%20Capital%20and%20Interest%20Subsidy%20Guideline.pdf)). |
| Electricity-bill audit for factories | Found only ombudsman orders; no evidence of a paid audit market. |
| Lower-TDS certificates for NRIs | Folded into Idea 1 as a segment (TaxBuddy ₹16,949; SBNRI already sells it). |

---

## Open items to verify before the panel

1. **Remit Desk:** the share of Form 145 in Part C, from CBDT or an RTI. Then interview 10 CA firms issuing 20 or more Form 146 a month (ICAI WIRC/SIRC international-tax committees): time per certificate, current tool, and whether they would pay ₹99 per certificate. **Pass bar:** 4 of 10 pre-pay a 3-month plan.
2. **EO Desk:** collect real per-licence and EODC fees from 10 DGFT consultants (IndiaMART category, EPC-empanelled firms). Also: active authorisations per consultant, and how they track EO today. **Pass bar:** 3 of 10 pre-pay; at least 2 manage 50 or more active authorisations.
3. Check the Form 146 offline-utility schema (is a JSON/XML upload possible?) and the final 2026 form numbers for 27Q.
4. Check the default-interest rate under the EPCG and AA notifications, and pin down the ANF-5B tribunal case.
5. Open the 403'd government PDFs (Commerce Ministry monthly notes, CBDT fn-145, the eparlib XBRL answer) from a normal browser.
