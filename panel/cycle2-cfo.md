# Cycle 2 panel review: CFO / unit economics (2026-11-14)

**Panelist:** unit-economics and pricing analyst (Indian SaaS and consumer subscriptions). Same persona and lens as cycle 1.

**Question for each idea:** can a solo founder make the numbers work? I look at ARPU, variable cost, gross margin, CAC by channel, churn, payback, months to ₹1 Cr ARR, and cash needed before break-even.

I re-checked price anchors with 10 searches. I did not anchor on the researchers' rankings or on cycle 1.

## Common inputs

**Cost inputs** (carried from cycle 1 and verified there; sources are in `cycle1-cfo.md`):
- WhatsApp utility message: ₹0.115 at Meta's rate, ₹0.145 through a reseller.
  - Since 1 Oct 2026, replies inside the service window are free only up to 1,000 per number per month.
- Razorpay: 2.36%.
- Cheap LLM: $0.10 / $0.40 per 1M tokens.
- FX: ₹88 per $1.

**New cost inputs:**
- **Aadhaar eSign costs ₹10–40 per signature.** SignYu charges ₹15 pay-as-you-go ([HyperVerge](https://hyperverge.co/blog/e-signature-pricing-models/); [SignYu](https://slashdot.org/software/p/SignYu/)).
- Photo storage: about ₹1.3 per GB-month (assumption, R2/S3-class).

**Standing assumptions:**
- **GST:** every buyer here is a GST-registered business (importers, CHAs, CA firms, fire agencies, drug makers), so GST is neutral. Prices are ex-GST.
- **Fixed costs:** ₹40k/month, excluding founder pay. For E it is ₹90k, because a QA advisor is needed.
- **Build time:** 1–2 months before first revenue.
- **CAC, churn and ramp:** these are my assumptions, marked as such. They are not data.
- **The model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle2.py`

**One cross-cutting note:** A and B sell through the **same customs-broker channel**. One is import-side, the other export-side. A CHA bundle of the two would raise ARPU per CHA and split CAC across both. Neither proposal does this.

---

## A. Import EPR Desk. **Score 5/10**

**Price anchors (checked)**
- **Consultants:** IncorpX charges ₹9,999 per stream to register and **₹4,999 per stream per annual return** ([IncorpX](https://www.incorpx.io/epr-registration)).
- **CPCB fees:** registration costs ₹10k for under 1,000 TPA, plus an annual processing fee of 25% of that, i.e. ₹2,500 ([Compliance Calendar](https://www.compliancecalendar.in/learn/epr-registration-cost-in-india)).
- **Certificate prices:** ₹0.87–2.9/kg for Category I, ₹1.5–5/kg for II and ₹2.37–7.9/kg for III. Environmental compensation (EC) is ₹5,000/t for a first shortfall ([CSE/GIZ slide](https://cdn.cseindia.org/aad2026/SiddharthandTribhuwan.pdf); [GreenSutra](https://greensutra.in/news/plastic-epr-explained-2026/); indicative).

**How much is at stake for a small importer** (my illustration):
- 5–20 t of packaging a year.
- A target of about 60% gives an obligation of 3–12 t.
- Certificates cost about ₹3k–60k; EC on a full shortfall is about ₹15k–60k.
- **The money at stake is in the thousands of rupees.** The real stick is the customs hold, and customs checks *registration*, not returns.

| Line | Direct importer ₹5,999/yr | Broker white-label ₹2,999/mo (50 importers) |
|---|---|---|
| Revenue | ₹5,999/yr; **₹4,499 after the 25% broker share** | ₹2,999/mo = **₹720 per importer per year** |
| BoE parsing (≈100 BoEs/yr) | ₹10–100/yr (deterministic parser vs LLM) | ₹42–417/mo |
| SKU packaging-master setup and support | ₹750 in year 1 (about 1.5 h) | ₹500/mo |
| WhatsApp, payment gateway, hosting | ₹270/yr | ₹190/mo |
| **Gross margin** | **81–83%** in year 1, about 90% after | **63–75%** |

**CAC by channel** (assumptions)

| Channel | CAC |
|---|---|
| Broker associations (JNPT, Delhi ICDs, Chennai, Mundra) | ₹800–2,000 per importer, plus the 25% share |
| Google Ads on "EPR registration for importers" | ₹1,500–3,000 per importer |
| Researchers' figure (₹3–5 lakh for 1,000) | ₹300–500, which I consider optimistic |

**Churn:** annual renewal of 60–75%.
- Urgency falls after registration.
- Deadlines slip every year (FY25-26 has already moved to 31.12.2026).
- Small importers stop importing.

**Payback:** on the first invoice if prepaid annually. LTV/CAC is about 4–7 (3-year life, ₹4.5k contribution a year).

**Path to ₹1 Cr:**
- Needs about 3,300 importers at a blended ₹3,000/yr (direct plus broker), or about 1,700 direct.
- Model (ramp 30 → 250 importers/month, 3.3% monthly churn, ₹1k CAC): **month 24**. Cash need is **about ₹8 lakh**; annual prepay lowers it.
- Slow case (₹1.5k CAC, 4% churn): **month 36, about ₹14 lakh**.

**What is wrong with the numbers:**
- **The broker seat underprices the direct plan by about 88%** (₹720 against ₹5,999 per importer per year), so the channel will cannibalise it.
- ₹5,999 for a do-it-yourself tool costs more than the consultant's **done-for-you** ₹4,999 return.
- Revenue bunches around deadlines that keep moving.

**Veto: No.** Unit margins are high and cash is prepaid. Retention and pricing are the problem.

**Must-have (pricing):** **price per importer per year, annual prepaid, in obligation bands** (for example ₹3,999 up to 10 t and ₹7,999 up to 100 t). Sell to brokers at no less than ₹2,000 per importer per year; they resell at ₹4–6k. No flat ₹2,999 seat for 50 importers.

**What would move the score:**
- **Up:** brokers paying ₹2,000 or more per importer; year-2 renewal at 70% or more; customs or CPCB starting to check returns, not just registration; a bundle with B through the same CHA.
- **Down:** CPCB pre-computing obligations from ICEGATE; another deadline extension; renewal below 50%.

---

## B. Niryat Ledger. **Score 6/10**

**Price anchors (checked)**
- **CHA360 Starter** costs ₹2,999/month or ₹30,000/year; its home page says ₹1,500/month ([CHA360](https://cha360.in/account/pricing)). That is what a CHA pays for its *core* software.
- Live IMPEX is pay-as-you-go with no list price ([Live IMPEX](https://www.liveimpex.in/post/simplify-filing-and-finance-with-live-impex-pro-built-for-brokers-backed-by-trust)).
- CA export-refund work costs **₹8,000–9,999 + GST per claim cycle, or ₹89,999 a year as a retainer** (Patron, vendor: [link](https://patronaccounting.com/gst-refund-exports-with-igst/)).
- Skydo charges ₹19 per transaction under $2k (from the source report).
- The end customer already pays a lot for this work, so a CHA can resell at a margin.

**Usage assumption:** about 10 shipping bills per exporter per month.

| Line | ₹2,499 desk (20 exporters, 200 SBs) | ₹5,999 desk (75 exporters, 750 SBs) |
|---|---|---|
| Shipping-bill and IRM parsing | ₹90–250 (deterministic vs LLM) | ₹200–800 |
| WhatsApp alerts (≈1 per SB per month, plus reports) | ₹25 | ₹95 |
| Payment gateway | ₹70 | ₹167 |
| Data-ingest support and hosting | ₹350 | ₹600 |
| **Variable cost** | **₹535–695** | **₹1,060–1,660** |
| **Gross margin** | **72–79%** | **72–82%** |

The ₹799 exporter self-serve plan has about 82% gross margin, but its direct CAC is high and it will be a minor part of revenue.

**Blended desk:**
- Mix: 60% on ₹2,499 and 40% on ₹5,999, plus extra-exporter fees.
- **ARPU about ₹4,100; contribution about ₹3,075.**

**CAC by channel** (assumptions)

| Channel | CAC per CHA desk |
|---|---|
| FFFAI association talks (30 associations) | ₹5,000–10,000 |
| Free realisation-deadline checker in WhatsApp groups | ₹2,000–5,000 |
| Port-city visits plus first-month data onboarding | ₹10,000–20,000 |
| **Blended** | **₹8,000–15,000** |

**Churn:** I assume 5–7% a month. **If CHAs stop uploading, the ledger goes stale and they cancel.** That is the main driver, not price.

**Payback and LTV:** payback is **2.6–5 months**. LTV/CAC is **3–7**.

**Path to ₹1 Cr:**
- Needs **about 200 CHA desks**, which is 3–5% of the 4,000–6,500 CHAs.
- Model (3 → 15 desks/month, then +2%/month, 5% churn): **month 25, cash need about ₹3.5 lakh**.
- Slow case (₹15k CAC, 7% churn): **month 45, about ₹7.5 lakh**.

**What is wrong with the numbers:**
- **₹2,499–5,999 is as much as, or 2× more than, the CHA's core office software.** That is only credible if the CHA resells it. For example, ₹500/exporter/month × 20 exporters = ₹10k, against our ₹2,499.
- No CHA has been asked yet.
- Data-ingest support is the largest cost line and scales with every upload.

**Veto: No.**

**Must-have (pricing/metering):**
- **Bill per active exporter:** ₹2,499 minimum for 20 exporters, then ₹99 per exporter per month. Offer annual prepay at 10× monthly.
- **Import directly from CHA360 / Live IMPEX export files**, so a monthly data load takes under 10 minutes. Without this, churn destroys LTV.

**What would move the score:**
- **Up (to 7–8):** 5 of 10 interviewed CHAs commit at ₹2,499; one CHA's real month of data runs end-to-end; a CHA-software partnership; an EPR (A) bundle for the same CHA.
- **Down:** AD banks or Skydo/Xflow launching free EDPMS dashboards; CHAs refusing monthly uploads.

---

## C. Form B Desk. **Score 4/10**

**Price anchors (checked)**
- InspectExtinguishers costs CAD 29 / 99 / 249 per month, i.e. about ₹1,800–15,500; it is a non-Indian, NFPA-based tool ([Capterra](https://www.capterra.in/software/1111275/inspectextinguishers)).
- Remindi AMC software starts at ₹499 ([Techjockey](https://www.techjockey.com/detail/remindi)).
- IndiaMART service listings show extinguisher maintenance at about ₹200 per year and fire-fighting service at ₹2,000 per month ([IndiaMART](https://m.indiamart.com/visionindiasafetysolution/fire-fighting-services.html)).
- **No published agency fee for a Form B was found.**
- **What the agency earns:** if one building's AMC is about ₹5,000/yr, a 50-building agency earns about ₹2.5 lakh/yr. **₹999/month (₹12k/yr) would be about 5% of its revenue, which is high for a small firm.**

| Line | ₹999 (50 bldgs) | ₹1,999 (150) | ₹3,999 (400) |
|---|---|---|---|
| Photo storage (80 photos × 2 cycles × 1.5 MB per building), year-1 average | ₹8 | ₹24 | ₹63 |
| OTP sign-off and WhatsApp reminders (opt-in only) | ₹65 | ₹100 | ₹170 |
| Payment gateway, support and hosting | ₹170 | ₹280 | ₹300 |
| **Gross margin** | **76%** | **80%** | **87%** |
| **If Aadhaar eSign API is used (₹15 × 2 per building per cycle)** | **63%** | **61%** | **62%** |

QR stickers cost about ₹2 each, and 400 buildings × 30 assets is about ₹24k. **The agency must pay for printing; we cannot absorb it.**

**CAC by channel:** cheap.
- An official list of 847 agencies with emails; personal email plus a free pack generator costs about ₹0.
- Cluster visits cost ₹15–25k in total.
- **My estimate is ₹1,500–3,000 per paying agency**; the researchers estimate about ₹1,000.

**Churn:** I assume 4% a month. Usage bunches around January and July, so on monthly billing agencies will pay only around the filing cycles.

**Payback:** about 2 months.

**Path to ₹1 Cr** (the problem):
- **Maharashtra's ceiling is about ₹1.5 Cr ARR at 100% of 847 agencies paying ₹1,500.**
- Model (10 → 25 agencies/month, saturating at 60% of agencies): **ARR plateaus at about ₹50 lakh; it never reaches ₹1 Cr.**
- Cash need is only **about ₹2 lakh**.
- Getting past the ceiling needs a second state (Gujarat FSO count unknown) or a society-paid "fire passport". At ₹499/yr, 20% of 40k buildings is about ₹40 lakh.

**Veto: No.** The unit economics work. **But this is a ₹30–60 lakh business in one state**, and the score reflects that.

**Must-have (pricing):**
- **Charge per building per Form B cycle**, for example ₹49–99 per building, prepaid each December and June. That matches agency revenue and stops cancellations between cycles.
- **No paid eSign API**: use OTP for the society and the agency's own DSC.
- Agencies print their own stickers.

**What would move the score:**
- **Up:** 20 agency calls with 10 or more saying yes at ₹49+ per building per cycle; society or federation payment proven; a second state with a public agency list.
- **Down:** BMC or Directorate launching an official e-Form B; society apps (ADDA) adding it for free.

---

## D. QPR Desk. **Score 6/10** (5 at ₹399; 7 if repriced and validated)

**Price anchors (checked):**
- **ReraDesk:** ₹2,999 per QPR, ₹29,999 per project per year, and **a CA bundle of ₹2 lakh for 10 projects (₹20k per project per year)**; it lists no customers yet ([ReraDesk](https://reradesk.pages.dev/maharera-qpr-filing.html), via the source report).
- **Patron:** annual real-estate compliance packages from ₹14,999 ([Patron](https://www.patronaccounting.com/corporate-compliance-for-construction-and-real-estate)).
- **No published per-quarter CA fee for Form 3** was found ([TaxGuru](https://taxguru.in/corporate-law/rera-tech-audit-reality-surviving-crackdown-forensic-reconciliation.html)).
- **The proposed ₹399 per project per quarter (₹1,596/yr) is 9–19× below these anchors.**

| Line | ₹399 per project per quarter | ₹999 per project per quarter |
|---|---|---|
| Bank CSV reconciliation and transaction tagging | ₹6 | ₹6 |
| Reminders and storage | ₹3 | ₹3 |
| Payment gateway (quarterly prepay) | ₹11 | ₹28 |
| Support, amortised per project | ₹40 | ₹40 |
| **Gross margin** | **85%** | **92%** |
| With 3 Aadhaar eSigns per quarter (₹45) | 74% | 88% |
| **Projects needed for ₹1 Cr** | **6,266 (19% of all 33,029 MahaRERA projects)** | **2,503 (7.6%)** |

**CAC by channel** (assumptions)

| Channel | CAC |
|---|---|
| WIRC CPE sessions (₹0–25k each) | ₹3,000–8,000 per CA firm |
| Free "QPR health check" in CA WhatsApp groups | ₹1,000–3,000 per firm |
| Direct demos | ₹5,000–12,000 per firm |
| **Blended** | **about ₹8,500 per firm** (assume 15 projects each) |

Every QPR involves the project's architect and engineer, so each project exposes the tool to two more professionals. That lowers CAC over time (not modelled).

**Churn:** I assume 4% a month at firm level. Projects end after 3–5 years, but new ones register (4,204 in FY26).

**Payback:**
- At ₹399: the firm-month contribution is about ₹1,700, so payback is **5 months**.
- At ₹999: about ₹4,400, so payback is **2 months**.

**Path to ₹1 Cr:**
- At ₹399 the model says month 34, but **only if about 420 CA firms serve 19% of every project in the state**. That is not credible.
- **At ₹999: month 16, cash need about ₹1.7 lakh**, and it needs about 167 firms.
- Revenue arrives in quarterly prepaid bursts around the 20th of Jan, Apr, Jul and Oct.

**Veto: No.** Margins are excellent; the problem is a price set far below its anchors.

**Must-have (pricing):**
- **₹999 per project per quarter for CA firms (minimum 10 projects) and ₹2,499 per QPR direct**, prepaid quarterly.
- That is still below ReraDesk, so the CA keeps a margin.
- Aadhaar eSign is passed through at cost.

**What would move the score:**
- **Up (to 7):** repriced at ₹999, with 5 CA firms (10+ projects each) prepaying the January 2027 quarter.
- **Down:** a MahaRERA portal filing utility; the CA-firm count turning out small (under 500 firms with 10+ projects); ReraDesk-style clones pricing at ₹399.

---

## E. GMP Register. **Score 5/10**

**Price anchors (checked):**
- **Qualcy:** $49–99/month, with $99 for 3 modules and 10 users (a Capterra listing as reported by my search; also in the source report via [SoftwareConnect](https://softwareconnect.com/roundups/best-pharmaceutical-qms/)).
- **Efficient QMS:** from $197 ([Capterra](https://www.capterra.in/software/139269/efficient-qms)).
- **SimplerQMS:** a starter plan of 17,500/yr on GetApp, or "from $1,150" on Techjockey; the two conflict ([Techjockey](https://techjockey.com/detail/simplerqms)).
- **Indian enterprise eQMS** (Sarjen QEdge and others) is quote-only.
- **IncorpX:** a Schedule M gap assessment plus documentation for ₹24,999 ([IncorpX](https://www.incorpx.io/gmp-certification)).
- **An Indian SMB guide says most small firms do not need an eQMS** until a regulator asks for validated electronic records ([echai](https://echai.ventures/startingup/tools-money-admin/which-quality-management-qms-software-should-a-small-business-use)). Controlled paper is a legitimate, free alternative.

| Line | No consultant | Via consultant (20%) |
|---|---|---|
| Net revenue per site | ₹7,999/mo | ₹6,399/mo |
| India-hosted validated environment, backups, audit log | ₹800 | ₹800 |
| QA-domain support and training | ₹1,500 | ₹1,500 |
| Payment gateway (annual prepay) | ₹186 | ₹186 |
| **Contribution (gross margin)** | **₹5,513 (69%)** | **₹3,913 (61%)** |
| Onboarding ₹25,000 vs its cost (15–30 h of SOP import at ₹500–800/h) | +₹1k to +₹17.5k | same |
| **Sites needed for ₹1 Cr** | **104** | **130** |

**CAC by channel** (assumptions)
- Cluster seminars in Baddi, Ahmedabad and Hyderabad, consultant partnerships, demo-inspection packs, and a 2–4-month sales cycle.
- **₹25,000–50,000 per site**, net of the onboarding margin.
- **Fixed cost of a QA advisor: about ₹50k/month**, which the founder needs given no pharma QA background.

**Churn:** I assume 2.5–3% a month. Records are sticky, but **4,000–5,000 unit closures are forecast**, which pushes churn up.

**Payback:** 5–10 months. LTV/CAC is about 4–6.

**Path to ₹1 Cr:**
- Model (2 → 8 sites/month, ₹90k fixed): **month 24, cash need about ₹14 lakh.**
- Slow case (1 → 5 sites/month, ₹40k CAC): **month 35, about ₹29 lakh.**
- Only about 104–130 sites are needed, about 1.5% of units. The count is easy; the cost of acquiring each site is the hard part.

**What is wrong with the numbers:**
- **Units fail inspection on capex** (HVAC, water, cleanrooms), not on software.
- Paper is acceptable and free.
- The founder must fund a QA advisor and a validation pack before the first sale.
- This is the highest cash need on the shortlist.

**Veto: No.** Per-site margin is fine. CAC and cash are the issue.

**Must-have (pricing):**
- **Annual prepay (₹79,999 per site) plus a non-refundable ₹25,000 onboarding fee, collected at signing**, so cash covers CAC on day one.
- The 20% consultant share applies to year 1 only.
- No monthly plan.

**What would move the score:**
- **Up:** 5 units prepaying after a mock inspection; a consultant who already serves 20 or more units signing on; RPTUAS subsidy confirmed to cover software.
- **Down:** buyers insisting on vendor audits and validation that the founder cannot pass; closures exceeding 50% of the base.

---

## Comparison (my model)

| idea | net ARPU | gross margin | CAC | churn | payback | months to ₹1 Cr | cash before break-even (excl. founder pay) |
|---|---|---|---|---|---|---|---|
| A EPR Desk | ₹3,000 per importer/yr (blended) | 63–83% | ₹1,000–3,000 per importer | 25–40%/yr | on prepay | 24–36 | ₹8–14 lakh (lower with prepay) |
| B Niryat Ledger | ₹4,100 per CHA desk/mo | 72–82% | ₹8,000–15,000 | 5–7%/mo | 2.6–5 mo | 25–45 | ₹3.5–7.5 lakh |
| C Form B Desk | ₹1,500 per agency/mo | 76–87% (61–63% with eSign API) | ₹1,500–3,000 | 4%/mo | 2 mo | **never in Maharashtra (plateau ≈ ₹50 lakh)** | ~₹2 lakh |
| D QPR Desk | ₹399 or ₹999 per project/quarter | 85–92% | ~₹8,500 per CA firm | 4%/mo | 2–5 mo | 34 and not credible at ₹399; **16 at ₹999** | ₹1.7–6.3 lakh |
| E GMP Register | ₹6,400–8,000 per site/mo | 61–69% | ₹25,000–50,000 | 2.5–3%/mo | 5–10 mo | 24–35 | ₹14–29 lakh |

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Import EPR Desk | 5 | No: high margin and prepaid cash. Retention and the underpriced broker seat are the problem. | Annual prepaid per importer in obligation bands (₹3,999 up to 10 t, ₹7,999 up to 100 t). Brokers pay ≥ ₹2,000 per importer per year, not a ₹2,999/month seat for 50. | Will importers renew in year 2 once registered (customs checks only registration), and will brokers pay ≥ ₹2,000 per importer? |
| B. Niryat Ledger | 6 | No | Per-active-exporter billing (₹2,499 minimum for 20, then ₹99 each; annual prepay at 10×), plus import from CHA-software export files so monthly loads take under 10 minutes. | Will CHAs load data every month, and pay ₹2,499+ when their core software costs ₹1,500–3,000/month? |
| C. Form B Desk | 4 | No: unit economics work, but Maharashtra caps ARR at ~₹1.5 Cr at 100% penetration (plateau ≈ ₹50 lakh). | Per-building-per-cycle pricing (₹49–99, prepaid each Dec and Jun). No paid eSign API. Agencies print their own QR stickers. | Will agencies pay at all, and can a second state or a society-paid tier break the one-state ceiling? |
| D. QPR Desk | 6 (5 as priced) | No | Reprice to ₹999 per project per quarter for CA firms (minimum 10) and ₹2,499 per QPR direct, prepaid quarterly. ₹399 needs 19% of every MahaRERA project to reach ₹1 Cr. | How many CA firms run 10+ MahaRERA projects, and will they prepay ₹999 per project per quarter instead of using Excel? |
| E. GMP Register | 5 | No: per-site margin is fine, but this needs the most cash (₹14–29 lakh) and the longest sales cycle. | Annual prepay ₹79,999 plus a non-refundable ₹25,000 onboarding fee at signing; consultant 20% on year 1 only. | Will units failing on capex buy software when controlled paper is acceptable, and can a non-pharma founder pass customer validation audits? |

---

## Round 2 (pivot)

I re-ran the numbers for the pricing and payers in `/Users/rajakumar/ventures/research/cycle2-pivot.md`, using the same inputs and fixed costs as round 1. I ran 2 new searches:
- **WIRC (ICAI) covers more than 1.5 lakh CAs** across Maharashtra, Gujarat and Goa, but publishes no count of practising CAs ([ICAI](https://resolve.icai.org/?p=4647)). Nationally, ICAI lists about 1.05 lakh active members, May 2026 ([PD ICAI](https://pdicai.org/opportunities.aspx?id=43043)). **No count of CA firms doing RERA or export work exists.**
- **RERA Easy is a service firm** working with developers for 8+ years, with no published price ([ThePrint](https://theprint.in/ani-press-releases/simplifying-real-estate-compliance-how-rera-easy-is-changing-maharashtras-property-market/2674939)). ReraDesk still lists ₹29,999 per project per year ([ReraDesk](https://reradesk.pages.dev/pricing)).

The model is in `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle2r2.py`. CAC and churn are still my assumptions.

### D2. RERA Desk (CA firms, ₹999 per active project per quarter). **Score 7/10** (up from 6)

**Variable cost per active project per quarter:**
- Bank-statement PDF/CSV parsing: about ₹8.
- About 15 reminders to the accounts person, architect and engineer: ₹1.7.
- Storage: ₹2.
- Payment gateway on the quarterly invoice: ₹28.
- Support: ₹60.
- **Total about ₹100, so gross margin is 90%.**
- If the architect and engineer sign by Aadhaar eSign through our provider (2 × ₹15–25), add ₹30–50, which gives **85–87%**.

**Free first 2 projects for one quarter:** about ₹190 of cost to serve plus ₹2,000 of revenue forgone per firm. That is acceptable as CAC.

| Metric | Value |
|---|---|
| ARPU per firm | 10 billable projects × ₹999 = ₹9,990 per quarter, prepaid (₹3,330/month equivalent) |
| Contribution | about ₹2,900/month |
| CAC | ₹8,500–12,000 per firm (WIRC study circles, demos, free projects) |
| Payback | **about 1 quarter**; cash comes in before the work |
| Churn | 4–5%/month at firm level (assumption) |
| LTV/CAC | 4–8 |
| Firms needed for ₹1 Cr | **about 250** (2,503 billable projects) |
| Months to ₹1 Cr ARR | **22** (5 → 20 firms/month) to **46** (3 → 12 firms/month, ₹12k CAC) |
| Cash before break-even | **₹3–7 lakh**, less because of quarterly prepay |

**What improved:**
- The price moved from ₹399 to ₹999 per project per quarter, which is what I asked for.
- It is still 7× below ReraDesk's ₹29,999 a year, so the CA can pass it on.
- Quarterly prepay gives payback in about one quarter.
- Billing only selling projects removes bad debt from stalled developers.
- The architect/engineer "next project free" loop lowers CAC over time (not in my model).

**What is still wrong:**
- **The "active only" rule shrinks the pool.** If 13–20k of the 33,029 projects are selling, the billable pool is ₹5–8 Cr a year. **₹1 Cr needs 13–19% of all selling projects in one state.** That is a high share; real upside needs K-RERA, GujRERA or TNRERA.
- **There is a billing leak.** CAs can mark a project "stalled" to avoid paying while still using the tool. Stalled projects still owe QPRs; they are exactly the 8,212 non-filers.
- The CA-firm count and willingness to prepay are still unmeasured.

**Veto: No.** These are the best unit economics in cycle 2: 85–90% margin, prepaid, low cash.

**One change that would raise it to 8:** 5 CA firms, each with 10 or more selling projects, prepay the January 2027 quarter. Also, a sample of 300 MahaRERA project pages should show at least 300 firms certifying Form 3 for 10 or more projects.

### B2. Export Realisation Desk (export CA firms, ₹2,499 for 20 active exporters + ₹99 each). **Score 7/10** (up from 6)

**Variable cost per CA firm per month:**
- About 5 files per exporter per month (SB export, EDPMS, IRM, FIRA, GSTR-1). Parsing PDFs costs about ₹2 per file.
- Alerts: ₹0.115 each.
- Payment gateway: 2.36%.
- Support: ₹150 plus ₹4 per exporter.

| Active exporters | Price | Variable cost | Gross margin | Price per exporter |
|---|---|---|---|---|
| 8 | ₹2,499 (floor) | ₹408 | 84% | ₹312 |
| 20 | ₹2,499 | ₹586 | 77% | ₹125 |
| **35 (my base case)** | **₹3,984** | ₹849 | **79%** | ₹114 |
| 60 | ₹6,459 | ₹1,288 | 80% | ₹108 |

**Price anchor:**
- A CA earns ₹8,000–9,999 per refund claim cycle, or about ₹90k a year per exporter on retainer (Patron, round 1).
- **₹114–125 per exporter per month is only about 1.5–2% of that fee.** This fixes my round-1 objection that the price was above the CHA's core software.

| Metric | Value |
|---|---|
| ARPU per firm | about ₹3,984 |
| Contribution | about ₹3,000 |
| CAC | ₹9,000–14,000 per firm (ICAI GST/export study circles, export-council webinars, CHA referrals) |
| Churn | 4–6%/month (assumption); lower if the import really is part of the monthly GST routine |
| Payback | 3–5.4 months |
| LTV/CAC | 3–8 |
| Firms needed for ₹1 Cr | **about 210** |
| Months to ₹1 Cr ARR | **23** (base) to **47** (slow) |
| Cash before break-even | **₹3.3–8.3 lakh** |

**What improved:**
- The payer now holds the bank-remittance data and already bills exporters a lot.
- Per-active-exporter metering is in place, as I asked.
- Monthly data loads become a step in a routine the CA already runs, which addresses my main churn driver, at least on paper.
- The market is national (1.73 lakh exporting MSMEs), unlike D2's single state.

**What is still wrong:**
- **Zero retyping is asserted, not shown.** EDPMS, IRM and FIRA files differ by AD bank. Parser upkeep across banks, plus rule churn, is fixed cost that grows with every new bank.
- **The ₹2,499 floor is ₹312 per exporter for a firm with 8 exporters.** Small CA firms will decline.
- **"Active" must be detected from imported shipping bills**, not declared by the CA, or billing leaks.
- No count of export-focused CA firms exists, and none has been asked yet.
- **FEMA liability:** capped at fees in our terms, but professional-indemnity insurance (about ₹50k–1 lakh a year, my assumption) is a fixed cost.

**Veto: No.**

**One change that would raise it to 8:**
- Run one export CA firm's real month of files, across all its AD banks, with **no retyping and ≥90% automatic IRM↔shipping-bill matching**.
- Get 5 of 10 interviewed firms to commit at ₹2,499.
- Add a ₹999 tier for up to 8 exporters.

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| D2. RERA Desk | 7 | No: 85–90% margin, quarterly prepay, ₹3–7 lakh cash | ₹999 per project per quarter, prepaid. A project is billable whenever a QPR pack is generated for it in the quarter, whatever its "stalled" flag. Aadhaar eSign passed through at cost, or professionals use their own DSC, so cost stays ≤ ₹150 per project. | Do at least 250 CA firms certify Form 3 for 10+ selling projects, and will they prepay? (₹1 Cr needs 13–19% of selling projects in Maharashtra.) |
| B2. Export Realisation Desk | 7 | No: 77–84% margin, ₹3–8 lakh cash | Bill per active exporter, detected from imported shipping bills (one in the last 90 days): ₹2,499 for 20, then ₹99 each, plus a ₹999 tier for up to 8. Annual prepay at 10×. | Can every AD bank's EDPMS/IRM file be imported without retyping, and how many export-focused CA firms will pay? |
