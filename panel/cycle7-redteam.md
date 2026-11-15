# Cycle 7 stage-1 red-team review (2026-11-15)

**Panelist:** redteam (ex-founder whose Indian startup failed, now a competitive analyst). Same calibration as cycles 1–6. I am a stage-1 screener with vc and cfo. An idea needs an average of at least 6.0 and no veto to reach the full panel. The build bar is 7.0.

**Method:** I read panel/CALIBRATION.md, panel/PANEL.md and research/cycle7-shortlist.md in full. I also read the source sections: cycle7-auctions.md Ideas 1–2, cycle7-licences.md Idea 1 (and section 0), and cycle7-subsidy.md Ideas 1–2. I ran 10 web searches and tried 7 page fetches. Four fetches worked. DigiNotice did not resolve, Tandora returned 403 and Vault Proptech returned 404. For those three I rely on search snippets, and I say so. Vendor pages are vendor claims.

**Does each idea have the shape that earned 7+?** That shape is: public inputs, heavy checking that software does well, a payer already billed per unit, money moving on the outcome, and no deep incumbent.
- **A (Nilami Desk):** the closest fit. The notices are public and advisers are paid per property. But the easy part (reading a 2-page notice) is the part software does. The hard part (title, EC, court, site) stays manual. And the aggregators that hold the bidders are moving into "verification".
- **B (Nozzle Desk):** a weak fit. The ₹5,000 per nozzle goes to the verifier, not to tracking. In practice the tracking job is a few dates per station per year.
- **C (Protsahan Desk):** a good shape on a small pool. The money is real and consultants take success fees. But the pool is ₹7–10 Cr, and the state portals are getting simpler every year.
- **D (Lot Desk):** a poor fit. Nobody is shown to pay for software, and a free nightly crawler of MSTC, BAANKNET and IREPS already exists.

**Is "paid today for this job" real?**
- **A:** partly. Buyers pay humans ₹4,999–14,999 per lot (CityAir). Nobody is shown paying software, and the brief has no count of advisers.
- **B:** no. Dealers pay for the verification itself. I found no one paying for a compliance tracker. Pump software at most bundles it.
- **C:** yes for the service (₹4 lakh + 7% for large projects; flat retainers for small units). No for software.
- **D:** no. MSTC registration is an access fee, and BigMint sells prices, not reading.

None scores 6 or more from me.

---

## A. Nilami Desk: diligence and bid desk for bank-auction property advisers

**Score: 5.5/10. Veto: no.** This holds only if the pack never gives a title opinion (the advocate signs it). The lot memory must also come from lender pages and forwarded notices, not from scraping BAANKNET or the aggregators.

### Competitors and failures the brief missed
- **XpertARC** says it lists 2,72,340 properties from 200+ banks, ARCs and NBFCs, with 3,25,000+ registered bidders. It claims "100% verified listings", EMD reminders, possession-type filters and title-diligence guides. It is free, with "zero brokerage" (vendor claims, https://www.xpertarc.com/). That is the user base and the lot history Nilami needs, in one company's hands.
- **Tandora** launched in May 2026 as an auction-property marketplace. After a buyer shortlists a lot, it handles "inspections, document verification, auction participation guidance, financing assistance, title transfer" (search snippet; the page returned 403, https://www.theceo.in/press-release/tandora-launches-indias-first-digital-marketplace-for-auction-properties). That is the human version of the pack, sold to the end buyer.
- **DigiNotice** digitises newspaper public notices. It sells one-click "AI Property Reports" as due-diligence summaries, aimed at advocates, banks and corporates (search snippet; the host did not resolve, https://diginoticewebsite-a6bzg0dhgrdrgve8.southindia-01.azurewebsites.net/faq/). That is the closest software rival. It targets the same advocate buyer, and it reads the same newspaper notices.
- **CityAir is both the proof and the threat.** It indexes lender notices city by city and sells the ₹4,999 and ₹14,999 tiers on top (https://cityair.in/). It can add an AI pack to its own listing pages more easily than Nilami can win its advisers.
- **Vault Proptech** publishes 2026 Bangalore bank-auction legal guides, and a search snippet says it sells a paid property legal verification report. The price is not visible (https://www.vaultproptech.com/blogs/what-is-a-bank-auction-in-bangalore-2026-legal-guide).
- **A one-person site already crawls BAANKNET nightly.** The nl06 auction house crawls MSTC, BAANKNET and IREPS every night. It maps each lot to agency, category, location, reserve, EMD and dates, and keeps a snapshot of each (https://nl06-auctionhouse.pages.dev/). So "lot memory across months" is not hard to copy. It also shows others are crawling a source our own legal line says we will not scrape.
- **e-auctiondekho** is another free listing app (third-party page only).
- **The demand maths is weaker than the lot count.** About 85% of BAANKNET auctions fail. Most failed lots get no EMD at all, so nobody did diligence on them. The 1,24,798 count also includes re-runs of the same property. My estimate is 30,000–60,000 real diligence events a year on PSB lots, not 2–4 lakh. That would make a ₹3–6 Cr pack pool, plus private lenders and ARCs. This is unverified, but the brief's ₹20–40 Cr rests on "several bidders per lot", and the 15% success rate argues against that.

### Top 3 kill risks
1. **The aggregators add a free AI summary.** XpertARC, CityAir, eAuctionsIndia and Tandora already hold the notices, the lot history and the bidders. DigiNotice already sells AI reports. A free "summary + deadlines + possession type" button on a listing page kills the investor tier and squeezes the adviser tier.
   *Mitigation:* sell only to advisers, never to bidders. Build what a listing site will not give away: the white-label pack on the adviser's letterhead, a client watchlist, the all-in bid ceiling (state stamp duty, registration, TDS above ₹50 lakh, GST, society and municipal dues), and page-cited reading of the EC and court PDFs the advocate pulls. Offer the engine to one aggregator (CityAir sells a ₹4,999 tier) as a white-label partner instead of fighting it.
2. **Demand is a fraction of the lot count, and advisers are uncounted.** See the demand maths above. If the median adviser handles 3–5 lots a month, the ₹3,999 plan with 10 packs is overpriced for them, and the pool shrinks to a few crore.
   *Mitigation:* before building, run a 30-day paid pilot with 10 advisers (DRT advocates, ARC-sale specialists, CityAir-type consultants). Count packs per adviser. Kill the idea if the median is under 8 packs a month, or if fewer than 5 of the 10 renew. Price per seat with metered packs, so low-volume advisers still pay something.
3. **Software automates the easy part; the risk sits in the manual part.** Any chatbot can summarise a 2-page sale notice. The losses come from title defects, tenants, litigation and dues. Those need EC and e-Courts searches (captcha-gated and run by the user), the title deeds (often unseen) and a site visit. A pack that looks complete but misses the real defect will hurt the adviser who signed it.
   *Mitigation:* make the moat the cross-check. Read the notice, the EC and the court-search PDFs together. Flag every conflict between them, with a page citation. Print "not checked" in red for every item the adviser did not supply. Back-test on 50 past auctions: did the pack flag what the advocate found by hand?

### What would have to be true
- At least 2,000 advisers each handle 10+ auction lots a month.
- They pay ₹3,000+ a month, because the pack halves their review time and they resell it.
- Lender public pages plus forwarded notices are enough to link re-auctions lawfully.
- No aggregator ships a free AI pack aimed at advisers within 12 months.

**Must-have for the MVP:** a notice-plus-EC-plus-court cross-check with page citations and an all-in bid ceiling for 3 states. Add re-auction linking from lender public pages. Validate it against an advocate's own review on 50 real notices. Sign 10 paying advisers before adding the investor tier.

---

## B. Nozzle Desk: legal-metrology re-verification and licence desk for fuel and CNG stations

**Score: 4/10. Veto: no.** We only keep records and book visits. The GATC or the LM officer verifies and signs.

### Competitors and failures the brief missed
- **Pump management software already sells to dealers and touches compliance.** iDaksh Petro Care lists "calibration management" that tracks expiry (https://www.techjockey.com/detail/idaksh-petro-care). Petrometer lists tank calibration and "environmental compliance tracking" (https://www.softwaresuggest.com/petrometer). Others in the same buyer's hands: Petrosoft (https://www.capterra.in/software/1086664/Petrosoft), LePetro (https://www.techjockey.com/detail/lepetro), PetroPulse360 (https://www.softwaresuggest.com/petropulse360), Fuel Station Pro (https://www.techjockey.com/detail/fuel-station-pro), Cogxim Petro Genius (https://www.techjockey.com/blog/cogxim-petro-genius) and Vyapar's free petrol-pump accounting (https://api1.vyaparapp.in/free/small-business-accounting-software/petrol-pump). A roundup lists 14 such products (https://geekchamp.com/?p=247860). A licence-date screen is one feature away for any of them. They already sit in the dealer's daily workflow (DSR, tank dips, nozzle readings).
- **PESO licensing went paperless, and licences are verifiable on PESO's portal** (https://psuwatch.com/dpiit-launches-paperless-licensing-for-fuel-retail-outlets). One of the brief's four licences therefore has an official online status already.
- **The GATC dispenser channel is weeks old and unproven.** The petrol, diesel and gas dispenser scope came in an amendment reported on 24–26 May 2026. Categories went from 18 to 23 (https://www.energetica-india.net/news/govt-expands-gatc-rules-for-verification-of-cng-lng-hydrogen-dispensers; FIPI May 2026, https://fipi.org.in/Policy_Economic_Report/May26/files/basic-html/page60.html). The Dec 2025 batch of 12 certificates to 11 firms was announced with weighing scales, water meters and energy meters as examples. Fuel dispensers were not mentioned (https://mail.morungexpress.com/govt-awards-12-gatc-certificates-to-11-private-entities-to-boost-legal-metrology-ecosystem). Nobody says how many of the 51 GATCs do dispensers. GATCs "supplement" state verification. Nothing says dealers must use them.
- **The fee is fixed at ₹5,000 per nozzle** (Energetica, above). If state LM fees are lower, dealers stay with the state, and the "₹30,000 per station" GATC spend never arrives (my judgment; state fees not checked this cycle).
- **TeamLease RegTech already tracks this rule change** (https://teamleaseregtech.com/updates/article/56264/doca-legal-metrology-rules-amended-to-expand-verification-of-fuel-disp). Adding "fuel dispenser" as a line item is trivial for them if a large CNG company asks.
- **I could not confirm whether OMC dealer apps track licences.** One search on dealer portals and one on the Marketing Discipline Guidelines found nothing. The kill check is still open. My own experience is that OMC field officers inspect stamping certificates on routine visits, but I did not verify this.

### Top 3 kill risks
1. **The job is a calendar entry.** All nozzles at a station are normally verified on the same visit. So "one row per nozzle" is really one re-verification date per station per year, plus a PESO licence, a fire NOC and a pollution consent that renew every few years. The verifier, the dispenser service engineer and the OMC officer all have reasons to remind the dealer already. A single-outlet dealer will not pay ₹6,000 a year for 3–4 reminders.
   *Mitigation:* do not sell to dealers first. Sell to GATCs as their operating system: scheduling, route plans across 50–500 stations, per-nozzle certificates, recalls and the inspection file. Price it per verification. That is the only buyer for whom the per-nozzle detail is real work.
2. **The GATC channel may stay small.** Dispenser scope is new (May 2026). The count of dispenser GATCs is unknown, and the fee is fixed at ₹5,000. If most dealers keep using state LM, there are few GATCs to sell through, and the brief's distribution plan fails.
   *Mitigation:* before building, call 10 of the 51 GATCs. Ask how many do dispensers, how many stations each serves, and what software they use. Kill the idea if fewer than 5 sign paid pilots at ₹100 per verification.
3. **Pump software and OMCs are one feature away, and dealers are price-sensitive.** Fourteen-plus pump software vendors already bill the dealer every month. OMCs own the dealer relationship and inspect the outlets. Most dealers run one outlet.
   *Mitigation:* offer the compliance register as an add-on that pump software vendors resell, rather than a rival app. Target only multi-outlet dealers and city gas companies with 50+ CNG stations, where one sale covers many sites.

### What would have to be true
- At least 20 GATCs do dispenser work, each verifying 2,000+ nozzles a year, and pay ₹100 per verification for scheduling and certificates.
- Or at least 5,000 multi-outlet dealers and city gas companies pay ₹5,000+ per outlet a year.
- OMCs and pump software vendors do not add a licence register within 18 months.
- Jan Vishwas improvement notices do not remove the fear of sealing.

**Must-have for the MVP:** a GATC-side tool: visit scheduling and routing, per-nozzle certificate generation, automatic recall 30 days before the due date, and a station inspection binder. Run it with 3 GATCs that do dispensers before building anything for dealers.

---

## C. Protsahan Desk: state-incentive claim book for subsidy consultants and CA firms (Gujarat, then MP)

**Score: 5.5/10. Veto: no.** We never hold portal logins, and the consultant or CA files and certifies.

### Competitors and failures the brief missed
- **Gujarat already runs the claim online end to end.** Its industrial-incentive scheme pages say the state built an online platform for "the complete application, sanction and claim procedure", filed through the Investor Facilitation Portal (https://ic.gujarat.gov.in/new-scheme-for-incentive-to-industries-general-2016-2021.aspx). Add the single-click ₹1,100 Cr release and the 16 documents dropped (in the brief), and the direction is clear. The state is making the claim easier for the unit. That shrinks the consultant's share of the work.
- **The state already has the data to compute net SGST itself.** The net-SGST rule is a formula: 100% (Category 1) or 90% (Category 2) of net SGST, capped at 7.5% or 6.5% of eFCI a year (https://www.myscheme.gov.in/schemes/agmsmecsgst; https://www.publicservicesmap.in/schemes/aatmanirbhar-gujarat-scheme-for-assistance-to-msmes-net-sgst-reimburseme--agmsmecsgst). Each project also needs a separate GST registration. A state that receives the GSTN SGST data can prefill this. I found no state doing it yet, but it is a small step from "single click".
- **MP planned a real-time tracking portal by June 2026** (https://english.dainikjagranmpcg.com/states/madhya-pradesh/69c9227147e29/article-16210). I found no report that it went live. The Invest MP portal already lists application tracking, a document repository and an investor dashboard (https://negd.gov.in/isl/Directory/statedata/147). MP's Udyog Kranti applications go through the Samast portal (https://www.iifl.com/blogs/business-loan/madhya-pradesh-msme-subsidies). So MP's second-state plan meets a state tool on day one.
- **The free "Chhoot Scan" hook is already free elsewhere.** myScheme, publicservicesmap, citizennest (https://www.citizennest.com/scheme/aatmanirbhar-gujarat-scheme-for-assistance-to-mega-apply-online-2) and StartupGrantsIndia (https://www.startupgrantsindia.com/madhya-pradesh-industrial-policy-2025-msme-incentives) all publish scheme eligibility and "apply online" guides.
- **No claim-management software found** in my search either. The gap is real. It is also the kind of gap that exists because the pool is small.

### Top 3 kill risks
1. **The pool is too small, and the buyers are uncounted.** ₹7–10 Cr a year at 100% share is inside the calibration's "too small" band. The number of Gujarat consultants and CA firms doing this work is unknown. My guess is a few hundred active firms. Each scheme version (2016–21, Aatmanirbhar 2022–27, Viksit Gujarat 2026–31, textile) also has its own rules, so maintenance grows with every state.
   *Mitigation:* add a success-linked component (for example 0.5% of the amount disbursed, collected from the consultant) to lift ARPU above ₹3,999. Plan MP and Rajasthan as states 2 and 3 only after Gujarat shows 300 paying units. Count the consultants first: list every Gujarat firm on IndiaMART, Justdial and ICAI branch rosters before building.
2. **The states simplify or compute the claim themselves.** Gujarat already runs application, sanction and claim online and pays by single click. It has the SGST data. If it prefills net SGST, the core calculation is gone.
   *Mitigation:* build the parts a state will never do for the unit. These are: the clocks the unit is about to miss (90-day electricity duty, one-year capital subsidy, end-of-next-quarter CLCSS), screening for disallowed components before filing (the CAG findings), caps and years left across schemes, and receivable ageing with success-fee invoicing for the consultant. Keep the engine rule-table based, so a state change is a data edit, not a rebuild.
3. **Consultants sell relationships, not arithmetic.** The hard part of a subsidy file is eligibility, sanction and follow-up with DIC and IC officials. Computing a quarter's net SGST is a spreadsheet the consultant already has. They are paid on success, and software does not speed up the sanction. They may see ₹3,999 per unit as a cost with no new revenue.
   *Mitigation:* pre-sell before building. Get 10 Gujarat consultants or CA firms to pay for a 5-unit pilot. Use the Chhoot Scan as a lead tool they can resell to new units under the 2026–31 scheme, so the software brings them new clients. Kill the idea if fewer than 4 of 10 pay.

### What would have to be true
- At least 300 consultants and CA firms across Gujarat and MP each run 30+ claiming units.
- They pay ₹3,999+ per unit a year.
- Gujarat and MP keep paying on time.
- Neither state prefills claims from GSTN data for 3 years.

**Must-have for the MVP:** a quarterly net-SGST and interest-subsidy engine for the Gujarat MSME 2022–27 and 2026–31 schemes. It reads GSTR-3B/GSTR-1 and bank interest certificates and applies the eFCI caps. Add window clocks per unit. Prove it reproduces 20 past sanctioned claims to the rupee.

---

## D. Lot Desk: scrap-lot reading and bid-ceiling desk for MSTC / IREPS / customs auction traders

**Score: 3.5/10. Veto: no.** Automated reading of IREPS still needs a terms check before launch.

### Competitors and failures the brief missed
- **The reading layer already exists, apparently for free.** The nl06 auction house crawls MSTC's 20 regional offices, BAANKNET and IREPS nightly. It maps each lot to agency, category, location, reserve, EMD, start and close. It fetches and excerpts the annexure PDFs, scores lots and sends at most one email alert a day. No price is shown (https://nl06-auctionhouse.pages.dev/). One person with an AI agent built the "reads catalogues lot by lot" half of the pitch.
- **MSTC itself** emails registered buyers about upcoming auctions and publishes e-auction services (https://mstcindia.co.in/content/Eauction_Services.aspx). Its own write-up confirms about ₹2,000 Cr of scrap and surplus a year (https://steel.gov.in/sites/default/files/2026-01/MSTC%20Write%20Up.pdf).
- **Sellers publish catalogues as PDFs** (e.g. IBM Nagpur, https://ibm.gov.in/writereaddata/files/1719552607667e4a5fe8a72Auction_Catalogue_Lot_No_32_NR_office.pdf). The data is easy to get, which also means it is easy for anyone to read.
- **BigMint** owns price intelligence (in the brief). **Tender18** sells scrap tender alerts (https://tender18.com/tenders-details/18076202).
- **No product found that sells bid ceilings to scrap traders.** The likely reason is that traders keep their price sheet in their heads and their WhatsApp groups.

### Top 3 kill risks
1. **Nobody is shown to pay for software.** Traders are cash- and WhatsApp-native. The only fees found are MSTC access fees and BigMint data.
   *Mitigation:* do 10 trader interviews in Mandi Gobindgarh and Mayapuri before writing code. Kill the idea unless 3 pay ₹2,999 up front.
2. **Free tools already cover the reading.** MSTC's free emails, the nl06 nightly crawler and tender-alert sites leave only the bid maths and post-win tracking.
   *Mitigation:* drop the reading pitch. Sell post-win compliance (lifting deadlines, ground-rent penalties, GST/TCS, EMD refunds) to traders who win often. That part comes from documents the trader already receives.
3. **The bid maths is rough, and the edge is private.** Quantities are "approximate", lots are sold "as is where is", and results are mostly not public. A ceiling from a typed price sheet adds little to a trader who has bid on these lots for 20 years.
   *Mitigation:* none strong. At best, offer it as a free calculator inside the post-win tracker.

### What would have to be true
- At least 3,000 yards bid every week across several sellers.
- They lose real money to missed lifting deadlines or misread lots, enough to pay ₹3,000 a month.
- Free crawlers do not add post-win tracking.

**Must-have for the MVP:** a post-win tracker. It reads the sale order and catalogue terms and alerts on every lifting deadline, penalty and refund. Prove it on 5 traders' real wins.

---

## Summary

| Idea | Score | Veto | Must-have for the MVP | Biggest open question |
|---|---|---|---|---|
| A. Nilami Desk (auction-property adviser desk) | 5.5 | No (advocate signs any title opinion; no scraping BAANKNET or aggregators) | Notice + EC + court-search cross-check with page citations, all-in bid ceiling for 3 states, and re-auction linking; validated against an advocate's review on 50 notices; 10 paying advisers first | How many advisers handle 10+ lots a month? 85% of auctions fail, mostly with no bidder, so real diligence events may be 30–60k a year, not 2–4 lakh. And will XpertARC, CityAir, Tandora or DigiNotice ship a free AI pack first? |
| B. Nozzle Desk (fuel-station re-verification desk) | 4 | No | GATC-side scheduling, routing, per-nozzle certificates and recall; piloted with 3 dispenser GATCs before any dealer product | How many of the 51 GATCs verify dispensers, and do dealers leave state LM at a fixed ₹5,000 per nozzle? (Still open: do OMC dealer apps already track licences?) |
| C. Protsahan Desk (state-incentive claim book) | 5.5 | No | Gujarat MSME 2022–27 and 2026–31 net-SGST and interest-subsidy engine with eFCI caps and window clocks, reproducing 20 sanctioned claims to the rupee | Are there 300+ consultants with 30+ units each who will pay, given a ₹7–10 Cr pool, Gujarat's online claim portal and the state's ability to prefill SGST from GSTN? |
| D. Lot Desk (scrap-lot reading desk) | 3.5 | No (IREPS terms check needed) | Post-win tracker for lifting deadlines, penalties and EMD refunds, proven on 5 traders' wins | Will cash- and WhatsApp-native traders pay at all, when MSTC alerts and a free nightly crawler (nl06) already read the catalogues? |
