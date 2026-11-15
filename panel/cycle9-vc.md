# Cycle 9, stage 1: VC screen (seed-stage partner lens)

**Reviewer:** partner at an Indian seed fund (Bharat consumer + SMB SaaS). **Date:** 2026-11-15.
**Lens and calibration:** the same as cycles 1–7. I score market size, why now, defensibility and the path to big. I ask whether I would write a ₹1–2 Cr pre-seed cheque after 3 months of traction. A 7 means "I'd seriously consider it once the 30-day evidence comes in." This is stage 1. Ideas averaging ≥6.0 across vc + redteam + cfo go to the full panel. I scored on merits, not to the gate.
**Method:** I read panel/CALIBRATION.md, panel/PANEL.md and research/cycle9-shortlist.md in full. I also read cycle9-dsa.md, cycle9-bigflow.md and cycle9-registration.md in full. I ran 10 web searches. Sources I added are listed at the end. Vendor pages are vendor claims; I did not test any product.

## The cycle in one table

| idea | inputs are public or already arrive | someone already pays for THIS job | money on the outcome | incumbent one feature away | realistic pool (my plan number) |
|---|---|---|---|---|---|
| A. Lender-Fit File Desk | **Arrive** (the borrower's own PDFs). But the lender grids are private and must be kept fresh by hand | **Yes for statement reading** (Precisa ₹70–100 an account). No proof for the policy-matching part | **Yes:** ₹10,000–40,000 payout per disbursed file | **Yes, several:** free aggregator apps (Ruloans already publishes per-lender FOIR to partners), a dozen statement analysers, DSA eligibility tools | Brief ₹45–60 Cr. I'd plan on ₹10–25 Cr, under price pressure |
| B. Entry Desk | **Arrive** (the importer sends them with every job). The rules library (tariff, notifications, FTA rules) is public | **Brokers are paid per job.** No proof they pay software for reading | **Yes:** duty, penalties, demurrage on a held container | **Partly:** broker software (Shipmnts says it already parses BE/SB files), small AI builders, global AI customs tools not yet in India | Brief ₹19–31 Cr. I'd plan on ₹15–25 Cr, with a credible path past it |
| C. Moolam Desk | **Arrive** (the client brings the old deeds) | **No proof at all.** Writers buy typing software once | Duty moves, but the writer's fee is capped | **Yes:** Verified.RealEstate (LandLens) and Landeed (Terra) already read TN deeds and ECs with AI; STAR 3.0 is a ₹564 Cr state AI build | Brief ₹35–52 Cr national. TN alone ₹7 Cr. I'd plan on ₹5–15 Cr |

**One idea reaches 6 from my lens (B). None reaches 7.** B is the closest to the Nivida shape this panel has seen since cycle 1. A has the biggest flow but the weakest moat. C rides a middleman the state is removing.

---

## A. Lender-Fit File Desk (eligibility and file desk for DSAs) — **Score 5/10**

**Why 5.**
- *Market and why now.* The flow is huge and real. Andromeda alone disbursed ₹1.08 lakh Cr in FY25. At Home First, connectors brought 77.6% of leads. The payout on each file is large (₹10,000–40,000). A ₹149 tool fee is small next to that. That is the good news.
- *The "why now" is weak.* Cheap LLM reading of scanned statements is the main new thing. But it is new for every competitor too. The RBI multi-lender rules (from 1 Nov 2025) press on borrower-facing aggregators, not on DSA back offices. DPDP duties from May 2027 add cost to anyone holding bank statements. Neither creates a buyer.
- *The field is crowded at every layer.*
  - Statement reading is a commodity. Precisa, ScoreMe, FinBox, Perfios, HyperVerge, Finuit, Arya.ai, AuthBridge and more sell it. Precisa already prices it at ₹70–100 an account and pitches DSAs directly. LLMs will push that price down, not up.
  - Eligibility for DSAs is already sold. Worthiness markets "credit score and loan eligibility checks for India's DSAs". CypherZen shows bank-wise eligibility. FOIR calculators are free.
  - Aggregators give it away. Ruloans' partner docs publish lender-by-lender policy (for one Piramal business loan, FOIR from 25% to 90%). So the aggregator already holds the grids and hands them to its DSAs for free, inside an app that also routes the file and pays out.
- *Defensibility is the policy grid, and the grid is the problem.* The only moat is a fresh, per-lender rule library. But the grids are private, change monthly and come by WhatsApp from lender sales managers. The DSA must upload them by hand. That is the calibration's "customer uploads private files by hand every month" failure. Aggregators get the same grids officially, for 275+ lenders.
- *Path to big.* It exists, but it runs through becoming an aggregator: owning lender codes, routing files and taking a payout cut. That is a sales-and-relationships business. Andromeda, Ruloans and others already own it. A pure tool sits between them and their DSAs and gets squeezed.

**Claims wrong or overstated.**
- **"Paid today" proves only the reading layer.** Precisa's price shows DSAs pay for statement reading. It says nothing about paying for multi-lender matching. Precisa's "1,000+ clients" are across all use cases; the DSA share is unknown.
- **The CypherZen anchor (~$1,049 a user a year) is unverified.** If true, it is ~₹87,000 a seat. That points to a few large DSA firms, not 50,000 small ones.
- **"50,000 file-making DSAs × ₹12,000 a year" overstates the paying base.** The brief's own maths gives Andromeda partners about 18 disbursed files a year each. At 1.5–2 files worked per disbursal, the median DSA works about 3 files a month. At ₹149 a file that is ~₹450 a month, not ₹1,000. The ₹1,499 plan fits DSAs doing 15+ files a month. My guess is 8,000–15,000 such firms. That gives ₹10–25 Cr at 100% share.
- **"Each free app covers only one aggregator's panel" understates them.** Ruconnect claims 275+ lenders. That is close to the whole market. The real gap is narrower: DSAs with several direct codes who do not route through an aggregator.
- **The file-view pool rests on two guesses stacked** (Andromeda = 15% of the channel; 1.5–2 files per disbursal). Treat ₹45–60 Cr as a ceiling.
- **Not raised in the brief:** many DSA agreements have confidentiality clauses on lender policy and on customer data. Uploading a lender's grid, or a borrower's statements, to a third-party tool may need the lender's consent under its outsourcing policy. This is a legal check, not a veto.

**Veto:** No. It pulls no bureau data, takes no Account Aggregator data, shows no borrower-facing "best lender" screen and has no lender contract. The DSA is the data fiduciary. We are the processor, hosted in India, with 90-day auto-delete. Get a lawyer's view on DSA-agreement confidentiality and lender outsourcing rules before launch.

**Must-have for MVP:**
- a reader for statements, ITRs, GST returns, salary slips and the CIBIL PDF that gets average balance, EMIs, bounces and income right in ≥95% of fields across the top 15 banks, including scans;
- EMI-to-tradeline matching against the CIBIL report;
- a per-lender rule engine with each grid dated ("grid as of 3 Nov"), loaded from the DSA's own grids, with a clear stale-grid warning;
- an output of eligible amount, reasons and document checklist per lender, ready in under 3 minutes;
- consent template, India hosting and auto-delete on day 1.

**Biggest open question:** will DSAs with direct codes upload and keep their lender grids fresh (and are they allowed to), and pay ₹149 a file when aggregators give eligibility free and Precisa reads statements at ₹70?

**30-day evidence.**
- *Raises the score (to 6):*
  - 20 DSAs with ≥3 direct lender codes and ≥15 files a month are found and interviewed;
  - ≥10 of them upload grids for ≥5 lenders, and ≥5 keep them updated for a month;
  - ≥5 pay ₹1,499 for month 2;
  - on 100 past files, the desk's top lender matches the lender that actually sanctioned in ≥70% of cases, and it catches ≥1 wrong routing per 10 files.
- *Lowers the score (to 3–4):*
  - DSAs say the aggregator app is enough;
  - DSA agreements bar sharing grids or files;
  - DSAs will not pay more than ₹50 a file;
  - an aggregator adds document upload to its free app.

---

## B. Entry Desk (document reader and entry checklist for customs brokers) — **Score 6/10**

**Why 6.**
- *The shape is right.* The documents arrive with every job; the importer sends them to the broker anyway. The rules are public: tariff, CBIC notifications, FTA origin rules, other-agency rules. The reading is heavy: 3–5 documents compared line by line, many times a day. A licensed professional is paid per job and signs. Pricing per job is natural. This is the nearest thing to the Nivida shape this panel has seen since cycle 1.
- *There is a real "why now".*
  - ICEGATE 2.0 became the only portal in April 2026, when the legacy portal was retired. Every broker's workflow was touched this year.
  - SWIFT 2.0 now links other-agency documents to the bill of entry by IRN.
  - CBIC is building an AI "Customs 2.0" platform for its own risk checks (reported, not live). Better risk checks on the officer's side make the broker's own pre-check worth more.
  - New FTAs (EFTA in force since Oct 2025, UK signed in 2025) add origin claims that brokers get wrong.
  - A search extract says post-clearance voluntary revision of entries started from 1 Nov 2025. If true, a "re-check your last 20 BoEs" scan has a real use: fix errors before an audit finds them.
- *Defensibility is moderate.* It comes from three things: a dated library of tariff rates and notifications that changes every Budget, a per-importer item memory (same item, same code, every time) that builds switching cost, and output in the broker software's import format.
- *Path to big.* It is the best of the three. India imports about $700 billion of goods a year. From the broker desk, it can grow into importer-facing FTA savings, duty-drawback and RoDTEP tracking, post-clearance audit and export refund tracking (the cycle-2 Niryat Ledger work). Global AI customs firms (KlearNow and others) show the category can raise money. No one owns it in India yet.
- *Why not 7.*
  - **The pool is borderline (₹19–31 Cr) and the volume is one week × 52.** It is not yet checked against a CBIC annual count.
  - **No proof brokers pay software for reading.** They pay for filing and billing software (CHA360, Live IMPEX, Shipmnts). Those prices were not checked.
  - **The workflow owner is one feature away.** Shipmnts sells to CHAs and says it parses shipping-bill and bill-of-entry files. StrideShip builds custom AI for CHAs. Cargo Docket (Chennai) automates logistics documents. Any of them can add invoice reading with an LLM.
  - **A free stack covers part of the job.** A chatbot can pull invoice fields and suggest an HS code. CIP gives duty and other-agency rules once the code is known. Vatayan offers a free HS finder. The paid value is the cross-document check at volume, the importer memory and the export file, not the reading alone.
  - **Accuracy carries liability.** A wrong code or a missed notification means penalties. The broker has a due-diligence duty under the broker regulations. The product must cite its sources and must not ship below a 95% field-accuracy gate.

**Claims wrong or overstated.**
- **"≈69 lakh documents a year" is a one-week extrapolation.** The NTRS week is a sample. Not every document goes through a third-party broker: IEC holders can self-file, and large importers often have in-house teams. Many shipping bills are simple repeats by the same exporter. The share that needs real reading is smaller than 69 lakh.
- **"₹5,000–12,000 per BoE" is from a payments firm's blog.** It likely bundles handling and transport. The core agency fee on a routine BoE in a competitive port is often lower. The ₹45 price still looks small next to it, but the "under 1%" ratio is optimistic.
- **"No dominant incumbent" is true. "Early AI builders" understates the field.** Shipmnts (sells customs features to CHAs), StrideShip, Cargo Docket, XEMI, Cusbuzz (an "AI-enabled customs duties app") and free HS finders are all here at the idea stage. Global tools (KlearNow, Magaya, iCustoms, DeepCognition PaperEntry, Nanonets bill-of-entry OCR) do this job in other countries today.
- **"Charging per job makes the pool independent of the broker count" is only half true.** Per-job revenue still needs brokers to adopt. Volume is concentrated in large firms that may build in-house.
- **"Broker count 4,000–6,500" is unconfirmed.** The FFFAI figure may include freight forwarders.

**Veto:** No. The broker holds the licence, checks, signs and files. We never file and never store an ICEGATE login or signing key. Invoices are mostly commercial data. Sign a processor contract and host in India. Every flag must cite the notification or rule it comes from, and the pack must say "checklist for the broker, not a classification ruling".

**Must-have for MVP:**
- intake by email or upload of invoice, packing list, bill of lading or air waybill and certificate of origin (PDF, scan or Excel);
- line-by-line extraction and cross-document mismatch flags (quantity, value, weight, consignee, marks, currency, Incoterms);
- an HS code suggestion with reasons, shown next to the codes this importer used before;
- duty with notification serial numbers (basic duty, social welfare surcharge, IGST, anti-dumping, safeguard) from a dated library updated at every Budget and notification;
- FTA origin check and other-agency flags (FSSAI, BIS, plant quarantine, WPC);
- export in the format the broker's filing software imports;
- ≥95% field accuracy on 200 real past BoEs before charging.

**Biggest open question:** will brokers pay ₹45 a job for reading and checking when repeat importers make most jobs easy, and their filing-software vendor (Shipmnts, CHA360, Live IMPEX) can add the same feature?

**30-day evidence.**
- *Raises the score (to 7):*
  - 10 brokers at JNPT, Chennai and Mundra run their last 20 BoEs through it, and it finds ≥1 material flag per 10 jobs (wrong code, missed exemption, document mismatch);
  - field accuracy is ≥95%;
  - ≥5 brokers pay ₹2,999 for month 2;
  - one filing-software vendor agrees to take our import file;
  - a CBIC annual report or RTI confirms ≥60 lakh BoE + SB a year, with a known share filed by third-party brokers.
- *Lowers the score (to 4):*
  - brokers say a clerk does this in 10 minutes;
  - repeat items are >70% of jobs;
  - a filing-software vendor ships AI reading inside its existing price;
  - the CBIC count comes in under 40 lakh.

---

## C. Moolam Desk (old-deed reader and registration pre-check for document writers, TN then KA) — **Score 4/10**

**Why 4.**
- *The flow is big and the reading is hard.* TN registered 33 lakh documents in 2023-24. Old Tamil and Kannada deeds on stamp paper are hard to read by machine. That part is genuine.
- *The "why now" points the wrong way.*
  - TN's STAR 3.0 is a ₹564 Cr project due by January 2027. It promises real-time land-record checks, AI anomaly and fraud detection, Aadhaar checks and e-signatures.
  - First sales of plots and flats must now be registered online in TN. Mortgage, settlement, release, partition and revocation deeds are being added to digital registration.
  - Karnataka is going faceless and paperless (Kaveri-3). AP planned Seva Kendras. Maharashtra cut out its leave-and-licence service providers.
  - The state is building the pre-check itself and moving the citizen past the writer.
- *No proof the buyer pays.* Writers buy Tamil typing software once (₹3,595–9,000). Fees are capped by rule in several states (TN even fixes ₹100 per measurement statement). The business is cash-based. I found no deed-writer software with a price or a customer count. This is the same gap that sank cycles 2–3.
- *Funded tools already read TN deeds with AI.* Verified.RealEstate (Chennai) sells LandLens. It auto-fetches the EC, runs 30 checks and publishes "how AI reads Tamil Nadu land records: from scanned deed to structured title chain". Landeed (≈₹100 Cr raised) launched Terra in June 2026 for title checks at lenders, and sells TN deed and EC copies and guideline values. Both sell to buyers and lenders today. A "writer plan" is one feature away for either.
- *Path to big.* Weak. It needs 4–5 separate state builds, each with its own language, forms and rules, to clear ₹25 Cr. Each state is shrinking the writer's role. The property-data layer it could grow into is where Landeed already is.

**Claims wrong or overstated.**
- **"No free tool reads the old papers" is true, but it misses the paid ones.** LandLens and Landeed already read TN parent deeds and ECs with AI. The brief lists Landeed only as a citizen-facing fixed-fee service.
- **"Chain of ownership" is not the writer's job.** The writer copies the schedule of property and the earlier document number into the new deed. Title and chain checks belong to the buyer's advocate or the lender, which is where Landeed sells. So the heaviest reading has value for a different buyer.
- **The state may hold the parent document already.** TN offers EC search by earlier document number, and registered deeds have been digitised for decades. STAR 3.0 could fill the schedule from the earlier document number by itself. This is my inference, not a confirmed plan, but it is the "free government tool one feature away" risk.
- **"60% via writers × 60% needing old papers" are two generous guesses** on top of a guessed 2.4 crore national count. TN volume fell 3.44% in 2023-24. Mortgage, release and cancellation deeds need little reading.
- **"Flags what is likely to get the document returned"** needs return-reason data from sub-registrar offices. That data is not public.
- **"AP 1.5–2 lakh writers" is self-described** and not a count of offices that could pay. Karnataka's 4,000 is the only floor.
- **₹1,499 a month is ~₹18,000 a year.** The only proof of spend is a one-time ₹3,595–9,000 typing tool.

**Veto:** No, but it is close to a commercial veto. The legal design is clean: the licensed writer drafts, signs and files; we store no portal login; we mask Aadhaar and act as processor. The commercial risk is that the state is removing the step we serve. I would not fund it before TN confirms the writer stays in the loop under STAR 3.0.

**Must-have for MVP:**
- Tamil OCR on old stamp-paper, typewritten and handwritten deeds that gets schedule fields right ≥95% of the time (survey and subdivision number, extent, boundaries, village, earlier document number);
- EC and patta reading with a match against the deed;
- name matching against ID papers, with Aadhaar masked and never stored;
- guideline value and duty by village and survey number;
- a paste-ready sheet for the STAR 3.0 form;
- it must work from a phone photo at the sub-registrar office gate, in Tamil, with UPI prepaid packs.

**Biggest open question:** will cash-based, fee-capped writers prepay for software at all, and will they still sit in the TN flow once STAR 3.0 is complete in 2027?

**30-day evidence.**
- *Raises the score (to 5–6):*
  - 20 writer interviews at two sub-registrar office clusters show a median of ≥40 documents a month that need parent-deed reading;
  - ≥10 writers prepay a ₹4,900 pack;
  - OCR is ≥95% on 100 real deeds, including pre-1990 ones;
  - writers say it saves ≥30 minutes a document;
  - the TN registration department confirms writers keep a login role under STAR 3.0.
- *Lowers the score (to 2–3):*
  - writers say copying the schedule takes 10 minutes;
  - fewer than 3 pay;
  - Landeed or Verified.RealEstate launch a professional plan;
  - STAR 3.0 fills the schedule from the earlier document number.

---

## Ranking from the VC chair

1. **Entry Desk (6).** The best shape since Nivida: documents that arrive, a public rules library, heavy cross-document checks, a licensed professional paid per job, and a real path to a large trade-compliance company. It falls short of 7 on a borderline, extrapolated pool, no proof brokers pay for reading, and broker software that can add the feature. Worth the full panel if the other two stage-1 scores agree. The 30-day test is cheap: re-check 20 past BoEs at 10 brokers.
2. **Lender-Fit File Desk (5).** The biggest flow and real payer proof for the reading layer. But the reading is a commodity, aggregators give eligibility away with the grids already inside, and the moat depends on private grids that DSAs must upload each month.
3. **Moolam Desk (4).** Hard, real reading, but no buyer who pays, a state building the same checks, funded AI title readers in TN already, and a state-by-state build for a ₹7 Cr first state.

For the next research brief (if B fails the full panel): the strongest signal this cycle is a licensed professional with high job volume whose rules are public and change often (tariff, notifications), where the documents arrive with every job. Look for neighbours of that shape: duty drawback and RoDTEP claims, FTA origin certificates for exporters, other-agency import clearances (FSSAI, BIS, plant quarantine).

## Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Lender-Fit File Desk | 5 | No (no bureau pulls, no AA data, no borrower-facing ranking, no lender contract; check DSA-agreement confidentiality and lender outsourcing rules) | ≥95%-accurate reader for statements, ITR, GST, salary slips and CIBIL PDF (EMIs, bounces, average balance, tradeline match); dated per-lender rule engine from the DSA's own grids with stale-grid warning; eligible amount, reasons and checklist per lender in <3 min; consent, India hosting, auto-delete | Will DSAs with direct codes upload and keep lender grids fresh (and may they), and pay ₹149 a file when aggregators give eligibility free (Ruloans already publishes per-lender FOIR) and Precisa reads statements at ₹70? |
| B. Entry Desk | 6 | No (broker signs and files; no ICEGATE login or key stored; every flag cites its rule; "checklist, not a ruling") | Email intake of invoice, packing list, BL/AWB and COO; line-level cross-document mismatch flags; HS suggestion with reasons and the importer's past codes; duty with notification serials from a dated library; FTA origin and other-agency flags; export to the broker's filing software; ≥95% accuracy on 200 past BoEs before charging | Will brokers pay ₹45 a job when repeat importers make most jobs easy and their filing-software vendor (Shipmnts already parses BE/SB) can add AI reading, and does a CBIC annual count confirm ≥60 lakh third-party-broker documents? |
| C. Moolam Desk | 4 | No (writer drafts, signs, files; no stored logins; Aadhaar masked), but close to a commercial veto: the state is removing the writer step | Tamil OCR ≥95% on old deed schedule fields; EC and patta match; ID name match; guideline value and duty by survey number; paste-ready STAR 3.0 sheet; phone photo at the SRO gate, Tamil UI, UPI prepaid packs | Will cash-based, fee-capped writers prepay for software at all, and will they still be in the TN flow once STAR 3.0 is complete in 2027, with Landeed and Verified.RealEstate already reading TN deeds with AI? |

### Sources I added (accessed 2026-11-15)
- Lender-Fit File Desk:
  - [Ruloans partner docs: Piramal business loan policy, FOIR 25%–90%](https://docs.ruloans.com/b2b/webapp/loans/business-loan/piramal-ubl) (aggregator publishes per-lender policy to its DSAs)
  - [Ruconnect app listing](https://appgoblin.info/apps/com.ruloanss)
  - [Worthiness: credit score and loan eligibility checks for DSAs (GetApp)](https://www.getapp.com/all-software/a/worthiness/)
  - [Sigma Tech FOIR eligibility calculator](https://sigmatechind.pages.dev/banking/eligibility/)
  - [Maktech DSA loan management software (GoodFirms)](https://www.goodfirms.co/software/dsa-loan-management-software), [LeadSquared LOS with DSA module](https://www.leadsquared.com/loan-origination-software/)
  - [Precisa pay-per-use listing (SoftwareSuggest)](https://www.softwaresuggest.com/precisa)
  - Statement analysers: [HyperVerge comparison 2026](https://hyperverge.co/blog/bank-statement-analysis-software/), [FinBox guide](https://research.finbox.in/blog/bank-statement-analyser-india-2/), [Finuit launch](https://techintelpro.com/news/finance/banking/finuit-launches-ai-bank-statement-analyzer-for-lenders), [Arya.ai](https://arya.ai/apex-apis/bank-statement-analyser), [ScoreMe listing](https://softwarereview.com/s/bank-statement-analyser), [AuthBridge](https://authbridge.com/blog/bank-statement-analysis-for-digital-lenders/)
- Entry Desk:
  - [Shipmnts customs product for CHAs](https://shipmnts.com/products/customs), [Shipmnts blog on AI customs and ICEGATE](https://blog.shipmnts.com/ai-customs-clearance-ace-2-icegate-freight-forwarders), [Shipmnts blog on AI for BLs, AWBs and customs entries](https://blog.shipmnts.com/generative-ai-freight-documentation-automation)
  - [StrideShip (F4 Fund)](https://f4.fund/startups/strideship), [Cargo Docket (Clutch)](https://clutch.co/profile/cargo-docket), [XEMI document intelligence preview](https://xemi-preview-9n7.pages.dev/platform/document-intelligence/), [Cusbuzz AI customs duties app (ThePrint)](https://theprint.in/ani-press-releases/cusbuzz-launches-indias-first-ai-enabled-customs-duties-app-to-revolutionize-the-exim-industry/2006959), [Vatayan free ITC-HS finder](https://vatayan.pages.dev/about.html)
  - Global tools: [KlearNow AI document capture](https://klearnow.ai/ai-based-customs-document-capture/), [DeepCognition customs entry automation](https://deepcognition.ai/customs-entry-automation/), [iCustoms HS code extraction](https://www.icustoms.ai/blogs/hs-code-extraction-software/), [KlearStack bill-of-entry OCR guide](https://klearstack.com/blogs/bill-of-entry-ocr-automation-guide)
  - ICEGATE and CBIC: [ICEGATE 2.0 guide, legacy portal retired April 2026 (secondary)](https://www.legalraasta.com/blog/icegate), [Taxscan: CBIC may launch AI "Customs 2.0"](https://www.taxscan.in/top-stories/cbic-may-launch-new-integrated-digital-system-to-cut-customs-clearance-time-1436715), [Customs 2.0 April 2026 (vendor blog)](https://oneunionsolutions.com/blog/indias-customs-2-0-is-coming-in-april-2026-are-you-ready-for-paperless-trade/), [ICEGATE advisory on LPCO upload under SWIFT 2.0](https://a2ztaxcorp.net/cbics-icegate-advisory-issued-on-upload-of-lpcos-under-swift-2-0-for-noc-processing/), [ICEGATE–LPMS integration](https://indianinfrastructure.com/2026/02/12/cbic-launches-icegate-lpms-integration-at-agartala/)
  - The post-clearance voluntary revision regulations (from 1 Nov 2025) came from a search extract; I did not open the source page.
  - No CBIC annual BoE/SB count was found; the PIB NTRS week sample stays the only volume source.
- Moolam Desk:
  - [Verified.RealEstate: how AI reads Tamil Nadu land records](https://corporate.verified.realestate/insights/how-ai-reads-tamil-nadu-land-records), [LandLens home](https://www.verified.realestate/landlens), [LandLens FAQ](https://verified.realestate/landlens/faq)
  - [Landeed AI Property Analyzer (Adgully)](https://www.adgully.com/landeed-unveils-india-s-first-ai-property-analyzer-141889.html), [Landeed home](https://www.landeed.com/home) (Terra, June 2026, from a search extract)
  - [STAR 3.0: ₹564 Cr AI platform by January 2027 (Hindusthan Samachar)](https://english.hindusthansamachar.in//Encyc/2026/6/8/TN-to-launch-AI-powered-Star-.php), [TN 11 registration reforms, EC search by earlier document number (DT Next)](https://www.dtnext.in/news/tamilnadu/tn-implements-11-key-reforms-in-registration-department-heres-what-you-need-to-know), [TN mandatory online first-sale registration (FPJ)](https://www.freepressjournal.in/india/tamil-nadu-makes-online-presence-less-registration-mandatory-for-first-sale-of-plots-and-flats-under-star-30), [STAR 3.0 faceless and paperless (DT Next)](https://www.dtnext.in/news/tamilnadu/star-30-to-make-deed-registration-faceless-paperless)
  - [TN software for citizens to prepare documents (Asianet)](https://newsable.asianetnews.com/south/tamil-nadu-government-registration-paper), [TN stamps and registration policy note 2021-22 (writers' licence rule fees)](https://cms.tn.gov.in/cms_migrated/document/docfiles/stamps_regn_e_pn_2021_22.pdf)
  - [Tamil typing tools, price on request (Techjockey)](https://www.techjockey.com/detail/tamil-typing)
- Not confirmed this session: a CBIC annual BoE/SB count; CHA360 and Live IMPEX prices; whether Andromeda's OneAndro reads uploaded documents; the DSA headcount; any deed-writer software with a price.
