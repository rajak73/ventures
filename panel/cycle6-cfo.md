# Cycle 6 stage 1: CFO / unit economics (2026-11-15)

**Panelist:** unit-economics and pricing analyst. Same persona and calibration as cycles 1–5. I am one of three stage-1 screeners, with vc and redteam. An idea needs a ≥ 6.0 average with no veto to reach the full panel.

**What I check for each idea:**
- price anchors, and whether the price is collectable;
- variable cost (AI reading, storage, people) and fixed cost;
- CAC by channel, and churn;
- payback, buyers needed for ₹1 Cr ARR, months to get there, and cash needed.

**For the outcome-paid ideas** (Wapsi, Bijli, Bilty), I also test cash timing, how the fee is proven and collected, attribution disputes, and minimums. **For Limit Desk**, I test the Tally channel economics.

**Inputs:**
- 10 new web searches plus 2 page reads (sources are cited inline).
- Carried from earlier cycles:
  - WhatsApp utility message ₹0.115.
  - Razorpay 2.36%.
  - LLM $3/$15 per 1M tokens.
  - Fixed cost ₹40–55k/month, not counting founder pay. My model uses ₹47.5k.
- Prices are ex-GST, because every buyer is a business.
- Collection rules for UPI AutoPay (RBI e-mandate framework):
  - Debits up to ₹15,000 need no extra authentication.
  - The payer gets a notice before each debit.
  - **The payer can cancel the mandate from their UPI app at any time.** So AutoPay makes paying convenient. It does not guarantee we get paid.

**Assumptions:** every CAC, churn, ramp, mix and recovery-rate figure is mine, not data.

**Model:** `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/cycle6.py`. It models annual prepay and renewal cohorts for Limit Desk, and a collection lag for the outcome fees.

---

## A. Limit Desk (bank cash-credit compliance, sold through Tally partners and CA firms). **Score 6/10**

### Proof of payment and price anchors

**Per-unit anchors are proven:**
- CMA reports sell for ₹4,999–14,999 each.
- CA stock-statement certificates are sold "on quote" ([Patron](https://www.patronaccounting.com/blog/quarterly-inventory-statement-bank-msme-borrower-guide)).
- Custom TDL work costs ₹4,999–9,999 one-time.

**The recurring anchor is not proven:**
- No ready-made "stock statement / drawing power" add-on turned up in two searches. Nobody is selling one. That cuts both ways: no competition, but also no proof of demand.
- The nearest TDL Store add-on (Payment Follow-up Manager) sells for **₹2,999 one-time**, down from ₹4,999 ([TDL Store](https://tdlstore.in/?p=22415)).
- **Free substitutes exist.** Patron and Petpooja give away stock-statement and drawing-power Excel templates ([Patron tool](https://www.patronaccounting.com/tools/stock-statement-template), [Petpooja](https://blog.petpooja.com/templates-checklist/stock-statement-format-drawing-power-calculator-template/)). The borrower's accountant does this in 1–2 hours a month. That staff time is worth about ₹125–250 (my estimate). **₹500/month is worth paying only if the borrower faces real penal charges, drawing-power cuts or covenant misses.**
- Penal charges prove the pain (Kotak ₹5,000/month). They do not prove that anyone spends on software. The borrowers who file late are often the least organised, and so the least likely to buy software.

**The GST kill risk is real but partial:**
- Indian Bank's IND-GST Advantage fixes drawing power once a quarter from GST sales, with no stock statement ([Indian Bank](https://indianbank.bank.in/en/ind-gst-advantage)).
- But DNS Bank's GST product still asks for monthly stock, debtor and creditor statements ([DNS](https://dns.bank.in/business-banking/borrow/dns-gst-insta-cash-credit)).
- Small limits are often quarterly ([Patron](https://www.patronaccounting.com/blog/quarterly-inventory-statement-bank-msme-borrower-guide)).
- **So target conventional cash-credit limits of roughly ₹1 Cr or more, which file monthly.** The smallest limits get less value from a monthly subscription.

### Channel economics (Tally partner)

- Partner share is 30% in year 1 and 20% on renewal, so a partner earns ₹1,800 a borrower in year 1 and ₹1,200 a year after.
- That beats the partner's TSS margin of roughly ₹900–1,350 per client a year (20–30% of ₹4,500; the margin is unverified). It also beats Tally's 5–10% referral rate.
- **The conflict:** over 3 years at 70% renewal, the partner takes about **₹3,230** per borrower. A one-time custom TDL earns the partner **₹4,999–9,999 now, all of it theirs**.
  - Partners who write TDL will build their own statement add-on.
  - Sales-only "associate" partners will resell ours.
- **The CA plan undercuts the direct price.** ₹2,499/month for 15 clients is ₹167 per client a month, against ₹500 direct. If CAs become the main channel, ARPU falls by two thirds.

### Unit economics

**Variable cost per borrower a year (my estimate): about ₹1,500.** It covers:
- reading the sanction letter at onboarding and renewal (₹30–60);
- WhatsApp reminders and hosting;
- Razorpay fees;
- quality checks on the renewal CMA pack (30–60 minutes);
- about 10 minutes of connector and format support a month.

**Gross margin on net revenue is ~70–75%.** The connector support load is the risk to that margin.

| Metric | Value |
|---|---|
| Gross per borrower | ₹5,999 + 40% buying the ₹3,999 CMA pack (assumption) = **₹7,600/yr** |
| Net after partner share (blend: 75% via partners, 25% via CAs) | **₹5,140/yr (₹430/month)** in year 1; ₹5,710 on renewal |
| CAC | ₹2,500 (base) to ₹4,000 (slow): partner recruiting and training, plus the free pilot cycle |
| Churn | 30–40% a year (assumption) |
| Payback | Immediate on annual prepay, which is a big plus |
| Borrowers for ₹1 Cr ARR (net) | **~1,750–1,950**. That is <1% of the estimated 2–3 lakh, but needs **~195 partners each selling 10 borrowers (16% of 1,257 certified partners)** |
| Months to ₹1 Cr ARR | **20** (base: 20 new a month at the start, rising to 150; 70% renew) to **47** (slow: 10 rising to 80; 60% renew) |
| Cash before break-even | **₹1.5–6 lakh**, the lowest on this shortlist, because of prepay |

### Verdict

**Veto: No.**
- Pricing is collectable: an annual prepaid B2B invoice, sold through a partner who already collects TSS.
- Cash need is tiny.
- The pool is large.

**Two things hold it at 6:**
1. No one is proven to pay a recurring fee for this job, against a one-time and free anchor.
2. Reaching ₹1 Cr needs ~195 active reselling partners, from a channel that has mostly sold one-time add-ons.

**Must-have (pricing and metering):**
- **Meter per bank limit (per sanction letter), not per company.** Multi-bank borrowers pay per limit.
- **Annual prepay only.** The partner gets a **one-time install and mapping fee (₹1,500–2,500), paid by the borrower and kept in full**, plus 25–30% recurring. That pays the partner up front, as well as or better than a TDL sale.
- **The renewal CMA pack is included in the annual plan.** It is the per-unit item with a proven price, and the main reason to renew.
- **CA plan at ₹299 per client a month, minimum 5 clients.** Not a flat ₹2,499 for 15.

**What would move the score:**
- **Up (to 7):**
  - 10 Tally partners each pre-sell 5 annual plans at ₹4,999 or more.
  - ≥ 30% of 20 target borrowers paid a penal charge, or had drawing power cut, in the last 12 months.
  - CMA attach of 40% or more.
- **Down:**
  - RMs at 3 banks say monthly statements are being replaced by GST/AA-based drawing power for limits under ₹5 Cr.
  - Partners insist on one-time TDL pricing.

---

## B. Wapsi Desk (returns-claim desk with a scan station, 15% of approved credits, ₹999/month minimum). **Score 5/10**

### Proof of payment

**Sellers pay for half the job:**
- video tools at ₹499–7,999/month (DispatchO);
- 3PL claim filing bundled into their fees (Eshopbox).

**No Indian outcome-fee claim desk with a published percentage was found.** US services take 18–25%.

### Fee per station (my model; claimable share, claim value and approval are assumptions)

| Returns a day | Claimable share / avg value / approval | Recovered a month | **15% fee a month** |
|---|---|---|---|
| 20 | 5% / ₹450 / 50% → 8% / ₹600 / 60% | ₹6.8k–17k | **₹1,000–2,600** (the ₹999 minimum often binds) |
| 50 | same | ₹17k–43k | **₹2,500–6,500** |
| 100 | same | ₹34k–86k | **₹5,000–13,000** |

**The research's ₹9–27k/month figure assumes a ₹1 Cr/month seller.** The 20-returns/day seller the pitch targets is about ₹10–15 lakh GMV a month. For that seller, Wapsi is effectively a ₹999–2,600 SaaS. It is priced against DispatchO's ₹499–7,999, but carries much more service cost.

### Cash timing, proof, attribution and minimums

1. **Cash lag.** The claim clock is 24 hours to 7 days, but credits arrive later.
   - Meesho and Flipkart pay in later settlement cycles, after weeks.
   - **Myntra shares reimbursement amounts quarterly** ([Eshopbox](https://help.eshopbox.com/en/articles/11374216-managing-claims-for-marketplace-returns)).
   - So the first fee cash lands 1–4 months after a claim. I modelled a 2-month lag.
2. **Proof of credit depends on the seller.**
   - Myntra, Ajio, Nykaa and Meesho have no third-party API. The fee base is the seller's settlement-report export.
   - If the seller stops exporting, we cannot bill.
3. **Attribution is clean only if it is by claim ID.** Bill only on claims filed from a Wapsi pack, matched by claim ID to the settlement line. Never bill on "all credits".
4. **The outcome fee caps itself.**
   - Meesho rejects claims when a seller's "claim rate against returns is higher than the platform level" (2026 complaint, [Voxya](https://voxya.com/consumer-complaints/complaint-regarding-wrong-return-received-and-arbitrary-rejection-of-compensation-claim-order-id-1-/258694)).
   - So filing more claims can lower approval.
   - Meesho also says it now detects wrong returns proactively with AI ([Meesho blog](https://www.meesho.io/blog/when-the-wrong-thing-comes-back-how-meesho-stopped-putting-the-burden-on-sellers), company post; the page returns 403, so I saw only the search snippet).
   - Flipkart needs its own video system for SPF claims.
5. **There is no back-log.** A free 60-day audit can only *show* lost money, because the windows have closed. So unlike Katauti, there is no first-month recovery to fund the launch.

### Unit economics

**Variable cost about ₹650/station a month (assumption).** It covers:
- video storage (dispatch plus returns, kept 90 days: 50–600 GB depending on volume; only claim clips go to the cloud);
- claim-pack building;
- a filing operator for platforms that allow sub-users, about 5–7 minutes per claim;
- WhatsApp, payment fees and support.

**At ₹1,000–2,000/month, this is 30–65% of the fee.**

| Metric | Value |
|---|---|
| Blended net ARPU | **~₹2,070** (₹2,200 average; 30% of sellers via 3PLs that take 20%) |
| CAC | ₹9–12k: station kit ₹4–6k if we supply it, an install visit, the free audit |
| Churn | 6–7%/month; marketplace sellers are volatile |
| Payback | ~6.5 months (base), against a ~15-month seller life. LTV/CAC is about 2.3 |
| Stations for ₹1 Cr ARR | **~400**: 1–3% of the 15–40k estimated targets |
| Months to ₹1 Cr ARR | **21** (base: 40 new stations a month) to **>48** (slow: 25 a month) |
| Cash before break-even | **₹32–39 lakh** |

**Solo-founder limit.** The founder can install about 20 stations a month by hand. Anything above that needs self-install.

### Verdict

**Veto: No.** The ₹999 minimum plus an AutoPay mandate makes the fee collectable.

**But it scores 5:**
- small sellers sit near the minimum;
- the lag is long for Myntra;
- the fee base depends on seller exports;
- platform claim-rate screening caps the outcome fee;
- hardware, installs and high churn make CAC slow to recover.

**Must-have (pricing and metering):**
- **A base fee per station, tiered by orders recorded:** ₹1,499 (up to 1,500 orders), ₹2,999 (up to 5,000), ₹4,999 (up to 15,000). It covers video and the claim clock and sits beside DispatchO's tiers.
- **Plus 10–15% only on credits matched by claim ID to a Wapsi pack.**
- **A deemed-approval clause.** If the settlement export is not shared within 15 days, bill at the seller's trailing approval rate.
- **The seller pays for the station kit.**
- **Sell only to sellers with ≥ 30 returns a day on Meesho, Flipkart or Ajio.** Myntra-only sellers wait a quarter for reimbursement.
- **Collect by e-NACH above ₹15k a month.**

**What would move the score:**
- **Up (to 6):**
  - The research's own test passes: a median of ₹50k or more a month lost across 10 sellers' 60-day exports.
  - 5 sellers pay the tiered base fee for 2 months.
  - Approval rate stays at 50% or more after claim volume doubles.
- **Down:**
  - Meesho confirms it settles wrong returns automatically.
  - Myntra or Ajio mandate their own video tool.

---

## C. Bijli Audit Desk (HT bill audit and contract-demand right-sizing, 25% of credits and of the first 12 months' savings). **Score 5/10**

### Proof of payment

**Real, but not in this fee form:**
- Banks tender per-site energy audits, through BEE-certified firms.
- Hospitals sign shared-savings deals, but these are ESCO equipment contracts.
- Abroad, auditors take a share of recovery.
- **My search for an Indian bill-audit success fee found nothing**, only CGRF orders. This is the cycle-2–4 objection again: the pain is proven, the spend is not.

### Fee per client

These figures are my assumptions. The demand charge is assumed at about ₹500/kVA/month. The one published FY26 HT-industry figure I found is ₹449/kVA/month, but it is from a different licensee, Bidkin AITL/MITL ([MERC](https://merc.gov.in/wp-content/uploads/2025/01/Executive-Summay-English-MITL-SIA-239-of-2024.pdf)).

| Unit | Bill a year | Savings 1% → 2.5% | **25% fee a year** |
|---|---|---|---|
| 200 kVA | ₹0.8 Cr | ₹0.8–2 lakh | **₹20–50k** |
| 300 kVA | ₹1.2 Cr | ₹1.2–3 lakh | **₹30–75k** |
| 1,000 kVA | ₹4 Cr | ₹4–10 lakh | **₹1–2.5 lakh** |

**A worked contract-demand cut:** billing demand falls by 45 kVA at ₹500 → **₹2.7 lakh a year saved, a ₹67.5k fee.** Many units, though, keep headroom on purpose, or are under-contracted. I assume 40–50% of scans find nothing material.

### Cash timing, proof, attribution and collection

1. **The first fee cash comes 4–7 months after signing.** The path: the client applies to cut contract demand, MSEDCL approves, the next bill shows the change, we invoice, the client pays.
   - CGRF refunds are slower: a 60-day decision, then a credit on a later bill.
   - The Waluj case took about 3 years.
   - **Revenue in months 3–6 is borderline.**
2. **Attribution disputes.** "We would have cut demand anyway." "Production fell." "The tariff changed." "The capacitor vendor fixed the power factor."
   - The contract must define savings by a formula: old minus new billing demand, times the current demand rate, on each bill.
   - Power-factor savings need hardware from someone else, so do not charge a % on them.
3. **The tariff changes often.**
   - MERC's March 2025 MSEDCL order was stayed ([DCCIA circular](https://dcciapune.org/wp-content/uploads/2025/04/CIRCULAR-No-001-GEN-MERC-Temporary-suspends-multiyear-tariff-order-dated-28th-March-2025.pdf)).
   - It was re-issued in June 2025, and a review order followed in March 2026 ([DCCIA circular 085](https://dcciapune.org/wp-content/uploads/2026/04/CIRCULAR-No.-085-MERC-Order-dated-25th-March-2026-Review-Petition-of-MSEDCL-for-Tariff-Revision-w.e.f.-1-April-2025.docx.pdf)).
   - That is three rule sets in 12 months. Each one means rules-engine work and a baseline argument.
4. **Collection.** MSME factories pay contingency invoices late once the savings feel like "theirs". I assume 10–15% bad debt.
5. **The legal overlay.** MERC Reg. 8.10 bars paid representatives before the CGRF, and a % of a CGRF refund may count as "indirect remuneration". So the refund part of the fee is the riskiest part.

### Unit economics

- **Variable cost:** reading 12 bills at onboarding costs about ₹100–200. Analyst work to verify, draft and follow up is about ₹4k per client. **Gross margin is ~85–90%.**
- **This is project revenue, not ARR.**
  - Lifetime fee per client is about **₹53k**: 12 months of savings fee, a share of one refund, and 40% keeping ₹1,500/month monitoring (my assumptions).
  - ₹1 Cr of revenue a year needs **~20 new clients every month for ever**.
  - ₹1 Cr of *recurring* ARR needs **~556 connections** on ₹1,500/month monitoring. That is unproven, because monitoring is worth little after the one-time fix.

| Metric | Value |
|---|---|
| Fee per converted client | ₹30–75k in year 1 (300 kVA), then ₹0–18k a year |
| CAC | ₹12–22k (association events, free scans with analyst review, plant visits) + ₹4k delivery |
| Clients a year for ₹1 Cr revenue | **~200–240**: about 1% of Maharashtra's ~25.6k HT consumers each year |
| Months to ₹1 Cr trailing revenue | **29** (base: rising to 20 new a month) to **>48** (slow: 10 a month, ₹2.5k/month fee, 15% bad debt) |
| Cash before break-even | **₹24–44 lakh**, because CAC is paid up front and fees arrive months 4–15 |
| Payback | 8–11 months after signing |

### Verdict

**Veto: No.** The fee per client is large, the input bills arrive by email, and contract-demand savings can be computed by formula.

**But it scores 5:**
- No Indian buyer is shown paying this fee form.
- Revenue is a one-time treadmill.
- The first cash takes 4–7 months.
- Collection and attribution sit on a counterfactual baseline that the tariff keeps moving.
- Part of the fee carries a legal question.

**Must-have (pricing and metering):**
- **A non-contingent audit fee:** ₹9,999 per HT connection, paid after the free scan shows the ₹ found. This pays for the analyst and cuts CAC risk.
- **Then 20% of contract-demand savings only, for 12 months**, by a written formula on each bill. Collect it by **e-NACH within 7 days of each bill**.
- **Charge a flat drafting fee for refund letters and CGRF grievances, never a % of the refund** (Reg. 8.10).
- **Minimum size 200 kVA.**

**What would move the score:**
- **Up (to 6–7):**
  - 5 MIDC units of 200 kVA or more sign the ₹9,999 audit plus 20%.
  - 3 contract-demand cuts approved and showing on a bill within 90 days.
  - A lawyer clears the savings fee under Reg. 8.10.
- **Down:**
  - Free scans find under 1% savings in most units.
  - MSEDCL limits contract-demand reductions to a yearly window.

---

## D. Bilty Check (courier billing and COD audit, 20% of credits won). **Score 4/10**

### Fee per brand (my model)

Assumptions: ₹75 freight per parcel; leakage 0.5–2%; 50–60% recovered; 60% COD at ₹800 average order value; 0.6% COD exceptions, of which 25% are truly short.

| Parcels a month | Freight fee | COD fee | **Total fee a month** |
|---|---|---|---|
| 5,000 | ₹190–900 | ₹720 | **₹900–1,600** |
| 20,000 | ₹750–3,600 | ₹2,900 | **₹3,600–6,500** |

### Cash timing and collection

- **Credits land in the aggregator's wallet**, not the brand's bank. Shiprocket holds disputed extra-weight amounts until resolution ([Shiprocket](https://shiprocket.in/knowledgebase/shipping-charge-reconciliation)). So we must read wallet statements to prove a credit.
- **Late COD gets paid anyway.** Billing 20% on it will be disputed. Count only short remittances recovered after our chase.
- **The pitch has no minimum.** For a typical 5,000-parcel brand, the fee is close to the cost to serve (about ₹400/month), plus CAC.

### Unit economics

| Metric | Value |
|---|---|
| Blended ARPU | ~₹1,800/month (assumption) |
| CAC | ~₹8k (Shopify listing, free 30-day audit, founder calls) |
| Churn | 5%/month |
| Brands for ₹1 Cr ARR | **~460: 5–9% of an estimated 5–10k brands** |
| Months to ₹1 Cr ARR | ~27 |
| Cash before break-even | ~₹16 lakh |
| Fee pool | ₹15–30 Cr (borderline small) |

**The biggest leak, weight disputes, is free inside Shiprocket.**

### Verdict

**Veto: No.** But this is the weakest money case.
- The fee per typical brand is too small.
- The pool is borderline.
- The largest leakage line is free inside the aggregator.
- Cointab, Busy, JetPost and Prozo already sell or bundle it.

**Must-have (pricing):**
- ₹1,999/month minimum, plus 20% of credits on disputes we raised.
- Only brands shipping 10,000+ parcels a month on 2+ aggregators or direct courier contracts.
- Never bill on late COD that arrives on its own.

**What would move the score:**
- **Up (to 5–6):** 10 brands' real invoices show leakage of 1.5% or more after Shiprocket's free tool.
- **Down:** leakage of 0.3–0.9% (Terra's lower figure) confirmed.

---

## E. LBE Desk (pharma stockists' leakage/breakage/expiry claims, through Marg dealers). **Score 4/10**

### Proof of payment

**None.** Stockists are not shown paying for this job.
- Marg already records breakage/expiry receipts from chemists and issue challans and bills to suppliers ([Marg Care](https://care.margcompusoft.com/margerp/breakage-expiry-issue/82042/1/How-to-load-brk-expiry-issue)).
- Credit-note matching inside Marg is still unchecked.
- A Product Hunt listing (ClaimDS) already targets SMB expiry and breakage claims ([Product Hunt](https://www.producthunt.com/p/claimds-b2b-rebates-tpm-claims-for-smb/expiry-and-breakage-returns-who-collects-who-pays-and-how-it-settles); I have not checked its scale).

### Unit economics

**The 3% recovery fee is tiny** (my assumptions):
- A ₹10 Cr stockist with 1.5% LBE has ₹15 lakh a year of claims.
- 10–20% of that is short or late, which is ₹1.5–3 lakh.
- Recovering 30–50% of it after day 60 earns us **₹1.5–4.5k a year**.

**So ARPU is almost all subscription:**
- **Net ~₹730/month.** That assumes half pay ₹999/month and half pay ₹6,000 a year, less the dealer's 30%, plus the small recovery fee.

**AI cost matters here:**
- Each stockist gets 50–200 credit-note PDFs a month, in dozens of layouts.
- At about ₹1.5 per note (frontier model), 200 notes cost ~₹300 a month.
- **Gross margin is ~45–75%**, depending on note volume.
- Notes from company portals or on paper mean **manual monthly uploads**, a known red flag.

| Metric | Value |
|---|---|
| Net ARPU | ~₹730/month |
| CAC | ~₹3.5k via dealers |
| Churn | 3%/month (assumption) |
| Stockists for ₹1 Cr ARR | **~1,140: 1–4% of an unverified 30k–1 lakh** |
| Months to ₹1 Cr ARR | ~23 |
| Cash before break-even | ~₹30 lakh |

### Verdict

**Veto: No** on collectability: a dealer-collected subscription is collectable. **But** there is:
- no proof of payment;
- an unverified buyer count;
- thin margins at high note volume;
- competition-law exposure.

**Must-have (pricing and metering):**
- An annual prepaid plan metered by the **number of principal companies tracked**: ₹6,000 for up to 20, ₹12,000 for up to 60.
- **Drop the 3% recovery fee.** It earns little and invites disputes.

**What would move the score:**
- **Up (to 5–6):** 10 stockists show more than ₹1 lakh a year stuck past day 60; Marg confirms it has no credit-note matching; 3 dealers pre-sell annual plans.
- **Down:** Marg's module already matches credit notes, or a competition lawyer flags the AIOCD norm.

---

## Comparison (my model)

| idea | net ARPU | gross margin | CAC | buyers for ₹1 Cr | months to ₹1 Cr | cash needed | key economic issue |
|---|---|---|---|---|---|---|---|
| A Limit Desk | ₹5.1k per borrower/yr (₹430/mo) | 70–75% | ₹2.5–4k | ~1,750–1,950 (~195 partners) | 20–47 | ₹1.5–6 lakh | Recurring price against a one-time ₹2,999–9,999 TDL anchor and free Excel templates |
| B Wapsi Desk | ~₹2.1k per station/mo | 50–70% | ₹9–12k | ~400 stations | 21 to >48 | ₹32–39 lakh | Small sellers sit at the ₹999 minimum; Myntra pays quarterly; fee proof needs seller exports; claim-rate screening |
| C Bijli Audit | ₹30–75k per client, once | 85–90% | ₹12–22k + ₹4k delivery | ~200–240 new clients every year | 29 to >48 | ₹24–44 lakh | Project revenue, not ARR; first cash in months 4–7; fee rests on a counterfactual baseline; Reg. 8.10 |
| D Bilty Check | ~₹1.8k per brand/mo | ~75% | ~₹8k | ~460 (5–9% of pool) | ~27 | ~₹16 lakh | ₹900–1,600 fee at 5k parcels; Shiprocket's free tool; ₹15–30 Cr pool |
| E LBE Desk | ~₹730 per stockist/mo | 45–75% | ~₹3.5k | ~1,140 | ~23 | ~₹30 lakh | No proof of payment; 3% fee worth ₹1.5–4.5k a year; manual credit-note uploads |

---

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Limit Desk | 6 | No: annual prepay through partners is collectable and cash need is ₹1.5–6 lakh | Meter per bank limit; annual prepay with the renewal CMA pack included; partner keeps a one-time ₹1,500–2,500 install fee plus 25–30% recurring; CA plan at ₹299/client/month (min 5), not ₹2,499 for 15 | Will borrowers and Tally partners accept a recurring ₹5–6k/yr when the anchors are a one-time ₹2,999–9,999 TDL and free Excel templates, and can ~195 partners be made to sell it? |
| B. Wapsi Desk | 5 | No: the ₹999 minimum plus a mandate is collectable, but small sellers sit at the minimum and cash lags 1–4 months (Myntra quarterly) | Tiered base fee per station by orders (₹1,499 / 2,999 / 4,999) + 10–15% only on credits matched by claim ID; deemed-approval billing if exports are late; seller buys the kit; ≥ 30 returns/day, not Myntra-only | Does a 20–50 returns/day seller really lose ≥ ₹50k/month that is still claimable, and does approval hold once Meesho's claim-rate screening sees higher volumes? |
| C. Bijli Audit Desk | 5 | No: but it is project revenue (~₹53k lifetime per client), first cash lands in months 4–7, and part of the fee faces Reg. 8.10 | ₹9,999 audit fee per connection after the free scan; 20% of contract-demand savings for 12 months by a written formula, collected by e-NACH after each bill; flat drafting fee (no %) for CGRF refunds; ≥ 200 kVA | Will Maharashtra HT units sign a fee on savings when no Indian firm is shown charging one, and do contract-demand cuts show on a bill within 90 days? |
| D. Bilty Check | 4 | No: but the fee at 5k parcels (₹900–1,600/mo) barely covers service plus CAC; credits land in aggregator wallets | ₹1,999/month minimum + 20% on disputes we raised; only 10k+ parcels/month on 2+ aggregators or direct contracts; never bill on late COD | Is real leakage after Shiprocket's free tool 1.5%+ or only 0.3–0.9%? |
| E. LBE Desk | 4 | No: a dealer-collected subscription is collectable, but no stockist is shown paying for this job | Annual prepay metered by number of principal companies (₹6k up to 20, ₹12k up to 60); drop the 3% recovery fee | Is ≥ ₹1 lakh a year per stockist stuck past day 60, and does Marg already match credit notes? |
