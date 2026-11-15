# Cycle 3 panel: VC review (seed-stage partner lens)

**Reviewer:** partner at an Indian seed fund (Bharat consumer + SMB SaaS). **Date:** 2026-11-14.
**Lens:** reachable market, why now, defensibility, can it become large, and would I write a ₹1–2 Cr pre-seed cheque after 3 months of traction.
**Method:** read /Users/rajakumar/ventures/research/cycle3-shortlist.md and the named source sections (cycle3-incumbents.md, cycle3-professionals.md, cycle3-services.md). Ran 12 web searches on the claims that move a venture verdict: enforcement facts, platform automation, data access, funded or operating competitors, and the status of draft rules. I scored each idea fresh, without anchoring on the researchers' ranking or earlier cycles.

## How I read this cycle

- **The brief's filter works.** A and C both have a payer who pays today and a channel that already holds the data. But a filter for "will pay" is not a filter for "can be large". Software sold to Indian CA firms is anchored by incumbent suites priced at ₹3–10k a year. A tool that takes 2–4% of a professional's fee pool is a ₹5–20 Cr business unless it finds a second revenue line.
- **CA-channel SaaS raises small rounds and has modest outcomes.** Hisabkitab's seed was reported at about a ₹20 Cr valuation ([Ascendants](https://ascendants.in/business-stories/hisabkitab-raises-seed-funding-rs-20-crore-valuation/)), and Kitaabh announced about ₹8.5 Cr of revenue ([Newswav](https://newswav.com/article/fintech-startup-kitaabh-technologies-pvt-ltd-crosses-inr-8-5-crore-in-reven-A2606_Prmfee)). A ₹1–2 Cr pre-seed is plausible at this scale. A large outcome needs a story beyond seats.
- **Government automation is the recurring kill risk this cycle** (DGFT for B, GSTN for C, VAHAN/MoRTH for E). I weighted it heavily.

---

## A. Remit Desk (Form 146 / 145 desk for CA firms) — **Score 6/10** (highest)

**Why 6.**
- *Why now: the strongest on this list, and confirmed.* Forms 145/146 replaced 15CA/15CB from 1 Apr 2026 with UDIN built in. **CBDT's nationwide verification began on 18 Aug 2026**, covering about 394 entities and 36 professionals, with 117 entities in states along India's land borders ([SCC Online](https://www.scconline.com/blog/post/2026/08/20/income-tax-department-verification-suspicious-foreign-remittances/); [Business Today](https://businesstoday.in/latest/corporate/story/income-tax-dept-identifies-suspicious-entities-sending-money-abroad-394-entities-under-scanner-549884-2026-08-18)). **CBDT explicitly cautioned CAs issuing Form 146 to "exercise due care, diligence and professional judgment"** ([ABC Aus](https://abcaus.in/income-tax/cbdt-cautions-cas-issuing-certificates-form-15cb-form146-exercise-due-care-diligence.html)). Every honest CA now needs a defensible file, and that is a new job, not a nicer form-filler.
- *Money flow.* The bank cannot release the payment without Form 145, so the CA sits on the critical path of the client's money.
- *Payer.* CAs already pay remitters' work forward into software. Remitters already pay CAs ₹1,500–5,000 per certificate.
- *Why not higher:*
  - **The software pool is small.** At ₹40–100 per certificate, about 12 lakh certificates a year is a **₹5–12 Cr pool at 100% share**, not the ₹180–600 Cr fee pool the shortlist quotes.
  - **The price anchor is brutal.** Gen TDS includes 15CA/CB XML in a ₹3,500-a-year TDS suite. The proposed ₹999–2,999 a month is 3–10× the whole suite, so the diligence layer must visibly save hours and risk.
  - **Incumbents (SAG, Winman, CompuTax, Taxmann) can add a treaty table and red flags.**
- *Large?* Only by widening into a **cross-border tax desk for CAs**: non-resident TDS returns, lower-deduction certificates for NRI property sales, and FEMA reporting (the FEMA Desk held in reserve). A second path is a referral rail with outward-remittance fintechs, though "panel CA" models collide with CBDT's concern about concentrated certifiers.

**Claims wrong or overstated.**
- **"₹180–600 Cr of fees" is the CA's revenue, not ours.** Our share at the proposed prices is about 2–4% of that.
- **The volume is unverified.** The 12 lakh / 44–45 lakh figures were read from search snippets of ITD pages that block download. The share that is Part C, and so needs a CA, is unknown.
- **The portal-file output is uncertain.** Official offline-mode guidance describes bulk XML for Form 146, but 2026 practitioner guides say bulk upload is "discontinued, online filing only" or "not available currently" ([CA Sahuja, 2026](https://www.casahuja.com/2026/04/form-146-vs-form-15cb-complete-2026.html); [ITD Form 146 FAQs](https://www.incometaxindia.gov.in/documents/d/guest/form-146-faqs)). If online-only holds, the output is a field sheet the CA re-keys, and the value has to come from the diligence file and payee memory.
- **The concentration of heavy users is a sales risk, not just a target.** CBDT's own red flag is "a small group of professionals issued many certificates". The heaviest buyers of a throughput tool are partly the people under investigation.

**Veto:** No. It must be sold on diligence, not throughput: the CA always selects and confirms the rate, and the desk never e-signs or files.

**Must-have for MVP:** a **defensible due-diligence file per certificate in under 20 minutes**, containing:
- the payee master with TRC/Form 41 validity;
- an Act-vs-DTAA rate with the cited source paragraph;
- CBDT's published red-flag screens with a signed note;
- the Form 146 field sheet in portal panel order;
- the UDIN register.

**30-day evidence.**
- *Raises the score (to 7):* 10 CA firms prepay ≥₹999/month on top of their existing TDS software; second and later payments to the same payee take under 5 minutes; at least one firm says the file saved it during a department query.
- *Lowers the score:* CAs say "Gen TDS plus my Excel is enough"; a large incumbent ships a treaty table; online-only filing removes most of the time saved.

---

## B. EO Desk (EPCG / Advance Authorisation export-obligation desk) — **Score 4/10**

**Why 4.**
- *Stakes and pain.* Big duty at stake per authorisation, and a documented control failure (CAG Report 17/2024: 1,08,798 authorisations unredeemed).
- *Why now.* **The regulator is automating the exact pain.**
  - Trade Notice 15/2026-27 links ICEGATE voluntary duty payments to EODC processing automatically.
  - Trade Notice 21/2026-27 brings in an automated EO-extension facility, with the revised expiry posted to the DGFT system and ICEGATE.
  - A special drive issued 11,791 EODCs by 28 Mar 2026 ([IANS](https://ianslive.in/dgft-scraps-physical-duty-payment-challans-for-exporters-under-aa-epcg-schemes--20260810135403); [KNN](https://knnindia.co.in/news/newsdetails/sectors/exportimports/dgft-eliminates-physical-duty-challans-for-eodc-processing-via-icegate-integration); [India Briefing](https://www.india-briefing.com/news/voluntary-duty-payment-india-eodc-electronic-processing-46441.html/)).
  - The CAG backlog is from March 2021, and DGFT itself is working it down.
- *Market.* Fees are opaque ("price on request") and the consultant pool is uncounted. At ₹1,500 per active authorisation, 100% of an estimated 1–1.5 lakh active authorisations is about ₹15–22 Cr.
- *Large?* Not as a standalone. **It is a module, not a company.** Its natural home is the export-CA desk reviewed in cycle 2, where it would lift revenue per customer through the same channel and the same shipping-bill data.

**Claims wrong or overstated.**
- **"Frequent rule changes" read as a buying trigger, but the 2026 changes are mostly DGFT doing the work itself** (above). The why-now cuts both ways.
- **The CAG figure is presented as current but is stale** (as at March 2021). The 2026 drive has cleared part of it.
- **The one price point found is a single IndiaMART listing (₹5,000–25,000 per service).** There is no proof that consultants pay per licence, and the researchers say so honestly.

**Veto:** No.

**Must-have for MVP:** an **authorisation-PDF parser plus a shipping-bill import that shows EO left** (value and quantity, block-wise and average) with days left and alerts, and that **reconciles to what the DGFT portal shows**. If it disagrees with DGFT, it is useless.

**30-day evidence.**
- *Raises the score:* 5 DGFT consultants each load ≥20 live authorisations and pay; the desk finds a missed block-wise shortfall that DGFT's portal did not flag.
- *Lowers the score:* consultants say the DGFT dashboard now shows EO status; per-licence fees turn out bundled and unbillable.

---

## C. GST Rescue Desk (registration, suspension, cancellation and revival) — **Score 5/10**

**Why 5.**
- *Market.* The largest base on this list. There are 1.67 crore active registrations and 28.65 lakh new-registration filings a year, with a 5.52% helpdesk-ticket rate against 0.05% for returns (GSTN data). Cancellations run in the lakhs each year. Revival is a paid product today at ₹2,899–7,999.
- *Why now.* The dated hook is real and self-renewing: since 2025 the portal bars returns more than three years past due, and that bar moves forward every month.
- *Data access.* Solved, and cheap. That is also the problem (see below).
- *Large?* The interesting venture lever is the **second funnel**: a free public "can my GSTIN still be revived?" page that routes cancelled businesses to subscribing practitioners for a per-lead fee. That is a two-sided marketplace with a bigger ceiling than seats. But lead-gen for tax services is crowded (IndiaFilings, Vakilsearch and others) and SEO-dependent.
- *Why not higher:*
  - Small accountants have low willingness to pay.
  - Rule 14A has shrunk the new-registration pain.
  - GSTN or the GST suites (ClearTax, Masters India, Suvit, KDK) can add clocks quickly.

**Claims wrong or overstated.**
- **"No bulk tracker found" is overstated.** Bulk GSTIN status tools and APIs already exist at about ₹0.50–1 per GSTIN, for example Octagst's status report at ₹1 per GSTIN, a GSTIN API from ₹0.50 on Capterra, Cashfree's bulk GSTIN validation, Terra Insight's bulk validator, and a "GST health" score ([Octagst](https://octagst.com/solutions/data-services/gstin-status-report); [Capterra](https://www.capterra.in/software/1240769/GSTIN-API); [Cashfree](https://www.cashfree.com/blog/bulk-gstin-validation-api/); [Terra Insight](https://www.terra-insight.com/tools/vendor-gstin-bulk-validator/); [getbusiness](https://gst.getbusiness.co.in/gst-health/)).
  - Good news: the researchers' biggest risk (lawful data access) is solved cheaply through GSP APIs.
  - Bad news: the watchlist is a commodity. Only the **revival planner and clock engine** is unserved.
- **The cancellation total (48.58 lakh) comes from a 2024 Rajya Sabha answer the researcher could not open.** A large share is likely suo-motu cancellation of dormant or fake registrations, who are low-WTP rescuees (my inference).

**Veto:** No. It must use a licensed GSP API only, never store portal passwords, and keep the lead page from representing taxpayers.

**Must-have for MVP:** a client-list risk scan through a licensed GSP API that turns into **per-GSTIN revival clocks** (90-day revocation window, rolling three-year return bar) and a **revival plan**: pending returns in filing order, late fee and interest per return, and the REG-21 pack.

**30-day evidence.**
- *Raises the score:* 30 practitioners upload client lists, and ≥20% convert to paid watching; the public page generates ≥100 qualified rescue leads a month that practitioners pay for.
- *Lowers the score:* scans show few at-risk clients per practitioner; practitioners take the free scan and do revivals by hand; GSTN adds bar warnings to the dashboard.

---

## D. FCRA Desk (FC-4 / FC-6F working papers for CAs serving NGOs) — **Score 3/10**

**Why 3.**
- *Market.* Small, shrinking and politically exposed. **14,455 active registrations**, down from 29k, with the researchers' own ceiling of about ₹5.8 Cr a year plus ₹2.9 Cr one-time (FC-6F).
- *Why now.* The dated duties are real (revised FC-4 due 31 Dec 2026; FC-6F due 21 Jun 2027).
- *Political risk.* The **FCRA Amendment Bill went to a 31-member JPC on 12 Aug 2026**, with its report due in the Winter Session. It carries the asset-vesting provision, which could shrink the base further ([Business Today](https://www.businesstoday.in/india/story/fcra-bill-sent-to-31-member-joint-parliamentary-committee-for-detailed-scrutiny-548783-2026-08-12); [ThePrint](https://theprint.in/india/fcra-amendment-bill-referred-to-joint-parliamentary-committee-congress-sp-seek-bills-withdrawal/)).
- *Competition.* Free NGO-side tools (Sevastack) already list FC-4 tracking.
- *Large?* Only via the 4.3 lakh income-tax-registered charity base, which cycle 2 already rejected over free tools.

**Claims wrong or overstated.**
- The CA fee per FC-4 is unverified.
- "Proposed 20% admin cap" is only in a Bill under JPC review. The live rules (in force 22 Jun 2026) are the real driver, and they are a one-time wave (FC-6F), not recurring growth.

**Veto:** No. It is legal and useful, but not a venture market. For a seed fund the political sensitivity is also a portfolio-reputation issue.

**Must-have for MVP:** an FC ledger that tags every receipt and payment to purpose and State/UT, computes the 30% exposure and produces the revised FC-4 project tables before 31 Dec 2026.

**30-day evidence.**
- *Raises the score:* 20 CA firms each load ≥5 NGOs before 31 Dec.
- *Lowers the score:* CAs bill FC-4 at under ₹5k and won't pay ₹2.5–4k per NGO for software; the JPC report hardens the Bill.

---

## E. Transfer Desk (RC transfer and authorised-dealer desk for used-car dealers) — **Score 4/10**

**Why 4.**
- *Market.* The largest *money pool* this cycle. About 5.9M used-car transactions a year, every buyer using an agent, transfer costs up to about 10× the official fee, and 47–52k unorganised dealers. A fixed-price, SLA-scored managed transfer is a real services-marketplace idea with take-rate economics.
- *Why not higher:*
  - **The government is fixing it.** EVOI (Nov 2026) recommends under-24-hour transfers, MoRTH says it will examine them, and faceless Aadhaar transfers are spreading.
  - **The draft rule is not law.** Sources disagree on its date (21/22 Jul vs Sep 2026), and Autocar India (5 Nov 2026) says no changes or timeline have been announced ([Autocar India](https://www.autocarindia.com/industry/govt-to-examine-simplification-of-used-vehicle-ownership-transfer-441248); [TeamLease RegTech](https://teamleaseregtech.com/updates/article/58087/draft-central-motor-vehicles-amendment-rules-2026/); [Corpseed](https://www.corpseed.com/law-update/morth-proposes-changes-to-motor-vehicle-ownership-transfer-rules)).
  - **The big platforms already do transfers.** Cars24 obtained authorised-dealer status for deemed ownership and runs Seller Kavach tracking. Spinny claims 95% of RC transfers completed within 12 months. DriveX launched end-to-end RTO services in Bengaluru and Chennai ([Cars24](https://www.cars24.com/article/how-cars24-earned-authorised-dealer-status-for-deemed-ownership-across-india/); [FPJ on Seller Kavach](https://www.freepressjournal.in/latest-news/industry-report-seller-kavach-effectively-eliminates-post-sale-liability-risks); [Hans India on Spinny](https://assets.thehansindia.com/business/95-rc-transfers-in-12-months-spinny-sets-the-benchmark-for-car-seller-safety-in-2025-1035310); [Autocar Pro on DriveX](https://www.autocarpro.in/news/drivex-launches-end-to-end-rto-services-in-bengaluru-and-chennai-133565?amp=1)).
  - **Unorganised dealers are among the hardest SMBs to sell software to.**
  - **The managed model is ops-heavy** (a city agent network), which conflicts with a solo, software-first founder.

**Claims wrong or overstated.**
- **The "six-month clock" is presented as a dated duty, but it is only a draft** whose status is unclear (above). The CMVR 55A–55H dealer rules (2023) are real but have been weakly enforced, and Cars24 itself had to lobby MoRTH over blockers such as the GST prerequisite.
- **Part of the 10× premium is informal payments at RTOs.** A marketplace that coordinates agents to a "fixed price" can end up facilitating those payments, which is a legal and reputational exposure the shortlist does not name.

**Veto:** No for software-led transfer in faceless-transfer states. **Conditional no** on the managed-agent marketplace: build it only if every job carries official-fee receipts and no unreceipted "speed money" can pass through it.

**Must-have for MVP:** a per-car transfer tracker (Form 29C date clock, insurance and PUC validity, hypothecation status) with a seller-facing status link, and software-led filing by dealer staff in one faceless-transfer state (Maharashtra or Delhi).

**30-day evidence.**
- *Raises the score:* 20 dealers in one cluster pay per transfer, and ≥50% of their transfers go through the desk; median transfer time is measured below 14 days.
- *Lowers the score:* dealers keep their agent because "he handles the RTO"; faceless coverage turns out to be patchy; Cars24, Spinny or DriveX offer free transfer to dealers they buy from or sell to.

---

## Overall view

A (Remit Desk) is the only idea I'd consider funding this cycle. It has a confirmed, fresh enforcement trigger (CBDT's Aug 2026 drive and its due-care caution), a payer who already pays, and data the CA already holds. But it is a ₹5–12 Cr software pool unless it grows into a cross-border tax desk, so it sits at 6.
- **B** belongs inside an export-CA desk as a module, not as a company.
- **C** has the biggest base but a commodity data layer.
- **D** is small and political.
- **E** has the biggest money pool but the wrong shape for this founder, and it faces a government fix.

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Remit Desk | 6 | No (sell on diligence; CA always confirms rate, never e-sign/file) | Defensible per-certificate diligence file in <20 min: payee master + TRC/Form 41 validity, Act-vs-DTAA rate with cited source, CBDT red-flag note, Form 146 field sheet, UDIN register | Will CAs pay ₹999+/month on top of a ₹3,500/yr TDS suite, and can it grow into a cross-border tax desk beyond a ₹5–12 Cr pool? |
| B. EO Desk | 4 | No | Authorisation-PDF + shipping-bill import → EO left (value/qty, block-wise) with alerts, reconciled to the DGFT portal | Does DGFT's 2026 automation (ICEGATE-linked EODC, auto EO extension) leave a paid gap, and do consultants bill per licence? |
| C. GST Rescue Desk | 5 | No (licensed GSP API only, no stored passwords) | Client-list scan → per-GSTIN revival clocks (90-day window, rolling 3-year bar) + revival plan and REG-21 pack | With GSTIN status a ₹0.50–1 commodity, will small practitioners pay for the revival planner, and does the lead-routing funnel work? |
| D. FCRA Desk | 3 | No | FC ledger tagged to purpose and State/UT with 30% exposure and revised FC-4 tables before 31 Dec 2026 | Is a shrinking ~14.5k-NGO, politically exposed base (Bill in JPC) worth building for at all? |
| E. Transfer Desk | 4 | No for software-led; conditional no on an agent marketplace without official-fee receipts | Per-car transfer tracker (29C clock, insurance/PUC, hypothecation) with seller status link, software-led filing in one faceless state | Will unorganised dealers pay before MoRTH/VAHAN simplify transfers or Cars24/Spinny/DriveX offer it to them? |

### Sources I added (accessed 2026-11-14)
- CBDT remittance drive: [SCC Online](https://www.scconline.com/blog/post/2026/08/20/income-tax-department-verification-suspicious-foreign-remittances/), [Business Today](https://businesstoday.in/latest/corporate/story/income-tax-dept-identifies-suspicious-entities-sending-money-abroad-394-entities-under-scanner-549884-2026-08-18), [Khaleej Times](https://www.khaleejtimes.com/world/asia/india-launches-probe-against-394-firms-36-individuals-over-suspect-foreign-remittances), [ABC Aus: CBDT due-care caution](https://abcaus.in/income-tax/cbdt-cautions-cas-issuing-certificates-form-15cb-form146-exercise-due-care-diligence.html)
- Form 146 filing mode: [CA Sahuja](https://www.casahuja.com/2026/04/form-146-vs-form-15cb-complete-2026.html), [ITD Form 146 FAQs](https://www.incometaxindia.gov.in/documents/d/guest/form-146-faqs), [Compliance Calendar](https://www.compliancecalendar.in/learn/form-145-and-146-replace-15ca-and-15cb-from-april-2026)
- DGFT automation: [IANS](https://ianslive.in/dgft-scraps-physical-duty-payment-challans-for-exporters-under-aa-epcg-schemes--20260810135403), [KNN](https://knnindia.co.in/news/newsdetails/sectors/exportimports/dgft-eliminates-physical-duty-challans-for-eodc-processing-via-icegate-integration), [India Briefing](https://www.india-briefing.com/news/voluntary-duty-payment-india-eodc-electronic-processing-46441.html/)
- GSTIN bulk status: [Octagst](https://octagst.com/solutions/data-services/gstin-status-report), [Capterra GSTIN API](https://www.capterra.in/software/1240769/GSTIN-API), [Cashfree](https://www.cashfree.com/blog/bulk-gstin-validation-api/), [Terra Insight](https://www.terra-insight.com/tools/vendor-gstin-bulk-validator/), [getbusiness GST health](https://gst.getbusiness.co.in/gst-health/)
- FCRA Bill: [Business Today](https://www.businesstoday.in/india/story/fcra-bill-sent-to-31-member-joint-parliamentary-committee-for-detailed-scrutiny-548783-2026-08-12), [ThePrint](https://theprint.in/india/fcra-amendment-bill-referred-to-joint-parliamentary-committee-congress-sp-seek-bills-withdrawal/)
- Used-car transfer: [Autocar India](https://www.autocarindia.com/industry/govt-to-examine-simplification-of-used-vehicle-ownership-transfer-441248), [TeamLease RegTech](https://teamleaseregtech.com/updates/article/58087/draft-central-motor-vehicles-amendment-rules-2026/), [Corpseed](https://www.corpseed.com/law-update/morth-proposes-changes-to-motor-vehicle-ownership-transfer-rules), [Cars24](https://www.cars24.com/article/how-cars24-earned-authorised-dealer-status-for-deemed-ownership-across-india/), [FPJ: Seller Kavach](https://www.freepressjournal.in/latest-news/industry-report-seller-kavach-effectively-eliminates-post-sale-liability-risks), [Hans India: Spinny](https://assets.thehansindia.com/business/95-rc-transfers-in-12-months-spinny-sets-the-benchmark-for-car-seller-safety-in-2025-1035310), [Autocar Pro: DriveX](https://www.autocarpro.in/news/drivex-launches-end-to-end-rto-services-in-bengaluru-and-chennai-133565?amp=1)
- CA-channel SaaS comparables: [Ascendants: Hisabkitab](https://ascendants.in/business-stories/hisabkitab-raises-seed-funding-rs-20-crore-valuation/), [Newswav: Kitaabh](https://newswav.com/article/fintech-startup-kitaabh-technologies-pvt-ltd-crosses-inr-8-5-crore-in-reven-A2606_Prmfee)

---

## Round 2 — A2 Remit Desk

Same persona and calibration as round 1. I read /Users/rajakumar/ventures/research/cycle3-pivot.md in full and ran 4 of the 5 permitted searches.

**Score: 6/10 (unchanged from round 1).**
- As a bootstrapped product this is now about a 7: better built, better priced and legally cleaner.
- As a seed-VC bet my main round-1 objection, the size of the prize, is not answered. The pivot itself now says it is "a ₹10–30 Cr-a-year business if it works, not a venture-scale one on its own".
- Per-certificate pricing at ₹50–99 makes revenue per firm *lower* than my round-1 framing: a light certifier pays ₹400–700 a month. Reaching ₹1 Cr ARR needs about 8% of national volume, in a market fragmented across thousands of CA firms.

**Veto:** No. The legal design is now clean:
- the CA confirms every rate;
- MLI/PPT/beneficial-ownership items are checklists, not conclusions;
- flags are disclosed and never "cleared";
- "declined to certify" is a recorded outcome;
- no UDIN generation, no portal login, no filing;
- **no routing of remitters to CAs and no paid leads.**

### My round-1 objections: what is answered, what is not

| round-1 objection | status | why |
|---|---|---|
| Portal file may not be possible (online-only reports) | **Answered** | The Income Tax Department enabled an offline utility for Forms 145/146 on 15 Apr 2026 ([Taxscan](https://www.taxscan.in/top-stories/income-tax-dept-enables-offline-utility-for-forms-145-146-on-e-filing-portal-1444987); [TeamLease RegTech](https://teamleaseregtech.com/updates/article/54810/department-of-income-tax-enabled-offline-utility-for-form-145-and-form-146-on-e-filing-portal/); [CAclubindia](https://www.caclubindia.com/news/income-tax-portal-enables-offline-utility-for-forms-145-146-26456.asp)). Two things are still unconfirmed: bulk upload for 145/146 specifically, and whether the utility's schema is public. Making the field sheet the baseline output is the right call. |
| Heavy users are the certifiers CBDT is investigating | **Answered** | Per-certificate pricing makes revenue come from many light and medium certifiers. The decline record and disclosed flags select for careful CAs. CBDT's concentration finding is confirmed again ([ABC Aus](https://abcaus.in/income-tax/cbdt-cautions-cas-issuing-certificates-form-15cb-form146-exercise-due-care-diligence.html); [TaxClue](https://taxclue.in/news/income-tax-department-verifies-suspicious-foreign-remittances-36-professionals-who-issued)). |
| My must-have: a defensible diligence file in under 20 minutes | **Answered (adopted)** | The diligence working-paper PDF, payee master with re-checks, cited treaty paragraphs and decision log are now the core product. |
| Price anchor: Gen TDS at ₹3,500/yr | **Partly answered** | Pricing per certificate (about 2–4% of a ₹2,500 fee, and passable to the remitter) is the right reframing. There is still **zero evidence** that CAs will pay it; the 3 free certificates prove nothing. |
| Incumbents (SAG/Gen TDS, Winman, CompuTax, Taxmann) can add a treaty table and red flags | **Not answered** | The pivot concedes it is "likely over time". SAG Infotech, the maker of Gen TDS, is already publishing on the new 145/146 offline utility ([SAG blog](https://blog.saginfotech.com/offline-utility-it-forms-145-146)), so it is tracking the change. The claimed moat (payee master, working-paper history, study-circle network) builds slowly. Good news: I still found **no dedicated CA working-paper tool for Form 146**, so the gap is open today. |
| Small software pool (₹5–12 Cr from certificates) | **Not answered** | The add-ons (Form 128 NRI lower-deduction packs at ₹299, quarterly non-resident TDS tie-out at ₹499 or free) raise revenue per firm modestly but do not change the order of magnitude. The real widening is FEMA reporting, and that is still "held in reserve". |

**Smaller new points.**
- The free public "rate and red-flag check" is a weaker lead magnet than it looks, because free consumer DTAA rate finders already exist ([CalcGuru DTAA Rate Finder](https://calcguru.in/?p=6737); [CalcGuru remittance wizard](https://calcguru.in/do-i-need-form-15ca-15cb/)). Its differentiator has to be the red-flag screen and the CA-branded PDF, not the rate.
- Sending the upload link to the remitter rather than the payee is a sound fix (the user panelist's point). It also makes the remitter's experience part of the CA's service, which helps CAs pass the cost through.

### What would change my score
- **Up to 7:** evidence of *both* willingness to pay and volume per firm, *plus* a credible second paid module.
  - The cross-border desk should be dated in the plan: FEMA reporting (FC-GPR/ODI, held in reserve) or the Form 128 NRI desk shown selling on its own.
  - The ceiling has to read as ₹50 Cr+, not ₹10–30 Cr, for a seed fund.
- **Down to 5:** design partners use the free check and free certificates but don't buy packs, or Gen TDS adds a document checklist and treaty table to its ₹3,500 suite.

### Remaining must-have (single)
The **one-PDF diligence file**, delivered as:
- **Contents:** documents with validity windows, Act vs DTAA analysis with the stored treaty paragraph, CBDT flags with CA notes, and the CA's decision log, alongside the Form 146 field sheet.
- **Speed:** under 20 minutes the first time and about 2 minutes for a repeat payee, with every validity re-check firing.
- **Review:** treaty tables for the top 25 treaties signed off by a practising international-tax CA *before* the first paid certificate.

### 30-day evidence that would move it
- **Raises the score (to 7):**
  - of the 20 design partners, ≥10 buy a prepaid pack (₹1,999 or more) within 30 days;
  - ≥5 partners show they issue ≥20 certificates a month (the cfo's volume test);
  - ≥30% of certificates are repeat payees, with median repeat time ≤3 minutes measured in the product;
  - ≥3 firms buy a Form 128 pack or the TDS tie-out on its own (proof the widening sells).
- **Lowers the score (to 5):**
  - partners stop after the 3 free certificates;
  - CAs won't pass ₹99 to remitters;
  - a large incumbent ships treaty tables plus a document checklist;
  - partners say re-keying the field sheet into the portal cancels the time saved.

### Round 2 sources (new, accessed 2026-11-15)
- [Taxscan: offline utility for Forms 145/146](https://www.taxscan.in/top-stories/income-tax-dept-enables-offline-utility-for-forms-145-146-on-e-filing-portal-1444987), [TeamLease RegTech](https://teamleaseregtech.com/updates/article/54810/department-of-income-tax-enabled-offline-utility-for-form-145-and-form-146-on-e-filing-portal/), [CAclubindia](https://www.caclubindia.com/news/income-tax-portal-enables-offline-utility-for-forms-145-146-26456.asp), [SAG Infotech blog](https://blog.saginfotech.com/offline-utility-it-forms-145-146)
- [CalcGuru DTAA Rate Finder](https://calcguru.in/?p=6737), [CalcGuru remittance wizard](https://calcguru.in/do-i-need-form-15ca-15cb/)
- [ABC Aus: CBDT due-care caution](https://abcaus.in/income-tax/cbdt-cautions-cas-issuing-certificates-form-15cb-form146-exercise-due-care-diligence.html), [TaxClue: 36 professionals](https://taxclue.in/news/income-tax-department-verifies-suspicious-foreign-remittances-36-professionals-who-issued)
