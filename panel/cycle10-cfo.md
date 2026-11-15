# Cycle 10 stage 1: CFO / unit economics (2026-11-15)

**Panelist:** unit-economics and pricing analyst. Same persona and calibration as cycles 1–9. I am one of three stage-1
screeners, with vc and redteam. An idea needs a ≥ 6.0 average with no veto to reach the full panel.

**What I check for each idea:**
- price anchors, and whether the price is collectable;
- variable cost (AI reading, people) and fixed cost;
- CAC by channel, churn or repeat rate;
- payback, buyers needed for ₹1 Cr ARR, months to get there, and cash needed;
- my own bottom-up pool, and whether it really clears ₹25 Cr a year at 100% share.

**Inputs:**
- 10 web searches. Sources are cited inline.
- Carried from earlier cycles: WhatsApp utility message ₹0.115; Razorpay 2.36%; LLM $3/$15 per 1M tokens (cheap model
  $0.8/$4); ₹88/$; fixed cost ₹47.5k a month before founder pay; support time ₹300 an hour.
- Consumer prices are **incl. GST** (₹499 is ₹423 net). Jewellers are GST-registered and claim input credit, so their
  prices are **ex-GST**.

**Assumptions:** every CAC, churn, repeat rate, conversion, ramp, mix, support time and pool share below is mine, not
data. Sourced numbers carry a link.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle10.py`. Same
cohort model as cycles 7 and 9 (revenue from month 3, linear ramp of new buyers, CAC paid up front). Tunch Book adds
annual prepay. PF Wapas is modelled as one-time sales with a small repeat rate, because there is no subscription.

---

## A. PF Wapas (rejected or stuck EPF claims). **Score 4/10**

**Veto: No, but close.** The fee is small next to the money stuck, so a single sale is collectable. But the business is
one-time consumer sales at about ₹750 net. It makes about ₹440 per sale. Every paid channel I can price costs ₹2,000+ per
buyer. My pool centre is about ₹9 Cr, not ₹37 Cr. It works only if almost all buyers come free, and if the plan leans on
paid ads I would veto.

### Testing the "50 lakh members a year" guess
- **Claims, not people.** About 796 lakh claims were filed in FY25 and about 174 lakh rejected, roughly 22%. That is down
  from 29% in FY22 ([Business Today](https://www.businesstoday.in/personal-finance/news/story/epfos-instant-pf-withdrawal-promise-has-a-catch-one-in-five-claims-still-gets-rejected-541466-2026-07-07)).
  Final-settlement claims ran higher, at 33.8% in FY23 ([Outlook Money](https://www.outlookmoney.com/retirement/pension/epf-claim-settlement-why-epfo-rejects-the-claims-and-what-subscribers-can-do)).
- **Unique members.** A rejected member often files again, and many file more than one claim type (advance, final, pension,
  transfer). If each rejected member has about 2 rejected claims (my assumption), FY25 had **about 87 lakh unique members
  with a rejection**. So 50 lakh is not too high as "members with a rejection".
- **But most of them fix it themselves on the next try.** A re-uploaded cheque leaf or a corrected bank detail needs no
  paid help. The buyer is the member who is **still stuck after one self-retry**. I put that at 25–45% of unique members,
  so **about 15–40 lakh, centre ~26 lakh** (my assumption). The brief's 50 lakh "needing help" is about 2x my centre.
- **The trend is down.** Auto-settlement covered 3.52 crore claims up to ₹5 lakh in FY26. A 3-day settlement rule came in
  July 2026, with 12% penal interest for unjustified delays beyond 20 days ([Angel One](https://www.angelone.in/news/personal-finance/epfo-introduces-3-day-pf-claim-settlement-rule-on-july-3-2026-auto-settlement-limit-at-5-lakh),
  [Angel One](https://www.angelone.in/news/personal-finance/epfo-3-0-reforms-so-far-faster-claims-auto-transfers-digital-pension-boost-and-more)).
  Only 8% of transfer claims now need attestation, and 44% are raised by the system itself ([EPFO press release](https://epfindia.gov.in/site_docs/PDFs/EPFO_PRESS_RELEASES/06022025_EPFOAchievesSettlingOver_5CroreClaims_FY%20202425.pdf)).
  A search summary of an EPFO circular dated 19 Sep 2025 says claims must not be rejected because the employer did not
  remit, or because an old account was not transferred. I could not open the circular. If it is right, it removes two
  "hard case" causes. UPI and ATM withdrawal are tested but not live ([Business Today](https://www.businesstoday.in/personal-finance/news/story/epfo-upi-withdrawal-rules-explained-how-much-pf-balance-can-you-access-instantly-533725-2026-05-28)).
- **Volume is rising.** Claims settled went from about 6.0 crore in FY25 to 8.3 crore in FY26 (secondary source,
  [Loansjagat](https://www.loansjagat.com/news/epfo-cheque-free-claim-process-benefits-7-crore-members)). So the count of
  rejected claims may not fall much even as the rate falls. This is the one number that would help the idea.

### Price anchors and collectability
- **The incumbents do not publish prices.** Kustodian prices "by effort, a flat fee, not a percentage of your balance". It
  shows the fee before you start, and charges no resolution fee if it cannot resolve the case ([Kustodian pricing](https://kustodian.life/epf-pf-pricing)).
  Its own article puts a typical consultant's fee at ₹1,000–3,000 ([Kustodian](https://kustodian.life/resources/pf-epf-consultant-charges-price)).
  Mint reports one customer paying ₹10,000–20,000 to get a claim sorted ([Mint via Magzter](https://www.magzter.com/ja/stories/newspaper/Mint-Ahmedabad/IS-EPF-ADVISORY-THE-NEXT-FINTECH-GOLDMINE)).
  I found no FinRight price.
- **The scale of paid help is small.** Kustodian claims 10,000+ families in total. FinRight claims 8,000 customers in
  total (research file). That is under 20,000 cases across several years for the two named firms.
- **On value, ₹499 is collectable.** It is about 1.4% of a ₹30,000 advance claim. On trust, it is weak. EPFO publicly tells
  members not to pay agents. The buyers are often low-wage workers, and free help is everywhere: Hindi YouTube videos,
  FinRight's free CheckMyPF, the EPFiGMS grievance portal, and EPFO helpdesks.
- **The success fee is hard to collect.** The money lands in the member's bank, not ours. I assume only 70% of successful
  hard cases pay after the money arrives, and 50% succeed within 6 months.

### Variable cost per paid case (my model)
| pack | net revenue | main costs | contribution |
|---|---|---|---|
| Fix ₹499 | ₹423 | reading ~₹11, 10 min support, 15 WhatsApp messages, 10% refunds | **₹306 (72%)** |
| Chase ₹1,499 | ₹1,270 | 60 min human review and follow-up, 40 messages, 10% refunds | **₹793 (62%)** |
| Hard case, success fee only (avg ₹5,000) | ₹1,483 expected | 4 hours of operations, post and printing | **₹115 (break-even)** |
| Hard case, ₹999 upfront + success fee | ₹2,033 expected | same | ₹642 |
| **Blend 70/20/10 (₹999 upfront version)** | **₹753** | | **₹437 (58%)** |

- AI cost is trivial (about ₹11 a case). **The cost is people.** Every Chase or hard case needs someone to read the
  file, draft letters and follow up with an employer or a regional office. That is a services business with an app on
  top, like Kustodian.
- Selling inside an Android app may trigger Google Play billing fees. Sell through a web or WhatsApp UPI link.
- Fixed cost: ₹47.5k plus ₹40k a month for Hindi content, the rules map (EPFO rules change about every six months), and
  grievance tooling.

### My bottom-up pool (100% share, net of GST)
| view | inputs | pool |
|---|---|---|
| Brief | 50 lakh × 5% × ₹1,500 | ₹37.5 Cr |
| Low | 60 lakh unique (FY27 trend) × 25% stuck after self-retry × 3% buy × ₹800 | ₹3.6 Cr |
| **Centre** | 75 lakh × 35% stuck × 5% buy × ₹698 blended net | **₹9.2 Cr** |
| High | 87 lakh × 45% stuck × 8% buy × ₹1,100 | ₹34.5 Cr |
| Brief's 50 lakh, at my blended price | 50 lakh × 5% × ₹698 | ₹17.5 Cr |
| Paid-today check (firms) | ~20,000 cases a year × ₹5,000 | ₹10 Cr |
| Paid-today check (cyber cafés) | 10 lakh paid attempts × ₹150 (guess) | ₹15 Cr |

- **The brief's ₹1,500 blended price is too high.** The ₹499 pack will be most of the sales. Hard-case fees are capped and
  only partly collected. My blended net is about ₹700–750.
- **Verdict: about ₹4–35 Cr, centre about ₹9 Cr. It does not clear ₹25 Cr.** It clears only if the brief's 50 lakh are all
  truly stuck, 8% of them buy, and the blended price stays above ₹1,100. The paid-today checks agree: firms and cyber cafés
  together take about ₹10–25 Cr, most of it for in-person help, not software.

### Unit economics (consumer, one-time)
| metric | base | slow |
|---|---|---|
| Net revenue per paid case | ₹753 | ₹753 |
| Contribution per case | ₹437 | ₹437 |
| Repeat purchase in 12 months | 10% (another claim type, a family member) | 10% |
| CAC per paid case | ₹350 (organic Hindi YouTube, WhatsApp forwards, SEO) | ₹800 (some search ads) |
| Payback | first sale: +₹87 | never: each sale loses ~₹360 |
| LTV/CAC | **1.4** | 0.6 |
| Paid cases for ₹1 Cr a year | **~13,300 a year (~1,100 a month)**, so ~3.3 lakh free checks a year at 4% conversion | same |
| Months to ₹1 Cr run rate | **18** (needs 1,500 new buyers a month by month 24) | **never** (stalls near ₹0.6 Cr) |
| Cash needed | **₹7.3 lakh** | **₹1.45 Cr** and rising |

- **Paid channels do not work.** Search ads at ₹20 a click, 15% click-to-check and 6% check-to-paid cost about **₹2,200 a
  buyer**. App-install ads cost about ₹2,500. That is LTV/CAC of about 0.2.
- **The knife edge is CAC ₹400.** At CAC ₹350 the base case reaches ₹1 Cr in 18 months. At CAC ₹500 the same ramp
  loses money on every sale, and cash need goes to about ₹70 lakh over five years.
- **₹1 Cr needs more buyers than the whole paid market has shown.** 13,300 paid cases a year is more than Kustodian and
  FinRight have served in total, by their own counts.
- **There is no recurring revenue.** A member's PF problem comes once per job change. "ARR" here is a run rate that must
  be refilled with new buyers every month.

### Share Khoj (later module)
On the brief's own inputs it is about ₹25 Cr at 100% share (1.5 lakh claims × 25% paid help × ₹8,000 incl. GST). But
IEPFA says the process is free, documents were simplified from October 2025, and an integrated portal and AI help for
small claims are planned (research file). Large estates need court papers. I give it no credit in the score.

### Pricing / metering must-have
- **Free check, then a ₹499 Fix Pack incl. GST, paid by UPI link before the drafts are released.** No subscription.
- **Hard cases: ₹999 upfront (non-refundable, covers the first employer letter and grievance), then 5% of the money
  released, capped at ₹9,999, collected by UPI mandate or a pay link sent the day the money lands.** A success fee alone
  breaks even.
- Refund the ₹499 only if the drafted fix is wrong, not if the employer is slow. Cap refunds at 10%.
- Cap human time per pack (Chase Pack = 60 minutes over 90 days). Above that, move the case to the hard-case price.
- **The only recurring version is B2B2C:** a staffing firm, payroll vendor or union pays ₹20–50 per worker a year for PF
  health checks, with fixes included. Price per worker, with a minimum.

### What would move the score
- **Up to 6:** a 1,000-check test shows ≥ 6% buying at ₹499+ with organic CAC ≤ ₹300. Or a staffing firm signs for 10,000+
  workers at ≥ ₹20 a worker a year. Or an EPFO annual report or RTI shows ≥ 30 lakh unique members with repeat rejections.
- **Down to 3:** the rejection rate falls below 15%, or UPI/ATM withdrawal goes live with auto-settlement. Or ad platforms
  reject ads as a "government service". Or refunds run above 20%.

---

## B. Tunch Book (jewellers' HUID, hallmarking and stock book). **Score 5.5/10**

**Veto: No.** This is the first shortlist in several cycles where the buyer already pays for software of this kind every
year. Annual prepay is collectable, and my pool centre (~₹35 Cr) clears the bar. But the 40%-pay-₹9,999 assumption does
not survive the cheap-tool anchors. The field is crowded, founder-led payback is about 18 months, and ₹1 Cr ARR takes about
2.5 years.

### Buyer count check
- 2,36,624 BIS-registered jewellers (research file). Registration is required to sell hallmarked gold in the mandatory
  districts, so it includes very small shops and some inactive ones.
- I assume 85% are active selling shops (~2.0 lakh). The top 10% (chains, large shops) run GoFrugal, Wingold or in-house
  systems. That leaves **about 1.8 lakh small and mid-size shops** (my assumptions).
- About 25,000 jewellers are registered for silver (research file). Many of them also sell gold.

### Testing "40% pay ₹9,999"
- **The cheap end is real and has HUID.** Solitaire starts at ₹250 a month (₹3,000 a year) with HUID support (research
  file). Vyapar's jewellery plan has weight and purity billing, hallmark fields and barcode tags ([Vyapar](https://vyaparapp.in/pos-software/jewellery)).
  myBillBook has an old-gold exchange bill format ([myBillBook](https://mybillbook.in/s/jewellery-billing-software/)).
  Basic GST billing apps are listed from about ₹999 a year ([Techjockey listings](https://www.techjockey.com/category/jewellery-software?page=3)).
- **The jewellery-specific middle is ₹9–25k.** Online Munim is listed at ₹10,170 a year for one user and ₹18,000 for a shop
  package. Marg Jewellery starts at about ₹8,991. Globe SQL is about ₹25,423. SwarnApp is ₹18–25k on one guide (listing
  sites and the rival's guide; [Codingclave](https://codingclave.com/guides/best-jewelry-shop-software-india-2026)).
- **So ₹9,999 is a mid-market price, not a small-shop price.** A one-counter shop that pays ₹3,000 today will not pay 3x
  to switch for HUID alone. A realistic blend across tiers is **₹5,000–7,000 net a year, centre ₹6,500**.
- **40% is the share that pays anything, at best.** No source counts paying shops. Named vendors are small: Omunim claims
  2,000+ jewellers ([G2](https://www.g2.com/products/omgold/discuss)) and has 0 reviews on Capterra ([Capterra](https://www.capterra.in/software/1028283/omunim));
  Jwelly claims 1,000+ (research file). About 25 vendors with ~2,000 shops each would be ~50,000 paying shops, about 25–30%
  of small and mid-size shops (my assumption). Many others use Tally, Busy or Vyapar.
- **The brief's 40% at the cheap-tool price of ₹3,000 gives ₹28 Cr.** That is still above the bar, which is the idea's
  best point. But it would need 3,300 shops for ₹1 Cr ARR.

### A data-input warning for the pitch
- The pitch says it imports HUID lists from the hallmarking centre (AHC) and from BIS portal exports. In 2021 the
  government assured jewellers that HUID data would stay at the AHC and **would not be transferred to the jeweller's BIS
  account** ([Business Standard via PressReader](https://www.pressreader.com/india/business-standard/20210901/282063395068299)).
  I found no bulk HUID export for jewellers.
- So the input is the AHC's own delivery slip or file, in whatever format that centre's software prints. That suits AI
  reading. But it means a parser per AHC software, not one feed. It also makes the hallmarking-centre channel more valuable:
  a centre that sends a clean file saves the shop all the typing.
- Anyone can check a single HUID free in the BIS Care app ([explainer](https://www.compliancecalendar.in/learn/what-is-huid-number-in-hallmarking)).
  So the "WhatsApp HUID verification for customers" feature is a convenience, not a moat.

### Variable cost per shop (my model)
| item | ₹ a month |
|---|---|
| Hosting and backups | 25 |
| AI reading of AHC slips and karigar slips (~32 images with a cheap vision model) | 11 |
| WhatsApp utility messages (~200) | 25 |
| Support (30 minutes a month; jewellers phone) | 150 |
| Payments | 13 |
| **Total** | **~₹224 on ₹542 net, gross margin ~59%**, rising to ~65% after year 1 |

- One-time onboarding is the hidden cost. A shop holds 2,000–10,000 pieces. Importing stock and HUIDs takes 4–6 hours of
  help (about ₹2,000). I count it in CAC.
- AI cost is not the issue. **Support and migration are the cost**, as with every SMB vertical tool.
- Fixed cost: ₹47.5k plus ₹25k a month for a part-time support person who speaks Gujarati or Hindi.

### My bottom-up pool (100% share, ex-GST)
| view | inputs | pool |
|---|---|---|
| Brief | 2,36,624 × 40% × ₹9,999 | ₹94.6 Cr |
| Low | 1.81 lakh small/mid × 20% × ₹4,500 | ₹16.3 Cr |
| **Centre** | 1.81 lakh × 30% × ₹6,500 | **₹35.3 Cr** |
| High | 1.81 lakh × 40% × ₹8,500 | ₹61.5 Cr |
| Brief's share at the cheap-tool price | 2,36,624 × 40% × ₹3,000 | ₹28.4 Cr |
| Vendor cross-check | ~25 vendors × 2,000 shops × ₹6,500 | ₹32.5 Cr |

- **Verdict: about ₹16–60 Cr, centre about ₹35 Cr. It clears ₹25 Cr at the centre, but not in the low case.** The brief's
  ₹95 Cr is about 2.7x too high. The cross-check from vendor counts lands close to my centre.

### Unit economics (annual prepay)
| metric | founder-led clusters | hallmarking-centre channel | field reps | slow |
|---|---|---|---|---|
| Net ARPU | ₹6,500/yr (₹542/mo) | ₹5,200 after a 20% share | ₹6,500 | ₹5,000 |
| Gross margin | 60% | 60% | 60% | 55% |
| CAC (incl. ₹2k onboarding) | ₹6,000: a week in one sarafa market, demos to 30 shops, 3–5 sign | ₹4,300 | ₹7,800 | ₹8,000 |
| Churn | 1.8%/month (~20% a year) | 1.8% | 1.8% | 2.9% (~30% a year) |
| P&L payback | **18.5 months** | 16.5 months | 24 months | 35 months |
| LTV/CAC | **3.0** | 3.4 | 2.3 | 1.0 |
| Shops for ₹1 Cr ARR | **~1,540** (0.7% of registered jewellers) | ~1,930 | ~1,540 | never |
| Months to ₹1 Cr ARR | **30** | 28 | 21 | **never** (stalls near ₹1 Cr steady state) |
| Cash needed | **₹16 lakh** | ₹10 lakh | ₹59 lakh | ₹95 lakh |

- **Annual prepay keeps cash need low.** A new shop pays ₹6,500 up front against a ₹6,000 CAC. The P&L payback is still
  long, because support eats 40% of revenue.
- **If ₹9,999 really holds**, ₹1 Cr ARR takes ~1,030 shops and 22 months, with only ₹2 lakh of cash needed. The whole score
  turns on the realised price.
- **Revenue in 3–6 months is possible.** Shops prepay annually and the paying habit exists. But switching means moving
  stock off a local vendor, and buying peaks around Akshaya Tritiya and Diwali. Expect the first 100 shops to be slow.
- **The trigger is soft.** Silver hallmarking is still voluntary. In June 2026 BIS said it will go mandatory "gradually",
  with no date ([Business Today](https://www.businesstoday.in/personal-finance/news/story/will-silver-hallmarking-become-mandatory-bis-assesses-readiness-of-indian-market-534988-2026-06-05)).
  One trade report expects October 2026; I found no notification. One secondary source says July 2026 BIS guidelines let
  inspectors compare HUIDs in BIS software with stock on sale. That would help, but it is unverified.

### Pricing / metering must-have
- **Annual prepay, priced ex-GST, with a 30-day trial.** No monthly plan for the smallest tier; monthly small-shop plans
  churn.
- **Tier by live pieces in stock and counters, not one flat ₹9,999.** Starter ₹4,999 (1 counter, up to 2,000 live pieces);
  Shop ₹7,999 (2 counters, up to 8,000 pieces); Multi ₹12,999+. Silver-only ₹3,999. The entry tier must sit within 2x of
  the ₹3,000 tools.
- **Free migration is part of the price.** Import stock from Excel, Tally, Busy and Marg, and read AHC slips free for the
  first 90 days. Switching cost, not the sticker price, is what stops a shop.
- **Meter AI slip reading:** up to 100 slips a month included, then ₹1 a slip. This protects margin on large shops.
- **Hallmarking-centre channel:** 20% of year-1 revenue and 10% of renewals, paid only on collected money.
- No gold saving schemes or girvi lending in v1 (research file).

### What would move the score
- **Up to 7:** the kill check passes (≤ 3 of 10 shops in each town say their vendor already handles HUID stock) and ≥ 10
  shops prepay ≥ ₹6,999 after a demo. Or two hallmarking centres agree to send their jewellers' HUID files through us. Or
  BIS notifies mandatory silver hallmarking with a date. Or a source shows ≥ 30% of registered jewellers pay ≥ ₹5,000 a
  year for jewellery software.
- **Down to 4:** realised price falls below ₹4,000. Or Vyapar or myBillBook adds AHC slip reading and karigar balances. Or
  churn runs above 30% a year. Or most shops refuse to put stock in the cloud.

---

## Comparison (my model)

| idea | net revenue per buyer | gross margin | CAC | payback | buyers for ₹1 Cr | months to ₹1 Cr | cash needed | my pool (100%) |
|---|---|---|---|---|---|---|---|---|
| A PF Wapas | ₹753 per case, one-time, 10% repeat | 58% (people, not AI) | ₹350 organic; ₹2,200+ paid | first sale at ₹350 CAC; never above ~₹440 | ~13,300 paid cases a year | 18 to never | ₹7 lakh to ₹1.45 Cr | ₹4–35 Cr (centre ~₹9 Cr) |
| B Tunch Book | ₹6,500/shop/yr, annual prepay | ~60% (support) | ₹4.3–8k | 16–35 months (cash payback ~immediate) | ~1,540 shops (1,030 at ₹9,999) | 21–30, slow never | ₹10–59 lakh (₹2 lakh if ₹9,999 holds) | ₹16–62 Cr (centre ~₹35 Cr) |

Tunch Book clears ₹25 Cr at my centre. PF Wapas does not.

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. PF Wapas | 4 | No, but close: one sale is collectable (₹499 is ~1.4% of a ₹30k claim), but blended net is ~₹750 and contribution ~₹440 per one-time sale; paid channels cost ₹2,200+ (LTV/CAC ~0.2); pool centre ~₹9 Cr (₹4–35 Cr), not ₹37 Cr. Veto if the plan relies on paid ads | ₹499 Fix Pack incl. GST paid by UPI link before drafts; hard cases ₹999 upfront + 5% capped at ₹9,999 collected by mandate (success fee alone breaks even); capped human time per pack; no in-app Play billing; the recurring version is B2B2C at ₹20–50 per worker a year | Can organic Hindi content bring ~1,100 paid cases a month at CAC ≤ ₹400, more than Kustodian and FinRight have served in total, while EPFO auto-settlement and the 3-day rule shrink the "still stuck after one retry" group (my estimate 15–40 lakh, not 50 lakh)? |
| B. Tunch Book | 5.5 | No: jewellers already pay ₹3k–25k a year for software, annual prepay is collectable, and my pool centre is ~₹35 Cr (₹16–62 Cr); but 40% × ₹9,999 fails against ₹250/month HUID tools, so the realised price is ~₹6,500 and payback is ~18 months founder-led | Annual prepay ex-GST, tiered by live pieces and counters (Starter ₹4,999 within 2x of cheap tools; Shop ₹7,999; Multi ₹12,999+; silver-only ₹3,999); free stock migration and 90 days of free AHC slip reading; metered slip reading above 100 a month; hallmarking-centre share 20%/10% on collected money | Will small shops pay ~₹6,500+ to switch from a ₹3,000 local tool when HUID data comes only as each AHC's own slip (no BIS export), the silver mandate has no date, and Vyapar/myBillBook are one feature away? |
