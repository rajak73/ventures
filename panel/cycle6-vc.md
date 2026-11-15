# Cycle 6, stage 1: VC screen (seed-stage partner lens)

**Reviewer:** partner at an Indian seed fund (Bharat consumer + SMB SaaS). **Date:** 2026-11-15.
**Lens and calibration:** the same as cycles 1–5. I score market size, why now, defensibility and the path to big. I ask whether I would write a ₹1–2 Cr pre-seed cheque after 3 months of traction. A 7 means "I'd seriously consider it once the stated 30-day evidence comes in." This is stage 1: ideas averaging ≥6.0 across vc + redteam + cfo go to the full panel. I scored on merits, not to the gate.
**Method:** I read panel/CALIBRATION.md, panel/PANEL.md and research/cycle6-shortlist.md in full. I also read the source sections in cycle6-channel.md (Ideas 1–2), cycle6-seller-claims.md (Ideas 1–2) and cycle6-cost-audit.md (Ideas 1–2). I ran 10 web searches. Sources I added are listed at the end.

## What this cycle's brief asked, and what it got

The brief asked for two fixes to past near-misses: **proof of payment** and **a cheap channel**. Outcome pricing ("pay from money recovered") was meant to fix the first. Channel-first was meant to fix the second.

- **Outcome pricing removes the "will they prepay software?" question. It adds two new ones:** is the money really recoverable, and can we collect our fee after it lands? In B and D the credit lands inside the platform's or aggregator's payout. We must then invoice the seller separately. In C it lands as a lower DISCOM bill. Collection risk is real in all three.
- **Channel-first works only if the channel earns enough to push.** In A and E, 30% of a ₹6,000–12,000 yearly fee is ₹1,800–3,600 per client a year. That is small next to a Tally TSS renewal (₹4,500–13,500).

| idea | inputs arrive without monthly manual upload | someone already pays for THIS job | money on the outcome | incumbent one feature away | realistic pool |
|---|---|---|---|---|---|
| A. Limit Desk | Yes, after a Tally connector install | **Partly:** CAs are paid per CMA report (yearly) and per stock-statement certificate. The monthly statement is mostly done in-house, unpaid | Indirect: penal charges avoided, drawing power kept | **Tally itself**; free templates | ₹120–180 Cr headline; I'd plan on ₹30–60 Cr |
| B. Wapsi Desk | Yes (our own scan) | Yes for parts: video tools, 3PL claim filing | **Yes, direct** | **Yes:** WareIQ, Eshopbox, Unicommerce, EasyEcom, eVanik | Large headline, **shrinking** as platforms move QC upstream |
| C. Bijli Audit | **Yes** (bills are emailed) | **No Indian % fee found.** Banks pay per-site audits | **Yes**, on a bill-visible credit | No software player found; consultants and solar vendors | Large, but heavy in year 1, then thin |
| D. Bilty Check | Yes (API + email) | Some pay Cointab, Busy and others | Yes | **Yes:** Shiprocket's free tool + 8 others | ₹15–30 Cr, probably less |
| E. LBE Desk | No: Marg export by hand | **No proof** | Yes, partly | Marg, Logic ERP, ClaimDS, service firms | ₹36 Cr on a guessed count |

**None of the five clears 7 on today's evidence.** A and C are the two worth more work. Both sit exactly at 6.

---

## A. Limit Desk (bank cash-credit compliance through Tally partners and CAs) — **Score 6/10**

**Why 6.**
- *Market size.* Large in count. RBI shows about 9.5–11 lakh cash-credit accounts. Every one has a sanction letter, a drawing-power rule and a yearly renewal. The job repeats every month and every year.
- *Proof of payment.* Better than most past ideas, but not for the exact monthly job. CMA reports sell at ₹4,999–14,999 a set. Patron Accounting sells "stock statement certificate" services city by city and gives away a free stock-statement template ([Patron certificate](https://www.patronaccounting.com/stock-statement-certificate), [Patron template](https://www.patronaccounting.com/tools/stock-statement-template)). So people pay for the yearly CMA and the certified statement. The plain monthly statement is mostly done by the in-house accountant in an hour.
- *Why now.* Weak. There is no new rule. Penal charges replaced penal interest after RBI's 2023 rules, which makes late-statement costs visible (Kotak ₹5,000 a month). But that is a mild trigger, not a deadline wave.
- *Defensibility.* Moderate at best. The moat is a bank-format library plus covenant tracking plus live Tally data. **The channel owner is also the most likely competitor.** Tally could ship a "bank stock statement" report in one release, and its partners already build custom TDLs for ₹4,999–9,999.
- *Path to big.* This is its best feature. A borrower-side desk with live stock, debtor and limit data on thousands of MSMEs is a lending-lead asset. Renewal, enhancement and refinancing referrals pay far more than ₹6,000 a year. That is a real seed story, if the wedge sticks.
- *Why not 7.* Low pain per month. A low price anchor (free templates, one-time add-ons). A channel that earns only ₹1,800 a client a year. And the bank-side digitisation direction (GST on Account Aggregator, ULI, Bank of Maharashtra's online stock-statement portal) could slowly turn statements into a bank pull.

**Claims wrong or overstated.**
- **"₹120–180 Cr at full share" stacks guesses.** RBI counts accounts, not borrowers. It includes non-MSMEs. The table year is unconfirmed. Many small limits file quarterly, not monthly, or are not chased at all. Patron's own guide is about a *quarterly* inventory statement ([Patron guide](https://www.patronaccounting.com/blog/quarterly-inventory-statement-bank-msme-borrower-guide)).
- **Penal charges are not proof of payment for software.** They are a cost avoided. Calibration is clear: a fee someone else charges is not proof they will pay us. The open question is how often banks actually levy them.
- **"No ready-made product" is only half true.** Free stock-statement and drawing-power templates exist (Patron, [Petpooja](https://blog.petpooja.com/templates-checklist/stock-statement-format-drawing-power-calculator-template/)). Desktop CMA software already sells to CAs (for example SAG Infotech's Gen CMA; this is from my own knowledge and I did not re-check it this session). The gap is the *monthly, live, covenant-aware* link. That is narrower than the brief implies.
- **"Banks dropping statements" was not found, and that part holds.** I found no RBI or bank rule that replaces the monthly statement with GST or AA data. The direction is real, though: GST data is on AA, and the RBI Governor pushed cash-flow lending at GFF 2026 ([Inc42](https://inc42.com/buzz/rbi-gst-under-account-aggregator-regime), [SetIndiaBiz](https://www.setindiabiz.com/?p=26355)). Bank of Maharashtra already takes statements online ([MSME Suite](https://bankofmaharashtra.bank.in/msme-suite)). This is a 2–4 year risk, not a 12-month one.
- **"30% to the partner is above Tally's 5–10%"** is true in percent. In rupees it is about ₹1,800 a client a year. That is unlikely to move a partner who earns ₹13,500 on one Gold renewal.

**Veto:** No. Nothing is licence-gated. The borrower approves and sends each statement, so the drawing-power liability stays with the borrower. Keep it "prepared from your books".

**Must-have for MVP:** a Tally connector plus a sanction-letter reader. Together they produce the bank's exact stock and book-debt statement, with drawing power, margins and debtor-age cut-offs taken from *that* sanction letter. It must also cross-check against GST turnover, get the borrower's one-tap approval and keep a dated "sent" log. It needs a reminder 5 days before each due date. It must cover the top 10 bank formats on day 1. The CMA renewal pack can come in month 2.

**Biggest open question:** is the monthly pain real enough to pay for? How many borrowers actually paid a penal charge or had drawing power cut in the last 12 months? And will a Tally partner push a ₹6,000-a-year product?

**30-day evidence.**
- *Raises the score (to 7):*
  - ≥3 of 10 borrowers show a penal charge or drawing-power cut in the last year;
  - ≥5 Tally or Busy partners sign to resell, and ≥20 borrowers pay annually (not a free pilot);
  - ≥3 RMs at 3 banks confirm monthly statements are chased and no AA-based drawing-power pilot is planned;
  - ≥2 CA firms buy the CA plan for the CMA pack.
- *Lowers the score (to 4–5):*
  - borrowers say banks never levy the charge;
  - partners refuse anything not priced like a one-time TDL;
  - an RM names a live GST/AA-based drawing-power pilot at their bank;
  - Tally announces a bank-statement report.

---

## B. Wapsi Desk (returns-claim desk for marketplace sellers, outcome-paid) — **Score 5/10**

**Why 5.**
- *Market size.* Real and large in count. There are lakhs of sellers, and fashion return rates near 25% make the losses real. US recovery services (Getida, Seller Investigators) prove the outcome-fee model can build sizable companies.
- *Why now.* It runs the wrong way. **Platforms are moving return checks upstream.** Meesho says it now intercepts mismatched returns *before* they reach the supplier and charges the responsible logistics party. It claims a ~30% fall in claim rates ([Meesho blog](https://www.meesho.io/blog/when-the-wrong-thing-comes-back-how-meesho-stopped-putting-the-burden-on-sellers), a company claim). Myntra agents may run a quality check at the doorstep, and Flipkart's Open Box delivery removes wrong-item returns on those orders ([Zoutons on Myntra](https://zoutons.com/news/myntra-return-policy-refund-time-2026), [Zoutons on Flipkart](https://zoutons.com/news/flipkart-open-box-delivery-otp-rules-2026)). Each step shrinks the claimable pool.
- *Defensibility.* Weak. Funded players are one pricing change away. WareIQ already markets a "Returns QC" app and claims management with "100% approval" ([WareIQ](https://wareiq.com/returns-qc-and-marketplace-claims-management-solution/)). Eshopbox files claims for its clients ([Eshopbox](https://help.eshopbox.com/en/articles/11374216-managing-claims-for-marketplace-returns)). eVanik sells auto-claim and claim logs ([eVanik](https://www.evanik.ai/auto-claim)). Unicommerce and Ginesys sell the video proof and write the claim playbooks.
- *Platform dependency.* Every rule sits with the platform. Meesho rejects claims when a seller's "claim rate is higher than the platform level", and it uses a "fair usage" policy ([Voxya complaint](https://voxya.com/consumer-complaints/complaint-regarding-wrong-return-received-and-arbitrary-rejection-of-compensation-claim-order-id-1-/258694), [Inc42](https://inc42.com/buzz/meesho-sellers-protest-change-return-policy)). A tool that raises claim volume can *hurt* the seller's standing. That caps the outcome model.

**Claims wrong or overstated.**
- **"No one sells 'filed before the clock ends, pay only on credit'" is overstated.** WareIQ, Eshopbox, eVanik and Unicommerce together cover capture, filing and tracking. Only the pricing is different.
- **"We get it filed" is really "we prepare it".** Myntra, Ajio, Nykaa and Meesho have no public third-party API. The seller's staff must still submit. That weakens the "pay only on credit" promise and makes the fee harder to enforce.
- **The Meesho pool (₹150–510 Cr) is overstated.** Meesho now absorbs part of the job and screens claim rates. The open kill risk in the brief is partly confirmed.
- **The ₹1–3 lakh a month "at stake" per ₹1 Cr seller is a model.** The "2–3% of GMV lost to fake returns" figure is a vendor blog ([Ginesys](https://www.ginesys.in/blog/fashion-brands-lose-to-fake-returns-fashion-ecommerce)). What matters is the *approved* share after screening, which nobody has measured.
- **Vendor numbers contradict each other.** eVanik claims "₹1,098 Cr+ recovered" on one page, and a search snippet credits it with "₹3.2 Cr+ recovered in FY25". Treat all recovery figures here as marketing.
- **The windows are inconsistent.** One Unicommerce source gives Myntra SPF claims 30 days. The brief says 48 hours. The 48 hours may apply to evidence only. This needs checking per platform.

**Veto:** No. It is software on the seller's own phone plus a scanner. There are no logins and no licence. But "the founder installs the first 20 stations" pushes against the software-only, solo-founder constraint.

**Must-have for MVP:** a phone app that records each return opening keyed to the scanned AWB, uncut, with a tamper hash. It must start each platform's clock at the scan. It must build a one-tap claim pack in Myntra, Ajio and Nykaa format. It must then read the settlement report to match each approved credit to its claim, because that line is the fee trigger.

**Biggest open question:** after the platforms' own QC and claim-rate screening, how much return loss is still claimable *and approved*? And will a seller pay 15% on credits that their own staff had to file?

**30-day evidence.**
- *Raises the score (to 6–7):*
  - 10 sellers' 60-day exports show a median of ≥₹50,000 a month lost to expired or rejected claims on Myntra, Ajio or Nykaa;
  - 5 pilot stations reach ≥60% approval with no claim-rate warnings;
  - ≥3 sellers pay their first fee invoice.
- *Lowers the score (to 3–4):*
  - Myntra or Nykaa follow Meesho and absorb wrong returns;
  - approvals fall below 40%, or sellers get claim-rate warnings;
  - WareIQ or Unicommerce launch outcome pricing.

---

## C. Bijli Audit Desk (HT electricity bill audit, paid from savings, Maharashtra first) — **Score 6/10**

**Why 6.**
- *Shape.* This has the best shape this cycle. Bills arrive by email every month. Checking them against a tariff order is heavy, rule-bound reading that software does well and chatbots do badly at scale. The fee is triggered by a credit visible on a later bill.
- *Market size.* Large. Maharashtra HT industry and commercial bills total about ₹51,600 Cr a year. There are about 25,600 HT consumers in one state, and a national count is likely 1.5–2.5 lakh (an estimate). Errors exist on both sides. A CAG audit found DISCOM billing mistakes on HT accounts, including an excess bulk discount of ₹3.19 Cr and a ₹5.58 Cr excess power-factor rebate ([CAG](https://cag.gov.in/uploads/icisa_it_reports/32ea4a12b4386d19ed49e4462b8c6115.pdf); I saw this in a search summary and did not read the page).
- *Why now.* Real. ToD has been mandatory for C&I since April 2024. The 2025–30 MYT order adds new slots, a solar-hour rebate, kVAh for LT above 20 kW and a single-shift discount. Smart-meter billing disputes are a 2025–26 story, with UPERC ordering refunds to 92,000+ consumers. Rule churn creates errors.
- *Path to big.* Credible. A bill audit is a wedge into C&I energy procurement: ToD shifting, open-access and green power, rooftop solar. Developers pay well for qualified C&I leads. The set-off check (Idea 2) fits as a module.
- *Defensibility.* Moderate. A versioned tariff engine for each state plus an outcome library is hard to copy quickly. But each new state is a fresh build.
- *Why not 7:*
  - **No Indian buyer is shown paying a % of savings for a bill audit.** My search found none either.
  - **Much of the "saving" is optimisation, not refund.** Contract-demand cuts, power-factor fixes and ToD shifts need the client to act, and the PF fix needs capacitor capex. Those savings are mostly one-time and easy to dispute over attribution.
  - **Sales are direct and factory by factory.** The CA and electrical-contractor channel is a hope, not a fact.
  - **Local electrical consultants, APFC panel vendors and solar sellers already give "free bill analysis"** to sell their hardware.

**Claims wrong or overstated.**
- **"1% of ₹51,600 Cr recoverable = ₹500 Cr a year" has no evidence behind the 1%.** HT billing in Maharashtra is meter-read and centralised. The CAG errors favoured consumers as often as the DISCOM.
- **The power-factor line is overstated for Maharashtra HT.** MSEDCL moved HT consumers to kVAh billing from April 2020, which folds power factor into billed units ([MSEDCL kVAh deck](https://www.mahadiscom.in/wp-content/uploads/2020/01/002_ANNEXURE-7_POWER-POINT-PRESENTATION-ON-kVAh-BILLING.pdf)). So low PF is an optimisation to fix, not an overcharge to claim back.
- **The Himachal saving (₹6.72 Cr a year) is from 913 government buildings** where nobody watched the bill. Private factories with an electrical manager will have less slack. It was also a one-time reset.
- **"₹256 Cr pool in Maharashtra" assumes ₹1 lakh from every HT consumer.** That is mostly a year-1 fee. The recurring ₹1,500 a month monitoring fee is unproven, and after the first clean-up it may look like paying for nothing.
- **"Nobody re-computes every bill"** holds as software. My search found no Indian startup doing this. Bidgely and the Power Ministry's AI work point at DISCOM theft and losses, not consumer bills ([Bidgely](https://www.bidgely.com/bidgely-selected-for-energy-theft-solution-by-ministry-of-power/)). The absence of competitors cuts both ways: no one has proven buyers will pay.

**Veto:** No. Bill audit and advice need no licence. The MERC Reg. 8.10 bar on paid CGRF representation is handled by the client's staff filing. A lawyer must confirm a success fee is not "indirect remuneration". If it is, switch to a flat audit fee plus monitoring; do not drop the idea.

**Must-have for MVP:** an MSEDCL HT bill parser plus a versioned MERC tariff engine for FY25–30. The engine re-computes every line: demand, energy, ToD slots, kVAh, FAC, duty, incentives, prompt-payment rebate and security-deposit interest. Add a contract-demand optimiser over 12–24 months of recorded peaks. It must produce a "₹ found" report within 48 hours of 12 forwarded bills, split into "refund owed" and "saving if you act". Then it drafts the DISCOM letter and checks that the credit landed on a later bill before invoicing.

**Biggest open question:** what is the median *bill-visible* ₹ per HT consumer, as a refund or a no-capex saving? And will a factory sign a 25% savings contract with an unknown software firm instead of its local electrical consultant?

**30-day evidence.**
- *Raises the score (to 7):*
  - 30 free scans (Pune, Chakan, Waluj) find a median of ≥2% of the yearly bill as refund or no-capex saving;
  - ≥5 consumers sign the 25% contract;
  - ≥1 credit actually lands on a bill;
  - a lawyer clears Reg. 8.10;
  - one MIDC association or CA network agrees to refer.
- *Lowers the score (to 4–5):*
  - the median finding is <1%, or mostly capex-heavy fixes;
  - buyers insist on a flat fee below ₹10,000;
  - most targets had their contract demand reset by a consultant already;
  - MSEDCL bills prove too clean to find refunds.

---

## D. Bilty Check (courier billing and COD audit for D2C brands) — **Score 4/10**

**Why 4.**
- *Market size.* Too small. The research's own fee pool is ₹15–30 Cr market-wide, and that rests on a vendor leakage figure. Calibration called ₹5–12 Cr "too small". This is close to that range once you remove Shiprocket-only brands.
- *Crowded.* Shiprocket's Weight Dispute Manager is free. Cointab, Busy, JetPost TrueWeight, Prozo, Eshopbox, iCarry, Bombax, ProShip and ClickPost all touch this ([Busy](https://busy.in/ecommerce-reconciliation/shiprocket--delhivery-shipping-reconciliation-match-invoices--catch-overcharges/), [Shipway list](https://blog.shipway.com/automated-courier-management-software/), [iCarry](https://www.icarry.in/pages/blog/how-to-read-courier-invoice-india.html)). Aggregators are bundling "weight protection" to stop the leak at source.
- *Why now.* None.
- *Defensibility.* Low. Rate-card parsing and AWB matching are a weekend's work for any aggregator or OMS.

**Claims wrong or overstated.**
- **The leakage figure swings tenfold.** Terra says 1.5–3% and also 0.3–0.9%. iCarry says 3–8%. All are vendors. The pool is not knowable from this.
- **"Aggregators will not audit their own rate-card and COD errors."** Partly true. But JetPost and Prozo already sell weight protection as a feature, so the leak is being closed by the people who cause it.
- **"Collect 20% on credits"** ignores where the credit lands. It goes to the aggregator wallet, so we would bill the brand separately, which is a collection risk.

**Veto:** No. The pool size is a scoring issue, not a veto. It is better as a module of a broader seller tool than as a company.

**Must-have for MVP:** a rate-card parser plus AWB-level matching of invoices across at least 2 aggregators or direct couriers. It needs a per-courier dispute clock and a COD-remittance match against delivered orders.

**Biggest open question:** after Shiprocket's free tool, is the leftover leakage closer to 0.3% or 3% of spend?

**30-day evidence.**
- *Raises (to 5–6):* 10 multi-courier brands' invoices show ≥2% disputable, 30–50% reversed, and ≥3 pay the fee.
- *Lowers (to 3):* disputable leakage below 1%, or brands say Shiprocket already covers it.

---

## E. LBE Desk (pharma stockists' leakage, breakage and expiry claims, through Marg dealers) — **Score 4/10**

**Why 4.**
- *Proof of payment.* None. The research says so plainly. The stuck-money example (Honasa) is FMCG, not pharma.
- *Market size.* Small and guessed: ₹36 Cr at full share on an assumed 30,000 stockists.
- *Why now.* The AIOCD "MRP minus 25%" mandate (Dec 2025) is a real trigger. But it is an *association trade norm*. AIOCD has a long CCI history, so a product built to enforce it is a legal liability, not a moat.
- *Defensibility.* Low. Marg already handles breakage and expiry issue challans ([Marg care](https://care.margcompusoft.com/margerp/breakage-expiry-issue/106829/utils/messages)). Logic ERP sells pharma distribution software covering this ([Logic ERP](https://www.logicerp.com/distribution/pharma-and-healthcare/pharmacy-distribution-software)). ClaimDS is building B2B claims software for SMBs and writes about expiry and breakage settlement ([ClaimDS](https://www.producthunt.com/p/claimds-b2b-rebates-tpm-claims-for-smb/expiry-and-breakage-returns-who-collects-who-pays-and-how-it-settles)). Terra Insight and MYND sell stockist reconciliation as a service ([Terra](https://www.terra-insight.com/insights/pharmacy-stockist-reconciliation-india/), [MYND](https://www.myndsolution.com/pharma-channel-reconciliation-india/)).
- *Power balance.* A stockist chasing dozens of pharma companies has little leverage alone. Its leverage comes through the association, not software.

**Claims wrong or overstated.**
- **"Nothing matches their credit notes in one place"** is overstated. See ClaimDS, Logic ERP and the service firms above.
- **The AIOCD 60-day credit-note notice is undated and its authority is unclear.** My search found the same PDF with no date. Do not build the ageing logic on it until confirmed.
- **"A strong channel"** is unproven. Marg's partner numbers are from 2019. A Marg dealer earns little from a ₹999-a-month add-on, and Marg could ship the matching itself.

**Veto:** No, provided the rate-enforcement feature is dropped. Keep it as claim matching only, with no "enforce AIOCD rates" feature, until a competition lawyer signs off.

**Must-have for MVP:** a Marg export import plus a credit-note reader for PDF and Excel. It must match by batch across companies and months, age each claim and draft the follow-up letter.

**Biggest open question:** does any stockist pay anything for this today, and is stuck LBE money ≥₹1 lakh a year per stockist?

**30-day evidence.**
- *Raises (to 5–6):* 10 stockists show ≥₹1 lakh a year stuck; ≥3 pay ₹999 a month; a Marg demo shows no matching module; a lawyer clears it.
- *Lowers (to 2–3):* stuck money is under ₹1 lakh; Marg has the module; or the lawyer flags the AIOCD link.

---

## Ranking from the VC chair

1. **Bijli Audit Desk (6).** It has the best Nivida-like shape: emailed inputs, heavy rule checking, an outcome-linked fee, no software incumbent, and a credible path to C&I energy procurement. It goes to 7 if 30 scans show a ≥2% median bill-visible saving and 5 signed contracts.
2. **Limit Desk (6).** It has the largest repeat job and the best "big" story (borrower-side lending data). But the pain is mild, the price anchor is low and Tally is one release away. It goes to 7 if borrowers prove penal charges bite and partners resell at ₹6,000.
3. **Wapsi Desk (5).** The money is real, but platforms are taking the job in-house and funded 3PLs and OMSs are one pricing change away.
4. **Bilty Check (4)** and **LBE Desk (4).** Small pools and crowded fields. LBE also has no proof of payment and carries competition-law baggage.

## Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Limit Desk | 6 | No | Tally connector + sanction-letter reader that outputs the bank's exact stock/book-debt statement with drawing power, borrower approval and a dated sent-log; top 10 bank formats | Is the monthly pain real enough to pay ₹6,000/yr (do banks actually levy penal charges or cut DP), and will Tally partners push it for ~₹1,800/client/yr? |
| B. Wapsi Desk | 5 | No | Phone scan station: AWB-keyed uncut return video with tamper hash, per-platform clock, one-tap claim pack (Myntra/Ajio/Nykaa), settlement-line matching for the fee | After platforms' own QC and claim-rate screening (Meesho now intercepts wrong returns), how much loss is still claimable and approved, and will sellers pay 15% on claims they file themselves? |
| C. Bijli Audit Desk | 6 | No (lawyer to confirm Reg. 8.10; client files) | MSEDCL HT bill parser + versioned MERC FY25–30 tariff engine + contract-demand optimiser; "₹ found" in 48 h from 12 bills, split refund vs saving; credit checked on a later bill before invoicing | What is the median bill-visible ₹ per HT consumer (refund or no-capex saving), and will factories sign a 25% savings deal with software instead of their local consultant? |
| D. Bilty Check | 4 | No | Rate-card parser + AWB-level invoice match across ≥2 aggregators/couriers + dispute clock + COD remittance match | After Shiprocket's free tool, is the leftover leakage ~0.3% or ~3% of spend? (pool ₹15–30 Cr at best) |
| E. LBE Desk | 4 | No (drop AIOCD rate enforcement until a competition lawyer clears it) | Marg export import + credit-note reader + batch-level matching across companies, ageing and follow-up letters | Does any stockist pay for this today, and is stuck LBE money ≥₹1 lakh/yr per stockist? |

### Sources I added (accessed 2026-11-15)
- Limit Desk: [Patron stock-statement certificate](https://www.patronaccounting.com/stock-statement-certificate), [Patron free template](https://www.patronaccounting.com/tools/stock-statement-template), [Patron quarterly statement guide](https://www.patronaccounting.com/blog/quarterly-inventory-statement-bank-msme-borrower-guide), [Petpooja DP template](https://blog.petpooja.com/templates-checklist/stock-statement-format-drawing-power-calculator-template/), [Bank of Maharashtra MSME Suite](https://bankofmaharashtra.bank.in/msme-suite), [Inc42: GST under AA](https://inc42.com/buzz/rbi-gst-under-account-aggregator-regime), [SetIndiaBiz: GFF 2026](https://www.setindiabiz.com/?p=26355)
- Wapsi Desk: [Meesho blog](https://www.meesho.io/blog/when-the-wrong-thing-comes-back-how-meesho-stopped-putting-the-burden-on-sellers), [Inc42 seller protest](https://inc42.com/buzz/meesho-sellers-protest-change-return-policy), [Voxya claim-rate rejection](https://voxya.com/consumer-complaints/complaint-regarding-wrong-return-received-and-arbitrary-rejection-of-compensation-claim-order-id-1-/258694), [WareIQ Returns QC](https://wareiq.com/returns-qc-and-marketplace-claims-management-solution/), [WareIQ QC app blog](https://wareiq.com/resources/blogs/wareiqs-returns-qc-app-helps-sellers-achieve-claim-approval-on-returns/), [Eshopbox claims](https://help.eshopbox.com/en/articles/11374216-managing-claims-for-marketplace-returns), [eVanik auto-claim](https://www.evanik.ai/auto-claim), [Unicommerce return reconciliation](https://unicommerce.com/blog/why-marketplace-return-reconciliation-is-key-to-fixing-margin-leaks/), [Ginesys fake returns](https://www.ginesys.in/blog/fashion-brands-lose-to-fake-returns-fashion-ecommerce), [Zoutons: Myntra returns](https://zoutons.com/news/myntra-return-policy-refund-time-2026), [Zoutons: Flipkart Open Box](https://zoutons.com/news/flipkart-open-box-delivery-otp-rules-2026), [Shadowfax reverse logistics](https://shadowfax.in/e-commerce-d2c/reverse-logistics)
- Bijli Audit Desk: [MSEDCL Comm Cir 311 (PF incentive/penalty)](https://www.mahadiscom.in/consumer/wp-content/uploads/2018/10/Comm_Cir_311.pdf), [MSEDCL kVAh billing deck](https://www.mahadiscom.in/wp-content/uploads/2020/01/002_ANNEXURE-7_POWER-POINT-PRESENTATION-ON-kVAh-BILLING.pdf), [CAG power-sector audit](https://cag.gov.in/uploads/icisa_it_reports/32ea4a12b4386d19ed49e4462b8c6115.pdf), [Bidgely + Ministry of Power](https://www.bidgely.com/bidgely-selected-for-energy-theft-solution-by-ministry-of-power/), [SCC Online on bill recoveries](https://www.scconline.com/blog/post/2026/10/06/loss-aversion-electricity-bill-recoveries-india-behavioural-statutory-analysis/), [Elion energy audit](https://elion.co.in/energy-audit-services-india/)
- Bilty Check: [Busy shipping reconciliation](https://busy.in/ecommerce-reconciliation/shiprocket--delhivery-shipping-reconciliation-match-invoices--catch-overcharges/), [iCarry courier invoice](https://www.icarry.in/pages/blog/how-to-read-courier-invoice-india.html), [Bombax courier reconciliation](https://bombax.in/blog/courier-billing-reconciliation-weight-zone-surcharge), [Shipway platform list](https://blog.shipway.com/automated-courier-management-software/), [Prozo](https://www.prozo.com/logistics/weight-discrepancy-management/), [JetPost TrueWeight](https://thejetpost.in/trueweight-shield)
- LBE Desk: [Marg breakage/expiry issue](https://care.margcompusoft.com/margerp/breakage-expiry-issue/106829/utils/messages), [Logic ERP pharma distribution](https://www.logicerp.com/distribution/pharma-and-healthcare/pharmacy-distribution-software), [ClaimDS on expiry and breakage](https://www.producthunt.com/p/claimds-b2b-rebates-tpm-claims-for-smb/expiry-and-breakage-returns-who-collects-who-pays-and-how-it-settles), [Terra Insight stockist reconciliation](https://www.terra-insight.com/insights/pharmacy-stockist-reconciliation-india/), [MYND pharma channel reconciliation](https://www.myndsolution.com/pharma-channel-reconciliation-india/), [AIOCD trade-concerns notice (undated)](https://medicaldialogues.in/pdf_upload/issues-causing-concerns-to-trade-members-146429.pdf)
