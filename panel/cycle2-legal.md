# Cycle 2 panel review: legal (Indian technology lawyer)

**Date:** 2026-11-14
**Lens:** can a solo founder with no licence run this legally, and what compliance is needed from day one?
**Method:** I read /Users/rajakumar/ventures/research/cycle2-shortlist.md and the legal parts of the three source reports. I then checked the rules that decide each idea: 10 searches plus primary fetches of the CBLR 2018 text, RBI's FEMA 2026 Regulations and the Maharashtra Fire Directorate's 2026 Form B circular (text extracted from the official PDF). Where I could not reach a primary text, the source is marked *(secondary)*. This is a screening opinion for go/no-go, not formal legal advice. I scored each idea on its own facts and did not look at cycle 1 or the researchers' rankings.

---

## 1. Rules that apply to all five

| Topic | Status (14 Nov 2026) | What it means here |
|---|---|---|
| **DPDP Act 2023 / Rules 2025** | Core duties (notice, consent, security, breach, retention) start **13 May 2027**. MeitY's proposal to compress the timeline to 12 months was not notified; only an Oct 2026 Removal of Difficulties Order was issued ([KS&K](https://ksandk.com/data-protection-and-data-privacy/dpdp-act-rules-2026-compliance-deadline/); [SS Rana](https://ssrana.in/articles/meity-plans-to-cut-short-dpdp-compliance-timeline-and-notify-cross-border-restrictions-for-sdfs/), secondary). Until then, **IT Act s.43A and the SPDI Rules 2011** apply. A sole proprietorship counts as a "body corporate", and bank-account details are sensitive data. | All five are B2B. **We are the processor; the professional or the business client is the fiduciary.** Each needs processor terms. Personal data shows up in proprietors' PAN and bank records (A, B), allottee names and payments (D), residents and technicians (C) and employees' training records (E). One useful point: **DPDP does not apply to data "made publicly available ... by any other person who is under an obligation under any law"** (s.3(c)(ii)). That covers the Fire Directorate's published agency list and MahaRERA's public project pages, though portal terms still apply. |
| **Statutory signatures** | Where a law requires a document to be "signed" or "digitally signed", **IT Act s.5 recognises only s.3A electronic signatures**: a DSC, or Aadhaar eSign through a CCA-licensed eSign Service Provider. An OTP click is valid assent for a contract (s.10A) but is **not a statutory signature**. | Decisive for C (the Form B site report must be "digitally signed" by both parties) and D (the Forms 1–3 certificates). It is an open question for E (GMP records). Cost: Aadhaar eSign through an ESP aggregator runs about ₹15–30 per signature. A Class-3 DSC is about ₹1–2k a year per signer, and the signer buys it. |
| **WhatsApp (Meta Business Messaging Policy, 23 Sep 2026)** | We may message a person only if that person gave **us** their number and opted in ([policy](https://whatsappbusiness.com/policy/)). | Alerts to the professional (broker, CA, agency) are fine once they opt in. **Alerts to their clients (importers, exporters, society committees, developers) need each client's own opt-in**: a single tap, or OTP at invitation. |
| **TRAI TCCCPR (Feb 2025 + Sep 2026 amendments)** | Promotional calls only from 140-series numbers. Telemarketing from ordinary 10-digit numbers is banned, and automated calls must be declared ([TRAI PR 11/2025](https://cms.trai.gov.in/sites/default/files/2025-02/PR_No.11of2025.pdf); [PolicyEdge](https://www.policyedge.in/p/trai-finalises-new-spam-rules-covering-ai-detection-robocalls-and-consumer-appeals)). | **Founder cold-calling 847 fire agencies or CHAs from a personal mobile is technically unsolicited commercial communication (UCC).** Sell through email, visits, association events and opt-in WhatsApp. India has no general email anti-spam statute. |
| **RBI** | A UPI link or QR that pays the professional's own VPA is not payment aggregation (RBI PA Directions 15 Sep 2025, paras 4(i), 4(j), 10(g): [RBI MD](https://rbi.org.in/SCRIPTs/BS_ViewMasDirections.aspx?id=12896)). **FEMA has no rule on where a software vendor stores export data.** RBI's 2018 payment-data localisation applies only to payment system operators. | Keep "client billing" UPI links pointed at the CHA's, CA's or agency's own VPA. Never collect into our account. |
| **GST on our fees** | 18% on SaaS. The ₹20 lakh threshold applies, and inter-state service suppliers below it are exempt (Notif. 10/2017-IT, [TaxHeal](https://taxheal.com/notification-no-102017-integrated-tax.html), secondary). | **All five are B2B, so register from day one.** Clients want GST invoices for input tax credit (ITC), and resellers need them. A CA for returns costs about ₹1.5–2.5k a month. Revenue share paid to CHAs or consultants is their supply to us, invoiced with GST. |
| **ICAI Code (CAs as resellers)** | A CA in practice may not take a share or commission from non-members, or run another business, without Council permission. These are the Chartered Accountants Act First Schedule, Part I clauses; I did not re-check them this cycle. | Selling **to** CAs as a practice tool is fine (B, D). Paying CAs a **revenue share** or having them **resell a white-label** product is a structure to vet (A, B). |
| **CERT-In Directions 2022** | 6-hour incident reporting; logs kept for 180 days in India. | Applies to all five. Hosting in India is simplest. |

**Baseline launch kit (any idea): one-time about ₹40–80k, then about ₹4–8k/month.**
- Pvt Ltd company: SPICe+ ₹8–15k, plus ₹25–50k a year in compliance.
- A lawyer to draft the ToS, privacy notice and processor terms: ₹15–40k.
- Trademark filing: ₹4,500 per class.
- Professional indemnity / E&O and cyber insurance once revenue starts: ₹20–60k a year.
- GST registration.
- A named grievance contact.

---

## 2. Idea by idea

### A. Import EPR Desk (plastic, e-waste and battery EPR for small importers, through customs brokers). **Score 8/10, no veto**

**Is any of this regulated practice?** No.
- Computing EPR obligations and preparing Common EPR Portal files is unlicensed consultancy. Hundreds of consultants do it, and none of the sources shows a licence requirement (secondary).
- The importer (the PIBO) files from its own portal login, and the return goes in Forms IV and VI ([TaxTMI](https://www.taxtmi.com/article/detailed?id=14731), secondary).
- **CBLR 2018 is not engaged by us.** A "customs broker" is a person licensed "to act as an agent ... in transaction of any business relating to ... import or export of goods at any Customs Station" (reg 2(1)(d), 3), and we transact nothing with customs ([CBLR text](https://worldtradescanner.com/41-Cus(NT)-14.05.2018.htm)).

**How CBLR touches the broker who uses us:**
- **Reg 10(e)** (due diligence on the correctness of information given to the client) and **10(n)** (verify the client using "reliable, independent, authentic documents"): a broker cannot rely on our "registered" badge. It must rest on the CPCB portal record.
- **Reg 10(a)** (written authorisation from each client): it is the broker's job to have authority to share BoE data with us. We need a processor clause.
- **Reg 10(k)/(p)** (itemised records kept at least 5 years and produced to officers): if brokers keep records in our tool, we owe them a 5-year retention and export guarantee.
- **Reg 1(4)** (a licence cannot be sold or transferred): white-label resale by the broker is fine, since only software changes hands.

**Blockers:** none.

**Compliance at launch (about ₹25–40k on top of the baseline):**
1. **Never render, re-type or "format" an EPR registration certificate.** The backdrop is 6–7 lakh fake certificates and customs clearance that now depends on verifying registration (CBIC Instruction 15/2026, as cited by the researchers). A neat PDF of ours shown at the customs counter could be mistaken for, or misused as, a forged document (BNS forgery provisions).
   - Store the CPCB-issued file unchanged, with a hash, alongside a portal verification link and the date it was checked.
   - Label everything we generate: "working paper, not a government certificate".
2. **No certificate brokering.** Trading belongs on CPCB's platform among registered entities. Acting as an intermediary off-platform invites PRO and fraud questions. The researchers already exclude this: keep it out.
3. Computation disclaimers. Show the gazette table version (Schedule II category targets) and the rule date on every computed obligation. Cap liability at fees paid, which is enforceable B2B.
4. Processor terms with brokers and importers. Mark BoE data confidential (pricing and suppliers are commercially sensitive).
5. Broker revenue share (25%): invoice it as the broker's service, with GST. If CA firms join the channel, sell them a tool rather than a commission.

**Residual risk:**
- A wrong category split leads to environmental compensation (EC) or a show-cause notice, and the importer blames us. Commercial, and contained by the cap.
- Some sources say a Registered Environment Auditor must verify certificates and recycling data ([SS Rana overview](https://ssrana.in/?p=45597); secondary, unverified). We cannot supply that.
- Rules change often, so the version tags must be maintained.

**Veto:** No.

**Must-have legal feature:** **Registration proof shown only as the untouched CPCB-issued document plus a live portal-verification link and check date. Every generated sheet is watermarked "working paper, not a government certificate".**

---

### B. Niryat Ledger (shipment-to-money desk for CHAs and export CA firms). **Score 8/10, no veto**

**The rule, checked at the primary source:** FEMA (Export and Import of Goods and Services) Regulations 2026, FEMA 23(R)/2026-RB, in force from 1 Oct 2026, amended 22/24 Sep 2026 ([RBI](https://www.rbi.org.in/Scripts/BS_FemaNotifications.aspx?Id=13277)).
- The realisation period is **9 months** from shipment, or **12 months** for INR exports (reg 5).
- An EDPMS entry of **up to ₹10 lakh may be closed "based on a declaration from the exporter"**, either per bill or **"submitted by an exporter to the Authorised Dealer on a quarterly basis for bulk closure"** (reg 4(2) proviso).
- The researchers' claims hold.

**Is any of this regulated practice?** No.
- The declaration is the **exporter's** statement to its AD bank.
- eBRC self-certification is the exporter's, made with its own DSC on DGFT.
- Representing exporters before customs needs a CBLR licence and before GST authorities needs an authorised representative (CGST s.116), but **we represent no one; we track and prepare sheets.**
- Post-shipment tracking is not "customs business", so it sits outside CBLR and does not burden the CHA's licence.
- **FEMA data handling:** no FEMA or RBI rule restricts a non-PSO vendor from storing shipping-bill, IRM or EDPMS extracts. The data is uploaded by the CHA or exporter, with us as processor. Bank details of sole proprietors count as SPDI financial information, so they need written consent until May 2027.
- **GSTN data:** importing GSTR-1 JSON that the user exported needs no GST Suvidha Provider (GSP) status. Pulling GSTN APIs directly would need a GSP or ASP arrangement. Uploads only in v1.
- **ICEGATE:** there is no third-party API; uploads and exports only, with no credential use.

**Blockers:** none.

**Compliance at launch (about ₹25–40k on top of the baseline):**
1. **False-declaration guard.** The quarterly bulk EDPMS declaration and the eBRC mapping sheet are statements by the exporter that money was realised. A wrong IRM↔SB "match suggestion" turned into a declaration is a FEMA contravention by the exporter (s.13 penalty up to 3× the export value) and invites a claim against us.
   - Auto-matches must stay as suggestions until the exporter confirms them.
   - Every declared line must carry the matched IRM/FIRA reference.
   - The declaration is generated in the exporter's name, for the exporter's signature.
2. **Rule-version engine with dated citations.** The 9→15→9-month churn is the selling point. Each deadline shown must name the regulation version applied, with a "confirm with your AD bank" note.
3. **CHA-branded reports** carry "prepared using <product>; not a bank or RBI record".
4. **Alerts to exporters only after each exporter opts in.** The CHA's own opt-in does not cover its clients.
5. **CA firms:** sell to them as a practice tool. A white-label resale or revenue share needs an ICAI Code check.

**Residual risk:**
- A stale ledger (missed uploads) leads to a missed day-270 alert, and the exporter loses an IGST refund under Rule 96B. Commercial, and contained by the cap plus a "data as of" stamp.
- AD banks reject a bulk-declaration format. Use the bank's template.

**Veto:** No.

**Must-have legal feature:** **The exporter confirms every match.** No shipping bill appears as "realised" in an EDPMS declaration or eBRC sheet unless it is linked to a specific IRM/FIRA. The declaration is generated in the exporter's name, for the exporter's own signature.

---

### C. Form B Desk (fire-safety records for Maharashtra's licensed agencies). **Score 7/10, no veto**

**The rule, checked at the primary source:** the Directorate's circular *"Guidelines to be adopted for submission of Form B under Fire Rule, 2009"* (No. MFS-2026, Annexure A) ([official PDF](https://mahafireservice.gov.in/circular/Guidelines%20to%20issue%20Form%20B.pdf); text extracted from the PDF). Its key lines:
- the **site-inspection report must be "duly digitally signed by representative of both the parties"**;
- service and test reports must be "signed by both the parties ... on the day of testing";
- owner and fire officers must check that the **Form B "has same digital signature as that on the license issued by the Director"**;
- "**logo of Maharashtra Fire Service shall not be used**";
- "**There should not be any addition or deletion of any word(s) as given in the Form B**";
- the agency "**may also use the Barcode system**", so QR tags are expressly contemplated;
- the owner's covering letter accepts "**criminal action under the Section 36**" for wrong information.

The 2025 rule amendment says Form A/B/B-1 must be issued under the signature of a person with the rule-12 qualifications ([MFS Act & Rules 2025](https://mahafireservice.gov.in/directorate/fire-act/2025/Act%20to%20Rules%20(Amended)%20English.pdf), via search summary).

**Who may sign Form B?** Only the **licensed agency**, through its qualified signatory and with the **DSC registered on its licence**. We can never sign, and must not make it easy for anyone else to sign.

**Blockers (design-level, not licence-level):**
1. **Signatures.** The plan's "society signs on screen with OTP" does **not** meet "digitally signed" for the site-inspection report.
   - Use **Aadhaar eSign through a licensed ESP** for the society's representative, or a DSC.
   - The agency's Form B must carry its **licence DSC**. An export-sign-upload flow with a check that the certificate matches the licence works.
2. **Fabrication risk.** The free lead magnet ("Build your January Form B pack in 10 minutes") produces the paper without the test. False Form B information carries criminal exposure (s.36) for the owner and licence action for the agency.
   - A tool that fills in the wording, appendices and covering letter while skipping the dated photos and day-of-test signatures is a fabrication aid.
   - It risks the Directorate's displeasure toward the product, and in an extreme case abetment questions.
3. **Form B wording must stay verbatim** (no additions or deletions), with no MFS logo. Use the agency's own letterhead only.

**Compliance at launch (about ₹40–70k on top of the baseline, including ESP integration):**
- Licence-validity and licence-class check (hydrant/sprinkler, detection/alarm, passive) before a system's appendix can be issued. The guidelines accept Form B only up to 3 months past licence expiry.
- Tamper-evident evidence: server time-stamps, GPS, photos captured in the app (no gallery uploads for test photos), and hash-chained records.
- **Public QR page shows only what a signed service record states**, with its date and the agency name. No residents' data. A "status as recorded by <agency> on <date>" disclaimer.
- Processor terms with agencies.
- Technician location tracking only during jobs, with notice (employee data).
- Mock-drill attendance: names only, deleted after the cycle.
- Outreach: email the published list. DPDP's public-data exemption applies, but do not cold-call from a 10-digit number and do not WhatsApp before opt-in.
- Defect invoices paid to the agency's own UPI ID.

**Residual risk:**
- A fire in a building whose Form B was produced on our platform. Our records will be evidence. That cuts both ways, but it is better than paper.
- The Directorate changes the format or builds its own e-Form B.
- A single-state rule base.

**Veto:** No.

**Must-have legal feature:** **Evidence-first issuance.** Form B cannot be generated until the day-of-test photos (in-app, time-stamped, geo-tagged) and both parties' signatures are captured: the agency's licence DSC plus the society's Aadhaar eSign or DSC. The Form B text is locked verbatim, with no MFS logo.

---

### D. QPR Desk (RERA quarterly-report desk for CA firms, Maharashtra first). **Score 7/10, no veto**

**RERA Form 3 certification:**
- Every withdrawal from the 70% designated account needs the architect's Form 1, the engineer's Form 2 and **the CA's Form 3** (TaxGuru, 22 Jun 2026, per the researchers).
- MahaRERA requires the **Form 3 CA to be different from the CA who issues Form 5** (the annual audit) ([TaxGuru](https://taxguru.in/?p=665211); WIRC-ICAI material, secondary).
- MahaRERA has already **issued show-cause notices to CAs after UDIN mismatches exposed one CA signing both forms** (May 2023) ([CAalley](https://caalley.com/new-update/indian-news-listings/maharera-issues-show-cause-notice-to-chartered-accountants)).
- Whether only "MahaRERA-registered" CAs may sign, and whether UDIN is formally mandatory on Form 3, I could **not** confirm from a primary source (Bajaj explainer, secondary). The 2023 notices show MahaRERA reads UDINs.

**Is it regulated practice?**
- We do not certify; the CA, architect and engineer do. Software that collects data and routes it for their signature is not practice of chartered accountancy (CA Act s.24 bars non-members from *practising*, meaning signing or certifying).
- A RERA compliance consultant needs no RERA registration; only real-estate agents do (s.9).
- QPR portal entry stays the promoter's job, using its own login.

**Blockers:** none. Design constraints:
1. **Each professional must own their certificate.** Prefilling a Form 3 that the CA merely clicks through is the rubber-stamping MahaRERA prosecutes. The CA's figures must come from the CA's own reconciliation inside the tool, signed with the CA's **DSC or eSign plus UDIN**. Architect and engineer likewise, with their DSC or eSign and registration numbers.
2. **Independence checks.** Flag where the Form 3 CA is also the project's Form 5 CA or the statutory auditor. That is exactly what the May 2023 notices targeted, and the tool can enforce it.
3. **Allottee data.** Booking registers and bank statements carry homebuyers' names, phone numbers and payments: personal data, with financial information treated as SPDI. We are the developer's processor; minimise to what the QPR needs.

**Compliance at launch (about ₹40–60k on top of the baseline, including eSign and DSC flows):**
- Processor terms with CA firms and developers.
- UDIN field required before a Form 3 is marked final.
- Version history and an audit log per quarter. That is the evidence a CA needs if MahaRERA reopens a quarter.
- **Do not scrape MahaRERA pages** to find CAs until MahaRERA's site terms are checked. DPDP's public-data exemption does not cure a breach of the portal's terms or IT Act s.43.
- Client billing to the CA firm's own UPI ID.

**Residual risk:**
- A false Form 3 leads to MahaRERA or ICAI action against the CA, and we are named in a dispute. Contain it with the cap, audit logs and the independence flag.
- MahaRERA format changes.
- Multi-state rules later.

**Veto:** No.

**Must-have legal feature:** **The certificate stays the professional's own.** Forms 1–3 become final only when each professional signs with their own DSC or Aadhaar eSign; for the CA that includes the UDIN. An automatic independence check blocks the same CA signing both Form 3 and Form 5.

---

### E. GMP Register (revised Schedule M quality records for MSME drug makers). **Score 5/10, no veto**

**The rule:**
- Revised Schedule M was notified 28 Dec 2023 (G.S.R. 922(E)). It contains **separate provisions on computerised systems requiring "sufficient controls to prevent unauthorized access or changes to data"** ([JSA Prism, Jan 2024](https://www.jsalaw.com/wp-content/uploads/2024/01/JSA-Prism-Healthcare-January-2024-Schedule-M.Final_.pdf), secondary). Secondary sources describe audit trails, validation and data-integrity duties in the PIC/S Annex 11 mould.
- I could not retrieve the gazette text of the computerised-systems or e-signature clause. Vendor claims of "21 CFR Part 11-aligned e-signatures" are **unverified**, since Part 11 is a US rule.
- The MSME deadline of 31 Dec 2025 has passed, and inspections are active (per the researchers).

**Is any licence needed?** No. A quality-records system is not a drug, a medical device or a CDSCO-licensed activity. But:

**Blockers (liability, not licence):**
1. **We become part of a regulated system.** Under an Annex-11-style regime, the **manufacturer must validate the system and qualify its supplier**. Expect vendor audits, a written supplier agreement, and duties to support validation and change control and to give inspectors read access.
   - If an audit trail can be edited, records are lost, or the system is down during an inspection, the customer faces a **stop-production order or licence suspension**. That damages claim will be far larger than ₹8k a month.
2. **E-signature legal basis.** The Drugs Rules require many records to be "signed". A password-plus-reason e-signature is GMP-standard, but whether it satisfies **IT Act s.5** without a Second-Schedule signature is unsettled. Offer Aadhaar eSign or DSC for release-critical signatures (batch release, PQR approval).
3. **Domain competence and marketing.** A founder with no QA background selling "inspection-ready" SOP templates risks misrepresentation (CPA unfair trade practice does not apply B2B, but contract and tort claims do).
   - **Never claim "Schedule M compliant" or "CDSCO approved".**
   - SOP content must come from, and be signed off by, a qualified QA advisor or the client's consultant.

**Compliance at launch (about ₹2–4 lakh one-time; insurance ₹50k–1.5 lakh a year):**
- A computerised-system validation (CSV) documentation pack: URS, risk assessment, IQ/OQ scripts, traceability matrix, release notes. Have a CSV consultant review it (₹1–3 lakh).
- Supplier agreement with customers: SLA, change notification, an audit-access clause, data ownership and exit (full export in readable format), retention for the customers' record periods, backups with restore tests.
- India hosting. Record time from a reliable server clock (NTP).
- Append-only audit trail (who, what, when, old and new values, reason).
- Unique user IDs; no shared logins.
- Professional indemnity / E&O cover. Contractual cap at 12 months' fees, with carve-outs drafted carefully.
- Employee personal data (training matrix) under processor terms.

**Residual risk:** this is the highest of the five.
- A data-integrity finding traced to our software.
- A long-tail evidential burden: records must survive for years after a customer churns.
- Inspector distrust of an unknown vendor.

**Veto:** **No.** No licence is needed, and the liability is containable with a validation pack, insurance and caps. I would not launch it without a qualified QA advisor contracted before the first sale.

**Must-have legal feature:** **An append-only, validated audit trail and e-signature design (unique ID, re-authentication, reason, time-stamp, permanently linked to the record), shipped with a vendor validation pack.** Marketing says "supports your Schedule M records", never "makes you compliant".

---

## 3. Notes on the researchers' claims
- **B:** the FEMA claims check out at the RBI primary text (9 and 12 months; quarterly bulk declaration of ₹10 lakh and under, filed with the AD bank). The researchers' line "the licence stays with the customer" is correct, and the right framing.
- **C:** the guidelines **do** invite barcodes and digital signatures. But the plan's "society signs with OTP" falls short of "digitally signed", and the free "pack in 10 minutes" magnet is the riskiest piece of the whole idea.
- **D:** "CAs carry the certification liability" is true. MahaRERA has already caught CAs through UDINs, so the tool should enforce independence rather than ignore it.
- **E:** "validation/data-integrity expectations" understates the risk. The vendor becomes a qualified supplier inside a licensed manufacturer's quality system.
- **A:** "keep registration proof in the form customs checks" must not mean re-creating certificates.

---

## 4. Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Import EPR Desk | 8 | No | Registration proof only as the untouched CPCB-issued file plus a live portal-verification link; all generated sheets watermarked "working paper, not a government certificate"; no certificate brokering | What exactly customs accepts as "verification of EPR registration" under CBIC Instruction 15/2026 (portal lookup or a document)? And does a small importer's return need Registered Environment Auditor verification (unverified)? |
| B. Niryat Ledger | 8 | No | The exporter confirms every match: no bill is declared "realised" in the quarterly EDPMS declaration or eBRC sheet without a linked IRM/FIRA; the declaration is generated in the exporter's name, for the exporter's signature | Will CHAs and CA firms accept a fees-capped liability when a declaration prepared from our matching proves false (FEMA s.13, up to 3×)? And can CA firms resell or take a share under the ICAI Code? |
| C. Form B Desk | 7 | No | Evidence-first issuance: no Form B until in-app day-of-test photos plus the agency's licence DSC and the society's Aadhaar eSign or DSC are captured; verbatim Form B text, no MFS logo | Will local fire offices accept an Aadhaar eSign from the society for the "digitally signed" site report, and will the Directorate tolerate a third-party e-Form B pack, or build its own? |
| D. QPR Desk | 7 | No | Each professional signs their own Form 1/2/3 with DSC or eSign (UDIN for the CA), with an automatic block on the same CA signing Forms 3 and 5 | Must Form 3 be signed by a MahaRERA-registered CA, and is UDIN formally mandatory (secondary sources conflict)? And do MahaRERA's site terms permit collecting public project documents? |
| E. GMP Register | 5 | No | Append-only validated audit trail plus e-signatures (unique ID, re-auth, reason, time-stamp, linked to record), shipped with a vendor validation pack; never claim "Schedule M compliant" | What do the gazetted revised-Schedule-M computerised-system clauses require of e-signatures? Is a password-plus-reason signature enough under IT Act s.5, and will inspectors accept a small vendor's SaaS as a validated system? |

**Overall view:** none of the five needs a licence. **A and B are legally cleanest**: the professional keeps the licence, and we only track and prepare. **C and D are clean only if the certificate stays the licensed professional's own**, signed with a real DSC or eSign and backed by evidence. **E** carries supplier-of-a-regulated-system liability and needs QA and validation investment before the first sale.

---

## Round 2 (pivot)

**Read:** /Users/rajakumar/ventures/research/cycle2-pivot.md. Same persona and lens. I made 3 new searches: ICAI's UDIN rules, the CCA eSign rules for Application Service Providers (ASPs), and MahaRERA's rules on separating the Form 3 and Form 5 CAs. I give credit only where a change actually removes a legal objection.

### D2. RERA Desk (quarterly-compliance practice tool for CA firms). **Score 8/10 (up from 7), no veto**

**What improved (legally):**
- My round-1 must-have is built in. **Each professional signs only their own Form 1, 2 or 3 with their own DSC or Aadhaar eSign; we never sign; upload-only to MahaCRITI.** That removes the rubber-stamp and unauthorised-signing risk that drove the score down, so it is a real fix.
- The **Form 3 / Form 5 block** targets exactly what MahaRERA has enforced. The MahaRERA (General) Regulations 2017 as amended in 2021 require the Form 3 CA to be a **different entity** from the promoter's statutory auditor, and the Form 5 annual auditor to be a **separate legal entity** from the Form 3 CA. MahaRERA issued show-cause notices in May 2023 when one CA signed both, caught through UDINs ([StudyCafe](https://studycafe.in/?p=217778); [WIRC-ICAI booklet](https://old.wirc-icai.org/images/material/Form-5-under-RERA-NS.pdf), secondary).
- Targeting only active projects does not change the legal score.

**What is still wrong (all fixable in design):**

1. **eSign and DSC inside a no-login link.**
   - **A no-login link is legally workable for eSign.** Identity comes from the eSign itself (an Aadhaar OTP through a licensed ESP, a Second-Schedule technique under IT Act s.3A, recognised by s.5), not from our login.
   - **We become an eSign Application Service Provider (ASP)** if we integrate eSign directly. ASPs onboard with an ESP under the CCA guidelines, sign an agreement with the ESP, indemnify the ESP and the certifying authority, archive logs, and undergo CCA-mandated audits ([CCA eSign integration guidelines](https://cca.gov.in/sites/files/pdf/guidelines/CCA-ESAIG.pdf); [CCA ESP empanelment](https://www.cca.gov.in/sites/files/pdf/esign/CCA-ESP.pdf); [CyberSigma summary](https://www.cybersigmacs.com/knowledge-center/cca-esign-audit/), secondary).
   - **For a solo founder, integrate through an existing ASP or aggregator** (Leegality, Digio, SignDesk, eMudhra) so that the onboarding, logs and audits sit with them. Budget ₹15–30 per signature.
   - **The real gap is signer binding.** A bearer link lets a developer's staff member eSign the "architect's" Form 1 with their own Aadhaar. The signature would be valid, but it would be the wrong person's.
   - Fix: send the link only to the professional's verified contact; gate it with OTP and an expiry; **accept the signature only if the eSign or DSC certificate name matches the registered architect (Council of Architecture number), engineer or CA (ICAI membership number)**; and **lock the PDF hash** so nothing changes after signing.
   - DSC signing in a browser needs a local signer utility, or a "download, sign, upload" flow with a certificate check.
   - Aadhaar eSign works only for Aadhaar holders, so keep DSC as the alternative.
2. **The UDIN rules.** UDIN has been mandatory for **all certificates since 1 Feb 2019**. Practising CAs generate it themselves on the ICAI UDIN portal, and third parties may verify it without registering ([ICAI](https://icai.org/post/15371); [UDIN FAQs](https://www.udin.icai.org/pdf/FAQs%20on%20UDIN%20(5th%20Edition).pdf)).
   - The tool must **record** the UDIN and **verify** it on udin.icai.org, ideally by matching the certificate type, date and figures.
   - It must **never generate a UDIN or log in to the UDIN portal** for the CA.
   - Using third-party tools for certification work is not prohibited; ICAI itself showcases a certificate-lifecycle tool ([ICAI AI use case](https://ai.icai.org/usecases_details.php?id=186)). But the CA must perform and document the work.
   - **Our reconciliation is the CA's working paper.** It belongs to the CA, must be retained for ICAI's documentation period (SQC 1 sets at least 7 years; not re-checked), and is covered by the CA's duty of confidentiality to the client.
   - So we need full export, 7-year retention and processor terms in which we claim no rights over client data.
3. **The independence check can only see what it knows.** It must work at **firm or entity level**, not by individual CA, so another partner of the same firm also counts as a conflict.
   - It must also cover the **statutory auditor** as well as Form 5.
   - It needs a CA declaration ("my firm is not the promoter's statutory or annual auditor"), because Form 5 may be signed outside our tool.
   - Present it as a warning plus a declaration, not a guarantee.
4. **No-login data collection from the developer.** Bank statements and booking registers carry homebuyers' names and payments: personal data, with bank details counting as SPDI financial information until May 2027.
   - The link must be expiring and OTP-gated, collect only the fields the QPR needs, and use processor terms with the CA firm (as fiduciary).
   - Nothing goes by WhatsApp unless the recipient has opted in.
5. **A liability cap binds only the CA firm.** A developer or homebuyer who relies on a wrong reconciliation can sue in tort outside the contract. Add short end-user terms in each signer and developer link (no reliance; the professional's own certificate). Carry PI insurance.

**Veto:** No.

**The one change that would raise it to 9:** **signer-bound certificate links.** The link goes to the professional's verified contact with OTP and an expiry, signing goes through an aggregator ASP, the eSign or DSC name must match the CoA, ICAI or engineer registration, and the hash is locked after signing.

### B2. Export Realisation Desk (for export CA firms; CHAs refer). **Score 8/10 (unchanged), no veto**

**What improved (legally):**
- **The payer is now the CA firm using the desk as its own practice tool.** That removes my round-1 ICAI concern, which was CAs *reselling* a white-label product or taking a revenue share. CHAs become a referral channel, and CBLR 2018 has no fee-sharing bar, so a CHA referral fee is fine as long as no client data passes without the client's authorisation.
- My must-haves are adopted: no bill is marked "realised" without a linked bank remittance (IRM/FIRA); the declaration is drafted in the exporter's name for the exporter to sign; alerts go only to exporters who opted in.
- The score holds rather than rises, because B already scored on the assumption that these would be built.

**What is still wrong:**

1. **A linked remittance does not mean a correct link.** An IRM can belong to a different shipping bill, or be an advance. The FEMA declaration for bills up to ₹10 lakh is the exporter's own statement to the AD bank ("based on a declaration from the exporter", quarterly bulk closure allowed; FEMA 23(R)/2026-RB reg 4(2), [RBI](https://www.rbi.org.in/Scripts/BS_FemaNotifications.aspx?Id=13277)). A false one is the exporter's FEMA contravention, with s.13 penalty up to 3×.
   - Auto-matches must stay **suggestions** until the CA confirms each line.
   - The exporter's authorised signatory signs the final declaration, ideally after a line-by-line view.
   - The CA must never sign as the exporter.
2. **Exporters' bank data.**
   - **For a sole proprietorship, the bank statement is personal data.** A proprietorship has no separate legal personality: the account is the proprietor's, under their PAN. Until 13 May 2027 that makes it **SPDI "financial information"**, so it needs the proprietor's **written consent** (SPDI Rule 5). The CA's engagement letter is the natural place for that.
   - After May 2027, DPDP allows the CA (as fiduciary) to rely on consent, or on s.7(a) "legitimate use" (data the client provides voluntarily for a specified purpose).
   - For companies and LLPs, the statements are not personal data, but they still carry individuals' names (directors, counterparties).
   - We remain the CA's processor in every case. We need security safeguards and prompt breach notice to the CA (from May 2027 the CA has 72 hours to notify the Board), plus CERT-In 6-hour reporting.
   - FEMA itself does not restrict where a vendor stores this data.
3. **A liability cap binds only the CA firm.** Indian courts generally enforce limitation clauses between commercial parties (Contract Act s.23 voids only unconscionable or public-policy-offending terms; fraud is never excludable). But the **exporter is not a party**, so an exporter that loses an IGST refund under Rule 96B or pays a FEMA penalty can sue us in tort.
   - Fix: the exporter's own opt-in screen also accepts end-user terms: the declarations are the exporter's own, there is no reliance on our matches, and the same cap applies.
   - The CA's engagement letter should state that it uses third-party software.
4. **Data imports stay upload-only.** No GSTN API without GSP/ASP status, no ICEGATE login, and no credentials stored.

**Veto:** No.

**The one change that would raise it to 9:** **an exporter-signatory onboarding step.** One OTP by the exporter's authorised signatory gives (i) written consent for bank-data processing, (ii) WhatsApp and email opt-in, and (iii) acceptance of end-user terms with the cap. A line-by-line review screen comes before the exporter signs each quarterly EDPMS declaration.

### Round 2 table

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| D2. RERA Desk | 8 | No | Signer-bound certificate links: verified contact, OTP, expiry, eSign through an aggregator ASP, signer name matched to CoA/ICAI registration, hash locked. Plus an entity-level Form 3 / Form 5 / statutory-auditor independence check with a CA declaration, and the UDIN recorded and verified (never generated) | Must Form 3 be signed by a MahaRERA-registered CA? Does MahaCRITI accept Aadhaar-eSigned Forms 1–3 as well as DSC-signed ones? |
| B2. Export Realisation Desk | 8 | No | The CA confirms every IRM↔SB match. No bill is "realised" without a linked IRM/FIRA. The declaration is signed by the exporter's authorised signatory after an OTP onboarding that gives bank-data consent, opt-in and end-user terms | Will AD banks accept a CA-prepared quarterly bulk declaration format? Will a cap at fees hold up if an exporter sues in tort after a FEMA s.13 penalty? |

**Round 2 view:** both pivots now keep the certificate or declaration with the licensed professional or the exporter, and both reach 8. Each would reach 9 by binding the signer (D2) or the exporter (B2) to the record with a verified OTP step.
