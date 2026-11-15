# Cycle 4 red-team review (2026-11-15)

**Panelist:** redteam (ex-founder whose Indian startup failed, now a competitive analyst). Same calibration as cycles 1–3.
**Method:** I read /Users/rajakumar/ventures/research/cycle4-shortlist.md in full and the source sections (cycle4-dated-duties.md ideas A and B, cycle4-software-switch.md idea 1, cycle4-volume.md ideas 1 and 2). I ran 10 web searches. Vendor pages are labelled as vendor claims.

**This cycle's test: is the "software spend for the same job" proof real?**
- **A (contract-labour compliance):** real, and for the same job. It is also exactly why the market is crowded: tools already ship the gap the brief says is open.
- **B (TDS):** real, and for the same job. But the incumbents shipped the new forms, and the "cloud for many TANs" slot is already taken.
- **C (rooftop solar):** weak. It rests on price lists for *sales* CRMs (a different job), with no customer counts.
- **D (housing societies):** partly false. MyGate's ₹173.5 Cr is mostly gate security for gated complexes. For small Maharashtra societies, the actual accounting job is served **free** by co-operative banks and Vyapar.
- **E (DPDP legacy notice):** price lists only, a crowd of free tiers, and the delivery channel itself is legally constrained.

No idea survives the attack. A is the least bad.

---

## A. Theka Desk: monthly contractor-compliance checks for principal employers

**Score: 5/10. Veto: no.**

### Competitors and failures the brief missed
- **eSparsh** advertises the exact "gap" the brief says nobody shows: contractor licence tracking, **PF and ESI compliance verification, invoice verification and automated invoice matching**: https://esparsh.in/?p=3267
- **Simpliance Vendor (Aparajitha)**: a digital tool for managing and auditing contractor documentation, covering CLRA contractor document collection, verification and audit-readiness: https://www.aparajitha.com/llms.txt
- **MYND VendorX**, contractor compliance management with a published "contractor payment process" playbook: https://www.myndsolution.com/vendorx/ ; https://www.myndsolution.com/best-practices/setting-up-contractor-payment-process-in-staffing-and-manpower-management-in-india/ . Its guidance says to **hold the invoice until statutory proof is validated, and to check the challan's TRRN on the EPFO portal because vendors edit PDF receipts**, which is the brief's core workflow, already published as best practice: https://www.myndsolution.com/best-practices/handling-contractor-compliance-in-statutory-compliance-in-india/
- **TeamLease RegTech** offers contractor compliance management and periodic contractor audits (https://teamleaseregtech.com/services/labourcompliance/labour-law-compliance-services/). **Futurex** sells "principal employer liability protection" as a vendor-compliance service (https://futurexsolutions.com/services/vendor-compliance-services/). Also Digiliance (https://digiliance.in/product/labour-law-compliance), Mewurk, HROne and ezHRM blogs on OSH 2026.
- **Government consolidation is under way.** Shram Suvidha handles contractor licences in Form XXI, unified registration and a **common annual return**. The ministry describes a revamp toward single registration, common licences, a common annual return and web-based randomised inspections (https://www.policycircle.org/society/labour-codes-shram-suvidha/ ; https://taxguru.in/?p=1072788). The February return pack could become a pre-filled portal form.
- **The "why now" is weaker than stated.** Principal-employer liability for unpaid contractor wages isn't new: CLRA 1970 s.21(4) already made the principal employer pay if the contractor failed. Rule 98(8) restates it with a 15-day clock. The incumbents above were built on the old duty.

### Top 3 kill risks
1. **The exact workflow already ships.** eSparsh, Simpliance Vendor, VendorX and TeamLease sell contractor verification tied to invoices, and consultants sell it as a service. A new entrant competes on price and UX.
   *Mitigation:* a **contractor-side network**. A contractor uploads once a month, and the same verified pack satisfies every principal employer on the network. Incumbents are sold per principal employer, so the contractor re-uploads for each one.
2. **Verification needs portals we can't automate.** Edited PDF challans are a known fraud. Real checks mean the TRRN on EPFO and the matching ESIC check. The EPFO principal-employer view is free and covers PF only, and there is no ESIC equivalent. Without portal access, the "check" is document-matching, and that can be gamed.
   *Mitigation:* import the EPFO principal-employer view each month. Flag the ESIC side as "document-only" honestly.
3. **Urgency depends on state capacity.** Rollout of the codes depends on state capacity, and rules differ by state (LKS tracker). Inspections are soft until web-based random inspections go live. Plant HR at a mid-size factory buys when an inspector or an auditor forces it.
   *Mitigation:* sell through PF/ESIC consultants who already audit contractors (the brief's channel), at a price below AGNI HR or myBuro.

### What would have to be true
In one cluster (Chakan or Manesar), at least 20 contractors would each serve 3+ principal employers, and those plants would accept one shared monthly pack. That network is the only angle incumbents don't already sell.

**Must-have for the MVP:** a **reusable contractor pack**. One monthly upload (ECR plus TRRN, ESIC challan, wage-bank file, licence) is verified once and shared with each principal employer the contractor serves. Each plant gets its own hold or release memo against its own gate headcount.

---

## B. Naya TDS Desk: cloud TDS desk for CA firms under the Income-tax Act 2025

**Score: 4/10. Veto: no.**

### Competitors and failures the brief missed
- **KDK Spectrum Cloud TDS already is the pitch:** "cloud-based TDS filing software designed for Chartered Accountants, tax professionals, and enterprises managing multiple TANs", TRACES-integrated, Java-free, ISO 27001 (https://www.kdksoftware.com/spectrum-cloud-for-ca/tds/ ; https://www.kdksoftware.com/tds-software/). Its pricing is suite-bundled: 5 users and 14 months of GST + ITR + TDS for ₹27,000, and Essential Single from ₹6,300 a year (https://www.kdksoftware.com/blog/what-is-the-affordable-software-equivalent-to-taxcloud-cleartax/ ; https://www.g2.com/products/kdk-spectrum/pricing).
- **CompuTax** markets 2026 practice-management software for CA firms covering ITR, GST and TDS (https://computaxonline.com/blog/post/2026/04/29/practice-management-software-ca-firms-itr-gst-tds-fy-2026-27). **ClearTax** covers enterprise TDS reconciliation and new-Act payment codes (https://cleartax.in/s/erp-integration-tds-reconciliation ; https://cleartax.in/s/tds-and-tcs-changes-from-april-2026). TDS-software round-ups exist (https://www.taxaj.com/learn/?p=493), and calcguru offers a free "TDS working file" (https://calcguru.in/?p=687).
- **The researchers themselves found no failure wave:** no Q1 due-date extension, and incumbents shipped the new forms. The switch moment didn't break anyone.

### Top 3 kill risks
1. **The cloud slot is taken and the market is suite-bundled.** CAs buy suites (ITR + GST + TDS) from KDK, CompuTax, Winman, Saral and Gen. A standalone TDS product has to unbundle against a suite the firm renews anyway. At ₹4,999 for 15 TANs it also sits next to Saral's single-user price, so the saving doesn't trigger a switch.
   *Mitigation:* none strong. "Better workflow" is a weak reason to switch, against KDK's existing cloud product.
2. **Nobody switches software mid-year in a deadline business.** The first switch window (Q1) passed without failures. Q3 (31 Jan 2027) and Q4 (31 May 2027) are deadline weeks when firms avoid migration risk. Renewals cluster in April. One bad file run in a deadline week, with ₹200/day late fees under the old s.234E-type rule, loses every client firm at once.
   *Mitigation:* import from Saral/Gen/Winman with a guaranteed first-pass FVU check on the firm's own last-quarter data, offered for Q4 and timed to April renewals.
3. **Format churn is a solo-founder tax.** Two validators (FVU 1.x for the new Act, FVU 9.5 for corrections until about 2032) plus TRACES changes (FVU 1.0 to 1.2 in 7 weeks) mean continuous, deadline-critical maintenance against vendors with whole teams on it.
   *Mitigation:* none within a solo build. This is a structural cost.

### What would have to be true
At least 50 CA firms would leave a desktop vendor at April 2027 renewal for a TDS-only cloud tool, despite KDK's cloud suite, and the founder could keep two FVU lines passing at every deadline.

**Must-have for the MVP:** a one-click import of a firm's Saral/Gen/Winman data, plus Tally ledger-to-new-tax-code mapping, that produces files passing FVU 1.x on the first run against the firm's real last quarter.

---

## C. Surya Seva Desk: after-sale compliance desk for rooftop solar vendors

**Score: 4/10. Veto: no.**

### Competitors and failures the brief missed
- **Solar CRMs are moving into compliance content and subsidy tracking.** Quickest publishes MNRE guidelines 2026, policy updates and application-process guides (https://quickestimate.co/blog/mnre-guidelines-2026 ; https://quickestimate.co/blog/pm-surya-ghar-policy-updates). SurgePV publishes India solar-compliance guides and a subsidy calculator (https://www.surgepv.com/solar-compliance/india/guides/mnre-rooftop-policy ; https://www.surgepv.com/blog/solar-subsidy-calculator-installers). Sunbase markets subsidy management (https://www.sunbasedata.com/blog/solar-incentives-financing-in-india-crm-strategies). Fuzen SolarFlow and Frappe stories are in the brief.
- **Apps on the consumer side and the portal:** the Servotech–CIMSME app covers roof inspection, documentation, monitoring and subsidy help (https://urjadaily.com/servotech-cimsme-launch-mobile-app-to-speed-up-1-lakh-solar-homes-goal-by-2026-under-pm-surya-ghar-yojana/). The national portal tracks 10 stages and has the FQI defect section in the Vendor Main login (https://www.energetica-india.net/news/national-portal-issues-fqi-defect-rectification-guidelines ; https://solarquarter.com/2026/10/06/mnre-sets-15-day-defect-rectification-deadline-for-pm-surya-ghar-vendors/). A scheme app is on Google Play (https://www.heavengreenenergy.com/blog/pm-surya-ghar-subsidy-status).
- **A trap in the core feature:** one installer guide says DISCOM verification **flags photos carrying "stamp camera" or GPS-app watermarks as edited** (unverified, https://www.heavengreenenergy.com/blog/suryaghar-roof-photo-rejected). A product built on stamped photos could cause rejections.
- **O&M data is moving to inverter OEMs and government servers.** The 2026 inverter data rule requires India servers (https://www.heavengreenenergy.com/blog/mnre-inverter-data-localization-pm-suryaghar), and a "Digital Solar Passport" is proposed for the next phase. The 5-year service record may end up with the OEM app or the portal.
- **Execution problems:** only 13% of the target met per Down to Earth, and the portal is "riddled with technical glitches" (https://www.downtoearth.org.in/energy/slow-surge-in-indias-rooftop-solar-push-just-13-of-pm-surya-ghar-target-met). Vendors are concentrated in a few states (https://ieefa.org/resources/residential-rooftop-solar-grows-under-pm-surya-ghar-yojana-gaps-persist).

### Top 3 kill risks
1. **The subsidy cliff (March 2027), and the hedge is a free duty nobody enforces.** The 5-year O&M duty is unpaid work, its scope is undefined (CEEW), and enforcement isn't visible. Small vendors avoid unpaid service. They won't buy software to do it better unless a rule forces them. If installs fall after March 2027, the backlog and FQI pain falls with them.
   *Mitigation:* none until the next phase is announced with a service-record rule.
2. **The software-spend proof is for a different job.** The proof is sales CRM price lists (₹500–1,500 per user) with no customer counts or revenue. Nobody shows vendors paying for *after-sale compliance*. WhatsApp plus Excel is the real rival. The portal is the system of record with no API, so the vendor still uploads by hand.
   *Mitigation:* a free "FQI proof pack" tool. Charge only after measured acceptance on real defects.
3. **Photo rules could backfire, and MNRE can move the goalposts.** Overlay-stamped photos may be flagged as edited. MNRE changes portal screens and SOPs often (Aug deactivations, Oct proof rules, June violation SOP) and may build a vendor app.
   *Mitigation:* use native-camera capture with EXIF GPS and time (no overlays), inverter-serial OCR, and track the acceptance rate per DISCOM.

### What would have to be true
The next scheme phase (from April 2027) would keep volumes and add an enforced service-record or digital-passport rule that vendors must meet, and vendors would pay at least ₹999 a month for it.

**Must-have for the MVP:** an FQI defect-proof pack built from native-camera EXIF photos (no watermark overlays), with inverter-serial capture, the consumer undertaking and portal-named PDFs inside the 15-day clock, **measured by acceptance rate on real defects**.

---

## D. Society Khata: Maharashtra co-op housing society books under the 2026 Rules

**Score: 3/10. Veto: no (but it fails the "spend for the same job" test).**

### Competitors and failures the brief missed
- **Co-operative banks give society software away free in the target region:** Saraswat Bank's **Society Connekt** (billing and accounting for Mumbai and Pune societies: https://societyconnekt.saraswat.bank.in/billing-accounting ; https://societyconnekt.saraswat.bank.in/pricing) and **TJSB Society**, billed as "Free Accounting Software | Thane | Mumbai | Pune" (https://tjsbsociety.tjsb.bank.in/). Banks use it to win society deposits, so they will keep it free.
- **Vyapar** has a free co-op housing society billing tool with per-member ledgers, late-fee management and Tally import/export: https://api1.vyaparapp.in/free/small-business-accounting-software/cooperative-housing-society
- **ADDA already owns the accountant channel.** ADDA Books is an automated accounting service that "empowers accountants to onboard more housing societies", and ADDA has run an Accounting Service Partner programme since 2014 (https://cxotoday.com/media-coverage/addas-automated-accounting-service-adda-books-empowers-accountants-to-onboard-more-housing-societies-as-client/ ; https://ind.adda.io/adda-books). It is already blogging the 2026 Maharashtra rules (https://blog.ind.adda.io/?p=22568).
- Others: Hisab Kitab, which cites a Mumbai treasurer (https://hisabkitab.co/industries/cooperative-housing-society), MaintainEase (https://www.capterra.in/software/1100057/MaintainEase), MySocietyClub (https://mysocietyclub.com/housing-society-management-software), and MyGate's society ERP (https://mygate.in/society-erp/).
- **The rules aren't settled.** Draft model bye-laws went out for public comment only in Aug 2026 (https://www.moneylife.in/article/maharashtra-puts-draft-model-byelaws-for-housing-societies-up-for-public-comments-what-is-set-to-change/81379.html). My search could not confirm the 12% cap or the Form J and Y-6 details as notified (the brief's 12% figure traces to a draft).

### Top 3 kill risks
1. **Free tools in the exact segment.** The target is small, old, non-gated societies in MMR, Thane and Pune. They are served free by their own co-op bank (Saraswat, TJSB) and by Vyapar. MyGate's ₹173.5 Cr comes from gated complexes buying security, a different job and a different buyer.
   *Mitigation:* none for basic books. Only legal packs (Y-6 recovery) are a paid wedge, and they're episodic.
2. **The accountant channel is taken, and accountants may resist.** ADDA has partnered with society accountants for 12 years. Accountants who bill per society for Tally work lose hours to automation.
   *Mitigation:* the accountant plan (₹2,999 for 15 societies) has to beat ADDA's partner economics. That's unproven.
3. **The trigger is soft and still moving.** There is no penalty clock. The 12% cap *reduces* society income, so committees won't rush, and the bye-laws are still draft. Incumbents update within weeks of the final text.
   *Mitigation:* a free "12% recalculator" as lead generation. Incumbents can copy it in days.

### What would have to be true
At least 10 Mumbai, Thane or Pune society accountants would pay ₹2,999 a month instead of using ADDA's partner programme or bank-provided free software, and committees would pay ₹8 per flat when the bank's tool is free.

**Must-have for the MVP:** a court- and Registrar-ready **Y-6 recovery pack** (certified per-flat ledger recomputed under the notified interest rule, resolutions, notices) generated from a one-click import of Tally, Saraswat or TJSB data. It is the only output the free tools don't produce.

---

## E. Suchna: DPDP legacy-notice sender and consent ledger

**Score: 3/10. Veto: no.**

### Competitors and failures the brief missed
- **The exact feature already exists:** Leegality markets a **one-time (legacy) notice** product (https://www.leegality.com/consent-blog/one-time-notice), alongside its free 3,000 consents a month. consent.in (https://www.consent.in/blog/dpdps-silent-clause-one-time-notice-for-past-consents), Digio (https://www.digio.in/blog/legacy-notice-collecting-legacy-content-under-dpdpa/) and Watchdog Security's legacy-notice framework (https://watchdogsecurity.io/dpdp/legacy-data-notice) do the same.
- **Cheap or free DPDP platforms, at Suchna's price point or below:** Privacy Labs at **₹1,999 a month for 25,000 consent records** (https://www.capterra.com/p/10050501/Privacy-Labs/), NitiBharat from ₹1,499 with a free version (https://www.capterra.co.uk/software/1104961/NitiBharat-DPDP-Compliance-Platform), Privigo with a free version (https://www.capterra.in/software/1107458/privigo), DPDPA Shield (https://www.capterra.co.uk/software/1238842/DPDPA-Shield), Digital Anumati (https://toolradar.com/tools/digital-anumati), and **Complynz, backed by F4** (https://f4.fund/startups/complynz). Cross Identity gave its VISHWAAS AI platform away free to early adopters (https://www.tribuneindia.com/news/business/cross-identity-offers-vishwaas-ai-at-zero-cost-as-dpdp-readiness-lags-across-india-inc/).
- **Consent Manager registration opens from 13 Nov 2026** (https://mojoauth.com/blog/india-dpdp-consent-managers-november-2026.md). Registered, well-capitalised consent managers will offer the same notice-and-preference flows.

### Top 3 kill risks
1. **The delivery channel is legally constrained.** Commentary says a business **cannot start WhatsApp messages to existing customers on the basis of consent given for other channels**, and that separate WhatsApp opt-in is needed (Meta policy) (https://www.dpdpa.com/blogs/whatsapp_business_dpdpa_compliance_messaging_apps.html ; https://www.scconline.com/blog/post/2026/07/29/whatsapp-chatbot-opt-in-consent-dpdp-act-compliance/). SMS needs TRAI DLT templates, and one trade piece says promotional SMS to legacy databases now needs fresh consent (https://www.exchange4media.com/digital-news/dpdp-act-forcing-digital-marketing-reset-email-survives-pixels-die-and-sms-gets-reborn-149645.html). Mass legacy notices over WhatsApp risk number bans for the client.
   *Mitigation:* a channel-legal plan per record: email plus DLT service-implicit SMS, WhatsApp only where an opt-in exists, and a ledger that records why each channel was chosen.
2. **No hard date, and the law is still disputed.** "As soon as reasonably practicable", the Board still staffing up, and practitioners split on whether a notice suffices or fresh consent is needed (Leegality recommends fresh consent). Buyers will wait for May 2027 or the first penalty, and the revenue per record is one-time.
   *Mitigation:* none on timing. Sell to lenders and hospital chains that already face audit-driven deadlines.
3. **It's a feature in a crowded, free-tier market.** Legacy notice is one screen inside Leegality, Digio, Privy, Consently and a dozen ₹1,499–1,999 platforms. Notice-text liability sits with whoever drafts it.
   *Mitigation:* distribution through WhatsApp/SMS providers or DPDP law firms. That hands the margin to the channel.

### What would have to be true
At least 20 lenders, insurance brokers or hospital chains would pay ₹0.50 per record before May 2027 for a notice they could send through an existing consent platform, and the channel-legal plan would deliver more than 70% of notices without WhatsApp opt-in problems.

**Must-have for the MVP:** a **channel-legal sending engine**. For each record it picks email, DLT-registered service SMS, or WhatsApp only where opted in, and logs the legal basis, the notice version and delivery in a ledger that can be exported as Section 6(10) proof.

---

## Summary

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Theka Desk | 5 | no | Reusable contractor pack: one monthly upload, verified once, shared with every principal employer the contractor serves; per-site hold/release memo against gate headcount | Why would a plant pick this over eSparsh, Simpliance Vendor, VendorX or TeamLease, which already tie PF/ESI checks to invoices, and will contractors upload monthly? |
| B. Naya TDS Desk | 4 | no | One-click import from Saral/Gen/Winman plus Tally-to-new-code mapping that passes FVU 1.x first time on the firm's own last quarter | Will CA firms leave their TDS suite at renewal for a TDS-only cloud tool, when KDK's cloud already serves multi-TAN CAs and incumbents shipped the new forms? |
| C. Surya Seva Desk | 4 | no | FQI defect pack from native-camera EXIF photos (no overlays), inverter serial, undertaking and portal-named PDFs within 15 days, measured by acceptance rate | Will vendors pay for after-sale compliance after the March 2027 subsidy cliff, when the 5-year O&M duty is unpaid and unenforced? |
| D. Society Khata | 3 | no (fails the same-job spend test) | Registrar- and court-ready Y-6 recovery pack from a one-click import of Tally, Saraswat or TJSB data | Will small Mumbai, Thane and Pune societies pay ₹8 per flat when their co-op bank gives society accounting free and ADDA owns the accountant channel? |
| E. Suchna | 3 | no | Channel-legal sending engine (email, DLT service SMS, WhatsApp only with opt-in) with a ledger of legal basis per record | Can legacy notices be delivered at scale without breaching WhatsApp opt-in and DLT rules, and will anyone pay before May 2027 when Leegality already ships the feature? |

**Overall:** no cycle-4 idea survives the attack. The new spend test exposed the core problem: where spend for the same job is real (A, B), the job is already well served, and where it isn't served (C, D, E), the proof of spend is weak or the job is free. A is the least bad, and only if a contractor-side network gives it something incumbents sold per principal employer can't copy quickly.

---

## Round 2 — A2 and C2

**Method:** I read /Users/rajakumar/ventures/research/cycle4-pivot.md in full and ran 5 new searches: two for any contractor-side compliance passport or network in India, one for the global equivalent (Avetta, ISNetworld), and two for installer file-tracking tools. Same calibration as round 1: I credit only changes that fix a kill risk.

### A2. Theka Passport: one monthly compliance file per contractor, reused by every site it serves

**Score: 6/10 (round 1: 5). Veto: no.**

**Competitor check: is there a contractor-side passport in India already?** I found none.
- The tools I found are all site-centric: MyndSolution vendor compliance gates invoices until PF, ESI and LWF are verified (https://www.myndsolution.com/vendor-compliance/), AmpleTrails CLMS lets contractors upload ECR challans into one principal employer's portal (https://ampletrails.com/contract-labour-management-system), and EMSphere CLMS (https://www.emsphere.com/blog/contract-labour-management-system-india-compliance-guide/). They match the pivot's claim.
- **Two near-misses show how close the copy is:**
  - **Digiliance** gives contractors their own access, so challans "reach the principal employer site by site". It also sells **service providers a single login to manage compliance for multiple clients**, with data isolation (https://digiliance.in/ ; https://digiliance.in/compliance-management-software-for-service-provider?page=1061). That is the contractor half of the passport, already sold.
  - **TeamLease RegTech has publicly proposed standardised, digitally verified compliance credentials** issued by staffing partners in place of principal-employer audits (https://teamleaseregtech.com/blogs/200/the-power-of-employment-data-building-indias-employment-governance-stack). The largest incumbent is thinking about exactly this.
- **The model is proven abroad.** Avetta and ISNetworld run shared contractor profiles that many hiring clients view, and **both sides pay** (https://www.g2.com/compare/avetta-avetta-vs-isnetworld ; https://avetta.com/suppliers-contractors/products/company-prequalification). I found no India deployment for labour contractors. That validates the idea, and also shows funded players who could enter.

**Round-1 kill risks: answered or not**
1. *The exact workflow already ships:* **mostly answered.** The unit is now the contractor, shared across sites. Nobody in India sells that as a network today. It stays copyable: Digiliance's multi-client login plus TeamLease's credential idea is one product decision away.
2. *Verification needs portals we can't automate:* **not answered, and the pivot weakens it.** The contractor uploads the **ECR text file**, which is the contractor's own prepared file, not proof of payment, and is trivially editable. Payment proof is the TRRN or challan receipt, and edited PDF challans are a known fraud. Round 1's anchor, importing each principal employer's **free EPFO principal-employer view**, is no longer in the product list. EPFO and ESIC don't share logins, so the ESIC side stays document-only.
3. *Urgency depends on state capacity:* **partly answered.** OSH Code s.55(3) puts the wage liability on the principal employer under every state's rules, so the money at risk is real everywhere. Inspections and audits still set the buying moment.

**Kill risks left**
- **A two-sided cold start.** A passport only saves a contractor work if several of its clients are on the network. The principal employer pays and must adopt first, while contractors are free. Single-site contractors (unresolved in the pivot) get no benefit. Without density in one cluster, this is a site tool priced like one.
- **Verification can be gamed** unless each site's own EPFO principal-employer view is the cross-check (see risk 2).
- **Data-sharing law.** One contractor's worker data (UANs, wages) is seen by several principal employers. That needs strict per-site isolation, a clear fiduciary/processor chain under DPDP, and no leakage of a contractor's other clients to competing plants in the same cluster.

**What would have to be true (for 7 or higher)**
1. In one cluster, one PF/ESIC consultant serving 15+ plants signs, and **at least 30% of their contractors serve 2+ of those plants**.
2. For 3 months, at least 80% of contractors upload by the 8th.
3. At least one plant per quarter actually **holds** an invoice on the variance sheet. If nobody uses the hold, the product is a filing cabinet.
4. Verification ties each claim to the plant's own EPFO principal-employer data, not only to files the contractor supplies.

**Must-have for the MVP:** the shared monthly pack **verified against each site's own EPFO principal-employer view** (the site imports it each month, free) plus ESIC and bank proof, with strict per-site isolation of worker data. Build density in one cluster through one consultant before adding sites elsewhere.

---

### C2. Surya Seva: the rooftop installer's file desk, with every application, defect and visit on a clock

**Score: 4/10 (round 1: 4). Veto: no.**

**Competitor check: installer file-tracking tools.**
- **Solar Ladder** is India-built operations and CRM for installers: leads, proposals, project tracking, site surveys and O&M. It reportedly helps customers through **net-metering applications and the completion reports that trigger the subsidy transfer** (vendor-stated, via review: https://qbitsenergy.com/blog/solar-ladder-review/). That is the file-tracking job.
- **Arka360 has a dedicated PM Surya Ghar page** and a CRM add-on at ₹11,500 plus GST (https://arka360.com/in/suryaghar ; https://arka360.com/pricing-in). A review prices its India tiers at ₹46,000–1,00,000 a year (https://www.heavengreenenergy.com/blog/arka360-review).
- **Quickest** sells into the same installers with scheme quarterly reports and an "installer software stack" (https://quickestimate.co/blog/solar-installer-software-stack ; https://quickestimate.co/blog/pm-surya-ghar-second-quarter-report). Sunbase publishes a 2026 list of "best solar software for Indian EPCs" (https://www.sunbasedata.com/blog/best-solar-software-for-indian-epcs-in-2026).
- **The portal is absorbing the clock.** Reports say the national portal links to **80+ DISCOMs by API**, the net-metering agreement is signed digitally, and **feasibility is deemed or waived up to 10 kW**, which covers most homes (https://quickestimate.co/blog/pm-surya-ghar-application-process ; https://www.heavengreenenergy.com/blog/pm-suryaghar-updates ; https://zbotic.in/net-metering-application-process-india-state-wise-guide-2026/). Fewer stages need tracking, and the portal already shows them.

**Round-1 kill risks: answered or not**
1. *Subsidy cliff (March 2027), with an unpaid O&M duty as the only hedge:* **not answered.** Per-file pricing makes revenue shrink with volume instead of churning, but that is a revenue model, not a fix. Phase 2 is still "probably March", with a gap or extension undecided. Non-subsidy residential rooftop is a small share next to the scheme. Moving O&M to an add-on removes a bad core but leaves the core fully exposed to the cliff.
2. *The spend proof is for a different job:* **turned against the idea.** Solar Ladder and Arka360 show installers do pay for file and project tracking, so the job is real. It is also already sold, including to scheme installers specifically.
3. *Overlay-stamped photos get flagged; MNRE moves the goalposts:* **the photo half is answered.** In-app native capture only, server time and GPS, the consumer countersigning on their own phone. **The goalpost half is not:** the portal and DISCOM API integration and deemed feasibility are moving the clock inside the government system.

**Kill risks left**
- **A binary timing risk 4–5 months out.** If phase 2 starts late, new files and the FQI defect flow stop, and per-file revenue goes to near zero during the gap.
- **The core feature is narrow and copyable.** A defect-proof pack is a few weeks' work for Solar Ladder, Arka360 or Quickest, which already hold these installers' projects.
- **The new angle is real but small.** A dated log of DISCOM delays as evidence against "hoarding" deactivations (Aug 2026: 66 vendors) is the one thing I found nobody selling. It matters only to vendors facing deactivation.

**What would have to be true (for 7 or higher)**
1. Phase 2 (or an extension) is announced by March 2027 with no gap of more than about 2 months in new applications.
2. In-app defect packs are **accepted the first time on at least 90% of real FQI defects across 2+ DISCOMs**.
3. At least 100 installers pay ₹49 per file within 3 months, despite Solar Ladder, Arka360 and Quickest.
4. At least one deactivation or ranking appeal is won using the tool's DISCOM-delay log.

**Must-have for the MVP:** the in-app defect-proof pack (native capture, serial, consumer OTP countersign, portal-named PDFs) **plus the dated DISCOM-delay evidence log per file**, measured by first-time acceptance and by use in deactivation appeals. The rest of the file clock is already provided by the portal and the incumbents.

---

### Round 2 summary

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| A2. Theka Passport | 6 | no | Shared monthly pack verified against each site's own EPFO principal-employer view plus ESIC and bank proof, with per-site isolation; density in one cluster through one consultant | Will 30% or more of a consultant's contractors serve 2+ of its plants, and will plants actually hold invoices on the sheet, before Digiliance or TeamLease ship a contractor-side credential? |
| C2. Surya Seva | 4 | no | In-app defect-proof pack plus a dated DISCOM-delay evidence log per file, measured by first-time acceptance and appeal wins | Will phase 2 start without a gap, and will installers pay ₹49 per file when Solar Ladder and Arka360 already track scheme files and the portal links 80+ DISCOMs? |
