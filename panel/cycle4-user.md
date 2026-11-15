# Cycle 4 panel review: the everyday user (panelist id: user)

Date: 2026-11-15.

**Input:**
- `research/cycle4-shortlist.md`;
- source sections: `cycle4-dated-duties.md` (A, E), `cycle4-software-switch.md` (Idea 1 = B), `cycle4-volume.md` (C, D).

I did not anchor on the researchers' rankings.

**Lens:** as in cycles 1–3, for each idea I took the **payer** and the **end user**, then ran five tests: understand in 30 seconds, trust, use, pay the stated price, tell others.

**Method and limits.**
- 9 web searches.
- No Reddit or forum threads surfaced. The voices are:
  - government circulars;
  - trade press quoting vendors and officials;
  - law-firm notes;
  - vendor and competitor pages.
- **[persona]** marks my judgement as the user, not sourced evidence.

---

## A. Theka Desk: monthly contractor-compliance checks for principal employers. Score **7/10**

**Who we are**
- **Payer:** the HR and admin head of a Chakan auto-components plant. About 600 people on site: 200 direct staff and 400 contract workers through 8 contractors.
- **End user:** a labour contractor (thekedar) supplying 60 workers. A part-time consultant files his PF and ESIC.

**The five tests**
- **Understand in 30 s:** yes. "Before accounts pays the contractor's bill, the desk checks his PF, ESIC, wage and bank proof against our own gate count, and says release or hold ₹X."
- **Trust:** high. It is our own check on our own data, and the job already exists on paper.
  - Public bodies already refuse to pass a contractor's bill without proof of PF and ESIC deposits. An AIIMS circular says accounts will not process the bill without a compliance certificate ([AIIMS](https://aiims.edu/images/pdf/notice/budget-28-10-25.pdf)).
  - Indian Railways uses per-contract checklists before bill approval ([Southern Railway](https://sr.indianrailways.gov.in/cris//uploads/files/1748868438579-M_202504.pdf)).
  - EPFO has long told principal employers to check remittances before paying ([EPFO presentation](https://www.epfindia.gov.in:443/site_docs/PDFs/Updates/Presentation_ERservices062016.pdf)).
  - Today our HR clerk eyeballs challan copies. The classic leak is PF paid for 40 workers when 60 came through the gate. [persona]
- **Use:** every month, every contractor, every invoice. The highest frequency on this panel.
- **Pay:**
  - ₹499 per contractor per month comes to about ₹4,000 a month (₹48k a year) for my 8 contractors. That is small next to:
    - **Rule 98(8)**, under which we must pay full wages within 15 days if a contractor misses. TaxGuru calls contractor wage compliance "a business risk and governance issue for the principal employer" ([TaxGuru](https://taxguru.in/?p=1072788));
    - our new liability for statutory bonus when a contractor defaults ([KS&K via Legal500](https://www.legal500.com/firms/32698-king-stubb-kasiva/c-india/news-and-developments/the-four-labour-codes-and-their-rules-a-complete-guide-for-karnataka-s-manufacturing-sector-2));
    - the ₹2–3 lakh penalties.
  - Plants already pay compliance consultants and tools (AGNI HR ₹7,999 a month, brief). [persona]
- **Tell others:** yes, HR heads talk inside cluster associations (Chakan, MIDC). Contractors only "carry it to the next site" if one upload serves all their sites. Otherwise they resist. [persona]

**What makes us say no**
- **Gate-data integration.** Our attendance sits in a biometric or turnstile system (eSSL, Matrix etc.). If importing it means IT tickets, the check never runs. [persona]
- **Contractor pushback.** Bank-proof uploads expose cash wages and short PF. He complies only because we hold the bill, so the hold has to be easy for accounts to enforce. [persona]
- **Small contractors out of scope.** Contractors with fewer than 50 workers may fall outside the contract-labour licensing chapter ([KS&K](https://ksandk.com/labour-employment/contract-labour-licensing-osh-code/)). My smaller contractors will argue the rules don't apply to them.
- **Accuracy.** State minimum-wage tables and the 50% wage rule have to be right every revision. One wrong "hold" damages the relationship with a contractor we depend on.
- **"My consultant does this."** Many plants pay a labour-law consultant for monthly contractor audits. The tool must make the consultant faster (white label) or replace the visit.

**Veto:** **No.** A monthly money decision (release or hold) on an existing manual job, with new 2026 liability on the payer.

**Single MVP must-have:** a monthly per-contractor **variance sheet**:
- gate headcount vs UAN count in the ECR vs ESIC IP count vs wages paid by bank, against state minimum wage;
- a one-line **release / hold ₹X** for accounts;
- built from file uploads only: the plant's attendance export plus the contractor's ECR, ESIC challan and bank file. No integrations.

**What would move my score**
- **Up to 8:**
  - 5 plants running two monthly cycles, where at least 2 catch a real shortfall and hold money.
  - Contractors serving 2 or more sites asking for "one upload for all sites".
- **Down:**
  - AGNI HR, myBuro or TeamLease RegTech already doing the three-way match (check in demos).
  - Gate exports too messy to parse.
  - State rules lagging so the minimum-wage checks are disputed.

---

## B. Naya TDS Desk: cloud TDS for CA firms under the Income-tax Act 2025. Score **4/10**

**Who we are**
- **Payer:** a Jaipur CA with 40 client TANs (shops, two schools, contractors). Two article assistants file the returns on Gen TDS or Saral.
- **End user:** the article assistant, plus clients' accountants who send challans and deductee lists.

**The five tests**
- **Understand in 30 s:** yes. "Cloud TDS for all my TANs, built for Forms 138/140/144."
- **Trust:** fine for client data in the cloud. Low for a new filer whose files must pass the FVU every quarter.
- **Use:** quarterly, intense around 31 Jan and 31 May.
- **Pay:** this is where it fails.
  - ₹9,999 a year for 50 TANs is **more** than I pay now (Gen TDS renewal ₹3,500 a year; Saral ₹3,750 renewal, brief).
  - The switch moment has largely passed. Incumbents shipped the new forms and FVU 1.x (TDSMAN, CompuTax and Tally all documented Q1 filing: [TDSMAN FVU 1.2](https://blog.tdsman.com/2026/08/new-file-validation-utility-fvu-version-1-2-released-on-19th-august-2026/), [CompuTax](https://www.computaxonline.com/blog/post/2026/07/16/tds-return-filing-q1-fy-2026-27-new-forms-138-140-143-due-date)).
  - I found no reports of widespread FVU failures.
- **The cloud is not empty.**
  - When ClearTax wound down TaxCloudIndia for CAs (cut-off 31 Mar 2026), KDK marketed Spectrum Cloud to the CAs who had to move ([KDK](https://www.kdksoftware.com/blog/why-spectrum-cloud-is-better-than-cleartax/)).
  - ClearTax still sells multi-TAN direct-tax compliance to larger entities ([ClearTax](https://cleartax.com/in/direct-tax-compliance)).
  - So the firms that wanted cloud have mostly chosen already.
- **Tell others:** CAs share tools, but TDS software is sticky. Nobody changes before Q3 or Q4 deadlines. [persona]

**What makes us say no**
- **Switching cost:** deductee masters, challans, six years of old-Act corrections. Moving all that mid-year, just before a deadline, is risk with no reward. [persona]
- **Price:** above my current renewal, with no proven failure in my current tool.
- **Format churn** (FVU 1.0 to 1.2 in 7 weeks). An unknown vendor must patch faster than Relyon or SAG to be trusted.

**Veto:** **No.** It is a paid category and some firms do switch. But as pitched, it gives me no reason to switch now.

**Single MVP must-have:** a **one-evening switch**:
- a complete import of my Saral, Gen or Winman data (deductees, challans, filed statements including old-Act correction history);
- the first imported quarter producing an FVU-clean file without re-keying.

**What would move my score**
- **Up:**
  - A wave of incumbent failures at Q3 or Q4 (late patches, FVU rejects).
  - Evidence that firms with 30+ TANs lose days to per-PC licences.
  - Price at or below current renewals.
- **Down:**
  - More incumbent cloud offers (KDK Spectrum Cloud and similar).
  - Q3 passing without incident.

---

## C. Surya Seva Desk: after-sale compliance for rooftop solar vendors. Score **6/10**

**Who we are**
- **Payer:** a registered rooftop vendor in Lucknow: 6 staff, 20–40 installs in a good month, one "portal boy" who uploads files, Excel and WhatsApp.
- **End users:** his field technician (Hindi, ₹10k Android) and a home owner with a 3 kW system.

**The five tests**
- **Understand in 30 s:** yes. "Answer the inspection (FQI) defects within 15 days with photos, undertaking and file names right the first time. Track every file's 60-day clock. Keep a 5-year service register with a QR sticker for complaints."
- **Trust:** good. There is no portal login, and he uploads the files himself.
- **Use:**
  - Daily for field photos and file clocks.
  - Monthly for service visits.
  - The fear is live. MNRE deactivated 66 vendors for a month over backlog (brief).
  - A June 2026 SOP lets MNRE deactivate vendors who don't respond to consumer complaints ([SolarQuarter](https://solarquarter.com/2026/06/25/mnre-introduces-strict-sop-to-address-consumer-complaints-against-solar-vendors-under-pm-surya-ghar-scheme/), [Mercom](https://www.mercomindia.com/mnre-issues-sop-to-address-vendor-violations-under-pm-surya-ghar)).
  - UPNEDA has served notices on inactive vendors ([Mercom](https://mercomindia.com/upneda-issues-notices-to-inactive-rooftop-solar-vendors-under-pm-surya-ghar-program)).
  - A month's deactivation costs him 20–40 installs, which is lakhs. [persona]
- **Pay:** ₹999 a month is OK for a vendor doing 20 or more installs a month. Tiny vendors won't pay. [persona]
- **Tell others:** yes. Module and inverter distributors and vendor WhatsApp groups are dense, and a free "FQI proof pack" spreads.

**What makes us say no**
- **His biggest pain isn't his own backlog; it is upstream.**
  - Vendors complain of **subsidy delays** ([Mercom](https://www.mercomindia.com/rooftop-solar-vendors-complain-of-subsidy-delays)).
  - Inspection reports don't show on the portal in UP ([Saur Energy](https://www.saurenergy.com/solar-energy-news/pm-surya-ghar-technical-glitches-affecting-final-approvals-by-discoms)).
  - DISCOMs drag feasibility and post-commissioning approvals ([Outlook Business](https://www.outlookbusiness.com/industry/rooftop-solar-a-sunny-future-on-shaky-grounds)).
  - Software can't fix any of these, and he'll say "the problem is DISCOM, not me".
- **Subsidy cliff.** The phase ends March 2027 with the next phase undecided. Paying monthly for 4 uncertain months of installs feels risky.
- **Service intent.** The 5-year maintenance duty is the hedge, but only for vendors who intend to stay.
  - Consumer guides exist for when "the installer disappeared" ([HeavenGreen](https://www.heavengreenenergy.com/blog/solar-installer-abandoned)).
  - Consumers' rooftop "dreams turn sour" ([Mongabay](https://india.mongabay.com/2025/08/rooftop-solar-dreams-turn-sour-for-consumers/)).
  - Fly-by-night vendors won't pay for a service register. Serious ones will. [persona]
- **Language and effort.** Technicians need a Hindi, offline-tolerant camera flow. Anything slower than WhatsApp photos fails.

**Veto:** **No.** Dated clocks (15-day FQI, 60-day backlog, complaint SOP) with a real penalty (deactivation), and a reachable public vendor list.

**Single MVP must-have:** a **Hindi technician camera flow** that captures geo-tagged, time-stamped photos with the inverter serial and the consumer's signed undertaking, and **outputs the portal-named PDF set for an FQI defect in one tap**, with a 15-day countdown per file.

**What would move my score**
- **Up to 7:**
  - The next phase announced with service-record or "digital passport" rules.
  - 20 Lucknow or Jaipur vendors paying after a trial in the January rush.
  - The complaint SOP actually deactivating vendors for missed responses.
- **Down:**
  - The scheme pausing after March 2027 with no successor.
  - MNRE shipping its own vendor app with a camera flow.

---

## D. Society Khata: Maharashtra housing-society books under the 2026 Rules. Score **5/10**

**Who we are**
- **Payer:** the secretary of a 48-flat Thane society in a 1990s building with no gate app. He is a retired, honorary volunteer and reads Marathi and English.
- **End user:** the society's accountant, who keeps the books of about 25 societies in Tally.

**The five tests**
- **Understand in 30 s:** yes. "Maintenance bills at the new 12% simple-interest cap, sinking and repair funds, Form J and nominations, ready Y-6 recovery pack."
- **Trust:** fine, if the accountant is behind it. The committee won't move books without him.
- **Use:**
  - The accountant uses it monthly.
  - The secretary uses it a few times a year.
  - **The most valued pieces are one-off or occasional:** recalculating defaulter interest after 18 Jun 2026 (many societies charged up to 21%), and the **Y-6 recovery pack** for chronic defaulters. [persona]
- **Pay:**
  - **The committee:** ₹8 per flat per month (₹4,788 a year here) needs a resolution. The reply will be "accountant ko bolo" (ask the accountant).
  - **Free options are visible:**
    - Vyapar markets free housing-society billing ([Vyapar](https://vyaparapp.in/free/small-business-accounting-software/cooperative-housing-society)).
    - NoBrokerHood is "free to get started" ([NoBrokerHood](https://www.nobrokerhood.com/solutions/society-accounting-system)).
    - ADDA has run free-billing offers ([ADDA](https://blog.ind.adda.io/2021/12/free-erp-software-for-new-associations/)) and targets Maharashtra societies ([ADDA MH](https://contact.adda.io/housing-society-managment-software-maharashtra)).
    - A Thane co-operative bank's site is titled "TJSB Housing Society Management Software | Free Accounting Software" ([TJSB](https://tjsbsociety.tjsb.bank.in/); title only, terms not checked).
  - **The accountant:** ₹2,999 a month for 15 societies is about 10% of what he earns from them. He pays only if it cuts his monthly hours and doesn't let committees replace him. [persona]
  - The fees are thin: one Thane provider's older blog prices audit statements at ₹520 a year per society ([blog, 2023](https://accounting-services-mumbai.blogspot.com/2023/01/housing-society-accounting-services-in.html)).
- **Tell others:** yes. Secretaries' WhatsApp groups and federation trainings spread a free, useful re-calculator fast. Paid conversion is the hard part.

**What makes us say no**
- **No penalty clock.** The 2026 rule is "fix your bye-laws and interest", not "pay a fine by date X". Committees postpone. [persona]
- **Migration from Tally** for 25 societies, which the accountant will not do by hand.
- **Crowding:** ADDA is already blogging on the rules (brief), alongside MyGate and NoBrokerHood, and there are free and bank-bundled tools.
- **Slow committee decisions** and tiny budgets in old non-gated buildings, which are exactly the target.

**Veto:** **No.** Software is clearly paid in this category (MyGate ₹173.5 Cr), and the Y-6 recovery and interest recalculation are real needs. But willingness to pay is thin in the target segment.

**Single MVP must-have:** for the accountant's multi-society plan:
- **Tally import of per-flat ledgers**;
- automatic **12% simple-interest recalculation** from 18 Jun 2026, with an old-vs-new statement per defaulter;
- a **certified Y-6 recovery pack**.

**What would move my score**
- **Up:**
  - 10 accountants who each run 15 or more societies agreeing to the ₹2,999 plan.
  - Registrars or federations demanding the new registers or interest in a dated way.
- **Down:**
  - ADDA or MyGate shipping the Maharashtra 2026 pack free.
  - Bank-bundled free society software turning out to be widespread in MMR.

---

## E. Suchna: DPDP legacy-notice sender and consent ledger. Score **4/10**

**Who we are**
- **Payer:** the compliance head of a Pune NBFC with two-wheeler and MSME loans: 3 lakh borrowers, data from branches and loan agents (DSAs).
- **End user:** the borrower, a Marathi- or Hindi-first basic-smartphone user.

**The five tests**
- **Understand in 30 s:** yes. "Send the legacy DPDP notice to all old customers from our own sender, give each a preference page, and keep proof."
- **Trust:** low for a regulated buyer and a solo vendor.
  - A tool holding 3 lakh borrowers' personal data goes through our vendor-risk and IT-outsourcing checks (ISO/SOC reports, audits, exit clauses, RBI IT-outsourcing directions). A one-person startup struggles to pass. [persona]
  - We'd sooner extend a vendor we already use for e-sign or KYC. Digio markets a legacy-notice workflow (brief).
- **Use:** one blast, then a low-volume rights inbox.
- **Pay:**
  - ₹0.50 per record (₹1.5 lakh) plus ₹1,999 a month is affordable.
  - But there is **no hard date** ("as soon as reasonably practicable"), main duties start 13 May 2027, and the Board is still staffing up.
  - The industry is still at the understanding stage:
    - EY found about 71% of enterprises struggle to interpret the Act;
    - only 34.7% of financial-services firms reported initial steps ([BestMediaInfo on EY](https://bestmediainfo.com/insights/nearly-71-indian-enterprises-struggle-to-interpret-dpdp-act-ey-flags-uneven-readiness-11075407));
    - 85% of businesses fear DPDP verification costs ([Esya Centre via NewsBytes](https://www.newsbytesapp.com/news/business/esya-centre-survey-finds-85-businesses-fear-dpdp-verification-costs/story)).
  - Buyers at that stage buy advice first and tools later. [persona]
- **Borrower's view:** a WhatsApp message about "your personal data" with a link looks like the frauds we warn borrowers about. Many will ignore or report it. That hurts the NBFC's sender rating, so the notice must come from our verified sender, with no-link text options. [persona]
- **Tell others:** compliance heads talk at industry forums, but they recommend known vendors.

**What makes us say no**
- **Vendor-risk onboarding** for a solo founder.
- **No hard date**, so the job waits for the first penalty.
- **Crowding:** Consently, Leegality with free tiers, Digio, Privy and law firms.
- **Notice-text liability**, plus spam and DLT friction on SMS.

**Veto:** **No, but borderline.**
- For NBFCs, onboarding is close to a veto.
- Smaller D2C or clinic buyers face fewer onboarding hurdles but feel no urgency until enforcement.

**Single MVP must-have:** **run inside the business's own sender and data boundary**:
- deploy-to-their-cloud or an export-only ledger, with no PII retained by us;
- a hash-chained, Section 6(10)-ready proof export.

This lets a regulated buyer clear vendor risk.

**What would move my score**
- **Up:**
  - The Board publishing a dated expectation for legacy notices, or a first enforcement action.
  - A reseller deal with a WhatsApp or SMS provider that already passed the buyer's vendor checks.
- **Down:**
  - Incumbent consent vendors bundling legacy notice free.
  - Enforcement slipping past 2027.

---

## Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Theka Desk | 7 | No | Monthly per-contractor variance sheet (gate count vs UAN vs ESIC IP vs bank-paid wages vs state minimum wage) with a release / hold ₹X line, from file uploads only | Do AGNI HR, myBuro or TeamLease RegTech already do this three-way match, and will contractors upload monthly without a fight? |
| B. Naya TDS Desk | 4 | No | One-evening switch: full Saral, Gen or Winman import (deductees, challans, old-Act history) producing an FVU-clean quarter with no re-keying | Why would a CA switch now that incumbents shipped the new forms and KDK and others already offer cloud? |
| C. Surya Seva Desk | 6 | No | Hindi technician camera flow: geo-tagged, timed photos with inverter serial and signed undertaking, producing a portal-named FQI PDF set in one tap with a 15-day countdown | Will vendors pay through the March 2027 subsidy cliff, when their main pain is DISCOM and portal delays? |
| D. Society Khata | 5 | No | Tally import of per-flat ledgers, 12% interest recalculation from 18 Jun 2026, certified Y-6 recovery pack (accountant plan) | Will society accountants pay ₹2,999 a month when free and bank-bundled society tools exist and the rule has no penalty clock? |
| E. Suchna | 4 | No (borderline: vendor-risk onboarding nearly vetoes NBFC buyers) | Run inside the buyer's own sender and data boundary with no PII kept by us, plus a Section 6(10) proof export | Will anyone buy before the Board sets a date or fines someone, and can a solo vendor pass a regulated buyer's vendor checks? |

**Overall view:**
- **A clears 7 from the user's chair.** The payer already does this job by hand every month, money is held or released on it, and the 2026 rules put contractors' wage defaults on the payer.
- **C** has real clocks but upstream pain and a subsidy cliff.
- **D** is a real category, but buyers there won't pay.
- **B** offers no reason to switch.
- **E** has no deadline and a trust wall.

---

## Round 2 — A2 and C2

Input: `research/cycle4-pivot.md`, read in full. Same users' chair and calibration as round 1, with two additions:
- **A2:** a labour contractor serving 3–4 plants in Chakan;
- **C2:** the Lucknow installer and his technician.

I scored the concepts as written; no credit just for making a change.

**Checks (3 web searches)**
- **EPFO already gives plants a free view of contractors' PF.** Principal employers can add contractors on EPFO's portal and see employee-wise PF remittances on a compliance dashboard ([StudyCafe](https://studycafe.in/tracking-of-contractors-epf-compliances-by-principal-employer-101917.html), [Mondaq](https://webiis08.mondaq.com/india/contracts-and-commercial-law/1034566/towards-a-facilitative-social-security-regime-epfos-circular-on-verification-of-contractors-compliance)).
  - Advisers still tell plants to collect the monthly ECR with payment proof and pay only against proof matched to the muster roll ([FutureX](https://futurexsolutions.com/faq/what-documents-should-i-collect-from-contractors-for-vendor-compliance/)).
  - So PF is partly free. ESIC, wages actually paid and the minimum-wage check are not.
- **Why the 66 vendors were deactivated.** They had too many applications sitting at **"Agreement Uploaded"** in Apr–Jun 2026 ("artificial hoarding"). They can finish accepted jobs but take no new ones ([Mercom](https://mercomindia.com/mnre-deactivates-66-vendors-over-pending-pm-surya-ghar-applications), [SolarQuarter](https://solarquarter.com/2026/08/27/mnre-deactivates-66-pm-surya-ghar-vendors-over-rooftop-solar-application-backlog/)).
  - That is a vendor-side stage. DISCOM delays are a separate grievance: Rajasthan's vendor association once called for a boycott of vendor–DISCOM meetings ([Saur Energy](https://www.saurenergy.com/solar-energy-news/pm-surya-ghar-technical-glitches-affecting-final-approvals-by-discoms); article date not shown).
  - No vendor association response to the deactivations was found.
- **The FQI defect process (Oct 2026).** Vendors have 15 days.
  - Photos must be geo-tagged and time-stamped; documents need not be.
  - The **consumer undertaking is generated from the portal** ("Update and Download Undertaking"). It is printed on the vendor's letterhead, **signed and stamped by the vendor**, and signed by the consumer before upload ([Energetica](https://www.energetica-india.net/news/national-portal-issues-fqi-defect-rectification-guidelines), [SolarQuarter](https://solarquarter.com/2026/10/06/mnre-sets-15-day-defect-rectification-deadline-for-pm-surya-ghar-vendors/)).
  - File-naming rules are in the portal's FQI user manual, which I could not open.

### A2. Theka Passport. Score **8/10** (round 1: 7)

The point is earned because all five of my round-1 refusals and my round-1 must-have are answered by concrete design choices. It is not 9, because none of my round-1 evidence triggers has happened yet: no plant has caught a real shortfall, and no contractor has asked for "one upload for all sites".

**My round-1 "what makes us say no" points**

| Round-1 objection | Answered? | How |
|---|---|---|
| Gate-data integration will stall it | **Yes** | CSV from any attendance or biometric export, or a manual count. No integration needed. |
| Contractor pushback on monthly uploads | **Partly** | One passport serves every site, it is free for the contractor, there are WhatsApp reminders on the 5th and 8th in 5 languages, and the site's release depends on it. The network benefit only appears once 2 or more of his sites use it, so the first sites still face a cold start. |
| Small contractors say "rules don't apply" | **Yes (by fact)** | OSH Code s.55(3) puts unpaid contract wages on the principal employer whatever the licensing threshold; only the timing varies by state. |
| Accuracy: one wrong hold damages a contractor we depend on | **Yes** | Rules engine versioned per state. Hold capped at the site's legal exposure and citing the set-off clause. MSMED 45-day interest warning for small-enterprise contractors. The decision stays with accounts. |
| "My consultant does this" | **Yes** | Consultant white label at ₹299 per active contractor wholesale, under the consultant's own brand. |
| Round-1 must-have: per-contractor variance sheet with release/hold from uploads only | **Yes** | Products 3 and 4. |

**The five tests, briefly**
- **Understand in 30 s:**
  - Plant: "release or hold ₹X per contractor, each month."
  - Contractor: "upload once, every client sees its own part, and I get a 'verified' badge for new work." Both clear.
- **Trust:**
  - **Plant:** high; it is its own decision on its own data.
  - **Contractor:** medium. He accepts that each site sees only its own workers.
  - **He will refuse to upload a full bank statement.** It shows payments for his other sites, his other income and his cash withdrawals. A2 says "bank transfer file/statement", which is not narrow enough. [persona]
- **Use:** every month, every contractor, every invoice. Unchanged, and the highest frequency on the panel.
- **Pay:**
  - **Plant:** ₹499 per active contractor is unchanged and still small next to s.55(3) wage liability.
  - **Consultant:** ₹299 wholesale leaves room for his margin.
  - **Contractor:** pays nothing. Correct, since he is the one being checked.
- **Tell others:** much better than round 1.
  - Contractors in Chakan typically serve 3–4 plants. A passport they already keep is a reason for the next plant to accept it.
  - Consultants who audit contractors for 10–20 plants are a real channel. [persona]

**Veto:** **No.** It is an existing manual monthly money decision with statutory liability on the payer, now with a contractor-side reason to comply.

**Remaining must-have:** **contractor-side data minimisation.**
- Accept only the **wage-run payment file** (the bank's bulk-transfer or NEFT file for that wage period) or a bank payment advice, not a full statement.
- The contractor confirms which workers belong to which site. Each site sees only its own workers, UANs and amounts.
- Without this, contractors will refuse, and the network never starts.

**What would move my score**
- **Up to 9:**
  - In one cluster, 10 plants live and 20 or more contractors serving 2 or more of them on one passport.
  - At least 2 holds that caught real shortfalls.
  - One consultant reselling to 5 or more plants.
- **Down to 7:**
  - Contractors refusing bank-proof uploads.
  - An enterprise suite (eSparsh, Simpliance, TeamLease) adding a contractor-side shared portal.
  - EPFO adding ESIC and wage data to its free dashboard for plants.

### C2. Surya Seva file desk. Score **6/10** (round 1: 6)

The changes are real, but my **main** round-1 objection is only partly answered: the installer's biggest pain sits upstream at the DISCOM and portal, and the scheme's future after March 2027 is unknown. The score holds.

**My round-1 "what makes us say no" points**

| Round-1 objection | Answered? | How / what's left |
|---|---|---|
| Biggest pain is upstream (DISCOM, portal, subsidy delays) | **Partly** | DISCOM delays logged with dates, plus grievance-cell letters.<br>But the deactivations were for files piling up at "Agreement Uploaded", which is the vendor's own stage. The log defends some cases, not that one.<br>Letters don't move a DISCOM (the Rajasthan vendors' boycott call shows how bad relations are). |
| Subsidy cliff makes a monthly plan risky | **Partly** | ₹49 per file opened, no minimum for 3 months, and non-subsidy rooftop files use the same clocks. The installer's own risk is lower.<br>But a gap between phases still empties his pipeline, and phase 2 is "probably" March 2027, not announced. |
| Fly-by-night vendors won't pay for 5-year service | **Yes** | Service register is now an add-on at ₹2 per system per month. |
| Hindi, offline-tolerant camera flow for technicians | **Yes** | In-app camera only (no gallery, no stamped overlays), with serial capture, in 5 languages, plus a free offline defect tool. |
| Round-1 must-have: one-tap, portal-named FQI PDF set with 15-day countdown | **Mostly** | Product 2.<br>But the consumer "OTP on their own phone" signature does not match the portal's process: an undertaking **downloaded from the portal**, printed on vendor letterhead, **signed and stamped by the vendor** and signed by the consumer.<br>The wet-ink photo option must be the default. File-naming rules must come from the portal's user manual. |

**The five tests, briefly**
- **Understand in 30 s:** yes. "Every file on a clock, defects proved within 15 days, ₹49 a file."
- **Trust:** good. No portal login, no scheme branding, and no Aadhaar or bank numbers stored.
- **Use:** daily for the technician's camera and the defect queue.
  - An **"Agreement Uploaded" ageing alert** is the clock most directly tied to the August deactivations. It is covered by the 60-day stage clock, but should be named as such.
  - The portal already shows stages, so the "portal boy" may see the aggregate view as a nice-to-have. [persona]
- **Pay:**
  - Easier to start (₹49 per file, no minimum for 3 months).
  - **Dearer at volume:** for my 30 files and 500 service systems a month it is about ₹2,470, against ₹999 in round 1.
  - Many small installers will use only the **free** single-defect tool. [persona]
- **Tell others:** yes. The free defect tool spreads in distributor and installer WhatsApp groups. Paid conversion is the question.

**Veto:** **No.** The 15-day defect clock and the deactivation penalty are real, and the vendor list is public and reachable.

**Remaining must-have:** a defect pack that follows **the portal's own undertaking flow**:
- download from the portal, then letterhead print, vendor stamp, and the consumer's wet-ink signature captured in the app;
- file names and sizes taken from the portal's FQI user manual;
- an explicit **"Agreement Uploaded > 45 days" alert per file**.

**What would move my score**
- **Up to 7:**
  - Phase 2 formally announced with no gap.
  - 20 Lucknow or Jaipur installers paying per file through the Jan–Mar 2027 rush.
  - A documented case where the delay log saved a vendor from deactivation.
- **Down to 5:**
  - A gap between phases.
  - An MNRE vendor app with its own camera flow.
  - Installers sticking to the free tool and WhatsApp.

### Round 2 table

| concept | score | veto | remaining must-have | open question |
|---|---|---|---|---|
| A2. Theka Passport | 8 | No | Contractor data minimisation: wage-run payment file only (not a full statement) and a per-site worker split, so each site sees only its own workers | Will contractors serving 2 or more sites in one cluster keep a shared passport, before many of their sites use it? |
| C2. Surya Seva file desk | 6 | No | Defect pack following the portal's own undertaking flow (portal download, vendor stamp, consumer wet-ink signature), portal-manual file names, "Agreement Uploaded > 45 days" alert | Will installers pay per file through a possible gap between scheme phases, when their main pain is DISCOM-side? |
