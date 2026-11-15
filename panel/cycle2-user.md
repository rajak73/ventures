# Cycle 2 panel review: the everyday user (panelist id: user)

Date: 2026-11-14. Input: `research/cycle2-shortlist.md` plus the source sections it names. I did not anchor on the researchers' rankings or on cycle 1.

**Lens:** for each idea I took two views:
- the **payer** (the professional who would buy it);
- the **end customer** (the business they serve).

Then I asked the same questions as before: would I understand it in 30 seconds, trust it, use it, pay the stated price, and tell others?

**Method and limits.**
- 12 web searches and 3 page fetches. One fetch was blocked (403); one found nothing extra.
- No forum or Reddit thread on these niches came up.
- User voices are therefore news quotes from officials and association heads, practitioner guides and official documents.
- Points marked **[persona]** are my judgement as the user, not sourced evidence.

---

## A. Import EPR Desk. Score **4/10**

**Who we are**
- **Payer:** a customs broker (CHA) at Nhava Sheva with 60 importer clients.
- **End customer:** a Mumbai trader importing kitchenware and toys in about 40 containers a year.

**The five tests**
- **Understand in 30 s:** yes. "It works out your plastic-packaging EPR from your bills of entry and makes the CPCB annual-return file."
- **Trust:** medium.
  - CPCB itself warns that it has appointed no consultants and that fake "EPR" callers are around ([TeamLease RegTech](https://teamleaseregtech.com/updates/article/39079/cpcb-warns-against-fraudulent-impersonators-and-fake-notices)).
  - So importers are wary of anyone selling EPR.
  - Via my own broker, trust is fine.
- **Use, broker:** he cares about **registration**, because a stuck container is blamed on him. Industry pieces say that when clearance is delayed, "Customs Broker is finally held responsible" ([Maritime News](https://maritimenews.in/challenges-faced-by-indias-freight-forwarders-custom-brokers/), [Logistics Insider](https://www.logisticsinsider.in/customs-brokers-challenges-future/); quote from one of these two).
  - Registration is a **one-time** hurdle, now eased: CBIC Instruction 15/2026 tells officers to accept one-year EPR certificates as one-time registration ([World Trade Scanner copy](https://worldtradescanner.com/15-CBIC%20Instruction-09.09.2026.htm), [TaxClue](https://www.taxclue.in/news/customs-to-accept-one-year-epr-certificates-of-plastic-packaging-importers-as-one-time)).
  - After that, nothing at the customs counter touches him.
- **Use, importer:** "mujhe bas maal clear chahiye" (I just want my goods cleared).
  - The annual return is not checked at customs, and its deadline slips nearly every year (FY 2025-26 moved to 31.12.2026: [TeamLease RegTech](https://teamleaseregtech.com/updates/article/59143/moefcc-issued-extension-in-timeline-for-filing-of-annual-returns-of-pw/)).
  - Doing it myself means entering plastic weights per SKU, which I don't know. [persona]
- **Pay:**
  - The importer will not pay ₹5,999–9,999 a year for software. He would pay a consultant ₹4,999 once to "file karo" (just file it) (IncorpX price in the brief).
  - The broker would pay ₹2,999 a month only if his importers pay him for an EPR service. Unproven. [persona]
- **Tell others:** no. Brokers compete for the same importers.

**What makes us say no**
- **Effort:** packaging-weight data the importer doesn't have.
- **Weak enforcement:** small EC, slipping deadlines, and customs checks only registration.
- **Price:** a yearly fee for a duty that feels optional.
- **Broker economics:** he refers registration work to a consultant today and may already earn a referral cut. [persona]

**Veto:** **No, but borderline.** Registration demand is real but one-time and served by consultants. Annual-return software has no forcing event for small importers today.

**Single MVP must-have:** **zero importer effort.**
- The obligation is computed from the bills of entry the broker already filed, using HS-code packaging-weight defaults.
- The output is a ready annual-return file the broker can resell as a ₹2–3k service.

**What would move my score**
- **Up:**
  - CPCB issuing compensation notices to *small importers* for missing returns.
  - Customs or ICEGATE starting to check return status.
  - 5 of 10 brokers saying they would resell it.
- **Down:**
  - Another deadline extension.
  - CPCB computing obligations itself from ICEGATE data.

---

## B. Niryat Ledger. Score **5/10**

**Who we are**
- **Payer:** a JNPT customs broker filing about 300 shipping bills a month for 40 small exporters.
- **End customer:** a Moradabad handicraft exporter with 8–10 shipments a month, paid through his own bank.

**The five tests**
- **Understand in 30 s:** yes. "Which export money is stuck (realisation, eBRC, IGST refund, RoDTEP) and why, per shipping bill."
- **Trust:** split.
  - The exporter will share shipping bills with his CHA, who already has them.
  - He will **not** easily share bank remittance (IRM/FIRA) data with his CHA. That belongs with his CA and bank. [persona]
- **Use:**
  - IGST-refund and RoDTEP follow-up already sit near the CHA, because shipping-bill errors are often his.
  - Practitioner guides call an invoice-number mismatch between the shipping bill and GSTR-1 "the most frequent — and often irrecoverable — mistake" ([Winvesta 2026 checklist](https://www.winvesta.in/blog/businesses/2026-gst-export-compliance-checklist-youre-getting-wrong)). They tell exporters to chase the CHA or shipping line when a bill is stuck ([Winvesta](https://www.winvesta.in/blog/businesses/igst-refund-stuck-after-export-heres-why-and-how-to-fix-it)).
  - Realisation, EDPMS and eBRC are bank and CA territory. The CHA doesn't do that work today. [persona]
- **Pay:**
  - The money at stake is large: IGST refunds and FEMA exposure. Exporters are asking for an amnesty on IGST-refund recovery notices (India Sea Trade News, 02.11.2026, in the brief).
  - An export-focused CA would pay ₹2,499 a month for 20 exporters if it saves refund work. A CHA would pay only if he can bill it as a new "post-shipment" service.
- **Tell others:** exporters share a good free tool in export-council WhatsApp groups. A free realisation-deadline checker could spread, since even big guides got the 1 Oct 2026 rule wrong (brief).

**What makes us say no**
- **Data effort:** uploading shipping bills, IRMs, eBRC sheets and GSTR-1 JSON every month. If it isn't one upload from files I already have, the ledger goes stale.
- **Free alternatives:**
  - AD banks already chase pending EDPMS entries, and RBI asked banks to resolve long-pending mismatches ([Star Group, citing 20 Jul 2026 media](https://stargroup.in/edpms--idpms-reconciliation-how-exporters-and-importers-can-clear-pending-entries-blog-details-50.html)).
  - The same source notes that a pending entry is often a matching issue, not a violation.
- **Wrong payer:** most of the value (bank-side closure) belongs to the CA, not the CHA.

**Veto:** **No.** There is a real money flow and a rule-change confusion window. The payer is unclear (CHA vs CA), not absent.

**Single MVP must-have:** one-upload ingestion with no retyping:
- the CHA software's shipping-bill export plus the exporter's AD-bank EDPMS-outstanding statement;
- the result is a per-exporter "money stuck" list: days left under the correct rule version, the IGST scroll error and the exact fix.

**What would move my score**
- **Up:**
  - 10 CHA or CA interviews where at least 5 already sell refund or realisation follow-up as a paid service.
  - One real month of a CHA's data producing alerts the CHA didn't know about.
- **Down:**
  - Banks or CHA software (CHA360, Live IMPEX) adding free ageing views.
  - Exporters refusing to share bank data.

---

## C. Form B Desk. Score **5/10**

**Who we are**
- **Payer:** a licensed fire agency owner in Thane with 4 technicians, about 80 buildings on AMC, refills and hydro tests.
- **End customer:** a housing-society secretary, a 66-year-old volunteer who reads Marathi and English.

**The five tests**
- **Understand in 30 s:** yes. "The whole Form B pack on the phone at the site (checklist, dated photos, both signatures, PDF), with a QR tag on every extinguisher."
- **Trust:** fine. It is his own record.
  - The official guidelines already allow digital signatures and a **barcode system**.
  - They require the Form B to carry the same digital signature as the agency's licence ([Directorate guidelines](https://mahafireservice.gov.in/circular/Guidelines%20to%20issue%20Form%20B.pdf)).
- **Use:** intense in January and July, light otherwise. The heavy pack (dual-signed test reports, dated photos, covering letter) is real work at a deadline.
- **Pay:**
  - ₹999 a month for something used twice a year feels wrong to a small tradesman. He thinks in per-building terms: ₹50–100 per Form B. [persona]
  - AMC itself sells at about ₹5,000 a year per building on seller listings (brief; unverified).
  - No evidence agencies pay for software. The one Indian review of a global inspection app calls it "nothing but a nuisance" (Capterra, in the brief).
- **Tell others:** agencies compete for societies. The secretary would only pass it on if the next agency is asked to keep the same record.

**Evidence from the field**
- **The market rewards the minimum.** Mumbai's Chief Fire Officer: "only 10 to 20% submit Form B" and "most of the housing societies do not bother to have fire audit done".
- **Inspections are weak.** The Fire Officers Association says senior officers avoid "stringent inspections", and the prevention cell "exists only on paper" ([Free Press Journal, 24 Oct 2025](https://www.freepressjournal.in/amp/mumbai/mumbais-fire-safety-system-in-shambles-prevention-cell-exists-only-on-paper-say-officers)).
- **Enforcement comes in waves:** about 2,700 notices in Mumbai ([Lokmat Times](https://www.lokmattimes.com/mumbai/mumbai-2700-buildings-served-notices-for-fire-safety-violations-a507/amp)).
- **The secretary** wants the cheapest valid Form B with least hassle. A digital pack matters to him only once a notice arrives. [persona]

**What makes us say no**
- **Price model:** monthly billing for a twice-yearly job.
- **Effort:** technicians on cheap phones, in basements without network. The app must work offline, in Marathi or Hindi.
- **Transparency cuts both ways:** geo-tagged, time-stamped evidence protects honest agencies, but makes "light" inspections harder. Some agencies won't want that trail. [persona; I found no reported racket in search]
- **Free generator trap:** if the pack generator is free, many agencies will never pay for the record.

**Veto:** **No.** A dated, twice-yearly legal duty plus an official list of 847 reachable agencies is a real channel. Willingness to pay is the open risk.

**Single MVP must-have:**
- An offline, Marathi- or Hindi-capable on-site checklist that produces the exact Form B pack (wording, dated photos, society OTP sign-off, DSC-ready PDF) in **15 minutes or less per building**.
- Priced **per Form B per cycle**, not monthly.

**What would move my score**
- **Up:**
  - At least 5 of 20 agencies pre-paying before the January 2027 cycle.
  - BMC or PMC online filing accepting the pack as is.
  - A fire officer or the FSAI chapter endorsing it.
- **Down:**
  - Agencies using the free generator and churning.
  - The Directorate launching its own e-Form B.
  - ADDA or NoBrokerHood adding a Form B flow.

---

## D. QPR Desk. Score **6/10**

**Who we are**
- **Payer:** a CA in Pune who prepares QPRs and signs Form 3 for 18 projects of small developers. Form 3 is the CA's certificate tying designated-account withdrawals to project cost.
- **End customer:** a developer with 2 projects and one accountant.

**The five tests**
- **Understand in 30 s:** yes. "Every client project's quarterly report and Form 1/2/3 sign-offs in one workspace, ready to type into MahaRERA."
- **Trust:** good. CAs already pay for professional software, and this holds no money.
  - But I sign Form 3 and carry the liability, so I will treat the reconciliation as a workbook I check, not an answer.
- **Use:** every quarter for every project, plus withdrawals. The deadline is real:
  - MahaRERA sent show-cause notices to **8,212 projects**, with threats of cancellation, frozen accounts and a ₹50,000 penalty.
  - The chairman said it "will not hesitate to cancel" ([Outlook Money, 4 May 2026](https://www.outlookmoney.com/invest/maharera-flags-8212-projects-for-missing-qpr-deadline-gives-regulatory-warning)).
- **Pay:** ₹399 per project per quarter is small next to what I bill the developer. Easy yes *if* it removes the chasing. [persona]
  - Comparable prices: ReraDesk asks ₹2,999 per QPR ([ReraDesk](https://reradesk.pages.dev/pricing), beta); service firms sell ₹14,999 a year packages (Patron, in the brief).
- **Tell others:** some. CA study circles and ICAI branches already run RERA sessions (e.g. [ICAI Navi Mumbai branch deck, May 2025](https://navimumbai.icai.org/resource/Image/24-05-2025_PPT_CA-Aditya-Zantye.pdf); [WIRC RERA material](https://old.wirc-icai.org/images/material/RERA.pdf)). Architects and engineers invited to sign see it too.

**What makes us say no**
- **Effort for others:**
  - My real pain is chasing the developer's accountant for bookings and receipts, and chasing the architect and engineer for Forms 1 and 2. [persona]
  - If they need a login, they won't use it, and I'm back on WhatsApp and email.
- **Value ceiling:**
  - There is no MahaRERA API, so portal typing stays manual.
  - The 8,212 non-filers are mostly developers who don't engage a professional at all. The tool makes existing filers faster; it doesn't reach the non-filers. [persona]
- **Clones:** ReraDesk already exists. My switching cost is low until my history lives in the tool.

**Veto:** **No.** It has a dated, recurring, enforced duty, and a professional payer who already bills for the work.

**Single MVP must-have:**
- A **no-login WhatsApp/web link** that collects the quarter's data from the developer's accountant and sign-offs from the architect and engineer.
- Designated-account reconciliation from the bank-statement CSV, which outputs the Form 3 figures and copy-paste portal fields.

**What would move my score**
- **Up:**
  - 10 Pune or Thane CAs with 10 or more projects each running the January 2027 QPR on it.
  - MahaRERA following through with actual suspensions for missed QPRs.
- **Down:**
  - CAs saying "Excel is enough".
  - MahaRERA adding an offline utility or bulk upload.
  - A clone price war.

---

## E. GMP Register. Score **3/10**

**Who we are**
- **Payer:** the owner of a small tablet and capsule plant in Baddi.
- **User:** his QA head, a 38-year-old M.Pharm with two QA executives.
- **Channel:** a GMP consultant who sells SOP sets.

**The five tests**
- **Understand in 30 s:** yes. "SOPs, training, deviations, CAPA and change control in one system with an audit trail, ready for the inspector."
- **Trust:** this is where it fails.
  - Revised Schedule M expects **validated computerised systems**. An unvalidated tool from an unknown vendor is itself an inspection finding. [persona, from the rule summary in the brief]
  - The QA head's career rides on the inspection. Paper plus a consultant's SOP set is the defensible choice he knows how to show an inspector.
  - He trusts names other plants have passed with (AmpleLogic, Caliber) or his consultant's paper. A solo founder with no pharma background is a no.
- **Use:** daily, *if* adopted. Adoption is the problem.
- **Pay:** the owner's money and attention are on capex and survival.
  - HDMA president Dr Rajesh Gupta: debt-ridden MSMEs are "struggling to raise funds" for upgrades.
  - Also from him: "None of the MSME pharmaceutical units is capable of converting the MSME structure of 10,000 sq ft area to 50,000 sq ft within a year, where the requisite investment is to the tune of Rs 5-6 crore."
  - He warned 4,000–5,000 units could shut ([Tribune](https://www.tribuneindia.com/news/himachal/schedule-m-norms-pharma-units-stare-at-deadline-crisis), [Tribune](https://www.tribuneindia.com/news/himachal/pharma-msmes-seek-2-yr-extension-to-meet-revised-schedule-m-norms)).
  - 144 units in the state had already closed ([Tribune](https://www.tribuneindia.com/news/himachal/unable-to-upgrade-144-pharma-units-in-state-close-operations-640531)).
  - Units in Kangra shut, blaming "inspector raj" and US-aligned norms ([Tribune](https://www.tribuneindia.com/news/himachal/nine-pharma-units-shut-ops-in-kangra-blame-inspector-raj-us-aligned-norms-for-closures)).
  - Gujarat's DMMA warns of the same burden ([Indian Pharma Post](https://www.indianpharmapost.com/policy/lite/dmma-warns-regulatory-burden-threatening-gujarats-pharma-msmes-17883)).
  - ₹7,999 a month plus ₹25,000 is "one more cost" to an owner in that mood. [persona]
- **Tell others:** QA heads talk to each other. But they recommend what passed an inspection, and this has no such story yet.

**What makes us say no**
- **Trust and validation:** no URS/IQ/OQ pack, no vendor audit, no reference plant.
- **Founder credibility:** no named pharma QA expert behind it.
- **Timing:** survival mode. Capex, not software, decides whether units pass.
- **Alternatives:** inspectors accept paper. Consultants' SOP sets are cheap and familiar.

**Veto:** **Yes (trust veto).** A small-plant QA head will not put the inspected system of record on an unvalidated product from an unknown solo vendor during the inspection wave.
- It can be lifted only by a named pharma-QA co-founder or advisor, a supplied validation pack and one reference plant that passed a state inspection on it.
- Those are not things the stated builder constraints provide.

**Single MVP must-have:** an **inspection-defensible validation pack** (URS/IQ/OQ, immutable audit trail, e-sign with re-authentication and reason), endorsed by a named QA expert, before any feature breadth.

**What would move my score**
- **Up:**
  - One reference plant passing a state inspection on it.
  - The RPTUAS upgrade subsidy covering software.
  - GMP consultants bundling it into their engagements.
- **Down:**
  - More closures.
  - Inspectors explicitly fine with paper.
  - An enterprise vendor launching an SME tier.

---

## Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Import EPR Desk | 4 | No (borderline: registration is one-time, the annual return has no forcing event for small importers) | Zero importer effort: obligation computed from the bills of entry the broker already filed, with HS-code packaging defaults, producing a return file the broker resells | Will anyone enforce the annual return on small importers, so that brokers can sell a return service? |
| B. Niryat Ledger | 5 | No | One-upload ingestion (CHA shipping-bill export plus the AD-bank EDPMS statement) giving a per-exporter "money stuck" list with days left and the exact fix | Who is the natural payer (CHA or export CA), and will exporters share bank remittance data with them? |
| C. Form B Desk | 5 | No | Offline Marathi/Hindi on-site checklist producing the exact Form B pack (photos, society OTP sign-off, DSC-ready PDF) in 15 minutes or less per building, priced per Form B per cycle | Will small agencies pay for a twice-a-year tool when the market rewards a minimal Form B? |
| D. QPR Desk | 6 | No | No-login link that collects quarterly data from the developer's accountant and Form 1/2 sign-offs, plus designated-account reconciliation giving Form 3 figures and portal fields | How many CAs or consultants handle 10 or more projects, and will they move clients' quarterly data out of Excel? |
| E. GMP Register | 3 | **Yes**: QA heads won't stake an inspection on an unvalidated system from an unknown solo vendor | Inspection-defensible validation pack and audit trail, endorsed by a named pharma-QA expert | Can a solo founder with no pharma background ever earn the QA head's trust during the inspection wave? |

**Overall view:** none of the five clears 7 from the user's chair.
- **D is closest:** a dated, enforced, recurring duty with a CA who already bills for the work, but it is easy to clone.
- **B and C** have real pain but an unclear payer (B) or an unproven willingness to pay (C).
- **A** lacks a forcing event for small importers.
- **E** fails on trust.

---

## Round 2 (pivot)

Input: `research/cycle2-pivot.md`. Same persona and lens as before. I scored each concept as written and gave no credit for changes that don't remove my objection. Unsourced points are marked **[persona]**.

**New checks (4 searches).**
- **D2 (RERA):**
  - MahaRERA Order 65A/2026 shut the legacy portal on 11 May 2026; MahaCRITI is now the only filing channel ([Mondaq](https://www.mondaq.com/india/real-estate/1789146/maharera-order-no-65a2026-decommissioning-the-legacy-portal-and-mandating-migration-to-mahacriti)).
  - WIRC material says "All Form 1 / 2 / 3 shall be furnished on every quarterly filing compliance" ([WIRC Feb 2022 update](https://old.wirc-icai.org/images/law-updates/Maha-Rera-Feb-2022.pdf), [WIRC deck](https://old.wirc-icai.org/images/material/Rera-Compliances-Builders-Parikshit.pdf); quote from one of these).
  - The withdrawal-certifying CA should not be the promoter's statutory auditor ([WIRC certifications deck](https://old.wirc-icai.org/images/material/Certifications-under-RERA-AZantye.pdf)).
  - No public Form 3 fee data exists.
- **B2 (exports):**
  - A 2026 EPCES discussion note says exporters "are left with outstanding EDPMS entries despite full realization of export proceeds", and asks RBI to cap bank charges for small exporters ([EPCES](https://epces.in/uploads/highlight/Disscusion%20Points%20from%20SEZEPC202606271782550766.pdf)).
  - FIEO has complained of "persistent inconsistencies in shipping bill realisation data across platforms - EDPMS, DGFT (ICEGATE), and banks" that lead to wrongly issued show-cause notices ([Outlook Business](https://www.outlookbusiness.com/economy-and-policy/fieo-seek-rbi-intervention-exporters-facing-challenges-from-high-tariffs-input-cost-inflation); article date not shown, attribution from the search summary).
  - Only the AD bank can close an EDPMS entry; an eBRC is not a closure instruction ([Position is Everything](https://www.positioniseverything.net/edpms-closure-vs-ebrc-differences-purposes-and-when-each-is-needed/), [Skydo](https://www.skydo.com/blog/documents-required-for-edpms-closure)).

### D2. RERA Desk for CA firms. Score **6/10** (round 1: 6)

**Pune CA view.** I certify Form 3 for 12 projects of five developers, with two article assistants (CA trainees on stipends).
- My round-1 must-have is fully in:
  - a no-login collection link for the accounts person, architect and engineer;
  - Form 3 working papers from the designated-account statement;
  - Form 1/2/3 consistency checks;
  - a field sheet for the MahaCRITI portal.
- The UDIN record and the independence block (no Form 3 and Form 5 by the same CA) are hygiene I would expect.
- **But the price went from ₹399 to ₹999 per project per quarter.**
  - For my 12 projects that is about ₹48,000 a year. My tax and audit software costs less than that for hundreds of clients. [persona]
  - The work it saves is article-assistant hours: roughly 2–3 hours per project per quarter, which costs me far less than ₹999. [persona]
  - Its real value to me is risk (my signature on Form 3) and capacity in the 20-day crunch, not labour.
  - At ₹999 I try the 2 free projects and stop.

**Developer's accounts person view.**
- She keeps the books in Tally. A link that makes her retype bookings and receipts into a form gets the Excel sent to the CA on WhatsApp instead. [persona]
- The link must **accept her Tally or Excel export as is**. The pivot says "collection link", not upload-what-you-have.

**Project architect view.**
- I sign Form 1 for about 30 projects across several CAs. Signing my own form with my own DSC inside a link is fine *if* it's as quick as my current PDF-and-email.
  - DSC signing in a browser needs a signer utility.
  - Aadhaar eSign costs per signature, and nobody says who pays. [persona]
- I need an "upload my signed PDF" fallback.
- A free "workspace" for me is not a pull. I don't run QPRs. A one-click Form 1 generator from my own site data would be. [persona]

**What improved (real fixes)**
- **The no-login, three-party collection** with each professional signing their own form, which was my main objection.
- **Targeting active, selling projects** removes my "the non-filers aren't your customers" mismatch. It's a narrower but honest segment.
- **Working papers and history** give the CA a reason to stay beyond one quarter.

**What is still wrong**
- **Price.** ₹999 per project per quarter is above the labour it replaces and above CA software anchors. This is a step backwards from round 1.
- **Data entry friction.** Collection doesn't yet accept Tally or Excel exports, or signed-PDF uploads.
- **Portal churn.** MahaCRITI is new. If it adds professional logins where each certifier uploads directly, the collection step shrinks to reconciliation only. Unverified.
- **Copying is easy.** The moat is still CA relationships plus working-paper history.
- **No CA has been asked yet.**

**Veto:** **No.** A dated, enforced quarterly duty, with a professional who already bills for it.

**One change that would raise it:**
- Price at **₹399–499 per active project per quarter** (or about ₹1,499 per project per year), with the firm's whole book free for the January 2027 QPR.
- Make the collection link accept Tally or Excel and signed PDFs.
- With 10 CAs running January 2027 on it, I'd go to 7.

### B2. Export Realisation Desk for export CA firms. Score **7/10** (round 1: 5)

**Tiruppur export CA view.** I have 25 garment-exporter clients. I do their GST (including LUT export refunds), RoDTEP/RoSCTL and some eBRC work, so I already get their bank statements and GSTR data each month. [persona]
- The payer change fixes my main round-1 objection. The CA already holds the bank remittance data and already bills for adjacent refund work.
- **The pain is voiced.**
  - Exporters stuck with "outstanding EDPMS entries despite full realization" (EPCES).
  - FIEO's "persistent inconsistencies" across EDPMS, DGFT and banks.
- A ledger across banks plus the GST side is exactly what one bank's own list can't show me.
- **Pay:** about ₹3,000 a month for 25 exporters (₹2,499 plus 5 × ₹99) is fine if I can bill a "realisation monitoring" line of ₹500–1,000 per exporter per month. I'd bill it to the 8–10 clients who have had a bank notice or a refund scare. [persona]

**Small exporter view.** I am a knitwear exporter with 6–10 shipments a month on one or two AD banks.
- "Bank ne bill open kyun dikhaya jab paisa aa gaya?" (why does the bank show the bill open when the money has come?) is my exact question. [persona]
- A monthly "money stuck" report from my own CA, plus a drafted ≤₹10 lakh declaration I just sign, is worth paying my CA a bit more for.
- Trust is fine, because it's my CA.

**What improved (real fixes)**
- **Right payer, holding the right data,** in a routine he already runs monthly.
- **My must-have is largely in:** zero-retyping import of the files the CA already gets, and a per-exporter "money stuck" list with the fix.
- **Liability is handled sensibly:**
  - no bill is marked realised without a linked remittance;
  - declarations stay in the exporter's name.
- **Customs brokers become referrers,** which is the role they'll actually play.

**What is still wrong**
- **One input isn't routine.**
  - The AD bank's EDPMS-outstanding statement doesn't routinely reach the CA; the exporter has to ask the bank or forward its emails. [persona]
  - Each AD bank (SBI, Canara, IOB, HDFC, ICICI…) uses a different format.
  - Without these the "open despite realised" view, the headline value, is guesswork.
- **Matching is hard.**
  - Short realisations from bank charges, part payments, buyer-name mismatches and one remittance covering several bills will break naive matching.
  - The pivot doesn't say how these are handled.
- **The tool can't close entries.** Only the bank closes EDPMS. The output must be the closure request the bank accepts, not just a report.
- **Willingness to pay and CA counts are unmeasured.** Rule churn is a running maintenance cost for a solo founder.

**Veto:** **No.** It is a monthly money flow, the payer already holds the data and bills for related work, and the pain is voiced by FIEO and EPCES.

**One change that would raise it:** make **"realised but still open in EDPMS" the headline output**, with:
- parsers for the top 5 AD banks' EDPMS-outstanding and IRM statements;
- explicit handling of bank-charge shortfalls and one-to-many remittances;
- a ready per-bank closure request pack (letter, IRM–shipping-bill mapping, documents list) that the exporter signs and the CA sends.

With 5 of 10 export CAs piloting it on real data, I'd go to 8.

### Round 2 table

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| D2. RERA Desk | 6 | No | No-login link that accepts the accounts person's Tally or Excel export and the architect's or engineer's own signed PDF or eSign, plus designated-account reconciliation giving Form 3 figures and MahaCRITI fields | Will Pune CAs prepay ₹999 per project per quarter when article staff do the same work cheaply, and will MahaCRITI's own professional uploads shrink the collection step? |
| B2. Export Realisation Desk | 7 | No | Zero-retyping import, including the top AD banks' EDPMS-outstanding and IRM statements, giving an "open despite realised" list with a bank-ready closure pack | How many export CA firms have 20 or more active exporter clients, and can they get each client's AD-bank EDPMS statement every month? |

**Round 2 view:**
- **B2 is the real improvement:** the right payer already holds the data, and the pain is voiced by FIEO and EPCES.
- **D2 adopted my must-have** but priced itself above the CA labour it saves, so it stays at 6.
