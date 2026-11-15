# Cycle 4 research: the "software switch" angle (India, 2026-11-15)

Goal: find jobs where the buyer **already pays software** today, and a dated 2026–27 change forces them to re-buy, upgrade or switch.
Method: 15 web searches plus page reads. Primary sources where I could get them. Numbers I could not confirm are marked **(unverified)**.

Triggers checked and dropped are listed at the end.

---

## Idea 1 — Naya TDS Desk

**Pitch:** A cloud TDS desk for CA firms and accountants who file for many deductors. Built for the Income-tax Act 2025 first. It also handles old-Act corrections.

**Payer:** The CA or tax-practice firm (one subscription, many client TANs). Second payer: an SMB with its own accounts team.

### Proof of software spend today
- **Saral TDS (Relyon):** Pro single user ₹5,640, renewal ₹3,750. Corporate ₹9,780. Institutional ₹17,700. Multi-user up to ₹31,560. Windows desktop, perpetual licence. Relyon claims "60,000+ users" across its products. https://www.techjockey.com/detail/relyonsoft-saral-tds
- **Gen TDS (SAG Infotech):** ₹6,000 + GST to install, ₹3,500 + GST each year for updates. https://www.gartner.com/reviews/market/tax-software/vendor/sag-infotech/product/gen-tds-software
- **Winman TDS:** about ₹6,640 per licence. https://www.techjockey.com/detail/winman-tds
- Others sell the same job: TDSMAN (Taxmann), CompuTax, Tally, Busy, EZTax. https://blog.tdsman.com/2026/07/new-file-validation-utility-fvu-version-1-0-released-on-1st-july-2026/ · https://www.computaxonline.com/blog/post/2026/07/16/tds-return-filing-q1-fy-2026-27-new-forms-138-140-143-due-date · https://busy.in/tds/how-to-file-tds-returns-online/
- Key point: the government gives a free return tool (Protean RPU/FVU). People still pay ₹5,000–31,000 a year. So a free tool does not stop paid demand here. https://tinpan.proteantech.in/faqs/e-tds/faq-etdspreparation.html

### Unit volume
- **Weak spot.** I found no current count of TDS statements or active TANs. A 2017 CAG audit has old, unclear figures. https://cag.gov.in/uploads/download_audit_report/2017/Chapter_4_Implementation_of_e_TDS_Scheme.pdf
- Proxy: 6,60,794 establishments paid PF in October 2025. Almost every one also deducts TDS on salary, rent or contracts. **(my inference)** https://www.epfindia.gov.in/site_docs/PDFs/Updates/Newsletter_October_December_2025_EPFO.pdf
- Every deductor files 4 quarterly statements a year, often 2–3 form types.
- To do: get the real count from a Lok Sabha reply or CPC-TDS data.

### The dated trigger
- The Income-tax Act 2025 applies from 1 April 2026. The 2026 Rules renumber every TDS return: 24Q→Form 138, 26Q→Form 140, 27Q→Form 144, 27EQ→Form 143. https://www.businesstoday.in/personal-finance/tax/story/tds-tcs-rules-revamped-from-april-1-tax-forms-renumbered-lower-rates-simpler-compliance-523416-2026-04-01 · https://blog.tdsman.com/2026/06/new-tds-tcs-forms-it-act-2025-mapping-with-old-forms/
- The first new-form return (Q1, tax year 2026-27) was due 31 July 2026. https://taxguru.in/income-tax/q1-tax-year-2026-27-tds-tcs-return-filing-forms-due-dates.html
- The file format changed, not just the name. "Section code" became a 4-digit tax code. "Financial year" became "tax year". Challans now have 4 parts. Surcharge and cess merge into the TDS amount. https://blog.tdsman.com/2026/07/new-file-validation-utility-fvu-version-1-0-released-on-1st-july-2026/
- **Two systems run side by side for years.** Old periods still use FVU 9.5 (same source). Corrections are allowed up to 6 years, so old-Act corrections run until about 2032. https://blog.tdsman.com/tag/forms-24q
- **Next hard dates:** Q3 (31 January 2027) and Q4 (31 May 2027). Q4 brings the first full-year salary return under the new Act, then Form 130 (the old Form 16) for every employee. These dates assume the old 31 Jan / 31 May pattern; confirm in the notified rule.

### Incumbents and their weakness on this change
- The government's own validator came late and kept changing. FVU 1.0 came out on 1 July 2026, 30 days before the Q1 due date. FVU 1.2 followed on 19 August 2026. https://blog.tdsman.com/2026/08/new-file-validation-utility-fvu-version-1-2-released-on-19th-august-2026/
- An SAP note says Form 140/144 files "are not yet available for generation" in SAP Business ByDesign (undated). https://userapps.support.sap.com/sap/support/knowledge/en/3779085
- Saral TDS's listing still shows only 24Q/26Q/27Q, and Windows desktop. It is rated 3.7/5, and one 1/5 review says "after taking money they don't execute the orders". https://www.techjockey.com/detail/relyonsoft-saral-tds
- **Honest limit:** I found no extension of the Q1 due date and no wave of failed filings. The main incumbents did ship. Their weakness is old desktop design and per-PC licences, not a proven failure.

### Kill check (free tools)
- Protean RPU/FVU and upload on the e-filing portal are free. TRACES gives Form 16/16A free. They have been free for years, and paid tools still sell (see prices above).

### What free AI chatbots can't copy
- A deductee master for each client, carried across quarters and tax years.
- Mapping clients' Tally/Busy ledgers (still labelled "194C/194J") to the new 4-digit codes.
- Linking each challan to each deductee, then producing files that pass FVU 1.x and FVU 9.5.
- A record of PAN checks, lower-deduction certificates and late-fee risk per client, kept for audit.

### Price
- ₹4,999/year up to 15 TANs; ₹9,999 up to 50; ₹19,999 unlimited. This is close to Saral's single-user price but cloud-based and multi-user.
- Q3 free for firms that import their Saral/Gen/Winman data.

### First 100 paying buyers
1. CA WhatsApp and Telegram groups, plus ICAI branch talks on the new Act (many run in 2026–27).
2. Free tool: "map your old sections to the new tax codes" (upload a Tally export). It collects leads.
3. Pitch at two moments: before 31 January 2027 (Q3) and before 31 May 2027 (the first new-Act salary year-end).
4. Articles on Taxguru and CAclubindia. Target firms whose desktop renewal falls due.

### Top 3 risks
1. The main incumbents already shipped new forms, so few will switch just for the forms. The firm must win on workflow.
2. Crowded, low-price market with yearly renewals. Revenue bunches around deadlines.
3. Format churn (FVU 1.0 to 1.2 in 7 weeks) needs fast fixes. Automating TRACES needs client logins, which raises security and terms-of-use issues.

---

## Idea 2 — Shram Code Desk

**Pitch:** A Labour Code and new-PF-ceiling compliance layer on top of the payroll an SMB already runs. It turns each month's payroll into the new registers, wage slips and checks.

**Payer:** The employer with 20–300 workers (owner or HR head). Second payer: PF/ESI consultants who run 20–200 small establishments each.

### Proof of software spend today
- **greytHR:** Essential ₹2,495/month and Growth ₹4,495/month, each with 50 employees included. "Used by 34,000+ companies." https://www.greythr.com/pricing/
- **Simpliance (labour-law compliance):** from ₹20,000/year. **(unverified — the price is on a test subdomain)** https://bbtest.simpliance.in/simpliance_classic
- **Praans:** ₹15,000/month for 3 users and 1 entity. **(unverified vendor page)** https://praans.vercel.app/compliance-software
- **Avantis (Avacom):** says it serves "over 1,000 customers" for labour-law compliance. **(vendor claim)** https://www.slideshare.net/AvantisRegtech/avacom-labour-compliance-management-software
- HROne sells cover for the four Codes, state slabs and registers. https://hrone.cloud/labour-law-compliance-software/

### Unit volume
- 6,60,794 establishments paid PF in October 2025. https://www.epfindia.gov.in/site_docs/PDFs/Updates/Newsletter_October_December_2025_EPFO.pdf
- 2,86,894 new establishments joined EPFO in FY 2024-25. https://labour.gov.in/sites/default/files/pib2169975.pdf

### The dated triggers
- The four Labour Codes came into force on 21 November 2025. https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2025/government-of-india-notifies-the-labour-codes-ushers-a-new-era-of-compliances
- The final Central Rules were notified around 8 May 2026. https://www.business-standard.com/india-news/centre-notifies-final-ir-wage-code-rules-issues-model-standing-orders-126050801633_1.html · https://www.ey.com/en_in/technical/alerts-hub/2026/05/final-rules-published-by-central-government-under-new-labour-codes
- The rules set new formats: Form I (employee register), Form IV (wages, overtime and deductions), Form V (wage slip), Form IX (attendance-cum-muster roll). Overtime is at least twice the normal wage. The appointment letter has a set format. https://www.bdo.in/en-gb/insights/alerts-updates/alert-final-central-rules-notified-under-all-four-labour-codes
- State rules keep arriving. Maharashtra had notified rules under all four Codes. Karnataka and West Bengal were still pending in mid-2026. https://blog.ipleaders.in/labour-codes-2026-implementation/
- **EPF wage ceiling raised from ₹15,000 to ₹25,000 from 17 September 2026** (S.O. 5109(E)). More than 51 lakh more workers are covered. The September 2026 return had to split the month at the 17th. https://studycafe.in/epfo-issues-faqs-on-raises-wage-ceiling-from-rs-15-000-to-rs-25-000-over-51-lakh-employees-to-benefit-427171.html

### Incumbents and their weakness
- Dedicated compliance tools are quote-based or cost about ₹15,000/month. That is too much for a 50-worker factory. https://www.saasworthy.com/product/digiliance/pricing · https://praans.vercel.app/compliance-software
- Desktop payroll (Saral PayPack) has no public price and is sold on custom quotes. https://www.g2.com/products/saral-paypack/pricing
- Because state rules are still arriving, every vendor must keep shipping state-by-state updates.
- **Honest limit:** I found no reviews showing greytHR or Keka failing on the Codes. The gap is price and fit for blue-collar SMBs, not a proven failure.

### Kill check (free tools)
- The EPFO and ESIC portals take filings for free. Maharashtra runs portal-based compliance (ipleaders, above). The portals accept filings, but they do not compute wages or keep a register for each worker each month.

### What free AI chatbots can't copy
- Twelve months of registers for each worker, built from real payroll, kept with an edit log for inspectors.
- Checks run every month: the 50% wage test, PF at the new ceiling, EPS eligibility, 2x overtime, minimum wage by state, and gratuity for fixed-term staff.
- A rule engine that decides whether the central or state rules apply to each establishment, updated as states notify.

### Price
- ₹999/month per establishment up to 100 workers; ₹1,999 up to 300.
- Consultant plan: ₹7,999/month for 15 establishments. All below greytHR's ₹2,495 base and far below Praans.

### First 100 paying buyers
1. Start in Maharashtra, because its state rules are final. Work through MIDC industrial-estate associations and PF/ESI consultants.
2. Free "Labour Code health check": upload one month of payroll and see the overtime, wage-definition and PF-ceiling gaps.
3. Resell through CA firms that already run payroll for clients.

### Top 3 risks
1. greytHR (34,000+ companies) and other payroll tools can add the same registers. The moat is thin.
2. Rules keep moving, and an error is a legal risk for the client.
3. Proof of software spend for this exact job (registers and returns) is mostly enterprise-level and partly unverified. Many small firms only pay a consultant, which is the gap the panel punished before.

---

## Ranking

1. **Naya TDS Desk.** It has the clearest proof that buyers pay software for this exact job: four or more vendors with published prices of ₹3,500–31,560 a year, and one claiming 60,000+ users. The deadlines are hard and quarterly. Revenue can start at Q3 (January 2027) and peak at the May–June 2027 year-end. CA firms already hold the deductor data. Weakness: the switch moment is partly past, and the main incumbents did ship.
2. **Shram Code Desk.** The change is bigger and still unfolding (Central Rules in May 2026, state rules rolling, PF ceiling from September 2026). The low end is badly served on price. But the proof of software spend for this exact job is weaker, and several price points are unverified.

## Triggers checked and dropped
- **ICAI SQM 1/SQM 2:** deferred on 30–31 March 2026 "until further announcement". SQC 1 continues. https://icai.org/post/announcement-on-deferment-of-effective-date-of-sqm-1-and-sqm-2
- **MCA electronic statutory registers:** the 2025 amendment only replaced forms MGT-7, MGT-7A and MGT-15 (from 14 July 2025). I could not confirm a mandate for electronic registers. https://www.mondaq.com/india/corporate-governance/1673032/june-2025-mca-amendments-strengthening-corporate-compliance
- **GST:** the interest in GSTR-3B Table 5.1 is locked from the January 2026 period, but a July 2026 lock on Table 4 ITC is not confirmed by GSTN. The market is crowded (Clear, IRIS and others). https://www.taxmann.com/post/blog/gstn-enhances-gstr-3b-interest-and-itc-functionality/ · https://www.taxaj.com/learn/gstr-3b-table-4-itc-hard-locking-from-july-2026-no-manual-editing-surv/
- **New ITR and tax audit (Form 26, the old 3CD):** the first filings are in 2027, after tax year 2026-27 ends. That is too late for revenue in 3–6 months, and too big to build in 6 weeks. https://www.businesstoday.in/personal-finance/tax/story/income-tax-rules-2026-govt-renumbers-key-forms-tax-audit-now-form-26-pan-tds-itr-forms-changed-519996-2026-03-11
- **DPDP (13 May 2027):** not re-checked this cycle. No SMB software-spend proof is known from cycle 1.

## Open items before the panel
- Get a sourced count of active TANs or TDS statements (Lok Sabha reply or CPC-TDS).
- Get the confirmed Q3/Q4 and Form 130 due dates from the notified Income-tax Rules 2026.
- Confirm the Simpliance and Praans prices with the vendors directly.
- Read 20+ recent reviews of Saral, Gen and Winman for new-Act problems.
