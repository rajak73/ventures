# Cycle 4 panel review: CFO / unit economics (2026-11-15)

**Panelist:** unit-economics and pricing analyst (Indian SaaS and consumer subscriptions). Same persona and calibration as cycles 1–3.

**Question for each idea:** do the numbers work for a solo founder? I look at price anchors, variable and fixed cost, CAC by channel, churn, payback, payers needed for ₹1 Cr ARR, months to get there, and cash needed.

**This cycle's extra test:** does the claimed software-spend proof support the proposed price?

## Common inputs

**Searches:** 9 new ones this cycle.

**Carried from cycles 1–3:**
- WhatsApp utility message: ₹0.115.
- Razorpay: 2.36%.
- Cheap LLM: $0.10 / $0.40 per 1M tokens.
- Storage: ₹1.3 per GB-month.
- All payers are businesses, so prices are ex-GST.
- Fixed costs: ₹40k/month excluding founder pay, plus idea-specific add-ons (stated in each section).

**New input:** **bulk SMS costs ₹0.11–0.30 per message, plus DLT fees** ([Fast2SMS](https://fast2sms.com/pricing); [MessageCentral](https://www.messagecentral.com/blog/a2p-sms-pricing-india)).

**Assumptions:** CAC, churn and ramp figures are mine, not data.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle4.py`

---

## A. Theka Desk (contractor-compliance checks for principal employers). **Score 7/10**

**Does the software-spend proof hold? Yes, mostly.**
- AGNI HR costs ₹7,999/month, and myBuro charges ₹25–45 per extra labourer (source report).
- An IndiaMART listing prices 500 workers at ₹44,500 a year, about ₹7 per worker per month.
- **TeamLease RegTech's ₹45.7 Cr across 1,557 entities is about ₹2.9 lakh per entity per year** (enterprise, company-stated).
- A March 2026 comparison puts contractor platforms at $6–49 per contractor per month ([whichpayroll](https://whichpayroll.com/countries/india/contractor-management)).
- **The proposed ₹499 per contractor (about ₹12–19 per worker at 25–40 workers per contractor) sits inside these anchors.**
- **Caveat:** these tools mostly sell attendance and payroll. Spend on the specific job (challans checked against the gate headcount, deciding whether to hold the invoice) is not proven. The reason it is plausible is that the principal employer carries the liability: Rule 98(8) wages, and ESIC s.40 plus interest ([Futurex](https://futurexsolutions.com/services/vendor-compliance-services/)).

**Variable cost per contractor per month:**
- Parsing ECR, ESIC, wage and bank files: ₹2–10.
- Reminders: about ₹1.
- Storage: ₹2.
- Payment gateway: ₹12.
- **Contractor support (chasing uploads, Hindi/regional calls): ₹50–100. This is the line that matters.**
- **Total ₹70–130.**
- **February return pack (₹9,999):** about 4–8 hours of review, ₹2–4k.

| Contractors per site | Monthly fee | + Feb pack averaged | ARPU | Variable cost | Gross margin |
|---|---|---|---|---|---|
| 4 | ₹2,999 (minimum) | ₹833 | ₹3,832 | ₹447–853 | 78–88% |
| **8** | **₹3,992** | ₹833 | **₹4,825** | ₹727–1,373 | **72–85%** |
| 12 | ₹5,988 | ₹833 | ₹6,821 | ₹1,007–1,893 | 72–85% |

**Fixed cost:** a minimum-wage and state-rule table across states, revised every April and October, plus a labour-law adviser at about ₹25k/month. **Total about ₹65k/month.**

**CAC by channel** (assumptions)

| Channel | CAC per site |
|---|---|
| PF/ESIC and labour-law consultants (white label, 20–30% share) | ₹8,000–15,000 |
| Cluster associations (Chakan, Manesar, Sriperumbudur, GIDC) | ₹15,000–25,000 |
| Contractor carry-over to their next site | ₹3,000–8,000 (after the base exists) |
| **Blended** | **₹15,000–30,000** (mid-market B2B with a 1–3-month cycle; finance must agree to hold invoices) |

**Churn:** 2–3%/month. An evidence vault plus a monthly duty is sticky.

| Metric | Value |
|---|---|
| Contribution per site | about ₹2,900–3,800/month |
| Payback | 4–10 months |
| LTV/CAC | 3–7 |
| **Sites needed for ₹1 Cr** | **about 173–220, i.e. 0.35–0.45% of the ~50k estimated contractor-using sites** |
| Months to ₹1 Cr ARR | **22** (3 → 12 sites/month, ₹20k CAC) to **39** (2 → 8 sites/month, ₹30k CAC, 5 contractors each) |
| Cash before break-even | **₹10–26 lakh** |

**Veto: No.** The price sits inside proven anchors, margins are good, and only a small share of a large pool is needed.

**Must-have (metering):**
- **Bill per *active* contractor**, meaning one that uploaded a wage period that month. Minimum ₹2,999 per site.
- **Charge the February pack separately.**
- **White-label to consultants at a per-contractor wholesale price (about ₹349)**, not a flat seat.
- **Parse ECR and ESIC files automatically, so support stays ≤ ₹100 per contractor per month.**

**What would move the score:**
- **Up (to 8):** 5 sites where finance actually held a contractor invoice on our flag; at least 70% of contractors uploading without a call by month 2.
- **Down:** TeamLease RegTech or a CLMS bundling the check; states delaying the Form XVII return; contractors refusing to upload.

---

## B. Naya TDS Desk (cloud TDS for CA firms). **Score 4/10**

**Does the software-spend proof hold? Yes, but it proves the price is too high.**
- Spend is real: Saral, Gen and Winman cost ₹5,640–6,640, with **renewals at ₹3,500–3,750 a year** (source report).
- **CA-TDSMAN is ₹4,900 a year for ICAI members, with unlimited TANs** ([ICAI benefits](https://bsdbenefits.icai.org/?p=1546)).
- ClearTDS costs about ₹3,000–12,000 a year ([TaxAJ](https://www.taxaj.com/learn/?p=493)).
- **Cloud, multi-TAN tools already exist:** KDK Spectrum Cloud advertises unlimited clients and multi-TAN from one login, and TaxCPC is also cloud and multi-TAN ([KDK](https://www.kdksoftware.com/tds-software/); [Capterra TaxCPC](https://www.capterra.co.uk/software/1324063/TaxCPC)).
- **"Cloud plus many TANs" is therefore not a gap.** ₹4,999 for 15 TANs costs more than TDSMAN's unlimited plan, and more than the renewal a CA already pays.
- **No count of TANs exists** (search found none).

**Per CA firm:**
- Plan mix: 50% on ₹4,999, 35% on ₹9,999, 15% on ₹19,999. **ARPU about ₹750/month.**
- Variable cost: about ₹200 (deadline-peak support ₹150, payment gateway, hosting). **Gross margin 73%.**
- **Trap:** a paid PAN-verification API at ₹1 per call would cost about ₹1,000/month per 30-TAN firm, more than ARPU. Free TRACES bulk verification must be used instead.

| Metric | Value |
|---|---|
| CAC | ₹3,000–4,000 per firm (CA groups, ICAI talks, free mapping tool); the desktop licence and its deductee masters make firms reluctant to switch |
| Churn | 20–30% a year |
| Payback | 5–7 months |
| **Firms needed for ₹1 Cr** | **about 1,110–1,300** |
| Months to ₹1 Cr ARR | **21** (20 → 80 firms/month; aggressive) to **43** |
| Cash before break-even | ₹7–12 lakh |

**Veto: No.** The unit margin is fine. **The problem is price positioning:** we would charge more than incumbents that already did the hard part (shipping the new forms) and already offer cloud and multi-TAN.

**Must-have (pricing):**
- **Meter per statement generated (₹49–99 per TDS return)**, so the price follows the CA's own per-return fee instead of competing seat-for-seat with ₹4,900 unlimited plans.
- **Use TRACES bulk PAN verification, never a paid PAN API.**

**What would move the score:**
- **Up:** evidence of a job incumbents fail at (e.g. reviews showing FVU 1.x/9.5 failures in Saral, Gen or TDSMAN); a sourced TAN count; 20 firms switching at ₹4,999.
- **Down:** TDSMAN or KDK adding the Tally-ledger → new-code mapper.

---

## C. Surya Seva Desk (after-sale compliance for rooftop-solar vendors). **Score 5/10**

**Does the software-spend proof hold? Partly.**
- Solar CRMs cost ₹300–3,500 per user per month ([Quickest](https://quickestimate.co/best-solar-crm/india)).
- Quickest is ₹6,999 per user a year with a 3-user minimum, about ₹1,750/month.
- 60Hertz charges $20 per site per month; Solar Sanchalak sells per-site annual plans ([SourceForge](https://sourceforge.net/software/solar/india/)).
- **There are price lists but no customer counts or revenue, so this is medium proof.**
- CEEW and Bridge to India say few rooftop O&M providers are viable because customers resist long contracts ([Bridge to India](https://bridgetoindia.com/rooftop-solar-om-needs-urgent-policy-intervention/)). **That weakens the "5-year O&M duty" hedge.**

**The policy cliff, checked:**
- **Phase 2 "would probably commence in March next year"**, and a 3–4-month extension is under consideration. Consultations are "preliminary" ([Energetica](https://www.energetica-india.net/news/mnre-plans-second-phase-of-pm-surya-ghar-by-march-2027); [Business Standard](https://www.business-standard.com/india-news/govt-weighs-industry-proposals-for-next-phase-of-rooftop-solar-scheme-126080501770_1.html)).
- The next phase may add stricter service obligations, which would help this idea.
- **But first revenue (Feb–May 2027) lands exactly on the transition.**

**Variable cost per vendor:**
- Photos: about 10 per install plus 5 per service visit.
- **OCR of inverter serials by AI vision costs about ₹0.3 per photo.**
- WhatsApp service reminders to homeowners.
- Payment gateway; support ₹150–400.

| Plan | Photos/month | Variable cost | Gross margin | Gross margin without auto-OCR |
|---|---|---|---|---|
| ₹999 (≈17 installs, 500 systems) | ~480 | ₹340 | 66% | 80% |
| ₹2,499 (≈100 installs, 3,000 systems) | ~2,900 | ₹1,284 | **49%** | 83% |
| ₹4,999 (≈300 installs, 8,000 systems) | ~8,000 | ₹3,217 | **36%** | 84% |

**Blended:**
- Mix: 60% on ₹999, 30% on ₹2,499, 10% on ₹4,999. **ARPU about ₹1,850; contribution about ₹1,300 (70%)** with OCR limited.

| Metric | Value |
|---|---|
| CAC | ₹3,500–4,500 (public vendor list per DISCOM, free FQI pack, distributors, YouTube) |
| Churn | 6% base; 9% if there is a gap between phases |
| Payback | about 3 months |
| **Vendors needed for ₹1 Cr** | **about 450–500 (1.5% of 29,469 active vendors)** |
| Months to ₹1 Cr ARR | **22** (base) to **never** (cliff case: 9% churn, flat adds) |
| Cash before break-even | ₹3–5 lakh |

**Veto: No.** The unit economics work. The risk is demand timing driven by policy.

**Must-have (metering):**
- **Charge per install file (about ₹49) plus per service system (₹1–2/month), not by plan bands.**
- **Serial OCR off by default** (manual entry or barcode scan), so gross margin stays ≥ 75% on big vendors.

**What would move the score:**
- **Up (to 6–7):** phase 2 notified with a service-record rule and no gap; 20 vendors paying through the March 2027 transition.
- **Down:** a gap of 3 months or more between phases; MNRE shipping a vendor app.

---

## D. Society Khata (Maharashtra housing-society books under the 2026 Rules). **Score 4/10**

**Does the software-spend proof hold? It proves the wrong job and the wrong channel.**
- **MyGate's ₹173.5 Cr from about 25k societies is mostly gate and security revenue**, not books.
- **ADDA calls itself "the default platform for accounting service providers and auditors across Maharashtra"** (25k+ societies) and runs an Accounting Service Partner programme ([ADDA](https://contact.adda.io/housing-society-managment-software-maharashtra); [ADDA ASP](https://ind.adda.io/accounting-service-partner)). **The proposed channel, society accountants, is already ADDA's channel.**
- Price anchors run from ₹2/flat (SocietyKit, minimum 500 flats) to ₹15–30/flat (NoBrokerHood FAQ) ([Techjockey](https://www.techjockey.com/detail/societykit); [NoBrokerHood](https://www.nobrokerhood.com/blog/faqs-on-society-erp/)).
- **Accountants themselves are cheap.** One Thane provider lists audit preparation at ₹520 per society per year ([blog](https://accounting-services-mumbai.blogspot.com/2023/01/housing-society-accounting-services-in.html), old, single source).

**Variable cost per society per month:**
- Bank and UPI matching: ₹10.
- 40 WhatsApp bills plus defaulter reminders: ₹7.
- Payment gateway: ₹9–11.
- Support for secretaries and treasurers: ₹25 via accountants, ₹100 direct.
- Tally migration of 2–4 hours, amortised over 2 years: about ₹65.

| Route | Price per society/month | Variable cost | Gross margin | Societies for ₹1 Cr |
|---|---|---|---|---|
| Direct, minimum | ₹399 | ₹195 | 51% | 2,089 |
| Direct, 60 flats | ₹480 | ₹197 | 59% | 1,736 |
| **Accountant plan (₹2,999 ÷ 15)** | **₹200** | ₹115 | **43%** | **4,167 (3.3%)** |

**The accountant plan undercuts the direct minimum by half**, and accountants will choose it.

| Metric | Value |
|---|---|
| CAC | ₹10–20k per accountant, i.e. ₹700–1,300 per society; ₹3–6k per society direct |
| Churn | 15–25% a year |
| Months to ₹1 Cr ARR | **22**, but only if 40 → 200 societies a month (about 13 accountants a month) can be won from ADDA; realistically 36+ |
| Cash before break-even | **₹13 lakh+**, mostly migration labour |

**Veto: No.** But at ₹200 per society and 43% margin the numbers are thin.

**Must-have (pricing):**
- **Price per society at ≥ ₹299 wholesale for accountants** (they resell at ₹399+), not ₹2,999 for 15.
- **Make Tally import self-serve**, so migration costs nothing to us.

**What would move the score:**
- **Up:** 10 accountants each running 15+ societies that are *not* on ADDA, each committing at ₹299/society.
- **Down:** ADDA shipping a 12%-interest recalculator and the Y-4/5/6 packs (it is already blogging about the rules).

---

## E. Suchna (DPDP legacy-notice sender and consent ledger). **Score 4/10**

**Does the software-spend proof hold? Weakly.**
- **Price anchors:**
  - Consently: about ₹2.4–5 per consent (vendor comparison pages).
  - Flat-price DPDP tools: ConsentOS from ₹2,999/month, Consiva ₹5,999, truConsent from ₹8 lakh ([Capterra ConsentOS](https://www.capterra.in/software/1102983/ConsentOS); [Techjockey Consiva](https://www.techjockey.com/detail/consiva-ai); [Capterra truConsent](https://www.capterra.co.uk/software/1104617/truConsent)).
- **Competitors:** Digio CoTrust and consent.in already market legacy-notice workflows.
- **No customer counts for any DPDP tool.**
- ₹0.50 per record is cheap against these anchors, but **the market is crowded and the buyer's deadline is soft**: "as soon as reasonably practicable", with main duties starting 13 May 2027.

**Per customer with 1 lakh records:**
- **One-time ₹50,000** notice fee, about 90% margin; our compute is about ₹0.02–0.05 per record.
- **Plus ₹1,999/month** for the ledger.
- **Message cost is passed through:**
  - SMS: ₹11–30k.
  - WhatsApp: ₹11.5k if Meta classes the notice as utility, **₹86k if it classes it as marketing**.
- **The message bill can exceed our fee, so bad-debt risk is real unless messages are prepaid.**

| Metric | Value |
|---|---|
| Recurring ARR per customer | ₹24k |
| **Customers needed for ₹1 Cr recurring** | **about 417** |
| CAC | ₹30,000–80,000 (NBFC, hospital and edtech compliance buyers, law-firm referral fees, a 2–6-month cycle) |
| Net CAC after the one-time notice margin | about ₹13k |
| Churn | 3–4%/month once the notice wave is done |
| Months to ₹1 Cr ARR | **47–71** |
| Cash before break-even | about ₹10 lakh |

The one-time notice fees make cash flow work, but they are not ARR.

**Veto: No** as unit economics. **But the recurring base is too slow to reach ₹1 Cr in a reasonable time.**

**Must-have (pricing):**
- **Collect message credits and the ₹0.50/record notice fee in advance, before any send.**
- **Price the ledger by records retained** (₹1,999 per 50k) so it grows with the customer.

**What would move the score:**
- **Up:** the Board publishing an enforcement order on legacy notices; 5 NBFCs or hospital chains prepaying notices of 1 lakh records or more.
- **Down:** Leegality, Digio or WhatsApp providers bundling legacy notices free.

---

## Comparison (my model)

| idea | ARPU | gross margin | CAC | churn | payers for ₹1 Cr | months to ₹1 Cr | cash needed |
|---|---|---|---|---|---|---|---|
| A Theka Desk | ₹3.8–4.8k per site/mo | 72–88% | ₹15–30k | 2–3%/mo | 173–220 sites (≈0.4%) | 22–39 | ₹10–26 lakh |
| B Naya TDS | ₹750 per firm/mo | 73% | ₹3–4k | 20–30%/yr | 1,110–1,300 firms | 21–43 | ₹7–12 lakh |
| C Surya Seva | ₹1,850 per vendor/mo | 70% (36–49% with auto-OCR on big plans) | ₹3.5–4.5k | 6–9%/mo | 450–500 vendors (1.5%) | 22 to never (policy cliff) | ₹3–5 lakh |
| D Society Khata | ₹200–480 per society/mo | 43–59% | ₹0.7–6k | 15–25%/yr | 1,700–4,200 societies | 22 (optimistic) to 36+ | ₹13 lakh+ |
| E Suchna | ₹2k/mo + one-time ₹0.50/record | ~90% on fees | ₹30–80k (net ~₹13k) | 3–4%/mo | ~417 customers | 47–71 | ~₹10 lakh |

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Theka Desk | 7 | No | Bill per *active* contractor (₹499, minimum ₹2,999 per site); February pack separate; consultant white-label at a per-contractor wholesale price; automatic ECR/ESIC parsing so support stays ≤ ₹100 per contractor | Will contractors upload monthly without being chased, and will finance teams actually hold invoices on the flag (Rule 98(8))? |
| B. Naya TDS Desk | 4 | No: margin is fine, but the price is above incumbents (CA-TDSMAN ₹4,900 unlimited TANs; KDK and TaxCPC already cloud multi-TAN) | Meter per statement generated (₹49–99 per return); free TRACES bulk PAN verification, never a paid PAN API | Which job do Saral, Gen, TDSMAN and KDK fail at, so that a CA would switch? |
| C. Surya Seva Desk | 5 | No | Meter per install file (~₹49) plus per service system (₹1–2/month); auto-OCR off by default so gross margin stays ≥ 75% | Does phase 2 start in March 2027 without a gap, and will vendors pay for O&M records after the subsidy ends? |
| D. Society Khata | 4 | No: but thin at ₹200 per society and 43% margin | Accountant wholesale ≥ ₹299 per society, not ₹2,999 for 15; self-serve Tally import | Can it win accountants from ADDA, which already calls itself the default platform for Maharashtra society accountants? |
| E. Suchna | 4 | No: but ₹1 Cr recurring takes 4–6 years | Prepaid message credits and notice fees before any send; ledger priced by records retained | Will mid-size firms pay before the Board enforces, when Digio, consent.in and Leegality offer the same, some with free tiers? |

---

## Round 2 — A2 and C2

I re-ran my round-1 model on the pricing in `/Users/rajakumar/ventures/research/cycle4-pivot.md`, with the same inputs, fixed costs and calibration as round 1. The model is in `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle4r2.py`. CAC, churn, channel mix and contractor-sharing ratios are still my assumptions.

**What I checked (3 searches):**
- **PM Surya Ghar:** still no announcement. A 3 Nov 2026 report repeats that phase 2 will "probably" begin in March 2027, and the 3–4-month extension is still only under consideration ([Energetica](https://www.energetica-india.net/news/mnre-plans-second-phase-of-pm-surya-ghar-by-march-2027)).
- **The rooftop mix:** residential is 82–84% of rooftop additions, i.e. almost all of it is under the scheme; C&I is about 16–18% and goes to larger EPCs ([pv magazine](https://www.pv-magazine.com/2026/05/29/residential-segment-accounts-for-82-of-indias-rooftop-solar-additions-in-q1-2026-mercom/); [Mercom H1](https://mercomindia.com/india-added-6-6-gw-of-rooftop-solar-capacity-in-1h-2026)).
- **Contractor-check competitors:**
  - Mynd Solution sells a managed service that verifies "each contractor's PF, ESI and wage compliance before their invoices are cleared" ([Mynd](https://www.myndsolution.com/vendor-compliance/)).
  - Simpliance software lists at ₹10–20k a year; its vendor audits are quote-only ([Simpliance](https://simpliance.in/simpliance-classic)).
  - **So the invoice-gating job is already paid for**, both as enterprise software and as a managed service.

### A2. Theka Passport. **Score 7/10 (unchanged). Veto: No.**

**Per site with 8 active contractors:**
- Variable cost per contractor is about ₹55–113 (parsing, reminders, storage, support). It is split across however many paying sites that contractor serves.
- Payment gateway is added per contractor-site pair.

| Channel | ARPU (incl. Feb pack) | Gross margin at 1.0 sites per contractor | at 1.3 | at 2.0 |
|---|---|---|---|---|
| Direct (₹499, min ₹2,999, pack ₹9,999) | ₹4,825 | 72–85% | 76–87% | 81–90% |
| Consultant wholesale (₹299; pack assumed ₹6,999) | ₹2,975 | 56–77% | 63–81% | 71–85% |

| Metric | Value |
|---|---|
| Blended ARPU | **₹3,900** if 50% of sites come through consultants; **₹3,530** at 70% |
| Contribution | about ₹2,600–3,050 |
| CAC | ₹15k base; ₹25k slow; ₹10k if the contractor network works (contractors bring their next site) |
| Churn | 2–3%/month |
| Payback | **3–10 months** (about 5 in base) |
| LTV/CAC | 3–10 |
| **Sites needed for ₹1 Cr** | **about 214–242** (round 1: 173–220) |
| Months to ₹1 Cr ARR | **24** (base) / **42** (slow) / **20** (network case) |
| Cash before break-even | **₹9–22 lakh** (₹5 lakh in the network case) |

**What improved:**
- Metering is per active contractor, as I asked.
- Consultants get a per-contractor wholesale price, as I asked.
- **The proof of spend on the exact job is now stronger.** Enterprise CLMS (eSparsh), Simpliance case studies and Mynd's managed service all clear invoices against compliance, so the job is paid for today. The pivot's offer is a cheaper, contractor-shared version of it.
- **The liability is in the OSH Code itself** (s.55(3)), so it applies in every state.
- **The contractor passport is the one change that could lower both CAC and variable cost** over time, but only once contractors serve 2 or more paying sites.

**What is still wrong:**
- **The ₹299 wholesale has no stated site minimum.** A consultant site with 3 contractors yields about ₹1,480 a month.
- **A consultant-heavy mix lowers ARPU by 20–27%**, so the plan needs about 25% more sites than round 1.
- **"Contractors free" can create unbilled support** for contractors whose sites are not paying.
- **Early on the network is thin**: likely 1.0–1.3 paying sites per contractor, so the variable-cost savings arrive late.
- The two pieces of evidence I asked for in round 1 still do not exist: contractors uploading without being chased, and finance actually holding an invoice on our flag.

**This is why the score stays at 7 rather than rising.** The real gains (proof of the job, Code-level liability, a possible network) are offset by lower ARPU and unproven behaviour.

**Pricing must-have:**
- **A consultant floor of ₹1,799 per site per month and ₹6,999 for the pack.**
- **Bill each site–contractor pair in full**, with no discount when a contractor is shared; the sharing should improve our margin, not cut the price.
- **A passport is free only while it is linked to at least one paying site.** Otherwise it is self-serve with no human support.

**What would move the score:**
- **Up (to 8):** at least 3 consultants each onboarding 5 or more sites at ₹299 within 60 days; at least 70% of contractors uploading without a call in month 2; at least one documented invoice hold; at least 20% of contractors serving 2 or more paying sites by month 6.
- **Down (to 6):** consultant sites averaging fewer than 5 contractors with no floor; contractors refusing to share one passport across clients.

### C2. Surya Seva (per-file pricing). **Score 5/10 (unchanged). Veto: No.**

**Unit cost:**
- **₹49 per install file:** variable cost ₹10–16 (in-app photos kept 5 years, consumer OTP countersign, PDFs, about 5 messages, support, payment gateway). **Gross margin 67–80%.** Native capture removes the OCR cost that hurt big plans in round 1.
- **₹2 per service system per month:** variable cost ₹0.3–0.5. **Gross margin 75–85%.**

**By vendor size** (I assume 30% of installed systems are put in the maintenance register):

| Vendor (my mix) | Share of vendors | Files/month | Billed per month | Contribution |
|---|---|---|---|---|
| Small | 50% | 5 | ₹305, **rounded up to the ₹499 minimum** (about ₹100 per file effective) | ₹372 |
| Medium | 35% | 17 | ₹1,133 | ₹802 |
| Large | 15% | 100 | ₹6,700 | ₹4,990 |
| **Blended** | | | **₹1,651** | **₹1,215 (74%)** |

- **Large vendors are about 61% of revenue.** They are also the ones most likely to have their own CRM or ERP (Frappe and others), which is a concentration risk.

| Metric | Value |
|---|---|
| CAC | ₹4–5k (public vendor lists, free defect-proof tool, distributors, YouTube) |
| Churn | 6–8%/month, with a spike in month 4 when small vendors hit the ₹499 minimum |
| Payback | about 3–4 months |
| **Vendors needed for ₹1 Cr** | **about 505–556** (1.7–1.9% of active vendors) |
| Months to ₹1 Cr ARR | **25** (base) / **28** (if Apr–Jul 2027 volume falls to 40% and then recovers) / **45** (slow case) |
| Cash before break-even | **₹3–6 lakh** |

**What improved:**
- Per-file pricing follows volume, as I asked.
- Native capture removes the OCR cost.
- The 5-year maintenance register is an add-on, not the core.
- DISCOM-delay logging gives the clock a clear job.
- Cash need stays low.

**What is still wrong:**
- **The policy risk is unchanged and unannounced.** First revenue (Feb–May 2027) lands on the phase transition.
- **The "not tied to the subsidy" hedge is thin.** Residential is 82–84% of rooftop and almost all of it is under the scheme. C&I files go to larger EPCs, not the small vendors this targets.
- The ₹499 minimum from month 4 makes small vendors pay about ₹100 per file.
- Revenue depends on the largest 15% of vendors.
- **My round-1 condition for moving up has not happened:** phase 2 notified, ideally with a service-record rule.

**Pricing must-have:**
- **Replace the ₹499 minimum with prepaid file credits** (for example 10 for ₹449 or 25 for ₹999, valid 12 months), so small vendors pay per file without a monthly floor.
- **Volume pricing for large vendors** (₹29–39 per file above 50 a month), to keep the 61% of revenue they bring.
- The register stays at ₹2 per system per month.

**What would move the score:**
- **Up (to 6–7):** a phase-2 notification with no gap, especially one that requires service records; 20 vendors buying credits through the March 2027 transition; 5 large vendors using it for a full month.
- **Down (to 4):** a gap of 3 months or more between phases; MNRE launching a vendor app for defect proof.

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| A2. Theka Passport | 7 | No | Consultant floor ₹1,799 per site and ₹6,999 pack; each site–contractor pair billed in full; free passports only while linked to a paying site | Will contractors share one passport across 2+ paying sites, and will finance hold invoices on our flag? |
| C2. Surya Seva | 5 | No | Prepaid file credits instead of the ₹499 minimum; volume pricing for large vendors | Does phase 2 start in March 2027 without a gap, and will large vendors (61% of revenue) use this instead of their own CRM? |
