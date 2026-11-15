# Cycle 3 red-team review (2026-11-14)

**Panelist:** redteam (ex-founder whose Indian startup failed, now a competitive analyst).
**Method:** I read /Users/rajakumar/ventures/research/cycle3-shortlist.md and the source sections (cycle3-incumbents.md, cycle3-professionals.md, cycle3-services.md). I treated every claim as unverified and ran 10 web searches. Vendor pages are labelled as vendor claims. I did not use the researchers' ranking.

**Cross-cutting finding:** this cycle passes the "payer already pays" test better than cycles 1–2. Three ideas sit on fees paid today (A, C, E). But two new failure modes appear:
- **The government is computing the answer itself.** DGFT validates EO closures with data it already holds (B). VAHAN faceless transfer and RTO auto-approval are spreading (E).
- **The data that warns early is private.** GST notices sit inside the taxpayer's login, not in public search (C).

Only A clearly survives as a business. It does not yet reach 7.

---

## A. Remit Desk: certificate desk for CA firms handling foreign remittances (Forms 145 and 146, Form 41, non-resident TDS)

**Score: 6/10. Veto: no.**

### Competitors and failures the brief missed or under-weighted
- **BDO India "Remittance"**: bulk beneficiary masters, rate suggestions based on the tax treaty (DTAA), approval flows, XML and Form A2. It is enterprise and treasury-facing, but it proves the feature set is buildable and wanted: https://bdo.in/en-gb/services/bdo-digital/technology-products-and-solutions/compliance/remittance
- **Gen TDS (SAG Infotech)** already generates single or bulk 15CA/15CB XML for CAs: https://blog.saginfotech.com/e-filing-15ca-15cb-forms-gen-tds-software . The government's offline utility handles bulk upload too: https://cleartax.in/s/bulk-upload-form-15ca-online-offline-utility
- **Free decision tools** cover the "do I need it, which part" step: calcguru's free Foreign Remittance Scenario Finder and "Do I need 15CA/15CB" wizard, already updated for Forms 145/146 (https://calcguru.in/?p=2893 ; https://calcguru.in/do-i-need-form-15ca-15cb/), and savetaxs (https://savetaxs.com/tools/form-15ca-cb-requirement). Detailed free Form 146 guides exist from Taxheal (https://www.taxheal.com/form-146-user-manual-income-tax-act-2025.html), CA Sahuja (https://www.casahuja.com/2026/04/form-146-vs-form-15cb-complete-2026.html) and Taxfetch (https://taxfetchindia.com/blog/international-tax-compliance/form-146-cross-border-tax).
- **Fees are being compressed by online sellers:** CompanyMitra at **₹2,500, down from ₹5,000** (https://companymitra.com/services/15ca-15cb-filing-foreign-remittance-compliance-made-easy/), eZtax (https://eztax.in/form15ca-form15cb-remittance-approval-filing), Patron from ₹2,499, and IncorpX. Skydo, EximPe and Winvesta publish 15CA/CB content to their exporter and importer clients and could bundle panel CAs.
- **Mass CA suites** (Winman, Saral, CompuTax, KDK, Taxmann): my two searches found **no 15CA/CB treaty module** listed. That doesn't prove one is absent, but no vendor promotes one. The gap the researchers describe holds as far as I can check.
- **No shutdowns found** in this niche.

### Top 3 kill risks
1. **The heaviest users are the ones under investigation.** CBDT itself says certificates are "issued by a relatively small group of professionals", and its Aug 2026 drive targets 36 such professionals. A tool sold on throughput attracts exactly the firms most likely to be caught. An honest CA who certifies 2–5 a month won't pay ₹999 a month.
   *Mitigation:* price per certificate (₹39–99) and sell on **diligence**: a red-flag note on CBDT's published flags in every file, which suits a careful CA and deters a reckless one.
2. **It could be a thin layer over free and cheap form fillers.** The portal's own Form 146 flow, Gen TDS XML and free calcguru wizards cover form-filling and the "which part" step. The only parts that can't be copied are the treaty-rate table (which carries liability) and the payee-document memory. International-tax CAs trust their own treaty reading and may not want a tool's suggestion.
   *Mitigation:* treaty rates shown only with the source paragraph, the CA always chooses the rate, and the product is framed as the working-paper file, not advice. Partly mitigable.
3. **Fee compression and fintech bundling.** Fees are already halving online (₹5,000 to ₹2,500). Payment platforms (Skydo, EximPe, Xflow) touch the remitter first and could route certificates to panel CAs at ₹999, reducing the CA's appetite for paid tools.
   *Mitigation:* make the fintechs referral partners (the brief suggests this) before they build their own. Unproven.

### What would have to be true
At least 2,000 CA firms each certify 10+ Form 146 a month, and pay about ₹50 per certificate for a file that saves an hour of chasing documents and stands up to a CBDT query.

**Must-have for the MVP:** a **diligence working-paper file per certificate**. Payee TRC and Form 41 validity, a treaty rate with its source paragraph, CBDT red-flag screens (remittance against turnover, new payee, purpose drift) and a UDIN register, all exportable if the department asks.

---

## B. EO Desk: export-obligation and EODC desk for EPCG and Advance Authorisation holders

**Score: 4/10. Veto: no.**

### Competitors and failures the brief missed or under-weighted
- **DGFT's own systems.** DGFT built **EODC monitoring software (eodc.online)** with an SOP for Regional Authorities (https://www.eximguru.com/notifications/guidelines-to-ras-for-following-83264.aspx). Online closure has a **"with validation" route that uses shipping bills, bills of entry and eBRCs already in the system** (2023 circular via https://taxguru.in/dgft/issuance-eodc-aa-epcg-process-dgft-portal.html ; https://info.eepcindia.org/files/1681055833.pdf). TN 15/2026-27 now pulls duty payments from ICEGATE into the EODC workflow by **API**: https://www.india-briefing.com/news/voluntary-duty-payment-india-eodc-electronic-processing-46441.html/ ; https://www.logisticsinsider.in/dgft-scraps-physical-challan-requirement-for-eodc-applications-under-advance-authorisation-epcg/ . The government is building the EO arithmetic into the closure path.
- **EXIM Shift does track EPCG and AA**: imports under EPCG, EO monitoring, fulfilment status and deadline alerts. That contradicts the brief's "without multi-client EODC" framing on features, though it is enterprise-priced: https://fnshiftsolutions.com/exim-shift
- **OptiEXIM** covers SION tracking, EO fulfilment, DGFT coordination and bond management (https://www.ivldsp.com/products/optiexim). **ECOSIRE** has an ERPNext app that monitors Advance Authorisation licences and EO fulfilment (https://ecosire.com/apps/erpnext/erpnext-export-incentives-rodtep).
- **Services:** Corpseed (https://www.corpseed.com/service/epcg-authorisation), Afleo (https://afleo.com/?p=35502), and free explainers from Skydo and Xflow (https://www.xflowpay.com/blog/epcg-benefits).

### Top 3 kill risks
1. **DGFT computes the closure answer.** With validated closure plus ICEGATE data links, the backward-looking "EO fulfilled?" sum is increasingly done on DGFT's side. The claimed moat (EO arithmetic) overlaps the regulator's own validation.
   *Mitigation:* go forward-looking only. "At this export rate you miss the 50%-by-year-4 block. Extend, club or regularise now, with the duty and interest compared." DGFT doesn't advise.
2. **No proof anyone pays for monitoring.** Consultant fees are "price on request" and tied to events (application, closure). Watching EO for clients between those events isn't a service anyone bills for today. The consultant count is unknown.
   *Mitigation:* none until 10 consultant interviews show who would pay per authorisation each year.
3. **The CAG backlog is mostly dormant defaulters.** The 1,08,798 unredeemed authorisations are largely exporters who failed, closed or don't care. It's the same trap as RERA's non-filers in cycle 2. Active holders with consultants often manage fine in Excel, and the tool needs the exporter's DGFT data (consultants use the client's login, so credential handling is a risk).
   *Mitigation:* target only authorisations with exports in the last 2 quarters. Ingest uploads only, and never store DGFT logins.

### What would have to be true
DGFT consultants would bill exporters a yearly "EO watch" fee, and would pay ₹1,500 per active authorisation for planning that DGFT's validated closure doesn't provide.

**Must-have for the MVP:** a forward EO planner per authorisation. EO left against time left, the block-wise test, and a costed extend / club / regularise choice alerted at 6, 3 and 1 months before each block deadline.

---

## C. GST Rescue Desk: registration, suspension, cancellation and revival desk for tax practitioners

**Score: 4/10. Veto: no.**

### Competitors and failures the brief missed or under-weighted
The brief says "no bulk tracker found". That is wrong:
- **GST monitoring APIs** already sell the data feed with change notifications: Meon's GST Monitoring API (continuous registration-status tracking, bulk, notifications: https://meon.co.in/gst-monitoring-api) and Surepass's GST Monitoring and Return Status APIs (https://surepass.io/gst-monitoring-api/ ; https://surepass.io/gst-return-status-api/).
- **Bulk status tools:** Octagst's bulk GSTIN status report with cancellation date (https://octagst.com/solutions/data-services/gstin-status-report), Taxadda's bulk GSTIN checker plus office-management software (https://calculator.taxadda.com/bulk-gst-number-validator ; https://taxadda.com/?p=536731), KnowYourGST's bulk return-status check (https://www.knowyourgst.com/gstin-management/), getbusiness bulk (https://gst.getbusiness.co.in/bulk/), and AI Accountant's free return-status check (https://www.aiaccountant.com/resources/gst-return-status).
- **Alerts aimed at practitioners:** Enterslice's notice-management system sends WhatsApp, SMS and email alerts to client and CA, with a GSTN status tracker "to help prevent suspension" (https://enterslice.com/gst-notice-management-software). Corpbiz is similar (https://corpbiz.io/gst-notice-management-software).
- Plus ClearPro, GSTZen, KDK and Suvit (in the brief), and online revival sellers at ₹2,899–7,999.

### Top 3 kill risks
1. **The watchlist is a commodity.** Status data, bulk checks and suspension alerts are already sold by APIs and practitioner tools. Anyone can wrap Meon or Surepass in a weekend.
   *Mitigation:* make the revival planner the product: which returns to file, in what order, late fee and interest, and the three-year-bar countdown. None of the tools above clearly does this.
2. **The early warning needs private data.** Public taxpayer search shows a status *after* it changes. The events that warn early (REG-03 queries, REG-17 show-cause notices, REG-31 suspension intimations) sit inside the taxpayer's own portal login. Without storing credentials, which the brief rightly forbids, the desk learns about trouble when the client forwards it, which is no better than today.
   *Mitigation:* a practitioner forwards each notice in with one tap, and the desk runs the clock from there. Honest, but less magical than the pitch.
3. **The pain is shrinking and willingness to pay is low.** Rule 14A gives low-risk registrations in 3 working days, which attacks the 5.52% ticket rate at its source. Revival is episodic, and 77% of registrations are proprietorships served by small accountants who price their work low. Online sellers already compete for the end customer at ₹2,899.
   *Mitigation:* per-case pricing (₹149, charged only when a rescue is billed) plus the lead-routing page. Small, real revenue, but not a venture.

### What would have to be true
Practitioners would handle enough revivals each month (3+) to pay for a planner, and the three-year bar would create a cohort of urgent cases that the tool can find from public status plus forwarded notices.

**Must-have for the MVP:** the **revival planner**. For a cancelled GSTIN: the exact pending-return list and filing order, late fee and interest, days left before each return hits the three-year bar and before the revocation window closes, and the REG-21 pack.

---

## D. FCRA Desk: FC-4, FC-6F and utilisation working papers for CAs who serve foreign-funded NGOs

**Score: 3/10. Veto: no (but it cannot be a venture).**

### Competitors and failures the brief missed or under-weighted
- **Software on the NGO side:** Sevastack is free and lists FC-4 tracking, foreign-contribution reports and reminders (in the brief). mGrant, ngopartner and The Future Corporate list FCRA modules.
- **Services and free guidance:** Patron's NGO compliance from ₹9,999 a year (https://www.patronaccounting.com/fcra-fc-4-annual-return), IncorpX (https://www.incorpx.io/guide/how-to-file-fcra-annual-return-fc-4), IndiaFilings (https://www.indiafilings.com/fcra-registration/return-filing), Taxclue's FC-4 guide noting the 2023–26 form changes including UDIN (https://www.taxclue.in/blog/how-file-fc-4-annual-return-fcra-portal), and **FMSF's free "Do You Know" FCRA notices and workshops** (https://www.fmsfindia.org.in/notice-board/dyk137).
- **No CA multi-NGO tool found.** The gap is real, but small.

### Top 3 kill risks
1. **A tiny, shrinking, politically exposed base.** 14,455 active registrations (down from about 29,000). 91% of cancellations are linked to non-filing, so those NGOs are dying, not buying. The Amendment Bill (asset vesting, 20% admin cap) could shrink the base further. Full-coverage ceiling: about ₹5.8 Cr a year plus ₹2.9 Cr one-time. A realistic 5–10% is ₹30–60 lakh.
   *Mitigation:* the RNPO/80G calendar for 4.3 lakh trusts. That is the same low-WTP, free-tool-crowded space cycle 2 rejected.
2. **Bad timing, and most of the revenue happens once.** FC-4 is due 31 Dec 2026, about 6 weeks away against a 5-week build. FC-6F (21 Jun 2027) is a one-time wave. After that, revenue is one annual FC-4 per NGO.
   *Mitigation:* ship the FC-6F pack first (Jan–Jun 2027). This still yields mostly one-time revenue.
3. **Data sensitivity and who does the work.** Foreign donor and ultimate-donor lists are politically sensitive data for a solo founder to hold, under DPDP and with possible government data demands. Tagging spend by purpose and State/UT needs programme staff, not the CA.
   *Mitigation:* India hosting and minimal retention. The tagging gap has no mitigation.

### What would have to be true
At least 300 CA firms would each serve 5+ FCRA NGOs and pay ₹14,999 or more a year. I found no evidence such a concentration exists.

**Must-have for the MVP:** the FC-6F purpose and State/UT declaration pack, built from the CA's bank and Tally import and shipped before January 2027. It is the only wave large enough to test demand.

---

## E. Transfer Desk: ownership-transfer (RC) and authorised-dealer desk for used-car dealers

**Score: 3/10. Veto: YES.**

### Competitors and failures the brief missed or under-weighted
- **Platforms solve it for their own cars.** Cars24's app shows sellers RC transfer status at each RTO stage and admits 30–120 days (https://www.cars24.com/article/how-cars24-is-tackling-rc-transfer-in-india). Spinny offers free RC transfer and claims **95% of transfers completed within 12 months** (company PR: https://puneprahar.com/?p=14794). Both pull dealers toward their own platforms.
- **Dealer software already includes the RC step:** Kenro covers "purchase approval … RTO and the RC in the customer's hand" (https://www.softwaresuggest.com/kenro-dealership). MotorIQ, AutoSherpa and VehicleERP are in the brief. Park+/ParkSmart (https://www.parksmart.in/parksmart-blogs/rc-transfer-process) and DriveX (https://www.drivex.in/blogs/rc-transfer-india) sell or explain transfer, and VahanBazaar runs a content and tools business on top of VAHAN (https://vahanbazaar.in/news/free-rc-apps-vs-vahan-verify-used-car-buyer-guide-2026).
- **The government is fixing it.** RTO **online auto-approval of RC transfer** in Indore (https://vahanbazaar.in/news/indore-rto-online-auto-approval-rc-transfer-sell-used-vehicle-2026), dealer-point registration (https://vahanbazaar.in/news/dealer-point-registration-digital-rc-used-car-buyer-2026), and MoRTH examining the EVOI simplification (Nov 2026, in the brief). Dealers, including CARS24, are lobbying for **30–45-day mandatory transfer deadlines** (https://www.businesstoday.in/latest/economy/story/red-fort-blast-puts-spotlight-on-rc-transfer-delays-used-car-market-has-outgrown-regulation-say-dealers-502211-2025-11-14).
- **Failure precedent:** OLX exited its India Autos transaction business in 2023. **CarTrade bought it for about ₹537 Cr and shut its auto-sales arm two months later** (https://inc42.com/buzz/cartrade-to-acquire-olx-autos-india-business-for-inr-537-cr ; https://ts.yourstory.com/2023/10/cartrade-shutters-olxs-auto-sales-biz-after-two-months-of-acquisition). Running transaction services in used cars at scale has broken well-funded players.

### Top 3 kill risks
1. **A structural squeeze.** In states with faceless or auto-approved transfer, dealer staff can file on VAHAN themselves for free, so software adds little. In states without it, the 10× premium is agent and informal-payment cost, which software can't remove. There, the product becomes a **managed agent network**: an ops-heavy service outside the software-only constraint.
   *Mitigation:* none that keeps it software-only.
2. **Dealers often benefit from opacity.** One in five sold cars still carries the seller's name (CARS24 figure). Flipping cars without transfer avoids deemed-ownership liability and paperwork. A tool that makes every car's transfer clock visible exposes the dealer, and the seller shield helps the seller, not the payer.
   *Mitigation:* only if the draft six-month rule is notified and enforced. It is still a draft (Jul 2026).
3. **Hard customers, platform pull and legal grey areas.** Unorganised dealers run on cash and WhatsApp, at a field-sales cost of ₹3,000–5,000 per dealer. Cars24 and Spinny offer dealers their own B2B rails. Bulk VAHAN data access is legally grey. The researchers themselves flag that the e-trip register may count as inventory software and so breach the brief's exclusions.
   *Mitigation:* partial. Use dealer-entered data only.

**Veto reason:** where software is enough (faceless states), the government makes the product redundant. Where it isn't, the business is agent operations, not software. Many dealers prefer slow, opaque transfers. The OLX–CarTrade shutdown shows how unforgiving this market is.

**Must-have for the MVP (only if revived):** in one faceless-transfer state only, a Form 29C six-month clock per car with a seller status link, and no agent network.

---

## Summary

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Remit Desk | 6 | no | Per-certificate diligence file: payee TRC/Form 41 validity, treaty rate with source paragraph, CBDT red-flag screens, UDIN register | How many CA firms certify 10+ Form 146 a month and will pay per certificate, when the heaviest certifiers are the ones CBDT is investigating? |
| B. EO Desk | 4 | no | Forward EO planner: EO left vs time left, block-wise test, costed extend/club/regularise alerts at 6/3/1 months | Will consultants bill (and pay) for EO monitoring, when DGFT's validated closure and ICEGATE links already compute fulfilment? |
| C. GST Rescue Desk | 4 | no | Revival planner: pending-return order, late fee and interest, three-year-bar and revocation countdowns, REG-21 pack | Can it see REG-03/REG-17 notices before cancellation without client credentials? (Meon, Surepass, Enterslice already do status alerts) |
| D. FCRA Desk | 3 | no (can't be a venture) | FC-6F purpose and State/UT pack shipped before Jan 2027 | Are there 300+ CA firms each serving 5+ FCRA NGOs in a base that has halved since 2015? |
| E. Transfer Desk | 3 | **yes**: in faceless states software is redundant; elsewhere it's agent ops, not software; dealers gain from opacity; OLX–CarTrade shut their auto-sales arm | Six-month Form 29C clock with seller link, one faceless state, no agents (only if revived) | Will dealers pay to expose transfer delays that many of them benefit from? |

**Overall:** A is the only idea that survives the attack. It has a fee paid today, a blocked payment, a CA who holds the data, and no confirmed treaty module in the mass CA suites. It still needs proof of how many CAs certify in volume before it reaches 7. B and C overlap with government systems or existing tools, D is too small, and E gets a veto.

---

## Round 2 — A2 Remit Desk

**Method:** I read /Users/rajakumar/ventures/research/cycle3-pivot.md in full and ran 5 new searches: treaty-rate tables, ICAI/CBDT diligence guidance, the Form 145/146 offline-utility schema, fintech bundling, and working-paper or payee-master tools. I used the same calibration as round 1: a 7 needs proof that people pay, not just a better design.

**Score: 6.5/10 (round 1: 6). Veto: no.** Nothing here makes failure near-certain. The legal boundary is clean (we never generate a UDIN, log in or file), the official offline and bulk path exists, and the demand driver is confirmed. CBDT publicly cautioned CAs to "exercise due care, diligence and professional judgment" on Form 15CB/146 (https://abcaus.in/income-tax/cbdt-cautions-cas-issuing-certificates-form-15cb-form146-exercise-due-care-diligence.html ; https://www.moneylife.in/article/it-dept-flags-suspicious-overseas-transfers-by-shell-firms-scrutinises-394-entities-and-36-professionals/81397.html), and the press is asking "can a CA be exposed by a client's suspicious remittance?" (https://www.businesstoday.in/personal-finance/story/can-a-ca-be-exposed-by-a-clients-suspicious-foreign-remittance-what-form-15cb-means-551526-2026-08-26). ICAI has heard disciplinary cases over 15CBs (https://disc.icai.org/wp-content/uploads/2025/11/11.-DC-1871-2024.pdf).

### Round-1 kill risks: answered or not
1. **"The heaviest users are the ones under investigation": answered in design.** Per-certificate packs, no unlimited plan, no recurring free tier, and a "declined to certify" record mean revenue comes from light and medium certifiers. A CA doing 4–7 certificates a month pays ₹400–700, about 4% of their fee. This was my top risk, and the structure now fixes it. **Not yet proven:** whether light certifiers actually buy.
2. **"A thin layer over free and cheap form-fillers": partly answered, and partly worse.**
   - *Better:* I searched twice and found **no product that ships a Form 146 diligence working paper, a payee master with re-checks on copy-forward, or a red-flag screen with a decline record.** The only adjacent results are CA service pages (e.g. https://pnpcglobal.pages.dev/services/income-tax/form-15ca-15cb/). The gap the researchers describe is real. The **remitter link** (not a payee link) fixes the round-1 objection about foreign vendors who won't click. The official offline/bulk path removes the "online only" objection. I couldn't find the utility's JSON schema, so the field sheet stays the baseline.
   - *Worse:* **treaty tables are free and abundant.** CalcGuru's 2026 rate chart (https://calcguru.in/wp-content/uploads/2026/08/CalcGuru-India-DTAA-Rate-Chart-2026.pdf ; https://calcguru.in/india-dtaa-rates-by-country/), Beacon's rate finder (https://beaconfiling.com/blog/dtaa-withholding-tax-rate-finder-by-country) and India Briefing's FY 2026-27 chart (https://www.india-briefing.com/news/tds-rate-chart-fy-2026-27-domestic-cross-border-payments-44023.html) all exist. Most important, **TDSMan, a TDS-return software vendor, already keeps a country-wise DTAA rate file** for tax year 2026-27 (https://blog.tdsman.com/2026/07/country-wise-dtaa-rates-for-tax-year-2026-27/). The TDS-return vendors (TDSMan, Gen TDS, Winman, Saral) already hold the non-resident TDS return data and a rate file. They are the most likely copiers of the payee master and the tie-out. A free **ICAI guidance-note handbook gives a structured checklist and certificate formats** (https://www.taxmann.com/post/blog/opinion-a-practitioners-playbook-under-icais-guidance-note-and-the-handbook/), as does WIRC's "15CA-15CB filing issues and precautions" (https://old.wirc-icai.org/images/material/15CA-15CB-Filing-Issues-Precautions-Final.pdf). The rate engine and checklists are therefore **not** the moat. Only the payee master and the accumulated working-paper history are. (One point in A2's favour: the free tables disagree, e.g. UAE royalty/FTS at 10% versus 12.5%, so a table that shows the stored treaty paragraph has real value. It also shows the liability exposure.)
3. **"Fee compression and fintech bundling": not answered, and not yet live.** Online sellers are already at ₹2,500 (down from ₹5,000). Payment firms (Cashfree, Xflow, PayGlocal, Skydo) publish Form 145/146 guides to the remitters they serve (https://www.cashfree.com/blog/tds-on-foreign-payments-rates-section-396-form-145-compliance-guide/ ; https://www.xflowpay.com/blog/how-to-pay-international-vendors). I found none that bundles a CA certificate yet. The pivot's answer is still only "referral deals later". This risk is lower than A2's top risks today, but it stands.

### What changed my score (+0.5, not +1)
- **Up:** my top kill risk is now answered structurally, and the gap is confirmed after a second, deeper search. The demand driver (CBDT's caution aimed at certifying CAs) is primary-sourced, not inferred.
- **Held back:** the main "what would have to be true" from round 1 is untouched. Nobody has shown that ≥300 firms issue ≥20 certificates a month, or that 10 firms will prepay. The treaty engine has turned out to be a commodity. The scope has also grown again: the NRI property desk (Form 128) and the non-resident TDS tie-out add two more workflows to a 4–6 week build, and the tie-out lands on TDS-software vendors' home ground. Breadth isn't a moat here. It delays the one thing that is.

### Remaining must-have
**The diligence working-paper PDF built on a payee master that re-checks itself on every copy-forward** (TRC or Form 41 expired, new nature of payment, bigger amount, new bank account), with each red flag disclosed alongside a CA note and a decline record. That is the only part that compounds into switching cost before a TDS vendor copies it. **Cut v1 to modules 1–6 plus the free check (9). Defer the Form 128 desk (8) and the tie-out (7)** until design partners ask for them.

### What would have to be true (for a 7 or higher)
1. **At least 10 of the 20 design-partner firms buy a 30-pack (₹1,999) within 30 days of launch, and at least 6 buy again within 90 days.**
2. Measured time per certificate falls from the 1–2-day email chase to **under 20 minutes for a new payee and under 3 for a repeat payee**, with portal entry from the field sheet under 5 minutes.
3. The payee master and working-paper history create enough switching cost within one Jan–Mar remittance peak to survive the likely response: TDS-return software vendors adding a payee master and rate file within 12 months.
4. The treaty-table reviewer (a practising international-tax CA) and PI insurance are in place before the first paid certificate, because the free tables already disagree.

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| A2. Remit Desk | 6.5 | no | Diligence working paper on a self-re-checking payee master, red flags with notes and a decline record; v1 = modules 1–6 plus the free check | Will at least 10 of 20 design-partner CA firms prepay a ₹1,999 pack in 30 days and rebuy in 90, before TDS-software vendors copy the payee master? |
