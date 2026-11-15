# Cycle 3 panel review: CFO / unit economics (2026-11-14)

**Panelist:** unit-economics and pricing analyst (Indian SaaS and consumer subscriptions). Same persona and lens as cycles 1–2.

**Question for each idea:** can a solo founder make the numbers work? I look at ARPU, variable cost, gross margin, CAC by channel, churn, payback, months to ₹1 Cr ARR, and cash needed before break-even.

I checked price anchors with 9 new searches. I did not anchor on the researchers' rankings.

## Common inputs

**Carried from cycles 1–2:**
- WhatsApp utility message: ₹0.115 at Meta's rate.
- Razorpay: 2.36%.
- Cheap LLM: $0.10 / $0.40 per 1M tokens.
- Aadhaar eSign: ₹10–40.
- All buyers are GST-registered businesses, so prices are ex-GST and GST is neutral.
- Fixed costs: ₹40k/month excluding founder pay, plus idea-specific add-ons (stated in each section).

**Assumptions:** CAC, churn and ramp figures are my assumptions, not data.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle3.py`

---

## A. Remit Desk (Forms 145/146 for CA firms). **Score 6/10**

**Price anchors (checked)**
- **What CAs charge per Form 146 (15CB):** from ₹2,499 per remittance (Patron), with a market norm of ₹2,000–5,000 ([Patron](https://www.patronaccounting.com/foreign-remittance-certificate-15ca-15cb)). The 1.5–5k range comes from the source report.
- **What CAs pay for software today:** Gen TDS, which includes 15CA/15CB and Forms 145/146 filing, costs **₹6,000 to install plus ₹3,500 a year** ([SoftwareSuggest](https://www.softwaresuggest.com/gentds); [Techjockey](https://www.techjockey.com/detail/gen-tds-software)). The software anchor is therefore under ₹300 a month.
- **Volume:** about 12 lakh Form 146 certificates a year (ITD note, via the source report). CBDT publishes no split by part ([TaxGuru](https://taxguru.in/income-tax/form-15ca-guide-applicability-parts-procedure-common-issues.html)).

**Volume is skewed.**
- 12 lakh a year ÷ 15–25k certifying firms is **about 4–7 certificates per firm per month on average**.
- So the professionals report's **free tier of 5 a month would cover the median certifier**.
- Revenue would come only from the heavy minority, and CBDT's 2026 drive is targeting exactly those heavy issuers.

**Variable cost:** about ₹5 per certificate (invoice extraction plus nature-of-payment suggestion, about ₹1–3 of LLM; vault and payee link; email to foreign payees, because WhatsApp to foreign numbers costs more). Per-plan margins:

| Plan | Usage | Effective ₹ per cert | Variable cost | Gross margin |
|---|---|---|---|---|
| ₹999 for 25, then ₹39 | 30 certs | 40 | ₹283 | 76% |
| ₹1,999 for 30 (shortlist) | 30 certs | 67 | ₹306 | 85% |
| ₹2,999 unlimited | 100 certs | 30 | ₹784 | 74% |
| ₹2,999 unlimited | 300 certs | **10** | ₹1,784 | **41%** |

**How much of the national market ₹1 Cr needs:**

| Effective price per cert | Certs a year for ₹1 Cr | Share of national volume |
|---|---|---|
| ₹39 | 2.56 lakh | 21% |
| ₹67 | 1.49 lakh | 12% |
| **₹99** | **1.01 lakh** | **8.4%** |
| ₹149 | 0.67 lakh | 5.6% |

**Fixed cost:** an international-tax CA must review the treaty table, which I put at about ₹35k/month. Total fixed cost is therefore about ₹75k/month.

**CAC by channel** (assumptions)

| Channel | CAC |
|---|---|
| ICAI branch CPE talks | about ₹0 cash; slow |
| BCAS/IFA events (₹25–75k each) | ₹3,000–6,000 per firm |
| "Form 146" search ads plus free readiness check | ₹2,000–5,000 per firm |
| Fintech referral partners | revenue share |
| **Blended** | **₹4,500–6,000 per paying firm** (researchers estimate ₹1,000–1,500, which I consider optimistic) |

**Churn:** 4–5%/month. Switching cost is low until payee memory and the certificate register have built up.

| Metric | Value |
|---|---|
| ARPU per paying firm | about ₹1,600 |
| Contribution | about ₹1,250 |
| Payback | 3.6–5.7 months |
| LTV/CAC | 3–7 |
| Paying firms needed for ₹1 Cr | about 520–600 |
| Months to ₹1 Cr ARR | **23** (10 → 40 firms/month) to **42** (slow case) |
| Cash before break-even | **₹7–13 lakh** |

**Veto: No.** Unit margins are good, and the end customer already pays ₹2,500 per certificate.

**Must-have (pricing/metering):**
- **Bill per certificate (₹99, or packs such as 30 for ₹1,999).**
- **No unlimited plan.**
- **No recurring free tier:** 3 free certificates once, not 5 a month.

**What would move the score:**
- **Up (to 7):** proof that at least 300 firms issue 20 or more certificates a month and will pay ₹67–99 each; 5 pilot firms measuring the time saved per certificate.
- **Down:** the free offline utility or Gen TDS adding payee links and treaty tables; CBDT simplifying Part C.

---

## B. EO Desk (EPCG / Advance Authorisation EODC). **Score 5/10**

**Price anchors (checked)**
- **No per-licence consultant fee is published.** Afleo, Kireeti and the IndiaMART listings all say "request a quote" ([IndiaMART EPCG](https://m.indiamart.com/impcat/epcg-licensing-services.html); [Kireeti](https://www.kireeticonsultants.com/epcg-direct-import)).
- The only figure is one IndiaMART listing at ₹5,000–25,000 per service (source report).
- Government fees are small: ₹100–5,000 for MSMEs under Appendix 2K ([Corpseed](https://www.corpseed.com/service/epcg-authorisation)).
- **I cannot anchor the ₹1,500 price.** I can only compare it with the duty at stake: lakhs per authorisation, plus interest on default (CESTAT).

**Per active authorisation per year (₹1,500):**
- Parsing the authorisation PDF once: ₹5.
- Importing shipping bills each month: ₹0.5.
- About 12 alerts: ₹1.4.
- Payment gateway: ₹42.
- Support: ₹100.
- **Variable cost about ₹149, so gross margin is 90%.**

**₹1 Cr needs 6,667 active authorisations**, about 6% of the roughly 1.1 lakh active stock (unverified estimate).

**CAC by channel** (assumptions)

| Channel | CAC |
|---|---|
| IndiaMART/consultancy outbound to DGFT consultants | ₹10,000–20,000 per consultant, including loading existing licences |
| EPC webinars (EEPC, CHEMEXCIL) | ₹5,000–15,000 per consultant |
| Exporters direct (₹4,999/yr for 5) | ₹3,000–6,000 each; slow payback |

**Churn:** 3–4%/month at consultant level. Authorisations are sticky: 6-year EO for EPCG, 18 months for AA.

| Metric | Value |
|---|---|
| ARPU per consultant | about ₹5,000/month (40 authorisations × ₹1,500 ÷ 12) |
| Contribution | about ₹4,500 |
| Payback | 3–7 months |
| LTV/CAC | 3.5–10 |
| Consultants needed for ₹1 Cr | about 170 (at 40 authorisations) to 270 (at 25) |
| Months to ₹1 Cr ARR | **22** (base) to **51** (25 authorisations each, ₹20k CAC) |
| Cash before break-even | **₹3–10 lakh** |

**What is wrong:**
- Consultant fees are opaque and the consultant count is unknown.
- Exporters may expect this free from their consultant.
- DGFT keeps automating (ICEGATE-only EODC duty data, special drives).
- The numbers depend entirely on authorisations per consultant, which nobody has measured.

**Veto: No.**

**Must-have (pricing):** **₹1,500 per active authorisation per year, billed annually in advance when the authorisation is loaded.** It stays billable until the EODC is issued or the authorisation is regularised. That matches the 6-year obligation and turns the backlog into prepaid revenue.

**What would move the score:**
- **Up:** 5 consultants each loading 25 or more authorisations and prepaying; any published per-licence consultant fee.
- **Down:** a DGFT EO-monitoring dashboard for exporters; consultants averaging fewer than 15 authorisations each.

---

## C. GST Rescue Desk (registration-to-revival for practitioners). **Score 5/10**

**Price anchors (checked)**
- **Revocation services:** IndiaFilings ₹2,899 + GST; others ₹4,999–7,999 (source report). Our ₹149 case pack is 2–5% of what the practitioner earns.
- **What practitioners pay for software:**
  - TCS ION Tax Consultant: ₹12k–20k a year ([FitGap](https://us.fitgap.com/products/056914/tcs-ion-gst-compliance-solution)).
  - MyGSTcafe Professional: ₹8,850 a year ([Techjockey](https://techjockey.com/detail/mygstcafe)).
  - So ₹999/month (₹12k a year) is at the top of their current spend.
- **Free substitutes:** **GSTZen's bulk GSTIN validator and search are free**, and its paid API costs **₹5 per call** ([GSTZen](https://gstzen.in/pricing-tax-practitioner)). Other feeds run ₹0.1–1 per call ([knowyourgst](https://www.knowyourgst.com/question/information-regarding-price-of-gst-per-api-call/6656); [Infyner](https://www.infyner.com/api-pricing)).

**The data feed decides the margin.** Watching 200 GSTINs (status check plus a return-status check):

| Cost per call | Daily (6,200 calls) | Weekly (1,000 calls) |
|---|---|---|
| ₹0.1 | ₹620 | ₹100 |
| ₹0.3 | ₹1,860 | ₹300 |
| ₹1 | ₹6,200 | ₹1,000 |
| ₹5 | **₹31,000** | ₹5,000 |

**Per practitioner (₹999 + 3 case packs × ₹149 = ₹1,446):**

| Data cost per month | Gross margin |
|---|---|
| ₹100 | 78% |
| ₹300 | 64% |
| ₹1,000 | 16% |

- The **free "client-list risk scan"** of 500 GSTINs costs ₹300–5,000 per scan in API calls. It must be capped.

**CAC by channel** (assumptions)

| Channel | CAC |
|---|---|
| TaxGuru / CAclubindia / Telegram content | ₹1,500–3,000 |
| Tally/Busy resellers | 20–30% revenue share |
| Free risk-check page leads | ₹1,000–3,000, plus data cost |
| **Blended** | **₹3,500–5,000** |

**Churn:** 6–8%/month. Small accountants are price-sensitive, and Rule 14A's fast registrations reduce the pain.

| Metric | Value |
|---|---|
| Contribution | about ₹960 (at ₹0.3/call, weekly) |
| Payback | 3.6–6 months |
| LTV/CAC | 2–5 |
| Practitioners needed for ₹1 Cr | about 580–640 |
| Months to ₹1 Cr ARR | **19** (15 → 60 practitioners/month) to **38** (slow case) |
| Cash before break-even | **₹4–12 lakh** |

**Veto: No, conditional.** Daily polling of every GSTIN at ₹1 or more per call cannot work at ₹999. At ₹5 per call it costs ₹31k a month per account.

**Must-have (metering):**
- **Price per watched GSTIN** (for example ₹5 per GSTIN per month, minimum ₹999).
- **Poll weekly, or when a filing date or deadline is near**, keeping data cost at **≤ ₹1 per GSTIN per month**.
- **Cap the free scan at 50 GSTINs.**

**What would move the score:**
- **Up:** a written GSP/ASP quote at ₹0.3 per call or less, with terms that permit this use; 20 practitioners buying revival packs in the first month.
- **Down:** GSTN adding cancellation and three-year-bar alerts itself; the only lawful feed costing ₹1 or more per call.

---

## D. FCRA Desk (FC-4 / FC-6F working papers for CAs). **Score 4/10**

**Price anchors (checked)**
- **No published CA fee for FC-4.** There is no government fee for FC-4. A CA certificate is needed only when foreign contribution was received or used ([IncorpX](https://www.incorpx.io/guide/how-to-file-fcra-annual-return-fc-4); [FMSF](https://www.fmsfindia.org.in/news/dyk-released-on-the-last-date-for-filing-annual-return-under-fcra-2010-in-form-fc-4-is-31st-december-non-compliance-may-face-penalty-cancelation-or-procesuction)).
- Patron sells full NGO compliance from ₹9,999 a year, and website disclosure help from ₹7,500 ([Patron](https://www.patronaccounting.com/fcra-fc-4-annual-return)).
- Sevastack (NGO software with FC-4 features) is free.

**Per NGO per year (₹3,999):**
- Tagging bank and Tally transactions: ₹60.
- Storage: ₹20.
- Payment gateway: ₹111.
- Support during the December peak: ₹300.
- **Variable cost about ₹491, so gross margin is 88%.**

**The ceiling is the problem:**

| Effective price per NGO per year | NGOs needed for ₹1 Cr | Share of the 14,466 FCRA NGOs |
|---|---|---|
| ₹3,999 (direct) | 2,501 | **17%** |
| ~₹3,000 (CA plan blend) | 3,333 | **23%** |

- **The one-time FC-6F pack** is a ₹2.9 Cr pool even at 100% take-up, and about ₹29 lakh at 10%. That wave ends on 21 Jun 2027.
- The base has halved since 2015, and the Amendment Bill could shrink it further.
- Revenue bunches before 31 December.

**CAC:**
- ₹5,000–10,000 per CA firm, through co-hosted webinars at ₹20–50k each and SDR outreach.
- About ₹1,500–3,000 per NGO.

**Churn:** 20–30% a year, plus shrinkage of the base.

**Path to ₹1 Cr:**
- **Not credible from FCRA alone.**
- The ₹499 RNPO/80G calendar would need about 20,000 trusts (4.6% of the 4.3 lakh base). That is a different product, in a space with free competitors.
- **Cash need is low (₹2–4 lakh)**, but this is a ₹20–40 lakh business.

**Veto: No.** Unit margins work. The score reflects the ceiling and political exposure.

**Must-have (pricing):**
- **Annual prepay per NGO, collected before the FC-4 season** (September–October).
- The **FC-6F pack priced as a separate one-time ₹1,999**, never bundled free.

**What would move the score:**
- **Up:** CA firms each serving 20 or more FCRA NGOs found in quantity; the RNPO add-on proven paid, not free.
- **Down:** the Amendment Bill passing with asset vesting, shrinking the base further.

---

## E. Transfer Desk (used-car RC transfer for dealers). **Score 4/10**

**Price anchors (checked)**
- **Market price of a transfer:** ₹3,000–3,600 in Delhi, ₹7,000–8,000 in Hosur and ₹13,000–14,000 in Muzaffarpur, against an official fee of about ₹500–800 (EVOI, via source report). Agent fees come on top of the official fee ([Autocar India](https://www.autocarindia.com/auto-features/how-to-transfer-vehicle-ownership-in-india-process-documents-fees-explained-441160); [Bajaj](https://www.bajajgeneralinsurance.com/blog/motor-insurance-articles/rc-transfer-fee-in-india.html)).
- **What dealers pay for software:** Indian used-car DMS tools cost about ₹1,000–1,500/month. VehicleERP is ₹1,499/month; MotorIQ is ₹25,999 a year ([chatgate on VehicleERP](https://chatgate.ai/en/post/vehicleerp); [Capterra MotorIQ](https://www.capterra.com/p/10041776/MotorIQ/)).

| Line | Software-led ₹299 (faceless states only) | Managed ₹1,499 + government fee |
|---|---|---|
| Variable cost | ₹41 (status messages, storage, gateway, support) | agent ₹800–1,200 + ops ₹150 + gateway ₹42 |
| **Margin** | **86%** | **7–34%** (₹107–507) |

**Blended unit (70% software, 30% managed):**
- Revenue ₹659 per transfer; **gross profit ₹273 (41%)**.
- **₹1 Cr of "revenue" is mostly agent pass-through and yields only about ₹41 lakh of gross profit.**
- In Uttar Pradesh and Bihar, where the market rate is ₹13–14k, a fixed ₹1,499 cannot buy an agent, so managed jobs there would lose money.

**CAC:** field sales at ₹3,000–5,000 per dealer (researcher), in dense clusters.

**Churn:** 7–10%/month. Dealers already have agent relationships and can switch back at no cost.

| Metric | Value |
|---|---|
| Gross profit per dealer | ₹819 (3 transfers/month) to ₹1,366 (5/month) |
| Payback | 3–6 months |
| Dealers needed for ₹1 Cr revenue | about 250–420 |
| Months to ₹1 Cr revenue | **11–28** |
| Cash before break-even | **₹5–19 lakh** (includes an ops person and agent float, ₹30k/month fixed) |

**What is wrong:**
- This is an operations business with 7–34% margins on its main line.
- It depends on informal RTO costs that software cannot remove.
- Dealers switch away easily.
- The software-only line works only where Aadhaar faceless transfer exists.
- MoRTH is studying reforms.

**Veto: No.** But a **flat national ₹1,499 managed price is vetoed**, because it loses money wherever agents cost more than about ₹1,200.

**Must-have (pricing):**
- **Launch software-only at ₹299 per transfer, in faceless-transfer states only.**
- Price managed transfers **cost-plus per RTO**: government fee + quoted agent fee + a fixed ₹400–500 margin, shown before the sale. Never a flat national price.

**What would move the score:**
- **Up:** 30 dealers in one faceless state each doing 5 or more software-led transfers a month for 3 months.
- **Down:** VAHAN 4.0 e-KYC making transfers self-serve; CARS24 or Spinny offering transfers to dealers.

---

## Comparison (my model)

| idea | net ARPU | gross margin | CAC | churn | payback | months to ₹1 Cr | cash before break-even (excl. founder pay) |
|---|---|---|---|---|---|---|---|
| A Remit Desk | ~₹1,600 per firm/mo | 74–85% (41% on heavy "unlimited") | ₹4,500–6,000 | 4–5%/mo | 3.6–5.7 mo | 23–42 | ₹7–13 lakh |
| B EO Desk | ~₹3,100–5,000 per consultant/mo | ~90% | ₹10,000–20,000 | 3–4%/mo | 3–7 mo | 22–51 | ₹3–10 lakh |
| C GST Rescue | ~₹1,446 per practitioner/mo | 16–78% (depends on data cost) | ₹3,500–5,000 | 6–8%/mo | 3.6–6 mo | 19–38 | ₹4–12 lakh |
| D FCRA Desk | ₹3,000–3,999 per NGO/yr | ~88% | ₹1,500–3,000 per NGO | 20–30%/yr | under 1 yr | not credible (needs 17–23% of all FCRA NGOs) | ₹2–4 lakh |
| E Transfer Desk | ₹659 per transfer | 41% blended (7–34% managed) | ₹3,000–5,000 per dealer | 7–10%/mo | 3–6 mo | 11–28 (revenue, not profit) | ₹5–19 lakh |

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Remit Desk | 6 | No | Per-certificate billing (₹99, or 30 for ₹1,999). No unlimited plan. No recurring free tier (3 free once). | How many CA firms issue ≥ 20 certificates a month and will pay ₹67–99 each, when Gen TDS costs ₹3,500 a year and the average firm issues only 4–7 a month? |
| B. EO Desk | 5 | No | ₹1,500 per active authorisation per year, billed annually in advance when loaded, until EODC or regularisation. | Do DGFT consultants charge per licence and hold 25+ authorisations each, and how many consultants exist? (No price anchor found.) |
| C. GST Rescue Desk | 5 | No, conditional: daily polling at ≥ ₹1 per call cannot work at ₹999 | Price per watched GSTIN (≈ ₹5/month, minimum ₹999). Weekly or deadline-triggered polling at ≤ ₹1 data cost per GSTIN per month. Free scan capped at 50 GSTINs. | What does a lawful GSP/ASP GSTIN-status feed cost per call at scale, given GSTZen offers free bulk validation? |
| D. FCRA Desk | 4 | No: margins are fine, but ₹1 Cr needs 17–23% of a shrinking 14,466-NGO base | Annual prepay per NGO before the FC-4 season. FC-6F pack priced separately at ₹1,999 one-time. | Are there enough CA firms serving 20+ FCRA NGOs, and will the base survive the Amendment Bill? |
| E. Transfer Desk | 4 | No, but a flat national ₹1,499 managed price is vetoed (it loses money where agents cost > ₹1,200) | Software-only ₹299 per transfer in faceless-transfer states first. Managed transfers cost-plus per RTO, quoted before the sale. | Will dealers leave their own agents, and can agents be held to a fixed price per RTO? |

---

## Round 2 — A2 Remit Desk

**Score: 6/10** (unchanged). **Veto: No.**

I re-ran my round-1 model on the A2 pricing in `/Users/rajakumar/ventures/research/cycle3-pivot.md`. The model is in `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle3r2.py`. Customer mix, CAC and churn are still my assumptions.

**What I checked (3 searches):**
- **The offline utility for Forms 145/146 is live from 15 Apr 2026** ([Taxscan](https://www.taxscan.in/top-stories/income-tax-dept-enables-offline-utility-for-forms-145-146-on-e-filing-portal-1444987); [CAclubindia](https://www.caclubindia.com/news/income-tax-portal-enables-offline-utility-for-forms-145-146-26456.asp)). Form 146 must be done before Form 145 Part C. No public bulk-JSON schema is documented.
- **No Form 146 working-paper or treaty-rate tool for CA firms** turned up ([BDO](https://www.bdo.in/en-gb/news/2026/new-tax-declaration-forms-introduced-for-nri-remittances) and the blogs are guides only).
- **Form 128** replaces Form 13 (s.395) from 1 Apr 2026. No published CA fee for it was found; one Pune blog quotes ₹5,000–15,000 for 15CB work ([nriinformation](https://nriinformation.com/property/lower-tds-certificate-nri-property-sale); [Pune blog](https://punerealityhub.pages.dev/blog/pune-property-checklist-nri-seller-2026)). TaxBuddy charges ₹16,949 for the lower-deduction service (round 1), so ₹299 per Form 128 pack is easy to justify.

### The packs pull the effective price down to about ₹52, not ₹99

**A rational buyer behaves like this:**
- A light firm (5 certificates a month) buys the 30-pack, which covers 6 months, at ₹67 each.
- Medium and heavy firms buy the 100-pack at ₹50 each.
- Packs last 12 months, so nobody pays ₹99 except one-off users.

| Segment (my mix) | Share of paying firms | Certificates a month | Revenue a month | Contribution (₹7.5 per cert + ₹100 support) |
|---|---|---|---|---|
| Light | 50% | 5 | ₹335 | ₹198 (59%) |
| Medium | 35% | 20 | ₹1,000 | ₹750 (75%) |
| Heavy | 15% | 60 | ₹3,000 | ₹2,450 (82%) |
| **Blended** | | **18.5** | **₹968**, plus Form 128 ₹60 and tie-out ₹20 = **₹1,047** | **₹782 (75%)** |

**How much of the national market ₹1 Cr needs:**
- At the **₹52 blended effective price, ₹1 Cr ARR needs about 800 paying firms and about 1.77 lakh certificates a year.** That is **about 15% of all 12 lakh certificates**.
- The pivot's "8.4% at ₹99" holds only if nobody buys packs.

**The add-ons add almost no revenue:**
- **The tie-out is free for any firm buying 10 or more certificates a quarter.** That is almost every paying firm, so it is a support cost with about ₹20/firm/month of revenue.
- **The Form 128 pack is high-margin but rare** (I assume 20% of firms, about 1 a month).

**Fixed costs went up:**
- The base is ₹40k/month.
- The treaty-table reviewer is about ₹35k/month.
- PI insurance is about ₹6k/month, at ₹50k–1 lakh a year.
- **Total about ₹81k/month.**
- The reused Nivida practice layer saves build time, not monthly cost.

**Light certifiers need near-zero CAC:**
- They contribute about ₹198 a month, so **a ₹3,500 CAC pays back in about 18 months**.
- They must come self-serve, through the free check and treaty pages. Paid acquisition only pays back on medium and heavy firms.

**The free public check:**
- If it calls an LLM, it costs ₹1–2 per run, which is ₹10–20k a month at 10k runs.
- It must be deterministic (rules plus stored treaty tables) and rate-limited.

### Updated unit economics

| Metric | Round 1 (A) | Round 2 (A2) |
|---|---|---|
| ARPU per paying firm | ~₹1,600 (assumed ₹67–99 and 30 certificates) | **~₹1,050** (₹52 effective, 18.5 certificates) |
| Gross margin | 74–85% | **~75%** (59% light, 82% heavy) |
| Paying firms needed for ₹1 Cr | 520–600 | **~800–880** |
| Share of national certificates | 8–12% | **~15%** |
| Months to ₹1 Cr ARR | 23–42 | **23** (15 → 60 firms/month, ₹4.5k CAC, 4% churn) to **39** (10 → 40 firms/month, ₹6k CAC, 5% churn) |
| Cash before break-even, monthly-equivalent model | ₹7–13 lakh | **₹15–29 lakh** |
| Cash, adjusted for pack prepay (estimate) | | **~₹6–20 lakh** (the first pack, about ₹3,500 per new firm, covers about 75% of CAC) |
| Monthly cash-positive | month 11–18 | month 15–27 |

**For comparison,** if the effective price really held at ₹99 the model gives ₹1 Cr in 15 months, ₹5.4 lakh of cash and about 440 firms. **The pack discounts are what weaken the case.**

### Why the score stays 6

**Real improvements:**
- My round-1 must-haves were adopted: per-certificate billing, no unlimited plan, no monthly free tier.
- The remitter link is more realistic than a payee link.
- Selling on diligence fits the CBDT drive.
- Prepaid packs improve cash timing.
- The offline utility being live removes one output risk.

**Not fixed, or new:**
- The pack ladder lowers the effective price by about 47% from ₹99.
- So the plan needs about 1.5× more firms and about 15% of national volume. That is the ceiling problem I raised in round 1, now more acute.
- The tie-out add-on is free to almost every buyer.
- Fixed costs are now ~₹81k/month.
- The evidence I asked for in round 1 does not exist yet: 300+ firms issuing 20+ certificates a month, and pilot firms paying ₹67–99. The pivot lists this as unresolved.

**Veto: No.** Every segment is contribution-positive, cash comes in as prepaid packs, and the payer already earns ₹1,500–5,000 per certificate. The economics work. They are just small: the pivot itself calls this a ₹10–30 Cr-a-year business.

### Remaining must-have (pricing)

**Hold the effective price at ₹75 or more per certificate:**
- Keep ₹99 for single certificates.
- 30-pack at ₹2,499 (₹83 each).
- 100-pack at ₹6,999 (₹70 each), valid 12 months.

**Charge for the tie-out:** include it only at 30 or more certificates a quarter; otherwise ₹499 per remitter per quarter.

**Keep the free public check deterministic and rate-limited.**

At ₹75 effective, ₹1 Cr needs about 1.33 lakh certificates a year (11%), not about 15%.

### Evidence that would move the score

**Up to 7:**
- In the first 30 days, at least 10 of the 20 design-partner firms prepay a pack at the ₹70+ effective price.
- Their median usage is at least 15 certificates a month.
- Measured time per certificate falls from hours to under 30 minutes, with repeat payees at least 40% of volume.
- An ICAI, CBDT or bank data point showing at least 300 firms issuing 20+ certificates a month.

**Down to 5:**
- Design partners buy only 30-packs at under 10 a month.
- Gen TDS or the offline utility adds payee masters and treaty tables.
- CBDT simplifies Part C thresholds.

**Hand-back summary:** Score 6/10. Veto no. The pack ladder drops the effective price to about ₹52, so ₹1 Cr needs about 800 firms and about 15% of all national certificates, with fixed costs up to ~₹81k/month. Unit margins (~75%) and prepaid cash are fine.
