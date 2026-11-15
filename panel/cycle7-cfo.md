# Cycle 7 stage 1: CFO / unit economics (2026-11-15)

**Panelist:** unit-economics and pricing analyst. Same persona and calibration as cycles 1–6. I am one of three stage-1 screeners, with vc and redteam. An idea needs a ≥ 6.0 average with no veto to reach the full panel.

**What I check for each idea:**
- price anchors, and whether the price is collectable;
- variable cost (OCR and AI reading per document, storage, people) and fixed cost;
- CAC by channel, and churn;
- payback, buyers needed for ₹1 Cr ARR, months to get there, and cash needed.

**Inputs:**
- 10 new web searches plus 3 page reads (one returned 403). Sources are cited inline.
- Carried from earlier cycles:
  - WhatsApp utility message ₹0.115.
  - Razorpay 2.36%.
  - LLM $3/$15 per 1M tokens (₹88/$); cloud OCR about $1.5 per 1,000 pages.
  - Fixed cost ₹47.5k/month, not counting founder pay.
- Prices are ex-GST, because every buyer is a business.

**Assumptions:** every CAC, churn, ramp, mix, usage and pool-share figure below is mine, not data. I mark sourced numbers with a link.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle7.py`. It prices each document read, then runs a monthly cohort model (revenue from month 3, linear ramp of new buyers, monthly churn, CAC paid up front).

---

## A. Nilami Desk (bank-auction diligence packs for advisers). **Score 6/10**

**Veto: No.** Prepaid pack credits are collectable. Each pack costs about ₹90 to make. Payback is under 3 months. The problem is the size of the pool, not the unit.

### Price anchors
- **Per-property human help is proven.** CityAir's auction listings offer ₹4,999 document review and ₹14,999 legal summary + bid support (research file). But CityAir's own pricing page now shows only a free tier, a pay-per-search IGR tier and a "custom" Pro tier ([CityAir pricing](https://cityair.in/pricing.html)). So the ₹4,999 offer is a listing add-on, not a headline product.
- **Lawyers cost more.** Vendor guides put title verification at ₹15,000–25,000 and tell buyers to budget ₹50,000–1,50,000 for legal fees ([Vault Proptech](https://www.vaultproptech.com/blogs/how-online-bank-property-e-auctions-work-2026-guide); vendor blogs, unverified).
- **Auction buyers do pay memberships.** A vehicle-auction club charges ₹9,999 a year ([SAMIL BidClub](https://stagesamilnew.cartradeexchange.com/our-services/bidclub-services)). Auction Bazaar still hides its prices ([Gumroad](https://auctionbazaar.gumroad.com/l/membership)).
- **The money at stake is large.** PSB winning bids average about ₹86 lakh (₹15,731 Cr ÷ 18,361 wins, computed from the research file). EMD at 10% is about ₹8.6 lakh. A ₹600–1,000 pack is about 0.1% of the EMD.
- **No proof yet that advisers buy software.** They sell human help. A professional's fee is not proof they will pay software.

**Verdict on price:** a pack at ₹500–1,000 is 5–20% of the ₹4,999 the adviser resells. That is collectable. A flat ₹299 overage is too cheap for ₹2 Cr+ lots.

### Variable cost per full pack (my model)
| item | ₹ |
|---|---|
| OCR + vision reading of ~30 pages (notice 4, EC 20, court search 6) | 32 |
| Checklist, red flags, all-in bid and letterhead pack (one reasoning pass) | 18 |
| Human fix for noisy Hindi/regional notices (15% of packs × 20 min) | 20 |
| WhatsApp + Razorpay | 20 |
| **Total** | **~₹90** |

- **Lot-memory corpus is a fixed cost.** Reading ~2.5 lakh lender notices a year (3 pages each, cheap model) costs about **₹22k a month**. My fixed cost for Nilami is ₹72.5k a month, not ₹47.5k.
- Gross margin is about 85% at ₹700 net per pack.

### The pool is smaller than the brief says
The brief's ₹20–40 Cr assumes one paid pack per auction. But about 85% of PSB auctions fail, and many have no bidder. Nobody buys a pack on a lot nobody bids on.

My bottom-up estimate (all assumptions except the PSB count):
- Winning property sales a year: PSB 18,361 (sourced) plus private banks, HFCs, NBFCs and ARCs at 1–3× that → **40,000–70,000**.
- Lots checked seriously per win (other bidders, lots dropped after a look): **3–6** → 1.2–4.2 lakh checks.
- Share that pays for a pack rather than DIY or free help: **30–50%**.
- **Paid packs: ~36,000–2,10,000 a year. Pool at ₹700: ₹2.5–15 Cr.** The middle (~1 lakh packs, ₹7 Cr) sits in the panel's "too small" band.
- A top-down check agrees. If 40% of 40–55k winners pay a human ₹15k, human spend is ₹24–33 Cr. Software at 10–30% of that is ₹3–10 Cr.

### Unit economics
| metric | value |
|---|---|
| Net ARPU per adviser | 7 packs/month × ₹700 = **₹4,900/month** (usage is my assumption) |
| Investor buyer | 1.3 packs once, ₹975 net each; mostly one-off |
| CAC | Adviser ₹10k (base) to ₹15k (slow): outbound to Justdial/Maps listings, DRT bar meetings, 5 free packs. Investor ₹400–600 via YouTube/Telegram |
| Churn | Adviser 5%/month (base), 7% (slow). Usage is lumpy |
| Payback | Adviser ~2.5 months (₹10k ÷ ₹4,018 contribution) |
| LTV/CAC | ~8 (adviser) |
| Buyers for ₹1 Cr ARR | **~140 advisers** plus ~200 investor buyers a month (base). That is ~15,000 packs a year, or **7–40% of my paid-pack pool** |
| Months to ₹1 Cr ARR | **14** (base) to **49** (slow) |
| Cash needed | **₹4 lakh** (base) to **₹11 lakh** (slow) |

### Pricing / metering must-have
- **Prepaid pack credits, not a monthly plan.** Adviser usage is lumpy, so a monthly plan churns. Credits stay valid for 12 months.
- **Price by reserve band, because value scales with the lot:** ₹599 below ₹50 lakh, ₹999 for ₹50 lakh–2 Cr, ₹2,499 above ₹2 Cr. Investors pay a single pack at ₹999–1,499.
- **Meter pages:** a pack covers 40 pages of EC and court PDFs; each page after that is ₹5. This keeps a 300-page EC from eating the margin.
- **Make screening near-free:** 20 screens a month free, then ₹49. A screen covers deadlines, possession, dues and lot history, without the EC and court reading. The watchlist and lot memory are free too, which locks the adviser in.
- White-label is included. Do not sell any "% of reserve" service; that is brokerage.

### What would move the score
- **Up to 7:** 10 advisers pre-buy 10-pack credits at ≥ ₹600 a pack and use ≥ 7 a month for two months. Or a sourced count of ≥ 50,000 paid diligence jobs a year, or of ≥ 1,500 active auction advisers. Or private-lender (HFC/NBFC/ARC) sale volume sourced at ≥ 2× the PSB volume.
- **Down to 5:** advisers average fewer than 3 packs a month. Or more than 30% of Hindi/regional notices need over 20 minutes of human fixing. Or CityAir, Landeed or an aggregator adds an AI summary at ₹299 or less.

---

## B. Nozzle Desk (legal-metrology and licence desk for fuel stations). **Score 4/10**

**Veto: No.** An annual prepaid fee per outlet is collectable, and AI cost is tiny (~₹11 per station a year). But the job is small, the channel is new, and the GATC pool is a fraction of the headline.

### Price anchors and what they really mean
- **The ₹5,000 per nozzle GATC fee is real.** The amendment of 24 May 2026 added petrol, diesel, CNG, LPG, LNG and hydrogen dispensers to GATC scope (categories 18 → 23). Fees are ₹5,000 per petrol/diesel nozzle and ₹10,000 per CNG/LPG/LNG/hydrogen nozzle ([TeamLease RegTech](https://teamleaseregtech.com/updates/article/56264/doca-legal-metrology-rules-amended-to-expand-verification-of-fuel-disp); [Angel One](https://www.angelone.in/news/economy/government-expands-fuel-dispenser-verification-rules-to-cover-cng-lng-and-hydrogen-pumps-amid-clean-energy-push)).
- **But it is the fee paid to the test centre, not a software anchor.** It is also not clearly mandatory. The stated aim is to free state LM departments for enforcement. Nothing I found says the states stop verifying dispensers. Delhi's older state schedule charges **₹1,000 per pump** ([Delhi W&M fees](https://weightnmeasures.delhi.gov.in/sites/default/files/inline-files/fee_of_deptt.pdf)). A dealer will not choose ₹30,000 at a GATC over a few thousand at the state unless the state withdraws. So "~₹300 Cr if every nozzle goes to a GATC" is the ceiling, not the base.
- **GATC supply is thin and new.** The latest application window ran 17–31 Aug 2026 ([Angel One](https://www.angelone.in/news/economy/government-expands-fuel-dispenser-verification-rules-to-cover-cng-lng-and-hydrogen-pumps-amid-clean-energy-push)). The 51 entries span 23 categories. I found no count of GATCs that verify fuel dispensers.
- **The tracking job is small.** All nozzles are usually stamped in one visit a year (my assumption). PESO, fire NOC and consent run for several years; trade licence is yearly. That is about 4 dated events a year per outlet. A calendar does most of it.
- **The kill check on OMC apps is still open.** No OMC dealer app that tracks licences turned up in one search. The only tracker I found is a generic PNGRB checklist app ([Clappia](https://www.clappia.com/blog/pngrb-checklist-guide-for-petrol-auto-lpg-and-cng-outlets)). My understanding (unverified) is that OMC inspections already check the stamping certificate. If so, dealers already get a free reminder.

### Unit economics
| metric | value |
|---|---|
| List price | Dealer ₹499/outlet/month (₹6,000/yr); GATC ₹100 per recorded verification |
| Realistic dealer WTP | **₹1,500–2,400/yr** (my estimate) for ~4 dates a year, given the free reminders |
| GATC metered pool | 6 lakh nozzles × ₹100 = **₹6 Cr at 100% GATC take-up**. At 20% take-up, ₹1.2 Cr. Each GATC with 5,000 nozzles a year pays us ₹5 lakh |
| Dealer pool | 1 lakh outlets × ₹2,000 = **₹20 Cr at 100% share** (not ₹60 Cr) |
| Blended net ARPU | ₹250/station/month (base), ₹167 (slow) |
| CAC | ₹1,500 per station if a GATC onboards its own stations; ₹3,000+ by direct dealer calls. Most dealers run one outlet |
| Churn | 2.5–3%/month |
| Payback | ~7 months via GATC; ~21 months direct at ₹167 |
| Buyers for ₹1 Cr ARR | **~3,400–5,000 stations**, or 1 lakh metered verifications a year |
| Months to ₹1 Cr ARR | **26** (base: 250 stations added a month through GATCs) to **>60** (slow) |
| Cash needed | **₹15 lakh** (base) to **₹55 lakh** (slow) |

### Pricing / metering must-have
- **The GATC pays, metered per nozzle verified (₹100), with the recall engine included.** The dealer view is free. It is the GATC's sales tool.
- Multi-outlet dealers and CNG distributors pay ₹1,999 per outlet per year, prepaid. Drop the ₹499/month single-outlet plan.
- No revenue plan should depend on the state LM departments withdrawing.

### What would move the score
- **Up to 5–6:** ≥ 10 GATCs are shown verifying fuel dispensers, and 2 sign metered contracts. Or a state stops verifying dispensers itself, forcing GATC use. Or 3 multi-outlet groups prepay.
- **Down to 3:** OMC inspections or dealer apps already track stamping validity. Or the central eMaap portal shows each certificate's due date.

---

## C. Protsahan Desk (state-incentive claim book for subsidy consultants and CAs). **Score 5/10**

**Veto: No.** An annual prepaid fee per unit is collectable, and churn should be low over 5–10-year ledgers. But the pool is ₹5–7.5 Cr at a realistic price (₹8–12 Cr only if ₹3,999 sticks), and ₹3,999 is too much for small claims.

### Price anchors and claim values
- **Average claims are modest.** Ahmedabad district paid ₹62.83 Cr of interest subsidy to 3,283 units, or about **₹1.9 lakh per unit** ([Lokmat Times](https://www.lokmattimes.com/national/3283-msme-units-in-ahmedabad-granted-rs-6283-crore-interest-subsidy-gujarat-govt/amp)). The October release averaged ₹4.0 lakh per MSME and ₹8.1 lakh per textile unit (computed from the research file).
- **Consultant fees on those claims:** at 1–7%, a consultant earns ₹2,000–28,000 per unit a year. On a ₹1.9 lakh claim at 2–3%, that is ₹4,000–6,000. **₹3,999 would take most of that consultant's fee.** That is not collectable for small units.
- **The inflow of new ledgers is modest.** The same Assembly reply counts 2,844 new MSME units in Gujarat in 2025 (single source). If each unit claims for 5–10 years, Gujarat holds about 15–30k live ledgers. That matches the 14,853 units in one release.
- **Cash timing:** 10% of each SGST claim is held until the Final Eligibility Certificate ([draft SGST guideline](https://ic.gujarat.gov.in/documents/commondoc/2023/Draft%20SGST%20Guideline.pdf)). Payment is half-yearly. A success fee would wait 6–12 months. Do not charge one.
- **No software spend found.** The substitute is the consultant's Excel sheet. Net SGST from GSTR-3B is a simple formula. The value is in caps, windows and ageing across 50+ clients, not in the arithmetic.

### Unit economics
| metric | value |
|---|---|
| Variable cost per unit | ~₹380 a year (4 claim packs, bank-certificate reading, support, payments) + ~₹165 to onboard each unit's sanction letter and history |
| Blended net ARPU | **₹2,500/unit/yr** at the banded price below (₹3,999 list is unrealistic for the median unit) |
| Pool | Gujarat 15–25k + MP ~2k + Rajasthan unknown → **20–30k units × ₹2,500 = ₹5–7.5 Cr** at 100% share |
| CAC | ~₹20k per consultant (ICAI branch talks, demos, ledger migration) ÷ ~40 units in year 1 = ₹500 + ₹300 onboarding → **₹800 per unit** |
| Churn | 1–1.5% a month (low: 5–10-year ledgers) |
| Payback | ~5 months, or immediate on annual prepay |
| LTV/CAC | ~17 (strong, because churn is low) |
| Buyers for ₹1 Cr ARR | **~4,000 units = 13–20% of all paying-state claimants**, or ~80–100 consultants with 40–50 units each |
| Months to ₹1 Cr ARR | **27** (base) to **56** (slow); 23 if ₹3,999 really sticks |
| Cash needed | **₹8 lakh** (base) to **₹17 lakh** (slow) |

**The catch:** each new state is a new rule build. Gujarat also rewrites its guidelines (2022–27 and 2026–31 schemes run side by side). That adds about ₹10k a month of upkeep, plus founder weeks for each state.

### Pricing / metering must-have
- **Price per unit, banded by sanctioned annual claim:** ₹1,499 below ₹3 lakh a year, ₹3,999 for ₹3–15 lakh, ₹9,999 above ₹15 lakh. Prepaid each year by the consultant; the first unit is free.
- **Meter extra claim packs** beyond 4 a year at ₹299 each (textile units claim several schemes).
- **No success fee.** State payment is half-yearly with a 10% hold.
- **Chhoot Scan is free.** It is a lead hook, not revenue.

### What would move the score
- **Up to 6:** 5 Gujarat consultants with 50+ units each prepay. Or Rajasthan, Tamil Nadu or central schemes add a sourced ≥ 20,000 more paying claimants, so the pool tops ₹12 Cr. Or consultants show ≥ 2 hours per unit per quarter.
- **Down to 4:** Gujarat's portal starts computing net SGST from GSTN data. Or MP's real-time portal computes claims, not just tracks them.

---

## D. Lot Desk (scrap-lot reader and bid ceiling for MSTC / IREPS traders). **Score 3/10**

**Veto: No, but close.** There is no proof traders pay for software. The only anchor is a ₹3,000-a-year access fee. At a price traders might pay, payback is 15+ months and the model never reaches ₹1 Cr.

### Price anchors
- **The only proven spend is access.** MSTC registration costs ₹3,000 a year or ₹10,000 for life (research file). The proposed ₹2,999 a month is **12× that anchor**.
- **Data is sold, but prices are hidden.** BigMint's FAQ confirms monthly and yearly subscriptions but gives no price ([BigMint FAQ](https://bigmint.co/faqs)). It also sits next to the bid-maths job.
- **Buyer count unsourced.** MSTC says it has served "3.25 lakh users" across all its business lines, undated ([MSTC](https://mstcindia.co.in/content/about.aspx)). That is not a count of active scrap bidders.
- **The money flow is real** (₹6,642–6,814 Cr railway scrap, ~₹2,000 Cr MSTC). But the trader's bid ceiling is his own price sheet minus freight and GST. He does it in his head today. Catalogues give "approximate" quantities on an "as is where is" basis.

### Unit economics
| metric | value |
|---|---|
| Variable cost | ~₹70 to read a 150-lot catalogue, shared across all subscribers. Near zero per yard. Gross margin ~88% |
| Realistic WTP | **₹500–1,000/month** (₹6–12k a year), my estimate, for cash- and WhatsApp-native traders |
| Pool | 5–15k active buyers × ₹9k = **₹4.5–13.5 Cr** (not ₹18–54 Cr) |
| CAC | ₹10–12k per paying yard (field visits in Mandi Gobindgarh, Alang, Mayapuri, Kurla; WhatsApp groups) |
| Churn | 7–8% a month (seasonal, lumpy wins) |
| Payback | **~15 months** at ₹750/month |
| LTV/CAC | ~0.9 |
| Buyers for ₹1 Cr ARR | **~1,100 yards** at ₹9k a year; 280 at the ₹36k list price |
| Months to ₹1 Cr ARR | **>60** at ₹750/month (it stalls near ₹50 lakh ARR); >60 even at list price (it stalls near ₹90 lakh) |
| Cash needed | **₹8–90 lakh**, depending on price and CAC |

### Pricing / metering must-have
- If it is tested at all: an annual prepaid plan at ₹9,999 per yard, metered by watched seller-zones. Include post-win lifting and ground-rent alerts, which cost us almost nothing.
- No monthly plan. Churn would eat it.

### What would move the score
- **Up to 5:** 20 yards prepay ≥ ₹9,999 a year before the build. Or a sourced count of ≥ 10,000 active bidders. Or IREPS terms allow automated reading of catalogues.
- **Down:** BigMint or MSTC adds lot-level reading or bid ceilings.

---

## Comparison (my model)

| idea | net ARPU | gross margin | CAC | payback | buyers for ₹1 Cr | months to ₹1 Cr | cash needed | key economic issue |
|---|---|---|---|---|---|---|---|---|
| A Nilami Desk | ₹4.9k/adviser/mo; ₹700/pack | ~85% | ₹10–15k adviser; ₹400–600 investor | ~2.5 mo | ~140 advisers + investors (~15k packs/yr) | 14–49 | ₹4–11 lakh | Paid-pack pool ₹2.5–15 Cr, not ₹20–40 Cr; adviser usage unproven |
| B Nozzle Desk | ₹167–250/station/mo | ~85% | ₹1.5k (GATC) to ₹3k+ (direct) | 7–21 mo | ~3,400–5,000 stations | 26 to >60 | ₹15–55 lakh | GATC fee is not mandatory; ~4 dated events a year; metered pool ≤ ₹6 Cr |
| C Protsahan Desk | ₹2.5k/unit/yr | ~80% | ~₹800/unit (₹20k/consultant) | ~5 mo | ~4,000 units (13–20% of claimants) | 27–56 | ₹8–17 lakh | ₹5–7.5 Cr pool; ₹3,999 exceeds the small consultant's fee per unit |
| D Lot Desk | ₹750/yard/mo | ~88% | ₹10–12k | ~15 mo | ~1,100 yards | >60 | ₹8–90 lakh | No software spend; price 12× the ₹3k access anchor; LTV/CAC < 1 |

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Nilami Desk | 6 | No: prepaid packs are collectable, each costs ~₹90, payback < 3 months; the issue is pool size | Prepaid pack credits (12-month validity) priced by reserve band (₹599 / ₹999 / ₹2,499), 40-page cap then ₹5/page, 20 free screens a month, watchlist and lot memory free; no monthly plan, no % of reserve | How many paid diligence packs exist a year? My bottom-up is 36k–2.1 lakh (₹2.5–15 Cr), not 2–4 lakh, and no adviser count or per-adviser usage is sourced |
| B. Nozzle Desk | 4 | No: annual per-outlet fee is collectable and AI cost is ~₹11/station/yr; but value and channel are weak | GATC pays ₹100 per nozzle verified, with the recall engine included and the dealer view free; multi-outlet/CNG at ₹1,999/outlet/yr prepaid; nothing that relies on states withdrawing | Will dealers move from cheap state LM stamping (Delhi ₹1,000/pump) to ₹5,000/nozzle GATCs, how many GATCs verify fuel at all, and do OMC inspections already track stamping? |
| C. Protsahan Desk | 5 | No: annual per-unit prepay is collectable and churn is low; but ₹5–7.5 Cr pool | Per-unit annual fee banded by sanctioned claim (₹1,499 / ₹3,999 / ₹9,999), extra claim packs ₹299, no success fee (half-yearly pay, 10% hold), Chhoot Scan free | Will consultants pay ₹1.5–4k per unit when their own fee on a ₹1.9 lakh claim is ₹4–6k, and can more paying states lift the pool past ₹12 Cr? |
| D. Lot Desk | 3 | No, but close: no trader is shown paying for software; LTV/CAC ~0.9 at a realistic price | Annual prepaid ₹9,999 per yard, metered by watched seller-zones, with post-win lifting alerts; no monthly plan | Will cash-native scrap traders pay anything above the ₹3,000/yr MSTC access fee for lot reading and bid maths? |
