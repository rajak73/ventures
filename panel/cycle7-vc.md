# Cycle 7, stage 1: VC screen (seed-stage partner lens)

**Reviewer:** partner at an Indian seed fund (Bharat consumer + SMB SaaS). **Date:** 2026-11-15.
**Lens and calibration:** the same as cycles 1–6. I score market size, why now, defensibility and the path to big. I ask whether I would write a ₹1–2 Cr pre-seed cheque after 3 months of traction. A 7 means "I'd seriously consider it once the 30-day evidence comes in." This is stage 1. Ideas averaging ≥6.0 across vc + redteam + cfo go to the full panel. I scored on merits, not to the gate.
**Method:** I read panel/CALIBRATION.md, panel/PANEL.md and research/cycle7-shortlist.md in full. I also read cycle7-auctions.md (Ideas 1–2), cycle7-licences.md (Ideas 1–2) and cycle7-subsidy.md (Ideas 1–2). I ran 10 web searches and opened 3 primary documents. Sources I added are listed at the end.

## The cycle in one table

| idea | inputs are public or already arrive | someone already pays for THIS job | money on the outcome | incumbent one feature away | realistic pool |
|---|---|---|---|---|---|
| A. Nilami Desk | **Yes** (sale notices are public by law). The valuable checks (EC, e-Courts) are captcha-gated and stay manual | **Buyers pay humans** (₹2,500–14,999 a lot). No proof advisers pay software | Yes: EMD and a clean title | **Yes:** listing aggregators that already hold lot history and now sell diligence (CityAir, XpertARC, Auction Bazaar) | Brief says ₹20–40 Cr. I'd plan on ₹10–20 Cr |
| B. Nozzle Desk | Yes (certificates the dealer holds) | **No.** BPCL reimburses the stamping fee to the dealer | Weak: the fee is passed back to the oil company | **Yes: the oil company's own dealer portal** | Brief says ₹60 Cr. I'd plan on ₹3–8 Cr |
| C. Protsahan Desk | Yes (GST files and bank certificates the CA already has) | **Consultants are paid per unit**. No proof they pay software | **Yes, direct:** Gujarat and MP are paying | No software found. Excel and the state's own simplification | ₹7–10 Cr at 100% share |
| D. Lot Desk | Yes (seller-hosted catalogues) | **No proof** | Indirect | BigMint (prices), MSTC free alerts | Unknown; buyer count not sourced |

**None of the four clears 7. None clears 6 from my lens.** The two worth a 30-day test are A and C, and both sit at 5.

---

## A. Nilami Desk (diligence and bid desk for bank-auction property advisers) — **Score 5/10**

**Why 5.**
- *Market and why now.* The flow is real and growing. BAANKNET ran 1,24,798 PSB property auctions in under a year, and only about 15% succeeded. Most lots come back at a lower reserve. That churn is a real "why now".
- *The payer is the weak link.* Investors buy a few lots a year. Advisers are the real customer, but nobody has counted them. An adviser plan with 10 packs a month assumes 120 auction files a year per adviser. I doubt many do that.
- *The reading is light.* A sale notice is 2–4 pages. Pasting one notice into a free chatbot already gives the dates, the dues and a summary. This is not a 100-page GeM bid. The heavy, valuable checks (encumbrance, title chain, court cases) sit behind captchas, and the advocate pulls them by hand. So the software automates the easy part.
- *Defensibility is weak.* The claimed moat is "lot memory" across re-auctions. The listing aggregators already hold that history. XpertARC claims 1,93,796 verified listings. CityAir runs a free auction index with WhatsApp alerts. We will not scrape them or BAANKNET, so we start cold, with only the notices users forward.
- *Path to big.* It exists on the buyer side: auction-buyer home loans, investor deal flow, fractional buying. But that is where the funded and semi-funded aggregators already play. Ten years of bank-auction sites have not produced a big company. To me, that says the buyer side monetises poorly.

**Claims wrong or overstated.**
- **"Nobody sells software to the adviser" is technically true, but it misreads the field.** CityAir is a competitor, not a customer. Its pricing page now sells IGR search analytics (pay per search) and an "IGR Pro" tier with "assisted auction/diligence workflows". Its free tier has an auction index and WhatsApp alerts. Verified.RealEstate sells lawyer-verified legal opinions. XpertARC (Navodayan Proptech) publishes title-diligence playbooks next to its listings.
- **The CityAir price anchor is softer than stated.** The brief quotes ₹4,999 and ₹14,999 from one listing page. A search extract of CityAir's pricing page shows a ₹2,500 "Legal Red-Flag Review" and a ₹9,500 lawyer title search. The current pricing page shows neither. The non-lawyer review is priced at ₹2,500, and that price is moving down.
- **"2–4 lakh packs a year" double-counts.** Re-auctions of the same property are counted again. Most failed auctions had no bidder, so nobody did diligence on them. My rough count: about 18,000 PSB winners with 2–3 serious bidders each is 40,000–60,000 diligence events. Add private lenders, HFCs and ARCs (not counted) and you might reach 1–1.5 lakh. At ₹799 that is ₹8–12 Cr. Adviser plans add some, on an unsourced adviser count.
- **"Landeed is one feature away" was not confirmed.** I found no sign that Landeed targets auction buyers. The nearer threats are the aggregators above.
- **No BAANKNET AI feature is announced.** AI search on BAANKNET appears only as a recommendation on study sites, not as a launched feature. That risk is real but not dated.

**Veto:** No. It does not run auctions, broker, or buy on a client's behalf. It must store no portal logins, scrape no aggregator or BAANKNET page, and never call its output a legal opinion. The advocate signs. The pack needs a clear "flags only, not a title certificate" line, because a missed defect will be blamed on us.

**Must-have for MVP:** forward a notice PDF or newspaper clip by WhatsApp or email and get a pack in under 10 minutes. The pack must include:
- every deadline (inspection, EMD, bid, 25% deposit, balance) as calendar alerts;
- the possession type and the stated dues;
- a link to earlier auctions of the same property, matched by address and borrower, with reserve cuts shown;
- an all-in maximum bid that adds state stamp duty, registration, 1% TDS above ₹50 lakh, and stated society and municipal dues;
- page-cited reading of the EC and e-Courts PDFs the advocate uploads;
- the adviser's letterhead, as a white-label pack.

Hindi and Marathi notice OCR must be right on the key fields (dates, reserve, EMD) from day 1.

**Biggest open question:** is there a group of at least 2,000 advisers who each handle 5 or more auction files a month? And will they pay ₹3,999 a month instead of pasting notices into a free chatbot?

**30-day evidence.**
- *Raises the score (to 6–7):*
  - 30 interviews with DRT lawyers and auction consultants in 3 cities show a median of ≥5 files a month;
  - ≥10 advisers pay for month 2 after free packs;
  - on 200 real notices, the pack finds a prior auction of the same lot in ≥40% of cases, and advisers say it saves ≥2 hours a file;
  - one aggregator, DSA network or DRT bar body agrees to distribute.
- *Lowers the score (to 3–4):*
  - the median adviser handles <2 files a month;
  - advisers say a chatbot plus their clerk is enough;
  - CityAir, XpertARC or Auction Bazaar ship free AI notice summaries;
  - OCR gets <90% of key fields right on regional newspaper notices.

---

## B. Nozzle Desk (legal-metrology re-verification and licence desk for fuel stations) — **Score 3/10**

**Why 3.**
- *The core job happens every two years, not every year.* I read the gazette text of the Legal Metrology (General) Seventh Amendment Rules, 2025. It replaces rule 27(2)(a) with "twenty-four months for all weights, capacity measures, length measures, tape, beam scale, counter machine and fuel dispensers (petrol and diesel)". So a petrol or diesel nozzle is re-verified every 24 months. A tracker for a two-yearly event is a calendar entry.
- *The dealer does not carry the cost.* BPCL wrote to all its retail-outlet dealers on 19.12.2025. It has built an online portal for "claiming reimbursement for Legal Metrology Stamping fees of Dispensing Units", live from 15.01.2026, with payment within 7 days. So BPCL pays the fee back, and its portal already collects the stamping papers for every dispensing unit. That makes the oil company the natural owner of this register. It is one due-date field away from alerts.
- *The oil company already enforces it.* Under the Marketing Discipline Guidelines, the oil company acts against short delivery. Some states ask for a request letter from the oil company's sales officer before verification. The OMC sales officer is already the reminder.
- *The other licences are slow too.* PESO, fire NOC and pollution consent renew every few years, not every quarter.
- *Path to big.* I can't see one. There are 1 lakh outlets, mostly single-outlet dealers. Three oil companies control about 90% of outlets and can switch this feature on themselves.

**Claims wrong or overstated.**
- **"Most instruments are thought to be on ~12 months" is wrong for fuel dispensers.** It is 24 months for petrol and diesel (above). The CNG period was not checked.
- **"A station pays ~₹30,000 a year" and "~₹300 Cr a year" both halve** on a 24-month cycle, to about ₹15,000 and ₹150 Cr. Both assume every nozzle goes to a private test centre.
- **"₹499 a month is under 20% of the annual nozzle fee" uses the wrong anchor.** At ₹15,000 a year it is 40%. And if the oil company reimburses the fee, the dealer's own cost is close to zero.
- **"51 GATCs" overstates the channel.** That count covers 18 instrument categories. Fuel dispensers were added to the private test centres' scope only in May 2026. The number of centres approved for dispensers is likely much smaller, and state inspectors may still do most of the work.
- **"OMC dealer apps may already track licences" is now partly confirmed** for stamping, via BPCL's reimbursement portal. IOCL and HPCL were not checked.
- **"₹60 Cr pool" assumes every dealer pays ₹6,000 a year.** Most are single outlets with an oil company doing the chasing. I'd plan on multi-outlet dealers and CNG operators only: ₹3–8 Cr.

**Veto:** **Yes (commercial, not legal).** The fee is reimbursed by the oil company. The oil company already collects the certificates in its own portal. The event is every 24 months. So there is no independent buyer pain. This is only resolvable by pivoting to a different, smaller idea: job-sheet and recall software for test centres. That idea would need its own research.

**Must-have for MVP (only if the pivot is tested):** a test-centre app that imports the centre's own station list and applies the rule-27 period for each instrument (24 months for petrol/diesel; the CNG period read from the gazette). It must plan visit routes, issue the certificate record and produce the dealer's OMC reimbursement pack in BPCL portal format.

**Biggest open question:** do IOCL and HPCL (about two-thirds of outlets) also reimburse the fee and hold the certificates? And how many test centres are approved for fuel dispensers, with what share of nozzles?

**30-day evidence.**
- *Raises the score (to 5):*
  - IOCL and HPCL confirm they neither reimburse nor track stamping;
  - ≥5 dispenser-approved test centres, each covering ≥300 stations, agree to pay ₹100 a verification;
  - 20 multi-outlet dealers show a sealing or a fine in the last 2 years.
- *Keeps it at 2–3:*
  - IOCL or HPCL portals already store certificates;
  - fewer than 10 test centres are approved for dispensers;
  - dealers say the OMC sales officer reminds them.

---

## C. Protsahan Desk (state-incentive claim book for subsidy consultants and CA firms, Gujarat then MP) — **Score 5/10**

**Why 5.**
- *Money moves, and states pay.* This is the best evidence this cycle. Gujarat paid ₹1,100 Cr to 14,853 units on 14.10.2026. MP paid about ₹980 Cr in 2026 and cleared dues to 31.03.2026. Claims are real money on a clock.
- *Why now.* Gujarat's new 2026–31 MSME scheme starts fresh 5–10-year claim cycles, next to the old 2022–27 scheme. Each new unit is a long, sticky ledger.
- *A professional is already paid per unit.* Consultants and CA firms market this exact job. ICAI branches teach it.
- *No software incumbent.* My search found none either. I found only scheme finders (myScheme, StartupGrantsIndia, publicservicesmap).
- *Why not 6 or 7:*
  - **The pool is in the calibration's "too small" band**: ₹7–10 Cr at 100% share.
  - **Every state is a new rule build**, and only 2–3 states pay reliably.
  - **The state is simplifying the job the consultant sells.** Gujarat's "single click" release dropped about 16 documents and the bank-loan condition. Today the claim still needs a certificate from the Commercial Tax department. If the state links GSTN data to the claim, the computation goes away.
  - The computation (net SGST cash paid per quarter, within a cap) is a spreadsheet a CA already does from GSTR-3B. The value is the multi-year ledger and the clocks, not heavy reading.
- *Path to big.* There is one. Sanctioned-but-unpaid incentives are a receivable. A claim book on thousands of units could feed NBFC discounting of those receivables, and lead into a loan and subsidy desk for new units. That needs a lender partner and more states. It is a year-2 story, not an MVP.

**Claims wrong or overstated.**
- **"₹4 lakh + 7%" is a large-project price.** It says nothing about what a consultant earns on a micro unit. Small-unit fees are flat or unpublished.
- **₹3,999 a unit a year can be 40–80% of a consultant's fee on a small unit.** The brief's own maths says a consultant earns ₹5,000–35,000 a unit. On the low end, our price eats the margin.
- **The claim rhythm is not settled.** Sources differ: claims every 3 months, or yearly after GST filing. The "90% paid at claim, rest held" rule is from a draft guideline. "Late claims lose the delayed period" rests on a consultant note and a search extract.
- **"No claim-management software found" is absence of evidence.** The real competitor is Excel plus the IFP portal, which is free and already runs "application, sanction and claim" online.
- **The unit count may overlap.** About 14,600 Gujarat units in one release plus about 2,000 in MP is a ceiling for the active claimant base, not a floor.

**Veto:** No. It uses the unit's own files, stores no portal logins, and the consultant files. The CAG findings (double payments, ineligible components) are a reason to build the checks, not a legal problem.

**Must-have for MVP:**
- GSTR-3B and GSTR-1 import (JSON or Excel), turned into net SGST paid in cash per quarter;
- the taluka category cap (100%/90%/80% of net SGST, 7.5%/6.5%/5.5% of eFCI a year) and the lifetime cap with years left;
- interest subsidy per loan from bank certificates;
- window clocks (90 days, 1 year, next quarter);
- an IFP-format claim pack;
- a sanctioned/paid/unpaid ageing view across 30–100 client units.

It must cover both Gujarat schemes (2022–27 and 2026–31) on day 1.

**Biggest open question:** how many Gujarat consultants and CA firms each handle 20 or more claiming units? Will they pay ₹3,999 a unit when their own fee on a small unit may be ₹5,000–10,000? And does Gujarat plan to compute claims from GSTN data within two years?

**30-day evidence.**
- *Raises the score (to 6):*
  - a list of ≥150 named Gujarat consultants and CA firms doing this work;
  - 10 interviews show a median of ≥30 claiming units per firm;
  - ≥5 firms load ≥100 units and pay;
  - the free Chhoot Scan finds ≥₹1 lakh missed per unit in ≥30% of 50 scans;
  - an Industries Commissionerate officer confirms no GSTN auto-compute plan.
- *Lowers the score (to 3–4):*
  - the median firm handles <15 units;
  - firms will not pay more than ₹1,000 a unit;
  - Gujarat announces GSTN-linked claim computation;
  - MP's real-time portal starts to compute claims, not just track them.

---

## D. Lot Desk (scrap-lot reader and bid ceiling for MSTC, IREPS and customs auction traders) — **Score 4/10**

**Why 4.**
- *Market.* The money flow is big: ₹6,814 Cr of railway scrap in FY26 and about ₹2,000 Cr a year through MSTC. But the flow is not the pool. The buyer count is not sourced.
- *Proof of payment.* There is none. Traders pay MSTC to register (access, not software). BigMint sells price data. My search found no third-party lot-analysis product. That absence cuts both ways.
- *Bid maths.* It stays rough. Catalogues give "approximate" quantities sold "as is where is". The reserve is entered by the seller and not shown. Results are mostly not public. The trader's real edge is site inspection and phone tips, which software cannot read.
- *Defensibility.* Low. Catalogue parsing is easy to copy. BigMint, or a funded metals marketplace, could add it. The lot data sits on MSTC and IREPS, and IREPS terms on automated reading are unchecked.
- *Path to big.* It is a scrap-auction data layer that leads to trade finance and logistics for lifting. That is plausible, but funded players already sit nearer to it.

**Claims wrong or overstated.**
- **"₹18–54 Cr pool" rests on a guessed 5,000–15,000 buyers** paying ₹2,999 a month. Large yards run in-house staff. Small traders bid on few lots.
- **"Reading 100+ lots a day" assumes traders want breadth.** Most specialise in a grade and a region, and they already get MSTC's free emails for the lots they care about.

**Veto:** No. It must use only seller-hosted catalogues and alert emails the trader forwards. It needs an IREPS terms check before any automated reading. E-waste lots need the buyer's own CPCB authorisation.

**Must-have for MVP:** a catalogue reader for IREPS, MSTC and seller-hosted catalogues (like IBM's). It turns each lot into grade, approximate tonnes, location, EMD, GST/TCS, lifting days and ground rent. It applies the trader's own price sheet and freight to give a bid ceiling. After a win, it runs a lifting and penalty calendar.

**Biggest open question:** will any scrap trader pay ₹2,999 a month for reading and maths that a munshi now does on WhatsApp? And how many traders bid on 20 or more lots a month?

**30-day evidence.**
- *Raises the score (to 5–6):*
  - 20 traders in Mandi Gobindgarh, Alang and Mayapuri try it, and ≥5 pay for month 2;
  - the median user reads ≥30 lots a month;
  - one MRAI chapter agrees to promote it.
- *Lowers the score (to 2–3):*
  - traders say lots are won on inspection and tips, not catalogue reading;
  - IREPS terms bar automated reading.

---

## Ranking from the VC chair

1. **Nilami Desk (5).** It has the right shape (public notices, money on the bid, buyers paying humans per lot) and a real "why now" (85% failed auctions). But the reading is light. The heavy checks stay manual. The adviser is uncounted, and the aggregators hold the lot history. It goes to 6–7 only if advisers prove volume and pay.
2. **Protsahan Desk (5).** It has the best money evidence of the cycle and a sticky multi-year ledger. But the pool is too small, each state is a new build, and Gujarat is simplifying the job away. It goes to 6 if consultants prove 30+ units each and pay per unit.
3. **Lot Desk (4).** The money flow is big, but there is no proof anyone pays software, and the bid maths stays rough.
4. **Nozzle Desk (3, veto).** The cycle is 24 months, the oil company reimburses the fee and collects the certificates, and the dealer has no pain of his own.

For the next research brief: past winners were checks a professional runs many times a month on long documents. This cycle's ideas are lighter (A, D), less frequent (B), or small (C). Look for a professional with high monthly volume of long, public or already-arriving documents, where no platform or government owner holds the same data.

## Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Nilami Desk | 5 | No (no auctions, no brokering, no scraping, advocate signs; "flags only" line) | Forwarded notice to pack in <10 min: deadline alerts, possession and dues, re-auction link with reserve cuts, all-in max bid (stamp duty, registration, 1% TDS >₹50 L, stated dues), page-cited EC/e-Courts reading, adviser letterhead; Hindi/Marathi OCR right on key fields | Are there ≥2,000 advisers doing ≥5 auction files a month who will pay ₹3,999/month instead of using a free chatbot, given aggregators already hold the lot history? |
| B. Nozzle Desk | 3 | **Yes (commercial):** petrol/diesel re-verification is every 24 months (Seventh Amendment 2025); BPCL reimburses the stamping fee and collects certificates in its own portal (from 15.01.2026), so the dealer has no pain of his own | Only if pivoted: test-centre recall and job-sheet app with rule-27 periods, routes and the dealer's OMC reimbursement pack | Do IOCL and HPCL also reimburse and track stamping, and how many test centres are approved for fuel dispensers? |
| C. Protsahan Desk | 5 | No | GSTR-3B/1 import to quarterly net SGST within taluka and lifetime caps, interest subsidy from bank certificates, window clocks, IFP claim pack, unpaid ageing across 30–100 units; both Gujarat schemes | Do Gujarat consultants each handle ≥20–30 claiming units and pay ₹3,999/unit, and will Gujarat compute claims from GSTN data within 2 years? (pool ₹7–10 Cr) |
| D. Lot Desk | 4 | No (seller-hosted catalogues and forwarded emails only; check IREPS terms) | Catalogue reader (IREPS/MSTC/seller PDFs) to a lot table, bid ceiling from the trader's price sheet and freight, post-win lifting and penalty calendar | Will any scrap trader pay ₹2,999/month for what a munshi does on WhatsApp, and how many bid on ≥20 lots a month? |

### Sources I added (accessed 2026-11-15)
- Nilami Desk:
  - [CityAir pricing page](https://cityair.in/pricing.html) (IGR analytics, IGR Pro "assisted auction/diligence workflows", free auction index and alerts; the ₹2,500/₹9,500 tiers came from a search extract of the same page)
  - [XpertARC home](https://www.xpertarc.com/), [XpertARC about](https://xpertarc.com/about), [XpertARC title-diligence playbook](https://xpertarc.com/guides/title-due-diligence-playbook-bank-auction)
  - [Verified.RealEstate on risky auction deals](https://community.verified.realestate/article/risky-bank-auction-deals-the-hidden-problems-behind-low-prices/)
  - [Vault Proptech e-auction guide](https://www.vaultproptech.com/blogs/how-online-bank-property-e-auctions-work-2026-guide)
  - [Apnilaw SARFAESI document checklist](https://www.apnilaw.com/legal-articles/acts/documents-to-check-before-buying-sarfaesi-auction-property-in-india)
  - BAANKNET features: [Outlook Business launch](https://www.outlookbusiness.com/corporate/finmin-launches-baanknet-e-bkray-to-enhance-psu-bank-e-auctions-for-asset-sales), [Anantam IAS (AI search as a recommendation only)](https://anantamias.com/current-affairs/baanknet-e-auction-portal-launch-2025/)
- Nozzle Desk:
  - [Legal Metrology (General) Seventh Amendment Rules, 2025, gazette text (Simpliance copy)](https://www.simpliance.in/download/file/dXBsb2Fkcy9nb3Z0bm90aWZpY2F0aW9uL05vdGlmaWNhdGlvbiBvbiB0aGUgTGVnYWwgTWV0cm9sb2d5IChHZW5lcmFsKSBTZXZlbnRoIEFtZW5kbWVudCBSdWxlcywgMjAyNS5wZGY=) (rule 27(2)(a): 24 months for fuel dispensers, petrol and diesel)
  - [BPCL circular, 19.12.2025: online portal for LM stamping-fee reimbursement](https://www.bharatpetroleum.in/images/files/circular-on-online-portal-for-reimbursement-on-letter-head.pdf)
  - [TeamLease RegTech: GATC rules amended for fuel dispensers](https://teamleaseregtech.com/updates/article/56264/doca-legal-metrology-rules-amended-to-expand-verification-of-fuel-disp), [Outlook Business on the May 2026 GATC expansion](https://www.outlookbusiness.com/industry/govt-expands-fuel-dispenser-verification-to-cover-hydrogen-clean-fuels-amid-energy-transition)
  - [Parliament paper: verification cannot be delegated to oil-company officials; OMC acts under MDG](https://eparlib.sansad.in/bitstream/123456789/450157/1/63182.pdf), [J&K LM verification instructions (OMC sales-officer letter)](https://legalmetrology.jk.gov.in/pdf/Instruction%20for%20Verification%20(1).pdf), [MDG copy](https://www.scribd.com/document/469719144/MDG-2012-03082018-pdf)
- Protsahan Desk:
  - [Gujarat new SGST scheme 2016–21 page](https://ic.gujarat.gov.in/new-scheme-for-incentive-to-industries-general-2016-2021.aspx) (CT-department certificate, IFP online claims)
  - [myScheme: Aatmanirbhar Gujarat MSME net SGST](https://www.myscheme.gov.in/schemes/agmsmecsgst), [Startup Gujarat page on the scheme](https://startup-gujarat.pages.dev/schemes/aatmanirbhar-gujarat-scheme-for-assistance-to-msmes-net-sgst/), [StartupGrantsIndia Gujarat interest subsidy](https://www.startupgrantsindia.com/gujarat-msme-interest-subsidy)
  - [IC Gujarat draft SGST guideline](https://ic.gujarat.gov.in/documents/commondoc/2023/Draft%20SGST%20Guideline.pdf)
- Lot Desk:
  - [MSTC e-auction services](https://mstcindia.co.in/content/Eauction_Services.aspx), [IBM lot 32 catalogue](https://ibm.gov.in/writereaddata/files/1719552607667e4a5fe8a72Auction_Catalogue_Lot_No_32_NR_office.pdf), [Intratec ferrous scrap prices](https://www.intratec.us/chemical-markets/ferrous-scrap-price)
- Not confirmed this session: Landeed serving auction buyers (none found); IOCL/HPCL stamping reimbursement; CNG dispenser period; CNG station count; Metalbook's auction products.
