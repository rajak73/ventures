# Cycle 5 stage 1: CFO / unit economics (2026-11-15)

**Panelist:** unit-economics and pricing analyst, the same persona and calibration as cycles 1–4. I am one of the three stage-1 screeners, with vc and redteam. Ideas averaging ≥ 6.0 with no veto go on to the full panel.

**What I check for each idea:**
- price anchors;
- variable cost, including AI document-reading cost per unit;
- fixed cost;
- CAC by channel and churn;
- payback, buyers needed for ₹1 Cr ARR, months to get there, and cash needed.

**For Katauti Desk**, I also test the 10%-of-recovery fee for cash timing and collection risk.

**Inputs:**
- 9 new searches.
- Carried from earlier cycles: WhatsApp utility ₹0.115; Razorpay 2.36%; LLM rates of $3/$15 per 1M tokens (frontier) or $15/$75 (premium).
- All buyers are businesses or institutions, so prices are ex-GST.
- Fixed cost is ₹40–55k/month excluding founder pay.

**Assumptions:** CAC, churn, ramp, and customer-mix figures are mine, not data.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle5.py`. It includes a cohort lag for fees that are paid late.

---

## A. Katauti Desk (hospital claim-deduction recovery, 10% of money recovered). **Score 5/10**

### Proof that hospitals pay for this

The job is real and already paid per outcome:
- The AIIMS Nagpur tender pays a percentage of each settled claim, and its scope includes deduction handling.
- ClaimBuddy (250+ hospitals) and Care.fi (300+ hospitals, $8M raised) are funded and selling.

**The Indian fee percentage is still unverified.** US RCM benchmarks are 3–8% of net collections, and HFMA notes the percentage "varies little" with performance ([CapMinds](https://www.capminds.com/blog/the-complete-guide-to-outsourcing-medical-billing-costs-benefits-red-flags-how-to-choose-an-rcm-partner/); [HFMA via DotMed](https://m.dotmed.com/news/story/57969)).

**No source gives Indian deduction or dispute-success rates.** The pain itself is documented: AHPI accuses insurers of "arbitrary deductions" ([Moneylife](https://moneylife.in/article/hospitals-vs-insurers-tariff-battles-put-patients-in-the-crossfire/78365.html)).

### Fee per hospital under the 10% model

| Hospital | Insurer billing a year | Deduction / recovered share | Recovered a year | **Our fee a month** |
|---|---|---|---|---|
| 40 beds | ₹3 Cr | 5% / 15% → 8% / 25% | ₹2.2–6.0 L | **₹1,875–5,000** |
| 60 beds | ₹6 Cr | same range | ₹4.5–12 L | **₹3,750–10,000** |
| 120 beds | ₹12 Cr | same range | ₹9–24 L | **₹7,500–20,000** |

### Variable cost per hospital a month

Assumes 150 settlement letters a month:
- AI reading of letters at about ₹2 each, plus dispute drafts at about ₹4 each for 30% of letters: about ₹480.
- Hosting: ₹100.
- **About ₹580 if the hospital's own billing staff send and chase the disputes.**
- **About ₹3,080 if we add a claims analyst for QA and follow-up** (one ₹35–40k analyst per ~15 hospitals).

**A pure 10% fee on a 40-bed nursing home (₹1,875–5,000) does not cover an analyst-supported service (₹3,080).**

**The free 90-day look-back audit costs ₹2.9–4.9k each** (450 letters plus 4–8 analyst hours). At 30% conversion, that adds ₹10–16k to CAC.

### Cash timing and collection risk

1. **Cash lag.** A dispute is filed in 15–30 days, the money lands 15–45 days later, and then the hospital pays our invoice. **The first fee cash arrives 3–4 months after onboarding.** We carry the reading and analyst cost through that gap.
2. **Collection.** We bill only after money reaches the *hospital's* bank, so we need its bank-statement feed to see the credit. Small nursing homes pay invoices late. **I assume 5–10% bad debt.**
3. **Attribution.** Hospitals will dispute paying 10% on recoveries their own staff would have won anyway. The contract must define the base as "deductions on letters where *we* raised the dispute".
4. **Front-loading.** The 90-day back-log gives one big first recovery. Steady-state fees are lower, so revenue falls after month 3–4 and churn rises.
5. **Network fear.** If hospitals stop disputing to avoid being dropped by a TPA, recoveries (and our fee) fall toward zero, while our reading cost continues.

| Metric | Value |
|---|---|
| Blended ARPU | **~₹5,500** (60% small / 30% mid / 10% large, plus 30% taking the ₹2,999 reconciliation plan) |
| Contribution | ₹2,500 with an analyst; ₹4,800 software-only |
| CAC | ₹27–35k (free audit, association visits, two-city field sales) |
| Churn | 2.5–3.5%/month |
| Hospitals for ₹1 Cr | **~150–225**, only 1% of the 14–20k hospitals in TPA networks |
| Months to ₹1 Cr ARR | **21** (base) to **43** (slow case: ₹4k ARPU, 4-month lag, 8% bad debt) |
| Cash before break-even | **₹30 lakh** software-only; **~₹90 lakh** with analysts; **never cash-positive** in the slow case |
| Payback | 8–16 months after the lag |

### Verdict

**Veto: No.** The pool is big, the payer already buys this job per outcome, and only ~1% of hospitals are needed.

**But the pure 10% contingency fee is the wrong price for a solo founder.** Payment is late and uncertain, fees are front-loaded, and small hospitals do not cover their own service cost.

**Must-have (pricing):**
- **A hybrid fee:** a ₹2,999/month platform fee that covers reading and reconciliation, plus 10% of recoveries on disputes we raised.
- Collect the 10% by **UPI AutoPay or NACH mandate, triggered when the matched bank credit arrives.**
- **Minimum size:** about 50+ beds or ₹5 Cr+ of insurer billing.

**What would move the score:**
- **Up (to 6–7):** 5 hospitals of 50+ beds accepting the hybrid fee, with measured recoveries at or above 1% of insurer billing within 90 days.
- **Down:** TPAs reversing under 15% of disputed deductions, or Care.fi or ClaimBuddy launching a self-serve audit.

---

## B. Sambaddh (CBSE affiliation and disclosure desk). **Score 6/10**

### Proof of payment and price anchors

**The per-application anchor is strong:**
- Consultants charge ₹1.99 lakh (IndiaMART) up to ₹4–8 lakh (RAYSolute, vendor claim) per application.
- The ₹24,999 pack is 8–30× cheaper.

**The yearly anchor is weak:**
- School ERPs start around ₹10k a year (VIDYAOne) or ₹49 per student a year (TACHY) ([Techjockey](https://techjockey.com/detail/vidyaone); [TACHY](https://tachy.in/cbse-school-management-software-for-visakhapatnam-schools-pricing-features-setup/)).
- Schoolites publishes no price.
- Schools can update a disclosure page by hand for free.
- So **₹14,999 a year for "Always Ready" has no proof that schools pay yearly outside an application year.**

**The application count is still unverified** (search found none). My estimate is 10–13k a year: five-year extensions on about 30k schools, plus upgrades, extra sections and fresh applications.

### Unit cost per school

- **Onboarding:** reading 30–60 certificates (OCR plus AI on scanned, regional-language documents) costs ₹150–300.
- **The free crawl and audit** costs ₹5–10 per school, about ₹3 lakh for all 30k schools, one-time.
- **Pack build:** AI ₹100–300 plus 1–2 hours of human QA.
- **Gross margin: ~88%** (about ₹2,700 of cost on ₹22,499 of revenue a school a year).

| Metric | Value |
|---|---|
| ARPU | ₹14,999 a year, plus 30% buying a pack → **₹22,499 a year (₹1,875/month)** |
| CAC | ₹5–8k per paying school (free audit by email and WhatsApp, follow-up calls, Sahodaya clusters) |
| Churn | 31–39% a year (renewals outside an application year are weak) |
| Payback | 3–5 months |
| Schools for ₹1 Cr | **~445–490, only 1.5% of 30,415** |
| Months to ₹1 Cr ARR | **14** (20 → 60 schools/month) to **24** (slow case) |
| Cash before break-even | **₹3–9 lakh** |

**Timing is good:** the SARAS window opens in February, which matches revenue in months 3–6.

### Verdict

**Veto: No.**

**Must-have (pricing):**
- **Lead with the per-application pack (₹24,999), sold inside the SARAS window.**
- Make the yearly plan a **renewal that includes next year's pack credit.** That gives the school a reason to renew in a year it does not apply.

**What would move the score:**
- **Up (to 7):** a sourced count of applications a year; 10 schools prepaying a pack before the SARAS 2027 window; the free audit converting at 3% or better.
- **Down:** CBSE adding document pre-checks to SARAS, or yearly renewal below 50%.

---

## C. FER Desk (Indian patent FER responses for agents). **Score 6/10**

### Price anchors

**The per-unit anchor is strong:**
- Foreign clients pay €550–750 per FER, about ₹50–70k.
- Domestic responses run from ₹15k.
- Fiverr has a floor of about $170.
- **₹2,999–4,999 per FER is 5–10% of the professional's fee.**

**Global incumbents:**
- Solve Intelligence publishes no price. A third party says US office-action tools cost $199–499 per action or $500–1,500/month (unverified) ([SaaS Genius](https://www.saasgenius.com/blog/ai-patent-management-tools-for-law-firms); [eesel](https://www.eesel.ai/blog/solve-intelligence-pricing)).
- ClaimMaster costs $30–75 per user per month.
- **Rupee pricing per FER undercuts all of them.**

### Volume is the uncertainty

- FY25 FERs were 14,756–15,726, and FY26 is listed only as "backlogged" ([StartupFeed](https://startupfeed.in/india-files-1-43-lakh-patents-in-fy26/)).
- Another source says 40,606 FERs were *disposed of* in FY25, so the numbers conflict ([law.asia](https://law.asia/indian-patent-office-delays/)).
- 550 new examiners could add roughly 50k FERs a year if each does ~8 a month (my estimate).
- **No count of active patent agents** was found.

### AI cost per FER, the heaviest reading on this shortlist

Each FER means reading the FER, the specification and 3–5 cited documents: about 200–400 pages, or ~600k input tokens with multiple passes and ~40k output tokens.

| Model tier | AI cost per FER | Total variable cost | GM at ₹2,999 | GM at the ₹2,400 25-pack price | GM at ₹4,999 |
|---|---|---|---|---|---|
| Frontier ($3/$15) | ₹211 | ₹451 | 85% | 81% | 91% |
| Premium ($15/$75) | ₹1,056 | ₹1,296 | **57%** | **46%** | 74% |

Total variable cost also includes ₹40 of OCR and ₹200 of support.

**How big the pool is, by FER volume:**

| FERs a year | Pool at a ₹3,500 average | Share needed for ₹1 Cr (≈2,860 FERs) |
|---|---|---|
| 15,000 (trough) | ₹5.2 Cr | **19%** |
| 40,000 | ₹14 Cr | 7% |
| 70,000 (recovery) | ₹24.5 Cr | 4% |

| Metric | Value |
|---|---|
| Firm ARPU | ₹7–14k/month (2–4 FERs a month at ₹3,500) |
| CAC | ₹10–15k (weekly FER list as lead source; a free finished draft costs ₹450–1,300 to make; 10–20% conversion) |
| Churn | 3–4%/month |
| Payback | 1–3 months |
| Firms for ₹1 Cr | **~60–120** |
| Months to ₹1 Cr ARR | **12–25** |
| Cash before break-even | **₹1–3.5 lakh** |

### Verdict

**Veto: No.** Unit economics are excellent if FER volume recovers. At trough volume, this is a ₹5 Cr pool and needs 19% share.

**Must-have (metering):**
- **Price per FER with a document cap:** up to 5 cited documents or ~300 pages, then ₹299 per extra cited document.
- **25-packs no cheaper than ₹2,400 each.** That keeps gross margin at 75% or more even on the premium model needed for claim charts.

**What would move the score:**
- **Up (to 7):** an official FY26 or FY27 FER count of 40k or more; 10 firms buying 25-packs after a free draft.
- **Down:** FERs stuck under 20k a year; Solve or Patlytics launching India-specific FER rupee pricing.

---

## D. Pramaan (NAAC basic-accreditation pack). **Score 4/10**

### Price anchors

- RAYSolute charges ₹2–5 lakh per college (vendor claim).
- ₹39,999 is 8–20% of that, so the anchor works.

### Timing is the problem

- **There is no live portal.** NAAC's binary and MBGL manuals were "not publicly finalised as of 29 Aug 2026", and the launch date is "not yet confirmed" ([RAYSolute MBGL studio](https://www.raysolute.com/naac-binary-mbgl-studio.html); [RAYSolute](https://www.raysolute.com/naac-binary-accreditation-reaccreditation.html)).
- The VBSA Bill may also move accreditation to a new council.
- **So revenue in 3–6 months is not credible.**

### Unit economics

- Variable cost per college: ₹4–8k (reading 200–500 evidence documents plus 5–10 hours of QA). **Gross margin 80–90%.**
- **This is almost all one-time revenue.** ₹1 Cr in a year needs 250 packs. ₹1 Cr of recurring revenue at ₹9,999 a year needs 1,000 colleges.
- CAC: ₹8–15k per college.

**Veto: No** on unit cost. **But the revenue start date depends on a regulator with no date.**

**Must-have (pricing):** sell **only after the portal opens**, as a prepaid pack. Do not take yearly fees before then.

**What would move the score:** a live NAAC portal with a dated window, and the VBSA Bill shelved.

---

## E. EC Desk (environmental-clearance precedent and response desk). **Score 5/10**

### Proof of payment and price anchors

- **No software spend has been found** for this job.
- EIA consultancy tenders are worth ₹23.7–50 lakh each, so ₹14,999 per proposal is under 1% of a study.

### Buyer pool

- The NABET register is dated 19 Feb 2026 but shows no total. The last counts were about 166–170 ([NABET](https://eia.nabet.qci.org.in/Accredited_EIA_Consultant.aspx)).
- So the pool is about 170–300 consultants.

### Unit economics

- **Fixed cost:** a one-time corpus build of committee minutes and EC letters (OCR plus AI structuring), about ₹1–1.5 lakh.
- **Variable cost:** ₹50–200 of AI plus ~₹500 of support per proposal. **Gross margin ~95%.**

| Metric | Value |
|---|---|
| ARPU | 25-proposal plan ₹2.5 L a year = **₹20.8k/month** |
| CAC | ₹30k (demos, travel, free precedent report) |
| Payback | ~2 months |
| Consultants for ₹1 Cr | **~40, i.e. 13–24% of all accredited consultants** |
| Months to ₹1 Cr ARR | ~21 |
| Cash before break-even | ~₹2 lakh |
| Ceiling | ₹10–25 Cr |

### Verdict

**Veto: No.** Per-buyer economics are excellent. **But the pool is small, sales are relationship-driven, and no software spend is proven.** These are the cycle-2–4 objections.

**Must-have (pricing):** the 25-proposal annual plan prepaid; per-EC compliance matrices sold as a recurring add-on (₹2,999 per EC per half-year). The add-on is what grows ARPU beyond new proposals.

**What would move the score:** 5 consultants prepaying the annual plan after a free precedent report; a current NABET count above 250.

---

## Comparison (my model)

| idea | ARPU | gross margin | CAC | buyers for ₹1 Cr | months to ₹1 Cr | cash needed | key economic issue |
|---|---|---|---|---|---|---|---|
| A Katauti Desk | ~₹5.5k per hospital/mo | 45% with analyst; ~87% software-only | ₹27–35k | 150–225 (~1%) | 21–43 | ₹30–90 lakh, or never cash-positive | Pure 10% fee: 3–4-month cash lag, attribution and collection risk |
| B Sambaddh | ₹22.5k per school/yr | ~88% | ₹5–8k | 445–490 (1.5%) | 14–24 | ₹3–9 lakh | Yearly plan unproven; application count unknown |
| C FER Desk | ₹7–14k per firm/mo | 57–91% | ₹10–15k | 60–120 firms | 12–25 | ₹1–3.5 lakh | FER volume: ₹5 Cr pool at trough, ₹14–25 Cr if it recovers |
| D Pramaan | ₹40k one-time + ₹10k/yr | 80–90% | ₹8–15k | 250 packs/yr or 1,000 renewals | not datable | ~₹5 lakh | No portal or date; regulator may change |
| E EC Desk | ₹20.8k per consultant/mo | ~95% | ~₹30k | ~40 (13–24% of pool) | ~21 | ~₹2 lakh | Small pool (₹10–25 Cr), no software spend |

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Katauti Desk | 5 | No: pool and payer are real, but a pure 10% fee leaves the founder carrying a 3–4-month lag, attribution and collection risk (₹30–90 lakh cash) | Hybrid fee: ₹2,999/month platform plus 10% of recoveries on disputes we raised, collected by AutoPay/NACH when the matched bank credit lands; hospitals of 50+ beds or ₹5 Cr+ insurer billing | Do TPAs actually reverse deductions, and is recovery ≥ 1% of insurer billing, once hospitals stop fearing de-networking? |
| B. Sambaddh | 6 | No | Lead with the ₹24,999 per-application pack inside the SARAS window; the yearly plan renews with next year's pack credit | How many SARAS applications are filed each year, and will schools pay outside an application year? |
| C. FER Desk | 6 | No | Per-FER pricing with a document cap (5 cited documents or ~300 pages, then ₹299 each); 25-packs no cheaper than ₹2,400 each, so margin stays ≥ 75% on premium models | Will the 550 new examiners lift FERs to 40k+ a year, so the pool grows from ₹5 Cr to ₹14–25 Cr? |
| D. Pramaan | 4 | No: but revenue in 3–6 months is not credible with no NAAC portal or date | Prepaid pack only, sold after the portal opens | When does the basic-accreditation portal open, and does the VBSA Bill replace NAAC? |
| E. EC Desk | 5 | No: but the pool is small (₹10–25 Cr) | Prepaid annual 25-proposal plan plus a recurring per-EC compliance-matrix add-on | Will relationship-driven EIA consultants pay for software at all? (No spend found.) |
