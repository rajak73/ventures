# Cycle 8 research: agri value-chain businesses that already pay (2026-11-15)

**Angle:** storage, FPO, dairy, mandi, farm-input and food-processing businesses that already pay for software or services.
**Method:** 15 web searches, plus WDRA's own documents read in full (the 2024-25 Annual Report and two scanned notices).
**Labels:** "(unverified)" means one secondary or undated source. "(estimate)" and "(guess)" mark my own arithmetic or assumptions.

**Bottom line.** The strongest agri job is the back office of regulated storage: the warehouses and cold stores that hold
farmers' stock and issue receipts that banks lend against. Money moves on this job every day. But the honest bottom-up
pools are small. Idea 1 is ₹4–11 Cr a year and Idea 2 is ₹7–14 Cr a year, both at 100% share. One shared code core
could serve both, for about ₹17–22 Cr. Neither idea is likely to clear the CFO's size bar on its own.

---

## Idea 1: Bhandar Desk
**Pitch:** the WDRA compliance and e-NWR back office for private warehousemen and warehouse service providers (WSPs). It
holds stock by stack and by depositor and matches it to the repository's e-NWR statement. It also runs the clocks for
renewal, security deposit, receipt validity and inspections.

**Payer:** the warehouseman or WSP: a private firm, an individual or a partnership. Government warehouses (CWC/SWC) come later.

**Buyer count (sourced)**
- 7,770 warehouses are registered with WDRA. This is the homepage counter, and it is undated ([WDRA](https://wdra.gov.in/)).
- On 31.03.2025, 6,166 warehouses were active, with 560.67 lakh MT capacity. By owner: private 3,900, SWC 1,310, CWC 346, PACS/FPO 311 and APMC 299 ([WDRA Annual Report 2024-25](https://wdra.gov.in/documents/d/wdra/wdra_englsih-an_24-25-final-to-print-compressed), Table 3.11).
- New registrations were 2,184 in 2023-24 and 1,681 in 2024-25 (same report, §3.6).
- Only about 2,500 of about 5,000 registered warehouses were linked to e-NWR issuance (secondary, undated, unverified) ([C4S](https://c4scourses.in/agri-business/credit-guarantee-scheme/)).

**What is paid today for this job**
- WDRA charges a fee per warehouse at each registration and renewal. It runs from ₹5,000 (up to 500 t) to ₹30,000 (over 25,000 t) ([fee page, "as of Aug 2025"](https://wdra.gov.in/application-fee)). A fee waiver ran to 25.10.2025 ([Annual Report](https://wdra.gov.in/documents/d/wdra/wdra_englsih-an_24-25-final-to-print-compressed)). I could not confirm whether it was extended.
- The security deposit was ₹50,000 or ₹1 lakh per warehouse. On top came a "dynamic" deposit of 1% of the peak e-NWR value outstanding, updated every month (Annual Report §3.6). A gazette notice of 20.08.2026 ended the fixed deposit ([WDRA](https://wdra.gov.in/)). Whether the monthly dynamic part survives is **unverified**.
- Consultants bundle "WDRA registration" with cold-store permits, from ₹9,999 ([IncorpX](https://www.incorpx.io/cold-storage-license-in-hyderabad)).
- Large WSPs built their own software. Examples are SLCM's AgriReach ([Inc42](https://inc42.com/startups/how-slcm-is-solving-logistics-and-financing-for-indian-farmers-with-tech-warehouses)) and StarAgri's e-warehouse receipt system ([Wikipedia](https://en.wikipedia.org/wiki/StarAgri)). This shows the job is worth software. I found no independent vendor selling it to small warehousemen (two searches; that does not prove none exists).
- **Weak spot:** I found no public software price for this exact job.

**Money and rules at stake**
- In FY 2024-25, warehouses issued 65,181 e-NWRs worth ₹8,702 Cr, about ₹13 lakh each, covering 15 lakh tonnes (Annual Report §4.10). Cumulative pledge loans against e-NWRs are ₹18,397 Cr ([WDRA homepage](https://wdra.gov.in/)).
- Activity is concentrated. Gujarat issued 21,944, Rajasthan 18,764 and MP 6,823. Together that is 73% of the count and 57% of the value (Annual Report; my arithmetic).
- Under Rule 27, a registered warehouse may issue negotiable receipts only as e-NWRs, through a repository (§3.5). Every e-NWR has a validity date. It can be auctioned when it expires or when the loan is not repaid (§1.10).
- Renewal must be filed 90 days before expiry. If it is late, the warehouse loses its number and must register again (circular of 20.01.2020, §3.8).
- WDRA ran 1,464 surprise stock inspections in 2024-25 (§3.14). It publishes cancellation orders, such as the one for Nagpur warehouse 7034911. On 2 Sep 2026 it auctioned the stock of a defaulting WSP ([What's New](https://wdra.gov.in/whats-new-all)).
- **New paperwork**
  - A notice of 25.09.2025 bars the same godown from being registered by both the owner and a lessee. A warehouseman without "effective control" must surrender the registration ([notice](https://wdra.gov.in/documents/d/wdra/2-important-notice-for-warehousemen)).
  - Model lease and NOC clauses went to consultation in April 2026 ([What's New](https://wdra.gov.in/whats-new-all)).
  - Shelf-life norms for e-NWR commodities were proposed in July 2026 ([What's New](https://wdra.gov.in/whats-new-all)).
- **Credit push**
  - A credit guarantee scheme for e-NWR pledge loans, with a ₹1,000 Cr corpus, was launched on 16 Dec 2024 (Annual Report; [C4S](https://c4scourses.in/agri-business/credit-guarantee-scheme/)).
  - The Finance Ministry told all banks to join NCGTC and e-Kisan Upaj Nidhi in April 2025 ([Vision IAS](https://visionias.in/current-affairs/news-today/2025-04-19/economy/finance-ministry-pushes-for-farm-loans-against-e-nwrs)).

**Existing tools and why they are beatable**
- The WDRA portal (registration) and the repository consoles (issuing and pledging receipts) are free. But each one shows only its own side.
- Neither matches the physical stack register and depositor rent against e-NWR balances, lien status and validity dates.
- Neither runs the deposit and renewal clocks across 10–200 warehouses.
- The WSPs' in-house platforms are not for sale. The real competitor is Excel.

**Kill check (do this first)**
1. Make ten calls in Rajkot, Junagadh and Kota. Does the NeRL or CCRL console already reconcile stock against e-NWRs and send validity alerts for free? If yes, drop the idea.
2. Did the 20.08.2026 gazette also end the monthly dynamic deposit?
3. Is WDRA's list of registered warehouses public, with registration dates? The lead list depends on it.
4. Do at least 3 of 10 warehousemen accept ₹1,500 a month?

**Lawful data access**
- Inputs: the warehouseman's own stack register, gate passes and rent records; repository statements that the warehouseman downloads and uploads; WDRA's public lists and orders.
- We store no WDRA or repository logins.
- We never issue receipts, hold goods, lend money or handle payments.
- Depositors' names and phones are covered by a processor contract under DPDP. We store no Aadhaar numbers.

**The workflow free AI can't copy**
- A daily three-way match that runs for months: the stack register, the repository's e-NWR statement (including liens) and the depositor rent ledger.
- Per warehouse, it flags stack variances, expiring receipts, and renewal and deposit dates.
- It builds the inspection file from the warehouse's own documents.
- A chatbot can explain the rules. It cannot keep these ledgers over time.

**Price**
- ₹1,500 per warehouse per month (₹15,000 a year if prepaid).
- WSP plan for 10+ warehouses: ₹1,000 per warehouse per month.
- A free "renewal and inspection scan" built from public data.

**Bottom-up pool**

| Input | Value | Source or guess |
|---|---|---|
| Private warehouses | 3,900 to about 4,900 | 3,900 is sourced (31.03.2025); 4,900 is 7,770 × the 63% private share (estimate) |
| Share that actively issue e-NWRs | about half | guess, from the C4S 2,500 of 5,000 ratio |
| Price | ₹15,000–18,000 a year | proposed |

- Low case: 2,450 × ₹15,000 = **₹3.7 Cr a year**.
- High case: 4,900 × ₹18,000 = **₹8.8 Cr a year**.
- Adding SWCs later (1,310 warehouses, slow tenders) gives about ₹11 Cr.

**How the first 100 buyers come**
- Use WDRA's list (if it is public) to phone private warehousemen in the Gujarat, Rajasthan and MP clusters, with the free scan as the offer.
- Present at WDRA's warehouseman trainings and outreach events (Annual Report §3.17–3.18) and at repository onboarding sessions.
- Banks' agri-pledge desks can refer the warehouses they lend against.
- Funnel: 1,500 contacts → 15% demo → 40% convert ≈ 90 buyers (guess).

**Top 3 risks**
1. A repository adds reconciliation for free.
2. The pool is small (₹11 Cr or less).
3. Sales are slow and phone-heavy, and one WDRA notice can remove a job overnight, as the August 2026 deposit change may have done.

---

## Idea 2: Thanda Bahi (a cold store's money book with a path to bank loans)
**Pitch:** for potato and multi-commodity cold stores.
- Receipts, rent and farmer advances sit in one ledger.
- Each farmer's exposure is checked daily against live mandi prices ([Agmarknet](https://agmarknet.gov.in)).
- It sends season-end lifting notices.
- It prepares the WDRA/e-NWR file, so farmers can borrow from banks instead of from the store.

**Payer:** the owner of a rental cold store. Uttar Pradesh and West Bengal first.

**Buyer count**
- 8,760 cold stores with 397.08 lakh MT capacity on 30.01.2025 ([Lok Sabha AU1338](https://eparlib.sansad.in/bitstream/123456789/2988580/1/AU1338_qL7sHC.pdf)).
- 8,815 on 30.06.2025 (PIB, cited by [LegacyIAS](https://www.legacyias.com/storage-transport-of-agricultural-produce-upsc-notes/)).
- Uttar Pradesh has 2,207–2,488 (secondary, unverified) ([Credence](https://www.credenceresearch.com/report/india-potato-cold-storage-market)).
- Only 151 cold stores are registered with WDRA (Annual Report, note to Table 3.11).

**What is paid today**
- ColdStoreApp charges ₹1,199, ₹1,999 or ₹2,999 a month. Its ₹1,999 plan already includes "party loans" and WhatsApp alerts ([Techjockey](https://www.techjockey.com/detail/coldstoreapp)).
- Other vendors:
  - Vira ERP: ₹7,999 ([TradeIndia](https://thetechsr.tradeindia.com/vira-erp-software-for-cold-stores-management-10544426.html)).
  - CBS: ₹26,000 or ₹36,000, offline Windows software ([IndiaMART](https://m.indiamart.com/cbs-software/cold-storage-management-software.html)).
  - VASP: ₹2,00,000 ([IndiaMART](https://m.indiamart.com/vasp-technologies-ltd/management-software.html)).
  - Daksh: no listed price ([Techjockey](https://www.techjockey.com/detail/daksh-cold-storage-software)).
- Owners clearly buy software. **Weak spot:** the field is crowded and cheap, and the leader is one feature away.

**Money and rules at stake**
- Owners lend to farmers against their receipts. In a price crash, the "majority … unable to repay the loans … from cold store owners" ([Down To Earth, 2019](https://www.downtoearth.org.in/news/agriculture/slumping-potato-prices-hit-farmers-but-worse-is-yet-to-come-62754)).
- Farmers abandon stock rather than pay the rent ([Asian Age, 2017](https://www.asianage.com/india/all-india/131117/up-potato-growers-still-face-note-ban-slump.html)).
- West Bengal stores still held about 5 million bags past the 30 November clearing date (undated, unverified) ([FreshPlaza](https://www.freshplaza.com/asia/article/9800075/indian-potato-prices-slump-on-early-season-oversupply)). Bengal stores also say the state refuses to let them raise rent ([PotatoPro](https://www.potatopro.com/node/9571)).
- Kisan Credit Card holders can get post-harvest loans at crop-loan rates for 6 months, but only against receipts from WDRA-registered stores (Annual Report §2.13). WDRA has notified 24 horticultural commodities for cold storage ([WDRA FAQ](https://wdra.gov.in/web/wdra/faqs)). These loans are backed by the credit guarantee scheme and the e-Kisan Upaj Nidhi gateway ([WDRA](https://wdra.gov.in/ekun-eng)).

**Existing tools and why they are beatable**
- The field is offline Windows tools plus ColdStoreApp. ColdStoreApp's page does not mention WDRA, e-NWR or price-based exposure.
- This product wins only on the bank-loan path and the risk view, not on billing. It should import exports from the store's current software rather than replace it.

**Kill check**
1. Talk to 10 owners in Agra and Hooghly. What do they use and pay? Would they register with WDRA if a tool built the file?
2. Does any bank in UP or West Bengal lend against cold-store e-NWRs today?
3. Ask a lawyer: does tracking an owner's interest-bearing advances touch state money-lending acts?

**Lawful data access**
- Inputs: the owner's own records, Agmarknet's public prices and WDRA's public notifications.
- We never lend money or collect it.

**The workflow free AI can't copy**
- Daily exposure per lot and per farmer: rent + advance + interest against today's price × bags, across thousands of lots.
- Season-end notices in Hindi and Bengali.
- The WDRA registration file: Basic Data Sheet, proof of technical standards, ownership or lease papers, and the lists of assaying and weighing equipment (Annual Report §3.2.1).

**Price:** ₹1,999 per store per month (matches ColdStoreApp's middle plan), plus ₹99 per farmer bank-loan pack.

**Bottom-up pool**
- Buyers: rental stores are about 65% of 8,815, so about 5,700 (guess).
- At ₹24,000 a year: **₹13.7 Cr a year** at 100% share.
- UP and West Bengal alone (about 2,800–3,000 stores, partly unverified): about ₹7 Cr.

**How the first 100 buyers come**
- State associations: the Federation of Cold Storage Associations of India and the West Bengal Cold Storage Association.
- Clusters: Agra, Farrukhabad, Kannauj, Hooghly and Bardhaman. Stores sit side by side, so one commission field agent can visit 20 a day.
- Refrigeration maintenance contractors, who visit every store before the March loading season.
- Banks that want e-NWR borrowers.

**Top 3 risks**
1. A price war with ColdStoreApp and its clones.
2. Cold-store demand for e-NWRs may stay low; only 151 stores are registered after years.
3. Owners have the least cash in a price crash, which is exactly when this product matters.

---

## Ranking
1. **Bhandar Desk.**
   - For: the duties are set by the regulator and carry dates. Money moves on every receipt (₹8,702 Cr a year). Activity sits in three states. I found no independent incumbent.
   - Against: no proof of paid software for this job, and the pool is small.
2. **Thanda Bahi.**
   - For: clear proof that owners pay for software, and more buyers.
   - Against: a crowded, cheap field (the same shape as the mandi software rejected in cycle 2), and the e-NWR hook is unproven.

Both ideas share a core: a stock-by-lot ledger, rent and an e-NWR layer. Built once, the combined pool is about ₹17–22 Cr
a year at 100% share. My honest view is that neither reaches 7.0 alone. Run Idea 1's ten-call kill check before giving
it panel time.

## Checked and set aside
- **FPO compliance and equity-grant desk.**
  - The 10,000th FPO was launched in February 2025 ([PIB](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/feb/doc2025228510101.pdf)).
  - Equity grants of ₹280.3 Cr had reached 5,038 FPOs by March 2025 ([SFAC Lok Sabha reply](https://sfacindia.com/UploadFile/Statistics/LS%20Qus%20No.%204880%20dt.%2027.03.2025.pdf)).
  - The support organisations (CBBOs) get up to ₹25 lakh per FPO ([Rajya Sabha](https://rsdebate.nic.in/bitstream/123456789/750587/1/PQ_265_31072024_U968_p116_p117.pdf)).
  - What FPOs pay today is CA compliance at ₹6,999–45,000 a year ([Ebizfiling](https://ebizfiling.com/service/roc-annual-compliance-for-producer-company/), [IncorpX](https://www.incorpx.io/guide/annual-compliance-checklist-producer-companies)).
  - Pool: about 10,000 × ₹6,000 = ₹6 Cr (estimate). The buyers are cash-poor.
- **PMFME DRP desk** (District Resource Persons, who prepare project reports under the PMFME food-processing scheme).
  - 2 lakh units were sanctioned. The scheme ran on a temporary extension to 30.09.2026, and I found no confirmation of the 2026–31 continuation ([Hitavada](https://www.thehitavada.com/Encyc/2026/5/23/food-processing-industries-ministry-seeking-pmfme-scheme-extension-with-revised-norms.html), [Outlook Business](https://www.outlookbusiness.com/news/pmfme-scheme-set-for-extension-after-hitting-2-lakh-unit-target)).
  - Revenue would depend on an unannounced policy.
- **Mandi arhtiyas:** already rejected in cycle 2 for clone-priced software (research/cycle2-money-flow.md).
- **Dairy milk collection and fertiliser dealers:** not searched this cycle because the search budget ran out. They are likely crowded or covered by free union or state tools (unverified). One open lead: dealer licence and principal-certificate compliance, sponsored by input companies.
