# Cycle 2 research: money-flow verticals with proven spend and bad software (India, as of 2026-11-14)

**Brief.** Find trades where money moves every week, where the people handling it still use paper, Excel or WhatsApp, and where a solo founder plus an AI coder can ship a software-only product in 4–6 weeks. No licence-gated activity, no inventory or fleet, revenue in 3–6 months. Lessons from cycle 1: avoid ideas that free tools or ₹1-per-use clones already cover; avoid ideas where the buyer will not act (for example, chasing their biggest customer); there must be a cheap distribution channel. The best cycle-1 idea sat on a money flow and was sold to professionals who already serve many end customers.

**Excluded by the brief:** live auctions, B2B wholesale marketplaces, GeM/tender bid tools, generic invoicing/khata, clinic token queues, coaching fees, MSME late-payment chasing, and EPR/GMP/waste/CBAM/label compliance (another researcher covered those; see `cycle2-legal-deadlines.md`).

**Method and conventions.** About 70 web searches and page reads on 2026-11-14. Every factual claim has a URL and a date. "(accessed 2026-11-14)" means the page showed no clear date. **UNVERIFIED** marks a claim I saw in only one weak source or could not open. Prices marked **proposed** and channel costs marked **estimate** are my assumptions, not facts.

---

## Part A — Screening: which money-flow verticals are real, sizeable and underserved

| Vertical (from the brief, plus my additions) | Money flow: real and sizeable? | Software today | Verdict |
|---|---|---|---|
| **Small exporters: shipping bill to money** (realisation, eBRC/EDPMS, IGST refund, RoDTEP, drawback) | Yes. About 1.73 lakh exporting MSMEs in 2024-25 ([SME Times, 26.12.2024](https://www.smetimes.in/smetimes/editorial/2024/Dec/26/msmes-contribution-in-indias-exports.html)). New RBI rules from **1 Oct 2026**: export proceeds must be realised within **9 months**, and EDPMS entries up to ₹10 lakh can be closed on the exporter's own declaration, in quarterly bulk ([RBI FEMA 23(R)/2026-RB, amended to 02.11.2026](https://www.rbi.org.in/Scripts/BS_FemaNotifications.aspx?Id=13277)). | CHA software stops at filing (CHA360, Live IMPEX list no post-shipment money tracking). Enterprise tools (EXIM Shift, OptiEXIM, Cygnet) target ERP users. Fintechs (Skydo, Xflow) do it only for money routed through them. | **Idea 1, top pick** |
| **Government-works contractors: bills, deductions, deposits** | Yes. Contractors in Maharashtra claim ₹89,000–96,000 crore unpaid ([FPJ](https://www.freepressjournal.in/business/contractors-working-on-maharashtra-government-projects-claim-payments-totalling-89000-crore-unpaid-over-a-year); [FPJ](https://www.freepressjournal.in/india/maharashtra-contractors-body-threatens-to-stop-work-on-govt-projects-over-96000-crore-pending-dues)). Karnataka: ₹37,370 crore ([Organiser, 29.01.2026](https://organiser.org/2026/01/29/337500/bharat/karnataka-contractors-threaten-statewide-work-stoppage-as-congress-govt-fails-to-clear-rs-37370-crore-pending-bills/)). Each bill carries 4–6 deductions. | Tally and Excel; free InfraLens templates (beta); departments build their own trackers (Railways, NHAI, DIGIT Works). I found no contractor-side tool that covers many departments at once. | **Idea 2, top pick** |
| **Small hospitals: TPA, insurer and PM-JAY claim desk** | Yes. In FY25 insurers settled 3.26 crore health claims and paid ₹94,248 crore, which was only **71.14%** of the claim amount available for processing ([MediaInfoline, 01.09.2026, IRDAI data](https://www.mediainfoline.com/health/india-health-insurance-payout-gap-analysis)). PM-JAY had 13,866 private hospitals empanelled ([Moneylife, Mar 2025](https://www.moneylife.in/article/ayushman-bharat-scheme-609-private-hospitals-opted-out-due-to-payment-delays-low-reimbursements-since-2018-says-govt/76783.html)). | Crowded at the top: Care.fi ($8M, Feb 2026), ClaimBuddy (250+ hospitals), DeskZen (₹7,500/month), Medi Assist's own tools, HMIS vendors. Settlement reconciliation across payers for small hospitals is the thinner part. | **Idea 3** |
| **Construction sub-contractors: RA bills and measurement books** | Yes. Monthly RA bills; 5–10% retention held through a 6–12-month defect period ([BricknBolt](https://www.bricknbolt.com/blogs-and-articles/construction-guide/what-is-retainage-in-construction), accessed 2026-11-14). | Already served: Onsite lists "BOQ & RA Bills" at ₹12,000–15,000 per user per year ([GoodFirms](https://www.goodfirms.co/software/onsite-teams); [Techjockey](https://www.techjockey.com/detail/onsite)). Powerplay costs ₹74,999 a year; Tally has a construction ERP; a ₹999 Google Sheet exists. | **Idea 4 (weak)** |
| **Rooftop-solar vendors: PM Surya Ghar subsidy pipeline** (my addition) | Yes. 34,219 registered vendors, 29,469 of them active ([Mercom, Aug 2026](https://mercomindia.com/pm-surya-ghar-powers-5-million-homes-total-capacity-hits-15-gw)); ₹28,024 crore disbursed ([pv-magazine, 04.08.2026](https://www.pv-magazine-india.com/2026/08/04/pm-surya-ghar-rooftop-solar-scheme-surpasses-5-million-households/)). | Crowded: solar CRMs with subsidy trackers (Fuzen, Quickest, Sunbase, SurgePV), some with free tiers. | **Idea 5 (weak)** |
| Transporters' freight bills and POD | Real, but it was cycle 1's "Bilty-to-Cash" idea. Free and cheap bilty apps exist (Online LR, TruckBilty ₹2,360/yr); Fleetx and FreightFox automate freight settlement ([Fleetx blog](https://blog.fleetx.io/automating-freight-settlement-for-transporters/), accessed 2026-11-14). The channel is offline and relationship-driven. | Served at the low end and the enterprise end. | **Reject** (and close to "fleets") |
| Mandi commission agents (arhtiyas) | Real: e-NAM listed 1.12 lakh commission agents across 1,389 markets as of 29.02.2024 ([UAS Bangalore journal, 2025](https://mail.uasbangalore.edu.in/images/2025-1st-Issue/30.pdf)). | Saturated with cheap software: BUSY Mandi ₹8,000–10,000 per 360 days ([busy.in](https://busy.in/mandi/)); Shweta ₹4,000 ([Techjockey](https://www.techjockey.com/detail/shweta-vegetable-commission-agent-software)); lifetime licences around ₹15,000 (IndiaMART); Vyapar has a mandi module ([Vyapar](https://vyaparapp.in/free/small-business-accounting-software/mandi-software)). | **Reject** (clone-priced, offline channel) |
| Housing-society maintenance collection | Real. | Saturated: MyGate, ADDA and NoBrokerHood fight over migrations ([ADDA blog, Jan 2026](https://blog.ind.adda.io/2026/01/why-do-large-housing-societies-move-from-mygate-to-adda/)); Society123 at about ₹812 ([Techjockey](https://www.techjockey.com/detail/society123)). | **Reject** |
| Event and catering vendors' advances | Advances are 25–50% at booking ([GoClixy](https://saas.goclixy.com/blog/catering-event-management-billing-india), accessed 2026-11-14). | GoClixy and DineOpen already offer advance ledgers. Seasonal, one-off customers; low willingness to pay. | **Reject** |
| Marketplace seller settlement reconciliation (my addition) | Real leak: return credits are often delayed or missing ([base.com blog](https://base.com/en-IN/blog/payment-reconciliation-for-d2c-brands-in-india/), accessed 2026-11-14). | Crowded: Invi, eVanik (auto-claims), Rekonsile, HappySellers, BUSY Recom. | **Reject** |
| GST inverted-duty refunds through CA firms (my addition) | Real; 90% provisional refunds for low-risk claims ([Taxmann](https://www.taxmann.com/post/blog/cbic-introduces-risk-based-system-for-90-provisional-gst-refunds), accessed 2026-11-14). | Free calculators (Patron, Petpooja); GSTN released an offline utility on 19.05.2026 ([Taxmann](https://www.taxmann.com/post/blog/gstn-launches-offline-utility-for-annexure-b-in-itc-refund-claims/)). | **Fold into Idea 1** (LUT export refunds only) |
| Security and manpower agencies' bills with PF/ESI proof (my addition) | Real; labour codes in force from 21.11.2025 ([Ascent HR press note](https://ascent-hr.com/wp-content/uploads/2025/11/LabourCodeImplimentationPressNote21stNov25.pdf)). | Canticle, INDPayroll (free up to 10 staff), payroll bureaus at ₹8,000+/month ([Patron](https://www.patronaccounting.com/payroll-services-for-security-agencies/delhi)). Overlaps cycle 1's "Shram Kit". | **Reject** |
| RERA escrow withdrawals and QPR (my addition) | Real. | The other researcher rejected it: ReraDesk already sells it. | **Reject** |
| Pharma stockists' expiry and breakage claims (my addition) | Real: AIOCD asks companies to issue credit notes within 60 days ([AIOCD circular via Medical Dialogues](https://medicaldialogues.in/pdf_upload/issues-causing-concerns-to-trade-members-146429.pdf), accessed 2026-11-14). | Distributor ERPs (Marg and others) dominate. Means chasing your own principal. | **Not pursued** |

**What the screen shows.** The verticals that pass all three cycle-1 lessons share one shape. The money is owed by **a government system, or is held up by one** (customs, DGFT, RBI/AD-bank, GST, a works department). So the user does not risk a customer relationship by acting. A **licensed or professional intermediary already handles the paperwork for many end customers**: customs brokers and CAs for exporters, CAs for contractors. Consumer-facing and merchant-to-merchant flows (societies, caterers, mandis, marketplaces) are either saturated with cheap clones or need chasing that the user will not do.

---

## Part B — Five ideas

### Idea 1 — "Niryat Ledger": shipment-to-money desk for customs brokers and export CA firms

**One-line pitch.** For every shipping bill a customs broker (CHA) or CA handles, the desk tracks the four streams of money it creates: the export proceeds against the new 9-month RBI clock, eBRC/EDPMS closure, the IGST refund, and RoDTEP/drawback. It tells each exporter what is stuck and why, in a report branded with the CHA's name.

**Target user (who, where, how many).**
- **Payer: customs brokers and export-focused CA firms.** FFFAI, the national body of customs brokers' associations, has 30–31 member associations ([FFFAI 62nd AGM report](https://indiashippingnews.com/trending-news/fffai-elects-new-leadership-showcases-indias-trade-reforms-at-62nd-annual-general-meeting/), 2025). It describes itself as the voice of about 6,500 CHAs (figure repeated across FFFAI materials, undated: [fffai.org](https://fffai.org/user/about/profile)). A separate commentary estimates 4,000–5,000 licensed customs brokers (**UNVERIFIED**, [Basis Point](https://www.basispointinsight.com/Story/why-faceless-customs-is-failing-india-s-trade-system_e3e4836c0dbc.html)). Clusters: Mumbai/JNPT, Chennai, Mundra/Ahmedabad, Delhi ICDs, Tiruppur, Ludhiana, Moradabad.
- **End customers: small exporters.** 1,73,350 exporting MSMEs in 2024-25, up from 52,849 in 2020-21 ([SME Times, 26.12.2024](https://www.smetimes.in/smetimes/editorial/2024/Dec/26/msmes-contribution-in-indias-exports.html); the article date and the "2024-25" label are odd, so treat the figure as approximate).
- The licence stays with the customer. Representing exporters before customs is customs-broker business under CBLR 2018. We sell the tracking tool to the licensed broker; we never file anything ourselves.

**The money flow (size, frequency) and where it leaks.**
- **Realisation clock changed four times in 12 months.** The general realisation period moved from 9 to 15 months in Nov 2025 (FEMA 23(R)/(7)/2025-RB, as listed in [Skydo's timeline](https://www.skydo.com/blog/export-realisation-overdue-9-months)). It went back to 9 months from 5 June 2026 (FEMA 23(R)/(8)/2026-RB; [Taxmann](https://www.taxmann.com/post/blog/rbi-restores-export-proceeds-realisation-period-to-9-months/), June 2026). The new 2026 Regulations were notified with 15 months, but were amended on 22.09.2026 to **9 months (12 months for INR exports) from 1 Oct 2026** ([RBI](https://www.rbi.org.in/Scripts/BS_FemaNotifications.aspx?Id=13277); [KS&K, 27.10.2026](https://ksandk.com/newsletter/rbi-amends-fema-export-and-import-regulations-2026-export-proceeds-realisation-period-reduced-to-nine-months/)). Each shipment's deadline now depends on its shipment date. Even a large fintech's guide, updated 03.11.2026, still says "15 months from 1 Oct 2026" ([Skydo](https://www.skydo.com/blog/export-realisation-overdue-9-months)), which contradicts RBI's own text. TaxGuru advises exporters to check that their systems are "not still using the 15-month period" ([TaxGuru, 27.09.2026](https://taxguru.in/?p=1082965)).
- **Consequences of missing the deadline.** FEMA section 13 penalty of up to 3× the export value, caution listing, bank limits (as summarised in [Skydo](https://www.skydo.com/blog/export-realisation-overdue-9-months), 15.10.2026; secondary). Under CGST **Rule 96B**, an IGST or ITC refund must be paid back with interest if proceeds are not realised within the FEMA period ([Masters India](https://www.mastersindia.co/blog/refund-recovery-export-proceeds-not-realised-fema-rule-96b/), accessed 2026-11-14). A shorter FEMA clock therefore also shortens the GST refund-reversal clock.
- **New paperwork to close small bills.** EDPMS entries up to ₹10 lakh can be closed on an exporter declaration, filed quarterly in bulk ([RBI](https://www.rbi.org.in/Scripts/BS_FemaNotifications.aspx?Id=13277); first introduced by A.P. (DIR) Circular 12 of 01.10.2025, per [LKS, 23.09.2026](https://www.lkslaw.com/insights/articles/rbi-trade-regulations-2026-key-reforms-in-payment-timelines-realisation-reporting)). Small exporters have many such bills, so someone has to prepare those declarations every quarter.
- **eBRC is self-certified.** The exporter maps each bank inward remittance (IRM) to shipping bills on the DGFT portal. Bulk upload and API have existed since 20.08.2024 (Trade Notice 12/2024-25; [Taxscan](https://www.taxscan.in/dgft-issues-trade-notice-on-api-integration-and-bulk-upload-facility-for-self-certification-of-ebrc/428991)). A payments company's 2026 blog is titled "eBRC for exporters: why you do not need a CA in 2026" ([PayGlocal](https://payglocal.in/blog/how-to-get-ebrc-exporters), accessed 2026-11-14), which suggests exporters have been paying CAs for this.
- **IGST refunds stall on data mismatches.** The shipping bill, GSTR-1 and GSTR-3B must match exactly; invoice-number formats, port codes, LEO dates and exchange rates commonly break the match. Shipping bills can take days or weeks to appear in EDPMS ([Cygnet, 14.07.2026](https://www.cygnet.one/topic/challenges-to-manage-boe-idpms-edpms-export-incentives-gst-refunds-in-exim/)). In one case an exporter's refund was stuck 3.5 years over IEC alerts ([Taxscan](https://www.taxscan.in/top-stories/igst-refund-pending-for-3-years-delhi-hc-gives-dgarm-one-week-to-decide-warns-salary-will-be-withheld-1451414), 2026). Exporters are asking for an amnesty on IGST-refund recovery notices ([India Sea Trade News, 02.11.2026](https://indiaseatradenews.com/exporters-seek-amnesty-scheme-on-igst-refund-issues/)). One secondary source puts FY26 export refunds at ₹1,28,568 crore (**UNVERIFIED**, [StudyCafe](https://studycafe.in/gst-collections-in-india-show-steady-growth-in-fy-2025-26-415349.html)).
- **RoDTEP.** FY26 outlay ₹18,233 crore ([Angel One](https://www.angelone.in/news/market-updates/india-to-restore-exporter-tax-refunds-from-june-to-boost-trade), 2025). The scheme was extended to 30.09.2026 (DGFT notification 74/2025-26, [Taxscan](https://www.taxscan.in/top-stories/rodtep-scheme-extended-till-sept-30-rates-caps-remain-unchanged-1444437)); its status after that is **UNVERIFIED** (one source says 31.12.2026). Exporters claiming over ₹1 crore a year must file an Annual RoDTEP Return by 31 March, or scrolls are withheld ([Texprocil circular, 2025](https://texprocil.org/circular/1757053757-Eserve-143_of_2025.pdf)). The FY 2023-24 return was extended to 31.03.2026 with a ₹15,000 composition fee ([Taxscan](https://www.taxscan.in/top-stories/dgft-extends-deadline-for-filing-annual-rodtep-returns-for-fy-2023-24-with-composition-fee-1442934)).
- **Frequency:** every shipment, every month, plus quarterly EDPMS declarations and an annual RoDTEP return.

**Competitors (including free tools and clones).**
- **Government portals (free):** ICEGATE public enquiry checks one shipping bill at a time (port code, number, date); I found no confirmed bulk Excel export ([ClearTax guide](https://cleartax.in/s/icegate-shipping-bill-status), accessed 2026-11-14). The DGFT eBRC module and the bank's EDPMS lists are also free. Each covers one stream, one exporter at a time.
- **CHA office software:** CHA360 and Live IMPEX cover jobs, filing, ICEGATE status and billing. Neither lists IGST refund, RoDTEP, drawback, EDPMS, eBRC or realisation tracking ([CHA360 features](https://cha360.in/account/features); [Live IMPEX features](https://www.liveimpex.in/features), both accessed 2026-11-14). CHA360 shows an "Exporter Login", so it could add this later.
- **Exporter-side tools:** ExportEase, freemium post-shipment software that matches remittances to shipping bills; prices blank in the listing, no API, no reviews found ([SaaSworthy](https://www.saasworthy.com/product/exportease)). EXIM Shift (FnShift) reconciles ICEGATE data with SAP/Oracle ERPs ([FnShift](https://www.fnshiftsolutions.com/exim-shift)). OptiEXIM is an SAP add-on ([IVL](https://www.ivldsp.com/products/optiexim)). Cygnet is enterprise ("30% of Nifty 50"). Seasaw AI was founded in 2026, funding unknown ([Latka](https://getlatka.com/companies/seasaw-ai)). None is built for one CHA serving 20–200 small exporters.
- **Payments companies:** Skydo and Xflow give free FIRA, eBRC mapping and EDF help, but only for money that flows through them ([Xflow comparison](https://www.xflowpay.com/compare/xflow-vs-skydo)). Goods exporters paid through their own AD bank are left out.
- **Shutdowns:** none found.

**Willingness to pay and price.**
- Evidence: CAs have been paid for eBRC work (PayGlocal blog above). ExportEase and Skydo charge (Skydo: ₹19 flat under $2,000, 0.3% above $10,000). The amounts at stake are large next to any fee: IGST refunds can be 5–18% of export value ([Cygnet, 14.07.2026](https://www.cygnet.one/topic/challenges-to-manage-boe-idpms-edpms-export-incentives-gst-refunds-in-exim/), vendor estimate), plus the FEMA penalty exposure.
- **Proposed:** CHA/CA desk at ₹2,499/month (up to 20 exporters), ₹5,999/month (up to 75), ₹99 per extra exporter. Exporter self-serve at ₹799/month. Annual plans at 10× monthly. The CHA can resell it as a "post-shipment money service".
- **Gap:** no CHA has been asked yet. Ten CHA interviews are needed before pricing is fixed.

**Distribution to the first 1,000 paying users, and its cost.**
1. **Free lead magnet:** upload any list of shipping bills and get each bill's realisation deadline under the right rule version (9/15/9/9 months), with days left and Rule 96B exposure. It is shareable in exporter and CHA WhatsApp groups. This is uniquely timely because the rule changed on 1 Oct 2026 and public guides disagree.
2. **Customs-broker associations under FFFAI** (30–31 associations): talks on "FEMA 2026 + quarterly EDPMS declarations", then a referral discount per association.
3. **Export promotion council circulars and webinars:** councils such as Texprocil, Plexconcil and Chemexcil already send compliance circulars to members (e.g. [Plexconcil circular](https://plexconcil.org/public/custom/files/circulars/1780980069.pdf)).
4. **Partnership with a CHA software vendor** (CHA360 or Live IMPEX) to import their job data, making us their post-shipment module.
5. "1,000 paying users" counts both CHA desks and directly paying exporters. About 300 CHA desks plus about 700 exporters is a plausible mix (**assumption**).
- **Cost (estimate):** ₹3–6 lakh over six months for travel to 6–8 port cities, association events and the free checker. No paid ads needed at first.

**What free AI and free tools cannot copy.**
- A **persistent ledger per shipping bill, across many exporters**, that joins four government data streams (ICEGATE, DGFT eBRC/IRM, GSTN, AD-bank EDPMS) and remembers each bill's status over 9–12 months.
- A **rule-version engine:** which realisation period applies to which shipment date, which threshold triggers the Annual RoDTEP Return, and Rule 96B exposure.
- **Ready-to-upload files:** the DGFT bulk-mapping sheet and the quarterly ≤₹10 lakh EDPMS declarations.
- **The channel:** the CHA already holds the shipping-bill data. ChatGPT can explain an SB005 error code, but it cannot hold 2,000 open shipping bills and alert on day 240.

**Build scope (4–6 weeks).**
- Multi-tenant desk (CHA → exporters → shipping bills), with role logins and an exporter view.
- Imports: Excel/CSV from CHA software; shipping-bill PDF parser; DGFT IRM/eBRC Excel; bank FIRA/IRM statements; GSTR-1 Table 6A JSON; manual status entry with IGST scroll codes (SB000–SB006) and explanations of how to fix each.
- Engines: realisation deadline by shipment date and rule version; IRM↔SB matching suggestions (amount, currency, invoice fuzzy match); Rule 96B exposure; RoDTEP/drawback status; Annual RoDTEP Return threshold alert.
- Outputs: DGFT eBRC bulk-upload sheet; quarterly EDPMS exporter declaration (≤₹10 lakh) for the AD bank; per-exporter monthly "money stuck" report branded with the CHA; WhatsApp and email alerts at 180/240/270 days.
- Billing: plans, UPI/Razorpay subscriptions, GST invoices. Same stack as Thokly/Nivida (Node 22 + SQLite). AI is used only for PDF extraction and matching, with a deterministic fallback.

**Biggest risk.**
- **Data access friction.** There is no third-party API for ICEGATE or EDPMS, so data comes from uploads and exports. If CHAs will not upload monthly, the ledger goes stale.
- Mitigation: ingest straight from the CHA software's own exports, and partner with a CHA software vendor.
- Second risk: AD banks or payments companies add free EDPMS dashboards. Third: rules keep changing (that churn is also the reason to buy).
- First test: 10 CHA interviews, plus one CHA's real month of data run through a spreadsheet prototype.

---

### Idea 2 — "Works Ledger": money register for government-works contractors, sold through their CA firms

**One-line pitch.** For each work order a contractor holds, the ledger tracks every rupee earned but not yet in the bank account. That means bill-wise GST TDS, income-tax TDS, labour cess, royalty, security deposit/retention, EMD and performance guarantees. It reconciles each credit against the GST and income-tax portals and tells the CA which deposits, guarantees and credits to claim back this month.

**Target user (who, where, how many).**
- **Payer: CA firms and tax practitioners** whose clients are civil, electrical and water-works contractors registered with PWD, Water Resources, Zilla Parishads, municipal bodies, Railways or NHAI. One CA firm typically files GST, TDS and ITR for dozens of such contractors. A Bihar CA firm publishes a 2026 contractor checklist and sells tender paperwork services ([TAXAJ, 27.10.2026](https://www.taxaj.com/learn/?p=90937)).
- **End customers: contractors.** The Maharashtra contractors' association claims about 3 lakh members in 35 districts ([Scroll, 2025](https://scroll.in/latest/1083213/maharashtra-contractors-warn-of-state-wide-protest-if-rs-80000-crore-dues-not-paid)). In Nov 2026 the Maharashtra PWD cleared the pending bills of about 4,800 small contractors, those on works under ₹1 crore ([FPJ](https://www.freepressjournal.in/mumbai/maha-pwd-clears-bills-of-4800-small-contractors-releases-9700-crore-towards-pending-payments)). No official national count of contractors exists. A commercial directory lists 5.4 lakh contractors (**UNVERIFIED**, [BoldData](https://bolddata.nl/en/companies/india/contractors-india)).

**The money flow (size, frequency) and where it leaks.**
- **Per bill**, the department deducts 2% GST TDS (contracts over ₹2.5 lakh), 1–2% income-tax TDS, 1% labour welfare cess, seigniorage on minor minerals, and the security deposit/retention ([TAXAJ, 27.10.2026](https://www.taxaj.com/learn/?p=90937)).
- From **1 April 2026**, contractor TDS moved to section 393(1) of the new Income-tax Act, 2025; payments up to 31.03.2026 stay under old section 194C (same source). Credit matching across the two regimes is new work in FY 2026-27.
- **Leak 1, GST TDS credit.** It must be accepted on the GST portal; otherwise the contractor can end up paying GST in cash twice (TAXAJ above). Disputes over whether TDS applies on the gross or net value are common ([TaxGuru](https://taxguru.in/goods-and-service-tax/gst-tds-gross-vs-net-value-confusion-businesses.html), accessed 2026-11-14).
- **Leak 2, income-tax mismatches.** Departments that deduct TDS on GST-inclusive totals create 26AS turnover mismatches. These lead to demands that contractors fight in appeal ([TMI blog](https://taxmanagementindia.com/web/tmi_blog_details.asp?id=806412), accessed 2026-11-14; summary of case law, not read in full).
- **Leak 3, deposits and guarantees.** A security deposit is released only after a completion certificate and the defect period, often against a replacement bank guarantee ([WBXPress, West Bengal order](https://wbxpress.com/release-security-deposit-bank-guarantee/)). Bank-guarantee commission runs at 1–2.5% a year ([BG calculator](https://bids.professionalutilities.com/tools/epbg-calculator)); HDFC Bank lists 1.8% a year, minimum ₹2,000 ([HDFC Bank](https://www.hdfc.bank.in/msme-banking/trade-services/bank-guarantees)). Every guarantee not returned on time keeps costing commission. Court disputes over deposits and guarantees withheld after the defect period appear in search results (**UNVERIFIED**; not opened).
- **Leak 4, pending bills.** These are the largest by value: ₹89,000–96,000 crore in Maharashtra, half of it from PWD (FPJ links in Part A; [The Week, 05.09.2026](https://www.theweek.in/theweek/current/2026/09/05/why-is-the-maharashtra-govt-not-paying-its-contractors.html)). Software cannot make a state pay faster. The ledger only shows ageing per department, so this is a report, not the pitch (see the MSME late-payment exclusion).
- **Frequency:** every RA bill (monthly or per milestone), with a quarterly GST/TDS reconciliation cycle.

**Competitors (including free tools and clones).**
- Tally and Busy hold the books but have no work-order view of deposits and guarantees.
- InfraLens offers free Excel templates, including a tax-deduction tracker (v1.0-beta) and a retention-release format ([InfraLens](https://www.infralens.in/pmc/billing/tax-deduction-tracker), accessed 2026-11-14). It is a clone risk at the template level.
- Departmental systems show one department's view only: Railways' bill tracking for contractors ([Millennium Post](https://www.millenniumpost.in/nation/rlys-introduce-bill-tracking-system-for-contractors-274951)), the IR-WCMS e-MB ([manual](https://ircep.gov.in/IRWCMS/wpmsp2/HelpDocs/Billing_Contractor_e-MB.pdf)), DIGIT Works MB in some states ([DIGIT docs](https://docs.digit.org/works/works-v1.0/programmes/muktasoft-v2.0/implementation/training-resources/user-manual/employee-user-manual/billing)).
- Site-management apps (Onsite, Powerplay) target private builders' sites, not tax credits and deposits.
- I found no contractor-side product that works across departments, nor a shutdown.

**Willingness to pay and price.**
- Evidence is indirect: contractors already pay CAs for GST, TDS, ITR and tender paperwork (TAXAJ). Guarantee commission and double-paid GST are visible cash losses. No direct price evidence was found (**gap**).
- **Proposed:** CA plan at ₹1,999/month (up to 30 contractors) or ₹4,999/month (up to 100). Contractor self-serve at ₹2,999/year. A "deposit and guarantee release pack" add-on at ₹199 per work.
- Contractors are short of cash because of pending bills, so the price must sit inside the CA's existing fee.

**Distribution to the first 1,000 paying users, and its cost.**
1. **CA firms in contractor-heavy districts**, reached through ICAI branch CPE talks on "Income-tax Act 2025 section 393 and GST TDS for contractors", plus CA WhatsApp and Telegram groups. One CA account brings 20–100 contractors.
2. **District units of contractors' associations** (Maharashtra association: about 3 lakh members claimed), which run frequent meetings about pending bills.
3. **Cross-sell from the user's own Nivida bid desk.** Tender consultants and bidders who win a work need this ledger next. Nivida's round-2 concept already listed a "post-award tracker" module (`research/cycle1-pivot.md`), so this could be a Nivida add-on rather than a new company.
- **Cost (estimate):** ₹2–4 lakh over six months (CPE events, two state association meetings, onboarding help).

**What free AI and free tools cannot copy.**
- The **multi-department, multi-year record** per work order: bills, deductions, deposit and guarantee validity, and release-due dates after the defect period.
- **Reconciliation against GSTR-7A/2B and the TDS credit statement imports.**
- Ready letters for deposit and guarantee release and for credit corrections, each citing the work's own data.
- The CA channel: free templates have no reminders, no multi-client view and no history.

**Build scope (4–6 weeks).**
- Masters: contractor → work order (department, value, EMD, guarantee, defect period, retention %).
- Bill register with standard deduction templates by state and department (GST TDS, IT TDS under 194C or 393, labour cess, seigniorage, retention).
- Imports: GST TDS credit (GSTR-7A JSON/CSV), TDS credit statement (Form 26AS/AIS CSV), bank statements.
- Reconciliation and exceptions: unaccepted credit, mismatch, missing deduction. Guarantee/deposit calendar with release-due and expiry alerts. Letter generator (Marathi, Hindi, English). Department-wise ageing.
- CA multi-client dashboard, WhatsApp digest per contractor, billing.

**Biggest risk.**
- **Willingness to pay** among contractors squeezed by pending bills, and whether CAs will do the data entry.
- Mitigation: price it inside the CA's fee, and auto-import from GST and TDS portal downloads.
- Second risk: the government is considering dropping performance guarantees for MSMEs ([KNN India](https://knnindia.co.in/news/newsdetails/msme/govt-considers-removing-performance-bank-guarantees-for-msmes-to-ease-working-capital), accessed 2026-11-14). That removes one leak, though deposits and tax credits stay.
- Third: overlap with Nivida; decide whether this is an add-on or a separate product.

---

### Idea 3 — "Claim-to-Cash": settlement reconciliation and deduction recovery for small hospitals

**One-line pitch.** For a 10–100-bed hospital, it puts every insured or scheme admission in one ledger across all payers (TPAs/insurers, PM-JAY and state schemes, CGHS/ECHS). It matches each settlement and bank credit (UTR) to the claim, sorts every deduction by reason, and drafts the recovery or appeal letter using the IRDAI non-payables list and the hospital's own tariff agreement.

**Target user (who, where, how many).**
- India had about 44,100 private hospitals in 2024 ([Scroll](https://scroll.in/article/1086617/private-equity-has-vastly-improved-indian-healthcare-but-few-indians-can-afford-it)). Most private hospitals have under 50 beds ([NIPFP WP 254, 2019](https://nipfp.org.in/media/documents/WP_254_2019.pdf); dated).
- PM-JAY: 30,957 empanelled hospitals, 13,866 of them private, as of 01.03.2025 ([Moneylife](https://www.moneylife.in/article/ayushman-bharat-scheme-609-private-hospitals-opted-out-due-to-payment-delays-low-reimbursements-since-2018-says-govt/76783.html)).
- The hospital association AHPI says it represents 15,000+ hospitals ([Business Today, 15.09.2025](https://www.businesstoday.in/india/story/unjust-and-arbitrary-ahpi-demands-star-health-restore-cashless-services-at-major-hospitals-494093-2025-09-15)).
- **Payer:** the hospital owner or administrator. **Channel professionals:** hospital CAs, who reconcile TPA receivables (see [Patron Accounting guide](https://www.patronaccounting.com/blog/tpa-insurance-receivable-reconciliation-hospitals)), plus empanelment consultants and HMIS resellers.

**The money flow (size, frequency) and where it leaks.**
- **Private insurance.** FY25: 3.26 crore claims settled, ₹94,248 crore paid, 87.5% of claims settled by number but only **71.14% of the claim amount** paid ([MediaInfoline, 01.09.2026](https://www.mediainfoline.com/health/india-health-insurance-payout-gap-analysis)). The gap mixes rejections, deductions and pending amounts; how it splits is **UNVERIFIED**.
- **PM-JAY.** 9.84 crore admissions worth ₹1.40 lakh crore by June 2025 ([IANS, 25.07.2025](https://ianslive.in/ab-pmjay-over-984-cr-hospital-admissions-worth-rs-140-lakh-cr-availed-till-june-says-govt--20250725160242)). Haryana's private hospitals suspended services in Aug 2025 over about ₹490 crore of dues and complaints of deductions and rejections ([Medical Dialogues](https://medicaldialogues.in/amp/news/health/hospital-diagnostics/despite-partial-payments-haryana-private-hospitals-to-withdraw-ayushman-bharat-services-153101)). The state health agency then allowed hospitals to upload supporting documents before a claim is rejected or deducted ([Tribune](https://www.tribuneindia.com/news/haryana/no-disruption-in-ayushman-services-says-health-body)).
- **Hospital side.** Hospitals report unjustified deductions and delayed authorisations. One hospital hired a person only to chase insurer payments ([Down to Earth](https://www.downtoearth.org.in/coverage/treatment-has-changed-2538), older). A vendor claims receivable days of 60–90 can fall to 30–45 with a structured process ([MYND](https://www.myndsolution.com/best-practices/setting-up-finance-operations-for-healthcare-and-hospital-chains-in-india/), vendor claim). Hospitals that do not reconcile claim by claim end up with receivables ledgers that overstate cash (Patron, above).
- **Rules in motion.** IRDAI's master circular of 29.05.2024 requires cashless authorisation within 1 hour and discharge within 3 hours ([Business Today, 29.05.2024](https://www.businesstoday.in/personal-finance/insurance/story/health-insurance-irdai-sets-3-hour-time-limit-for-insurers-to-clear-cashless-claims-details-here-431354-2024-05-29)). The insurers' council is pushing common empanelment at PM-JAY-like rates; hospitals are resisting ([Outlook Business](https://www.outlookbusiness.com/economy-and-policy/pvt-hospitals-oppose-insurers-common-empanelment-proposal-how-it-helps-policyholders-why-the-resistance); [GI Council update, Jun 2026](https://www.gicouncil.in/common-empanelment-updates/)).
- **Frequency:** daily admissions, weekly settlements.

**Competitors (including free tools and clones).**
- **Care.fi:** raised $8M (equity plus debt) on 11.02.2026 ([The Week](https://www.theweek.in/wire-updates/business/2026/02/11/care.fi-raises-usd-8-mn-in-funding-round.html)). Its RevNow platform claims ₹600 crore+ of claims and about 300 hospital partners ([CXOToday](https://cxotoday.com/press-release/care-fi-launches-revnow-indias-smartest-ai-enabled-rcm-platform/)). It is paired with claim financing, which we exclude.
- **ClaimBuddy:** runs the insurance desk for Apollo; 250+ hospitals ([CXOToday](https://cxotoday.com/press-release/claimbuddy-secures-partnership-with-apollo-hospitals-for-streamlining-claim-processing/)).
- **DeskZen:** AI pre-authorisation from email; ₹7,500/month for up to 5 desks; © 2025 ([deskzen.pages.dev](https://deskzen.pages.dev)). This is a direct indie clone for the pre-authorisation step.
- **ClaimBook:** listed at about ₹10,000 per month per licence ([Techjockey](https://techjockey.com/detail/claimbooks), listing).
- **Medi Assist (the largest TPA):** over 50% of pre-authorisations approved in under 5 minutes; its MAgnum tool shows hospitals claim status, settled and paid ([CXOToday, 04.08.2026](https://cxotoday.com/media-coverage/medi-assist-advances-access-to-cashless-healthcare-over-50-of-hospital-pre-authorisations-now-approved-in-under-five-minutes/)). This is free, but covers its own claims only.
- **Others:** NHCX, the government claims exchange, live since 2024 with slow hospital adoption ([Digital Health News](https://digitalhealthnews.com/nha-s-nhcx-integrates-10-hospitals-8-insurers-marking-significant-achievement)); hospital information systems with TPA modules.
- **Gap:** settlement reconciliation and deduction recovery **across payers** for small hospitals that will not outsource their desk.

**Willingness to pay and price.**
- Evidence: a hospital TPA executive costs about ₹2.2–5 lakh a year ([AmbitionBox, Apollo](https://ambitionbox.com/salaries/apollo-hospitals-salaries/tpa-executive)). DeskZen charges ₹7,500/month and the ClaimBook listing ₹10,000/month.
- **Proposed:** ₹3,999/month (up to 150 claims/month), ₹7,999/month (up to 500). Consultant or CA plan at ₹14,999/month for 10 hospitals. Optional success fee on recovered deductions (**assumption**; test it).

**Distribution to the first 1,000 paying users, and its cost.**
- Hospital CAs and billing or empanelment consultants (one consultant serves several hospitals); IMA Hospital Board and AHPI state chapters; resellers of small-hospital HMIS software.
- This channel is weaker than Ideas 1–2. There is no single professional who serves hundreds of hospitals, and owners buy after demos.
- **Cost (estimate):** ₹6–10 lakh over six months, including one field salesperson in a tier-2 cluster (e.g. Pune–Nashik or Indore–Bhopal).

**What free AI and free tools cannot copy.**
- A **multi-payer ledger** linking claim, settlement letter and UTR.
- The hospital's own **tariff/MOU library**, history of deduction reasons by payer, and appeal outcomes.
- Monthly reconciliation export for the CA (Tally).
- Free insurer portals each show only their own claims.

**Build scope (4–6 weeks).**
- Admission/claim register (manual entry, CSV, PM-JAY TMS exports).
- Settlement-letter parser (PDF/email, AI with a rule-based fallback); bank statement import with UTR matching.
- Deduction taxonomy (non-payables per IRDAI lists — e.g. [IRDA list](https://www.iitg.ac.in/medical/IRDANonpayale.pdf) — room-rent proportionate, tariff, co-pay, query rejection).
- Appeal and grievance letter generator; payer ageing; Tally export; role-based access; audit log.

**Biggest risk.**
- **Crowding from funded players** (Care.fi, ClaimBuddy, Medi Assist) moving down to small hospitals, plus a slow, demo-heavy sales cycle.
- Health data adds security and DPDP duties (the cycle-1 panel noted DPDP core duties apply from 13.05.2027).
- First test: 10 hospital-owner interviews in one cluster; measure how many have a deduction backlog over ₹5 lakh.

---

### Idea 4 — "RA Gap": claimed-versus-certified RA bills and retention for private sub-contractors (weak)

**One-line pitch.** Sub-contractors (MEP, civil, finishing) working under builders and EPC firms log the quantity they claim against the quantity certified in each RA bill. The tool tracks the cut, retention and advance recovery, and pings the main contractor's billing engineer when certification stalls.

**Target user.**
- Sub-contractors and the freelance billing engineers or quantity surveyors who prepare their bills; RA and sub-contract billing is a standard QS job requirement ([foundit job](https://www.foundit.in/job/quantity-surveyor-origine-engineering-tech-private-limited-dahej-38577894)).
- **No count found (gap).**

**Money flow and leak.**
- RA bills are monthly. Certification often stalls on quantity differences, missing test reports or unsigned site records; a vendor estimates a 15–30-day delay ([Tata Nexarc blog](https://blog.tatanexarc.com/da/epc-payment-cycle)).
- Retention of 5–10% is held 6–12 months (BricknBolt, above).
- Pay-when-paid clauses push the main client's delays down to sub-contractors ([HFW](https://www.hfw.com/insights/time-to-ditch-pay-when-paid-clauses-in-indian-construction-contracts/)).
- Courts hold that admitted RA bills cannot be withheld (Delhi HC on MCD, [SupremeToday, 25.06.2026](https://supremetoday.ai/mcd-cannot-withhold-payment-on-admitted-ra-bills-hc-rules-20260625048)).

**Competitors.**
- Onsite: ₹12,000+GST per user per year, minimum 3 users, "BOQ & RA Bills" ([GoodFirms](https://www.goodfirms.co/software/onsite-teams)).
- Powerplay: ₹74,999 a year ([Powerplay](https://www.getpowerplay.in/compare/buildertrend-vs-coconstruct/)).
- Tally construction ERP with RA billing and retention ([Tally](https://tallysolutions.com/construction-erp-software/)); AI Accountant for entering RA bills into Tally ([AI Accountant](https://www.aiaccountant.com/blog/construction-accounting-software)).
- ₹999 Google Sheet ([AgenticVani](https://agenticvani.pages.dev/contractor-management-software)); free InfraLens RA templates.

**Willingness to pay and price.** **Proposed:** ₹999/month per sub-contractor; ₹2,499/month for a billing engineer with 10 clients. No direct evidence.

**Distribution.** Billing engineers on LinkedIn and in WhatsApp groups; construction-material dealers. **Cost (estimate):** ₹3–5 lakh over six months.

**What free tools cannot copy.** Little. Onsite and the templates already cover most of it.

**Build scope.** BOQ import, measurement sheet, RA bill with deductions, claimed-vs-certified variance, retention calendar.

**Biggest risk.** Clones and incumbents (lesson 1). Sub-contractors also will not pressure their main contractor (lesson 2: "chasing your biggest customer").

---

### Idea 5 — "Surya Desk": subsidy pipeline and balance collection for PM Surya Ghar vendors (weak)

**One-line pitch.** A rooftop-solar vendor sees every household application in one place, through each stage: national portal, DISCOM feasibility, installation, net meter, inspection, subsidy and loan. It warns before the MNRE 60-day holding limit and collects the customer's balance payment by UPI link.

**Target user.**
- 34,219 registered vendors, 29,469 of them active ([Mercom, Aug 2026](https://mercomindia.com/pm-surya-ghar-powers-5-million-homes-total-capacity-hits-15-gw)). Republic reported 37,000+ in Oct 2026 ([Republic World, 15.10.2026](https://www.republicworld.com/india/exclusive-pm-surya-ghar-scheme-emerges-as-green-jobs-engine-over-37000-vendors-join-network-2026-10-15-138977)).

**Money flow and leak.**
- ₹28,024 crore of central assistance disbursed to 50 lakh+ households ([pv-magazine, 04.08.2026](https://www.pv-magazine-india.com/2026/08/04/pm-surya-ghar-rooftop-solar-scheme-surpasses-5-million-households/)); a record 5.06 lakh installations in July 2026 ([SolarQuarter, 07.08.2026](https://solarquarter.com/2026/08/07/pm-surya-ghar-scheme-crosses-50-lakh-rooftop-solar-installations-adds-record-5-06-lakh-homes-in-july-2026/)).
- In a notice dated 24.08.2026, MNRE deactivated 66 vendors for application backlogs and said vendors should not hold applications for more than 60 days without valid reasons ([SolarQuarter, 27.08.2026](https://solarquarter.com/2026/08/27/mnre-deactivates-66-pm-surya-ghar-vendors-over-rooftop-solar-application-backlog/)).
- The national portal has frequent errors and weak complaint tracking ([IEEFA](https://ieefa.org/resources/residential-rooftop-solar-grows-under-pm-surya-ghar-yojana-gaps-persist)).

**Competitors.** Fuzen Solar CRM with a subsidy tracker ([Fuzen](https://www.fuzen.io/apps/solar-crm)); Quickest Solar CRM (free tier up to about ₹6,999 per user per year, per vendor blog summaries — **UNVERIFIED**); Sunbase; SurgePV ([SurgePV](https://www.surgepv.com/compare/solar-crm-india-vs-global)); custom Frappe builds.

**Willingness to pay and price.** **Proposed:** ₹1,499/month per vendor. Competitors set the ceiling.

**Distribution.** Panel and inverter distributors, who each serve many vendors; DISCOM vendor WhatsApp groups. **Cost (estimate):** ₹3–5 lakh.

**What free tools cannot copy.** Not much. The 60-day compliance angle is new, but existing CRMs can add it within weeks.

**Build scope.** Pipeline stages, document checklist, 60-day timer, loan status, UPI balance links, WhatsApp updates.

**Biggest risk.** Clones and free tiers already exist (lesson 1). The subsidy goes to the consumer, so the vendor's money depends on the customer paying, which pulls toward "chasing your customer".

---

## Part C — Ranking and the top 2

Scores run from 1 (weak) to 5 (strong). They are my judgement from the evidence above. "Buyer acts" asks whether the payer will act without risking a key relationship. "Clone risk" is scored so that 5 means low risk.

| # | Idea | Money at stake / frequency | Dated why-now | Buyer acts | Clone / free-tool risk (5 = low) | Channel via professionals serving many | Build in 4–6 wk | Price evidence | **Total /35** |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Niryat Ledger (CHAs / export CAs) | 5 | 5 (FEMA 2026 from 1 Oct 2026; 9-month clock; quarterly ≤₹10 lakh declarations) | 5 (government money plus compliance) | 4 | 5 (CHAs hold the data; FFFAI; export councils) | 4 | 3 | **31** |
| 2 | Works Ledger (contractors via CAs) | 4 | 4 (Income-tax Act 2025 section 393 from 1 Apr 2026; pending-bill crisis) | 4 (own credits and deposits; no client chasing) | 4 | 4 (CA firms; associations; Nivida cross-sell) | 5 | 2 | **27** |
| 3 | Claim-to-Cash (small hospitals) | 5 | 3 | 5 | 2 (Care.fi, ClaimBuddy, DeskZen, Medi Assist) | 2 (owner sales; demos) | 4 | 4 | **25** |
| 4 | RA Gap (private sub-contractors) | 3 | 1 | 2 | 1 (Onsite, Powerplay, templates) | 3 | 5 | 2 | **17** |
| 5 | Surya Desk (solar vendors) | 4 | 3 (MNRE 60-day rule, Aug 2026) | 3 | 1 (solar CRMs, free tiers) | 3 | 5 | 2 | **21** |

### Top pick 1 — Niryat Ledger (shipment-to-money desk for CHAs and export CA firms)
- It is the only idea with all three things cycle 1 rewarded:
  - It sits on a **money flow owed by government systems**: IGST refunds, RoDTEP/drawback, and EDPMS closure.
  - It has a **fresh dated duty**: realisation within 9 months from 1 Oct 2026, after four rule changes in a year, while public guides still disagree.
  - It is sold to **licensed professionals who already serve many exporters**. The CHA holds the shipping-bill data and keeps the licence, so we never do customs business ourselves.
- Free portals are single-bill and single-stream. CHA software stops at filing. Fintechs cover only money routed through them.
- What to verify first:
  1. Will CHAs pay, or resell it as a service (10 interviews)?
  2. Can one CHA's monthly exports feed the ledger without retyping?
  3. Is RoDTEP live after 30.09.2026?

### Top pick 2 — Works Ledger (money register for government contractors, sold through CAs)
- It has the same shape as pick 1: credits and deposits held up by government systems, a 2026 tax change (section 393), and a CA channel where one account brings dozens of contractors.
- Risks: willingness to pay is weaker (contractors are short of cash) and there is a free-template clone risk (InfraLens).
- It has a natural route to market through the user's existing **Nivida** tender-consultant base. The panel should decide whether it is a Nivida add-on or a standalone product.

**Runner-up:** Claim-to-Cash for small hospitals has the biggest rupee pain per customer and clear price evidence. It loses on channel and crowding: Care.fi and ClaimBuddy are funded, and DeskZen already sells an indie pre-authorisation tool at ₹7,500/month. It would need a narrow angle: multi-payer settlement reconciliation only, sold through hospital CAs.

**Verticals confirmed as not worth building now:** mandi commission agents (clone-priced at ₹4,000–15,000, offline channel), housing societies (MyGate/ADDA/NoBrokerHood), caterers' advances, freight bills/POD (cycle 1; Fleetx/FreightFox), marketplace reconciliation (Invi/eVanik/Rekonsile), security-agency billing (Canticle/INDPayroll), RERA (ReraDesk).

---

## Part D — Open items to verify before the panel

1. **CHA count and willingness to pay.** The FFFAI "6,500 CHAs" figure is undated, and the "4,000–5,000 brokers" estimate is unsourced; check CBIC's broker lists by commissionerate. Run 10 CHA interviews on price and on whether they would resell the service to exporters.
2. **Data feeds:** what exactly CHA360 and Live IMPEX can export (shipping-bill fields, LEO date, FOB, IGST, RoDTEP flags). Whether ICEGATE allows any bulk download for exporters, and what file format the DGFT IRM/eBRC download uses.
3. **RoDTEP status after 30.09.2026** (sources conflict: lapsed, or extended to 31.12.2026), and drawback scroll status access.
4. **Realisation timeline for shipments before 1 Oct 2026.** Confirm the transition rule against the RBI text. The Skydo table and the RBI page disagree.
5. **Contractor ledger:** a count of GST-registered works contractors in two pilot states. Interview 5 CAs who serve contractors, and test willingness to pay at ₹1,999/month. Check the status of the plan to drop performance guarantees for MSMEs.
6. **Hospitals (if the runner-up is reconsidered):** the split of the 28.86% gap between paid and claimed amounts (rejections, deductions, pending) from the IRDAI Annual Report 2024-25; Care.fi and ClaimBuddy pricing; how many sub-50-bed hospitals in one cluster have a TPA desk.
