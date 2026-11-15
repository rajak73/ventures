# Cycle 9 stage 1: CFO / unit economics (2026-11-15)

**Panelist:** unit-economics and pricing analyst. Same persona and calibration as cycles 1–7. I am one of three stage-1
screeners, with vc and redteam. An idea needs a ≥ 6.0 average with no veto to reach the full panel.

**What I check for each idea:**
- price anchors, and whether the price is collectable;
- variable cost (OCR and AI reading per document, people) and fixed cost;
- CAC by channel, and churn;
- payback, buyers needed for ₹1 Cr ARR, months to get there, and cash needed;
- my own bottom-up pool, and whether it really clears ₹25 Cr a year at 100% share.

**Inputs:**
- 10 web searches plus 2 page reads (the CBIC time-release study PDF, and Precisa's pricing page). Sources are cited inline.
- Carried from earlier cycles: WhatsApp utility message ₹0.115; Razorpay 2.36%; LLM $3/$15 per 1M tokens (cheap model
  $0.8/$4); ₹88/$; cloud OCR about $1.5 per 1,000 pages; fixed cost ₹47.5k/month before founder pay.
- Prices are ex-GST unless I say "incl. GST". Small DSAs and document writers are often not GST-registered, so for them
  the sticker price is what they feel.

**Assumptions:** every CAC, churn, ramp, mix, usage, page-count and pool-share figure below is mine, not data. Sourced
numbers carry a link.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle9.py`. It
prices each unit read, then runs the same monthly cohort model as cycle 7 (revenue from month 3, linear ramp of new
buyers, monthly churn, CAC paid up front).

---

## A. Lender-Fit File Desk (DSAs / loan connectors). **Score 6/10**

**Veto: No.** Per-file prepaid credits are collectable, and DSAs already pay software per account. But the honest pool
sits at the ₹25 Cr bar, not at ₹45–60 Cr. Incumbents cap the price, and small-DSA churn decides whether it works at all.

### Price anchors
- **Precisa is the real anchor, and it is lower than the brief says.** Its prices are **incl. GST**: ₹100 per bank
  account (12 statements), or ₹14,000 a year for 200 accounts (18 statements) ([Precisa pricing](https://precisa.in/pricing/)).
  Ex-GST that is **₹85 and ₹59 per account**. Its free trial already counts "bank statement, GST return, or credit bureau
  report" as accounts. Its custom plan adds scanned statements, GSTR analysis, bureau-report analysis and an AA connector.
  So Precisa already reads all three inputs. It lacks only the per-lender policy engine. It is one feature away.
- **Per file, ₹149 is not expensive against Precisa.** A 3-account file costs ₹178–254 ex-GST at Precisa. ₹149 incl. GST
  (₹126 net) is below that. Price is not the barrier.
- **But reading is commoditising.** A lending-industry guide puts bank-statement analysis at ₹15–50 per 12-month statement
  for lenders ([guide](https://javajack.github.io/b2b-lending-india/04-integrations/bank-statement-analysis/)). Anyone can
  resell that. Without the lender engine, the product is a ₹20–60 statement reader in a price war.
- **The lender engine also has rivals.** CypherZen already shows "bank-wise and product-wise eligibility" and sells to DSAs,
  from about $1,049 per user a year, with a 7-day trial ([SaaSworthy](https://www.saasworthy.com/product/cypherzen/pricing)).
  Finpass, Setu and Surepass sell FOIR analysis with free trials ([Finpass](https://finpass-website.pages.dev/blog/bank-statement-analyzer-underwriting)).
  OneAndro and Ruconnect give eligibility free inside their panels (research file).
- **The payout test.** ₹10,000–40,000 is paid per *disbursed* file. A DSA works 1.5–2 files per disbursal, and some
  files never disburse. Sub-DSAs also give up part of the payout to the aggregator. So the expected payout per file worked
  is about **₹6,000–20,000** (my assumption). ₹126 net is **0.6–2.1%** of that. On value, it is collectable.
- **The habit is thin.** Precisa claims 1,000+ clients across all segments. If all of them bought the ₹14,000 plan, that is
  about ₹1.4 Cr a year. The paid DSA-analyser market today is small next to "lakhs of DSAs".

**Verdict on price:** ₹149 incl. GST per file is collectable. ₹1,499 a month for 15 files is not, for most DSAs. A DSA
with an aggregator code averages about 18 disbursals a year (research file), so about 3 files a month.

### Variable cost per file (my model)
A file is about 132 pages: 3 accounts × 25 pages, ITR 18, GST returns 24, salary slips 3, CIBIL 12.

| path | ₹ per file |
|---|---|
| Hybrid: code parsers for digital PDFs (85% of pages), OCR + cheap model for scans (15%), one reasoning pass, 10% of files get 15 min of human fixing, payments | **~₹50** |
| LLM-only with a cheap model | ~₹120 |
| LLM-only at $3/$15 | ~₹360 |

- **The margin depends on bank parsers.** At ₹126 net, the hybrid path gives about 60% gross margin. LLM-only gives
  about 5%, or a loss. Precisa and FinBox spent years on parsers. A 4–6 week build can cover perhaps the top 15–20 banks.
- **A white-label at ₹75 per file earns only ~33% margin** at ₹50 cost. That is too thin.
- Fixed cost: ₹47.5k plus ₹15k a month for policy-grid upkeep and security (DPDP processor duties, 90-day deletion).

### My bottom-up pool (100% share)
| view | inputs | pool |
|---|---|---|
| File, low | 30 lakh heavy-reading files × 40% made by independent DSAs × ₹80 realised | ₹9.6 Cr |
| File, mid | 50 lakh × 50% × ₹100 | ₹25 Cr |
| File, high | 60 lakh × 60% × ₹110 | ₹40 Cr |
| Seat check | 50,000 DSAs (brief's guess) × 32 files a year × ₹110 | ₹18 Cr |
| Reading only (no engine) | 50 lakh × 50% × 3 accounts × ₹20 | ₹15 Cr |

- The brief's ₹45–60 Cr counts every file at ₹100 and every DSA at ₹12,000 a year. But aggregator-made files use free
  in-house tools. And the median DSA does about 3 files a month, so ₹12,000 a year is too high.
- **Verdict: about ₹15–30 Cr, centre about ₹20–25 Cr. It touches ₹25 Cr only in the mid-to-high case.** It does not
  clearly clear the bar.

### Unit economics
| metric | base | slow |
|---|---|---|
| Net ARPU per DSA | ₹1,000/month (70% small DSAs at ~3 files, 30% firms at 15–25 files) | ₹700/month |
| Gross margin | 70% (parsers work) | 55% (more scans, more fixing) |
| CAC | ₹2,500: DSA YouTube trainers on affiliate, WhatsApp/Telegram groups, 5 free files, referral credits | ₹4,000 |
| Churn | 6%/month (lumpy files, small shops) | 8%/month |
| Payback | **3.6 months** | 10.4 months |
| LTV/CAC | **4.7** | 1.2 |
| Buyers for ₹1 Cr ARR | **~830 DSAs**, or ~90,000 files a year (2–4% of the file pool) | — |
| Months to ₹1 Cr ARR | **15** | **never** (stalls near ₹0.8 Cr) |
| Cash needed | **₹7.6 lakh** | ₹48 lakh by month 60 |

- One white-label deal (1,500 active DSAs, half using it) adds about ₹20 lakh ARR and saves only one month.
- **The spread is the story.** The base case is about as fast as cycle 7's Nilami base case (14 months). The slow case
  never gets there. Churn and parser margin decide which one happens.

### Pricing / metering must-have
- **Prepaid file credits, priced incl. GST, valid 12 months.** No monthly plan for small DSAs.
- **Meter by account.** ₹149 covers 2 applicants and up to 3 accounts × 12 months, plus ITR, GST and CIBIL. Each extra
  account is ₹39. "All applicants included" with no account cap lets a 6-account file eat the margin.
- Re-running the same file against an updated lender grid is free for 30 days.
- White-label at **₹99 per file or more**, with a ₹50,000 monthly minimum, not ₹75.
- No success fee on payouts. They arrive 30–90 days late and can be clawed back.
- The lender engine and grid library are the paid core. Plain statement reading should be the free hook (3 files a
  month), not the product. Charging for reading alone means a ₹20–60 price war.

### What would move the score
- **Up to 7:** 20 DSAs with direct codes at 5+ lenders each upload their grids and prepay 30+ file credits at ≥ ₹129,
  then use ≥ 8 files a month for two months. Or a mid-size aggregator signs a white-label at ≥ ₹99 for ≥ 1,000 DSAs. Or
  parsers cover the top 20 banks at ≥ 98% transaction accuracy for ≤ ₹40 a file.
- **Down to 5:** OneAndro or Ruconnect starts reading documents. Or Precisa or CypherZen adds lender grids. Or DSAs average
  fewer than 4 files a month, or churn runs above 8%.

---

## B. Entry Desk (customs brokers). **Score 6/10**

**Veto: No.** Per-job credits are tiny next to the broker's fee, and brokers are licensed and clustered. But the proposed
flat ₹45 barely covers the cost of a job at launch. The pool is borderline, and paid field sales would need a lot of cash.

### Volume check (better than the brief says)
- The CBIC time-release study counted **62,981 bills of entry and 69,533 shipping bills in the first week of January 2025**
  ([NTRS 2025, PIB](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/jun/doc2025620574401.pdf)).
- **That week covers only 15 major formations**: 4 seaports (Chennai, Kolkata, Mundra, Nhava Sheva), 6 air cargo complexes,
  3 ICDs (Tughlakabad, Ludhiana, Whitefield) and 2 land ports. It leaves out Kandla, Visakhapatnam, Tuticorin, Kochi,
  Mumbai port and most ICDs.
- So **69 lakh a year (× 52) is a floor for those 15 formations, not for India.** If they hold 70–85% of volume (my
  guess), India is about **80–100 lakh documents a year**.
- Mix: sea 30,509 and air 28,572 of the bills of entry. The study's other numbers move value, as shown below.

| NTRS 2025 figure | what it means for the price |
|---|---|
| AEO importers file **36%** of bills of entry | They are the large, clean-data importers. This supports leaving out 30–40% of imports |
| Single customs queries arise in **under 5%** of bills of entry | The penalty-avoidance story is weaker than pitched. The value is mostly the checker's time |
| **51%** of seaport bills of entry are amended | Most of these were filed in advance, so many amendments are data updates, not errors (my reading) |

### Price anchors
- **No broker publishes a fixed fee.** One service says CHA charges are "quoted on review of your specific case"
  ([StartupGrants India](https://www.startupgrantsindia.com/services/customs-clearance-cha-services/fees)). The ₹5,000–12,000
  per bill of entry is a secondary source (research file). My assumption is that routine SMB jobs in competitive ports run
  ₹2,000–5,000. ₹45 is 1–2% of that, so price is not the barrier.
- **The labour value:** a checker spends 30–60 minutes a job comparing documents and looking up codes (my assumption), at
  ₹150–250 an hour, so ₹75–250 a job. The price should track this time. Few jobs face a penalty to avoid.
- **Software spend:** brokers pay for job and filing software (CHA360, Live IMPEX; research file). I found **no published
  price** for document-reading software sold to Indian brokers. AI builders are arriving: StrideShip maps invoice PDFs
  to bill-of-entry formats for Indian CHAs ([F4](https://f4.fund/startups/strideship)). XEMI has a preview with ICEGATE
  filing and invoice-vs-checklist comparison ([XEMI](https://xemi-preview-9n7.pages.dev/solutions/cha/)). Cygnet sells
  "bill of entry automation" ([Cygnet](https://www.cygnet.one/products/bill-of-entry-automation/); it may target
  importers' tax reconciliation, unverified). Cargo Docket in Chennai has 50–249 staff and integrates with CargoWise
  ([Clutch](https://clutch.co/profile/cargo-docket)).
- **Broker count:** still unconfirmed. 4,000–5,000 per one commentary ([Basis Point](https://www.basispointinsight.com/Story/why-faceless-customs-is-failing-india-s-trade-system_e3e4836c0dbc.html));
  6,500 per FFFAI (research file). CBIC publishes no count that I could find.

### Variable cost per job (my model)
A job is about 10 pages (invoice, packing list, BL/AWB, certificate of origin) and about 12 invoice lines.

| item | launch ₹ | mature ₹ |
|---|---|---|
| Read 10 pages (vision model; cheap model later) | 15 | 4 |
| HS code and notification reasoning, all lines in one batch | 9 | 5 |
| Compare documents and build the checklist | 9 | 6 |
| Human QA (5% of jobs at launch, then 2%), WhatsApp, payments | 9 | 5 |
| **Total** | **~₹41** | **~₹20** |

- **Each extra invoice line adds about ₹0.7.** A 200-line invoice adds about ₹124. A flat ₹45 loses money on large jobs.
- **At a flat ₹45, launch gross margin is about 10%. It is about 55% once mature.**
- Fixed cost: ₹47.5k plus ₹40k a month. That covers a dated tariff and notification library (it changes every Budget), FTA
  origin rules, and a part-time ex-customs checker for QA.

### My bottom-up pool (100% share)
| view | inputs | pool |
|---|---|---|
| Floor | 69 lakh (15 formations only) × 55% needing reading × ₹40 realised | ₹15 Cr |
| Central | 85 lakh national × 55% × ₹45 | ₹21 Cr |
| National, my guess | 95 lakh × 60% × ₹45 | ₹26 Cr |
| Split price | bills of entry 45 lakh × 60% × ₹79, plus shipping bills 50 lakh × 50% × ₹35 | ₹30 Cr |
| Ceiling | 95 lakh × 100% × ₹45 list | ₹43 Cr |
| Seat check | 1,000 large brokers × ₹96k a year, plus 4,000 small × ₹24k | ₹19 Cr |

- **Verdict: about ₹15–30 Cr, centre about ₹21 Cr.** It clears ₹25 Cr only if imports are priced at ₹69–79 and volume is
  national. The volume is better than the brief said. The realised price and the reachable share are worse.
- Concentration is the hidden risk. If the top 10% of brokers handle more than half the jobs (my guess), they will build
  in-house or buy CargoWise-class tools. Then the SMB-broker pool is nearer ₹10–15 Cr.

### Unit economics
| metric | founder-led | paid field sales | slow |
|---|---|---|---|
| Net ARPU per broker | ₹3,000/month (~70 jobs at ~₹43) | ₹3,000 | ₹2,000 |
| Gross margin | 60% (with line metering) | 60% | 45% |
| CAC | ₹10k: cluster visits, association demos, free re-check of 20 past jobs | ₹20k | ₹30k |
| Churn | 2%/month (daily workflow, importer item memory) | 2% | 3% |
| Payback | **5.6 months** | 11 months | 33 months |
| LTV/CAC | **9.0** | 4.5 | 1.0 |
| Buyers for ₹1 Cr ARR | **~280 brokers** (4–7% of all licences), or ~2.5 lakh jobs (~3% of volume) | same | — |
| Months to ₹1 Cr ARR | **26** | 26 | never |
| Cash needed | **₹12.6 lakh** | ₹38 lakh | ₹1.4 Cr |

- **The CAC must stay founder-led or go through a channel**, such as broker associations or a filing-software import
  partnership. With paid field reps, the cash need triples.
- **A flat ₹45 at launch cost ruins it.** At 15% margin, payback is 44 months and cash need is ₹1.7 Cr.
- **Revenue timing risk.** Brokers will not pay for code suggestions they have to redo. Nivida has taken weeks to get from
  72% to 89% clean accuracy. Sell document-mismatch flags and the checklist first, because they can be precise early. Keep HS
  suggestions as advice until they are measured.

### Pricing / metering must-have
- **Prepaid job credits, metered by invoice lines.** Bill of entry ₹69 for up to 15 lines. Shipping bill ₹35 for up to 15
  lines. ₹2 per extra line. Bundles roll over. A flat ₹45 for every job does not work.
- Amendments and re-runs on the same job are free. The importer item memory is included, because it locks the broker in.
- The free hook is a re-check of the last 20 jobs. Price per job, not per seat, because there are few logos.

### What would move the score
- **Up to 7:** a CBIC figure or RTI reply shows ≥ 90 lakh documents a year nationally. Or 5 brokers prepay ≥ ₹3,000 a month
  for two months on live jobs. Or mismatch flags reach ≥ 95% precision on 200 real past jobs. Or a filing-software vendor
  agrees to import our file, which would keep CAC ≤ ₹10k.
- **Down to 5:** CHA360, Live IMPEX or a CargoWise reseller adds AI reading to its bundle. Or the cost per job stays above
  ₹30. Or the top 10% of brokers hold more than 60% of volume.

---

## C. Moolam Desk (document writers, Tamil Nadu then Karnataka). **Score 4/10**

**Veto: No, but close.** At ₹49, a 45-page old-deed pack costs more to read than it earns: LTV/CAC is 0.7. A higher price
would fix the unit, but nobody has shown that writers will pay it. The first state's pool is about ₹6 Cr.

### Price anchors
- **Writers' fees are prescribed by the government in Tamil Nadu.** The state's registration handbook tells citizens to
  complain "if fees are demanded more than the prescribed rate" ([TN handbook](https://tn.gov.in/rti/rti_tamil/proactive/ctax/handbook-registration.pdf)).
  A 2010 order set licence fees at ₹750 to grant and ₹300 to renew. It also revised fees for drafting deeds
  ([TN Gazette 2010](https://stationeryprinting.tn.gov.in/gazette\2010\17-III-1%28a%29.pdf)). I could not open the
  current drafting-fee table.
- **Market fees are higher, and paid in cash.** One property blog puts writers' fees for a sale deed at ₹3,000–15,000
  ([99land](https://www.99land.com/blog/stamp-duty-tamil-nadu-2026); commercial, unverified). ₹49 is 0.3–1.6% of that.
  **So the fee cap does not make ₹49 unaffordable.** It makes the market informal. Writers who charge above the cap
  will not want a GST invoice on the file, or a line item they must explain.
- **Software spend:** writers pay ₹3,595–9,000 **once** for typing tools (research file). There is no recurring software
  spend, and no deed-writer software with a published price. This is the "no proof the buyer pays software" pattern
  from cycles 2–4.

### Variable cost per pack (my model)
A pack is about 45 pages: 2–4 parent deeds (30 pages of old Tamil scans), the EC (10 pages; online ECs from 1975 are text, by my understanding),
patta/chitta, and ID papers.

| item | launch ₹ | mature ₹ |
|---|---|---|
| OCR on all 45 pages | 6 | 6 |
| Model structures 30 pages of Tamil OCR text (Tamil script takes many tokens) | 60 | 16 |
| Chain of title, cross-checks and flags | 22 | 12 |
| Tamil reviewer for poor typewriter and handwritten scans (30% of packs at launch, then 15%, 20 min each) | 30 | 15 |
| Payments | 1 | 1 |
| **Total** | **~₹119** | **~₹50** |

- **₹49 loses money at launch and breaks even at best when mature.**
- Fixed cost: ₹47.5k plus ₹30k a month for a Tamil reviewer and guideline-value data upkeep.

### My bottom-up pool (100% share)
| scope | inputs | pool |
|---|---|---|
| Tamil Nadu | 33.2 lakh documents × 60% via writers × 60% needing old papers × ₹49 | **₹5.9 Cr** |
| TN + Karnataka | 53 lakh (Karnataka 20 lakh is my guess) × 60% × 60% × ₹49 | ₹9.3 Cr |
| All India | 2.4 crore (guess) × 50% × 55% × ₹49 | ₹32 Cr |

- **Verdict: it does not clear ₹25 Cr for any product a solo founder can build in 6 weeks.** The all-India ₹32 Cr needs 8+
  languages, state-specific EC and deed formats, guideline values and return rules. It also needs writers to keep their
  role in states that are cutting them out: AP Seva Kendras, Karnataka paperless, and TN's STAR 3.0, with the full
  platform due January 2027.

### Unit economics
| metric | at ₹49 (as proposed) | repriced to ₹149 |
|---|---|---|
| Usage | ~14 documents a writer a month in TN (33.2 lakh × 60% ÷ ~12,000 writers; the writer count is my guess), ~8 needing reading | 6 packs a month (fewer at the higher price) |
| Net ARPU | ₹400/month | ₹900/month |
| Gross margin | 25% | 65% |
| CAC | ₹3,000: rep walks at sub-registrar office clusters | ₹3,500 |
| Churn | 5%/month | 6%/month |
| Payback | **30 months** | 6 months |
| LTV/CAC | **0.7** | 2.8 |
| Buyers for ₹1 Cr ARR | ~2,100 writers (about 15–25% of TN's writers) | ~930 writers |
| Months to ₹1 Cr ARR | 48 | 24 |
| Cash needed | **₹1.5 Cr** | ₹18 lakh |

- The ₹1,499 monthly plan needs 31 packs a month to beat per-pack pricing. Only the top 5–10% of offices do that much.
- ₹149 works on paper. But there is no anchor that shows a writer will pay ₹149 a document to software.

### Pricing / metering must-have
- **Price per pack by pages: ₹99 for up to 20 pages, then ₹4 a page.** Sell prepaid 50-pack credits, priced incl. GST.
- Drop the ₹1,499 monthly plan.
- The free hook is a quick EC + patta check. Let e-stamp centres resell packs at a 20–25% margin.

### What would move the score
- **Up to 5:** 20 TN writers prepay 50-pack credits at ≥ ₹99 and use ≥ 10 packs a month. Or OCR plus review costs ≤ ₹35 a
  pack on 100 real old deeds. Or a sourced TN writer count and median fee confirm the usage above.
- **Down to 3:** STAR 3.0 adds parent-document reading, or TN makes online DIY filing mandatory for more deed types. Or
  writers will pay no more than ₹49.

---

## Comparison (my model)

| idea | net ARPU | gross margin | CAC | payback | buyers for ₹1 Cr | months to ₹1 Cr | cash needed | my pool (100%) |
|---|---|---|---|---|---|---|---|---|
| A Lender-Fit | ₹700–1,000/DSA/mo | 55–70% (parsers decide) | ₹2.5–4k | 3.6–10 mo | ~830 DSAs (~90k files/yr) | 15 to never | ₹7.6–48 lakh | ₹15–30 Cr (centre ~₹22 Cr) |
| B Entry Desk | ₹2–3k/broker/mo | 45–60% with line metering; ~10% at a flat ₹45 | ₹10–30k | 5.6–33 mo | ~280 brokers (~2.5 lakh jobs/yr) | 26 to never | ₹12.6 lakh (founder-led) to ₹38 lakh (field reps) | ₹15–30 Cr (centre ~₹21 Cr) |
| C Moolam | ₹400–900/writer/mo | 25% at ₹49; 65% at ₹149 | ₹3–3.5k | 30 mo at ₹49 | ~930–2,100 writers | 24–48 | ₹18 lakh–1.5 Cr | TN ₹6 Cr; TN+KA ₹9 Cr; India ₹32 Cr (8+ builds) |

None of the three clearly clears ₹25 Cr on my numbers. A and B sit at the bar (centres ₹21–22 Cr). C clears it only as
an all-India product that cannot be built in 4–6 weeks.

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Lender-Fit File Desk | 6 | No: per-file credits are collectable (₹126 net is 0.6–2% of the payout per file worked) and payback is 3.6 months in the base case; but the pool is ₹15–30 Cr, not ₹45–60 Cr | Prepaid file credits incl. GST, metered by account (₹149 = 2 applicants and 3 accounts × 12 months + ITR/GST/CIBIL; ₹39 per extra account); bank parsers so cost stays ≤ ₹50 a file; white-label ≥ ₹99 with a minimum; reading-only is the free hook, the lender engine is the paid core; no success fee | Will DSAs with direct codes upload their lender grids and pay ₹126+ a file when Precisa reads an account for ₹59–85 ex-GST, CypherZen already shows bank-wise eligibility, and aggregator apps check free? Will small-DSA churn stay ≤ 6% (base: ₹1 Cr in 15 months; slow: never)? |
| B. Entry Desk | 6 | No: per-job credits are 1–2% of the broker's fee, brokers are licensed and clustered, and churn is low; but a flat ₹45 leaves ~10% margin at launch and the pool is ₹15–30 Cr | Prepaid job credits metered by invoice lines (bill of entry ₹69 and shipping bill ₹35 for up to 15 lines, ₹2 per extra line); free amendments, re-runs and importer item memory; founder-led or channel CAC ≤ ₹10k; mismatch flags first, HS suggestions as advice | What is the national document count, and how much of it is in the hands of large brokers and AEO importers (36% of bills of entry)? That decides whether the reachable pool is ₹10–15 Cr or ₹25–30 Cr. Can mismatch flags reach ≥ 95% precision in time to charge in months 3–6? |
| C. Moolam Desk | 4 | No, but close: at ₹49 a 45-page old-deed pack costs ~₹119 to read at launch (~₹50 mature), so LTV/CAC is 0.7; the TN pool is ~₹6 Cr | Price per pack by pages (₹99 for up to 20 pages, then ₹4 a page) as prepaid 50-pack credits incl. GST; drop the ₹1,499 monthly plan; free EC + patta check as the hook; e-stamp centres resell for a margin | Will cash-based, fee-capped TN writers prepay ≥ ₹99 a pack when they have only ever paid once for typing tools? And can a second and third state build come before STAR 3.0, Kaveri and AP Seva Kendras cut writers out? |
