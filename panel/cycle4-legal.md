# Cycle 4 panel review: legal (Indian technology lawyer)

**Date:** 2026-11-15
**Lens and calibration:** the same as cycles 1–3. 10 means legally clean for a solo founder. An 8 is B2B software in which the licensed professional keeps the signature, we store no government logins and the data load is manageable. A veto means the idea needs a licence or carries unacceptable liability.
**Method:** I read /Users/rajakumar/ventures/research/cycle4-shortlist.md and the legal parts of cycle4-dated-duties.md, cycle4-volume.md and cycle4-software-switch.md. I ran 9 searches on the claims that decide each idea. Rules I verified in earlier cycles are reused: DPDP dates, statutory e-signatures under IT Act ss.3A/5, Meta's opt-in rule, TRAI TCCCPR, the RBI payment-aggregator line, ICAI rules on aggregators and referrals, and GST. Sources that are not primary are marked *(secondary)*. This is a screening opinion, not formal legal advice.

**Common to all five:**
- **DPDP:** core duties start 13 May 2027. Until then the SPDI Rules apply to bank and financial details. In every idea we are a **processor**; where a professional sits in between, we are a **sub-processor**. **Every customer contract needs flow-down processor terms.**
- **Portals:** no stored government logins (EPFO, Shram Suvidha, TRACES, e-filing, National Portal), no scraping, uploads and exports only.
- **Basics:** Pvt Ltd company, ToS with a liability cap and processor terms (₹15–40k), PI and cyber cover, GST registration at 18%, India hosting, CERT-In 6-hour reporting.
- **WhatsApp** only after the recipient opts in. **No cold calls** from 10-digit numbers.

---

## A. Theka Desk (monthly contractor-compliance checks for principal employers). **Score 7/10, no veto**

**Checking the brief's claims:**
- **Rule 93 and Rule 98(8) are right in substance.** If the contractor has not paid within 7 days of the wage period, "the principal employer [must] pay those workers in full within fifteen days and recover the money from the contractor afterwards". Recovery is by deduction from contract payments, as a debt, or from the security deposit ([TaxGuru, OSH Rules 2026 contract labour](https://taxguru.in/?p=1072788), secondary).
- **The annual return:** Rule 72(5)/74 require Forms XVII and XVIII to be uploaded by **28/29 February** for the year ending 31 December ([TaxClue on Forms XVII–XX](https://www.taxclue.in/blog/forms-xvii-to-xx-osh-central-rules-2026-annual-return-half-yearly-return-and-registers/), secondary).
  - **"Part III" is not confirmed.** The form's own instruction says it "consists of two parts" while four are printed. Check the notified form before building the pack.
  - The first return in February 2027 would cover a part year, since the Rules were notified on 8 May 2026.
- **What the brief misses:** these are the **Central** Rules. Under the OSH Code, the **State is the "appropriate government" for most private factories, warehouses, hotels and hospitals**. The Centre covers its own establishments, railways, mines, major ports, banks and similar. **For most target buyers, state OSH rules govern**, and those were still in draft in several states ([LKS tracker](https://employmentlaw.lkslaw.com/rules)).
  - The 15-day duty and the February date must be checked state by state.
  - The rule library must key every check to the establishment's appropriate government.
- The penalty of ₹2–3 lakh plus ₹2,000 a day is plausible from the Code's general penalty clause (secondary; not re-checked).

**Licences:** none. Labour-law consultants who white-label the desk are not a regulated profession, unless an advocate is involved, in which case BCI rules on solicitation apply.

**Blockers:** none. Design constraints:
1. **A "hold ₹X" is a flag, not a verdict.**
   - A hold is lawful only to the extent the **contract gives a set-off right** or the principal employer has actually paid wages directly under the wage-default duty (recoverable from bills).
   - **If the contractor is a micro or small enterprise, withholding past 45 days attracts MSMED s.16 compound interest at 3× the bank rate and the buyer's own deduction disallowance** (the s.43B(h) rule, carried into the new Act).
   - The desk must show the clause or rule relied on, cap the suggested hold at the statutory exposure, and warn on MSE contractors.
2. **Worker data is heavy and belongs to others.** Thousands of contract workers' names, UANs, ESIC numbers, wages and bank accounts are involved. Bank accounts are SPDI financial information.
   - The contractor is the employer and must give its workers notice.
   - The principal employer's own basis is the statutory sharing in Rule 93 (the wage notice to the principal employer) and its own wage liability. DPDP s.7(i) covers safeguarding an "employer" from liability, but whether a principal employer counts is arguable.
   - **Minimise:** masked bank numbers and UANs, **no Aadhaar**, no biometrics. Gate attendance is imported only as counts or punch logs, never as fingerprints or faces.
3. **EPFO principal-employer data, ESIC and Shram Suvidha:** import the files the principal employer exports. No stored credentials and no automated logins.
4. **Return pack:** a draft for the principal employer to file under its own login. We never file.

**Compliance at launch (about ₹40–70k on top of the baseline):**
- Processor terms with principal employers, and contractor upload terms with a worker-notice template for contractors to use.
- A state-wise rule table showing the source and date for each rule.
- A field-level encryption policy for bank data.
- PI cover sized for wage-calculation errors.

**Residual risk:**
- A wrong minimum-wage figure leads to a wrongful hold, then an MSE interest claim or a contractor dispute.
- A missed wage default leads to the principal employer paying twice.
- Both are contained by the cap, rule citations and "data as of" stamps. Leaked worker bank data would be a reportable breach.

**Must-have:** **Holds are tied to evidence and the contract.** Every "hold ₹X" cites the contract set-off clause or the direct payment actually made, is capped at the statutory exposure and carries an MSE 45-day warning. Worker data is minimised: masked bank numbers and UANs, no Aadhaar, no biometrics. Data comes from exports, never stored logins.

---

## B. Naya TDS Desk (cloud TDS desk for CA firms, Income-tax Act 2025). **Score 8/10, no veto**

**Checking the brief's claims:**
- **The renumbering is right:** 24Q→138, 26Q→140, 27Q→144, 27EQ→143, and 26QB–QE→Form 141. Q1 of tax year 2026-27 onwards uses the new forms; Q4 of FY 2025-26 and its later corrections stay on the old forms. Due dates are 31 Jul, 31 Oct, 31 Jan and 31 May ([Business Today](https://www.businesstoday.in/personal-finance/tax/story/tds-tcs-rules-revamped-from-april-1-tax-forms-renumbered-lower-rates-simpler-compliance-523416-2026-04-01); [TaxGuru](https://taxguru.in/income-tax/income-tax-act-2025-tds-tcs-forms-deductor.html); [TDSMAN on FVU 1.0](https://blog.tdsman.com/2026/07/new-file-validation-utility-fvu-version-1-0-released-on-1st-july-2026/); secondary).
- The FVU 1.0 and 1.2 dates are as reported by TDSMAN, a vendor; I did not re-check them.
- **The brief is wrong on "Form 130 generation".** Form 130, the old Form 16, is issued under s.395(4) and Rule 215. Secondary sources say it **must be generated and downloaded from TRACES** after the Form 138 statement is processed, and that a certificate prepared any other way is not valid ([SCC Online](https://www.scconline.com/blog/post/2026/06/15/overview-comparison-of-form-16-and-form-130-tds-certificate/); [TaxGuru](https://taxguru.in/income-tax/form-130-tds-certificate-salary-replacing-form-16.html); secondary).
  - **The desk may prepare the salary computation working and distribute PDFs that the CA downloaded from TRACES. It must not "generate Form 130".**

**Licences:** none. Selling to CAs is fine. A free "map old sections to new codes" tool is fine. **No paid lead routing to CAs** (ICAI Items 2, 5 and 6, as in cycle 3).

**Blockers:** none. Design constraints:
1. **No TRACES or e-filing automation with client logins.** The brief itself names "TRACES automation needs client logins"; that is out.
   - The CA or deductor uploads statements and downloads Form 130, 131 and the justification reports, then imports them into the desk.
   - Never store TAN or e-filing passwords.
2. **FVU:** use Protean's official free FVU, the version matched to the period (1.x for the new Act, 9.5 for old-Act corrections). Pass its output through unchanged; never alter a validated file.
   - **Check Protean's licence terms before running FVU on our servers.** Otherwise run it client-side, or have the CA run it locally.
3. **PAN checks** use the deductor's own TRACES verification, or a lawful PAN-verification API from an eligible provider. No scraping.
4. **Tax-code mapping is a suggestion the CA confirms.** It must not silently re-classify a ledger from 194C to 194J-type codes. Log who confirmed each mapping.
5. **Data:** deductee PANs, salaries and addresses for thousands of people. The deductor is the fiduciary, the CA is the processor and we are the sub-processor, so terms flow down. Field encryption for PAN and salary.

**Compliance at launch (about ₹30–50k on top of the baseline):**
- Processor and sub-processor terms.
- A written check of the FVU licence.
- Rule-version tags on every computed late fee or interest figure.
- A cap at 12 months' fees.

**Residual risk:**
- A wrong code or challan link leads to short-deduction notices, late fees or interest for the deductor, then a claim against the CA and us.
- Format churn, with two FVUs running in parallel until about 2032.
- Both are contained by the cap, FVU pass-through and confirmations.

**Must-have:** **Official rails only.** Files pass the official FVU unaltered. Form 130 comes only from TRACES, downloaded by the CA. No TRACES or e-filing credentials are stored or automated. Every tax-code mapping is confirmed by the CA.

---

## C. Surya Seva Desk (after-sale compliance for rooftop solar vendors). **Score 7/10, no veto**

**Checking the brief's claims:**
- **The FQI defect rules are confirmed in substance (Oct 2026):** 15 days to submit evidence once a defect is assigned, through the **Vendor Main login**; proof photos must be **geo-tagged and time-stamped**, while supporting documents need not be; a per-defect status, remarks and proof.
  - The declaration must be **"signed and stamped by the vendor" and countersigned by the consumer**, then uploaded.
  - The MNRE undertaking for repeated serial numbers must not be uploaded in the FQI module ([SolarQuarter, 06.10.2026](https://solarquarter.com/2026/10/06/mnre-sets-15-day-defect-rectification-deadline-for-pm-surya-ghar-vendors/); [Energetica](https://www.energetica-india.net/news/national-portal-issues-fqi-defect-rectification-guidelines); [Construction World](https://www.constructionworld.in/energy-infrastructure/power-and-renewable-energy/pm-surya-ghar-tightens-proof-rules-for-solar-defect-rectification/98625); secondary).
- **The "strict file names" claim is not confirmed.** Check MNRE's *User Manual for FQI Defect Module* before hard-coding it.
- The 66-vendor deactivation (Aug 2026) and the 5-year comprehensive O&M in the model agreement are as the researchers cite (not re-checked).

**Use of the scheme name and emblems:**
- The Emblems and Names (Prevention of Improper Use) Act 1950 bars using a Schedule name or emblem in **trade or business** without Central Government permission. **The Schedule's entries include the name or photograph of the Prime Minister** and the name, emblem or seal of the Government of India or any of its departments ([Emblems Act text](https://indiacode.nic.in/bitstream/123456789/1896/5/A1950-12.pdf); [summary](https://future.indiankanoon.org/doc/126816437/)).
- So: **no "PM", "Surya Ghar" or "Muft Bijli" in the product name, domain or logo; no PM photograph; no MNRE logo or State Emblem.**
- Descriptive mention in body text ("built for vendors registered on the National Portal for rooftop solar") is fine, with a "not affiliated with MNRE or the National Portal" line.

**Blockers:** none. Design constraints:
1. **Proof cannot be faked.** Proof photos are captured in the app, with server-side time and GPS, a device-integrity check where possible, and the inverter serial in frame. **No gallery uploads for proof and no editing of metadata.** Hashes are stored.
   - Faked geotags or time-stamps on a subsidy-scheme portal amount to cheating and forgery under the BNS, and to vendor deactivation. A tool that makes faking easy would be the aider.
2. **The consumer's countersignature is the consumer's own:** a wet signature scanned on the spot, or Aadhaar eSign if the portal accepts it. **Never OTP-click a "signature" for a portal that asks for a signed declaration.** The vendor signs and stamps its own part.
3. **No portal login.** Vendors upload through their own Vendor Main login. We never store it and never automate it.
4. **Homeowner data:** names, addresses, DISCOM consumer numbers, phone numbers, geo-tagged photos of homes (precise location) and sometimes subsidy bank details (SPDI).
   - The vendor is the fiduciary and we are its processor.
   - The QR-sticker complaint page shows a notice and collects only the minimum.
   - **No public page shows a home's address or photos.**
5. **Outreach to vendors** from the portal's public vendor list by email only. No cold WhatsApp, and no calls from 10-digit numbers.

**Compliance at launch (about ₹35–60k on top of the baseline):**
- Processor terms with vendors.
- An end-user notice on the complaint page.
- Branding cleared of scheme marks.
- Tamper-evident evidence store.
- eSign provider integration only if MNRE accepts it.

**Residual risk:**
- A rejected FQI submission leads to vendor deactivation, then a claim against us. Contained by the cap and "portal rules as of" stamps.
- A breach of home-location data.
- MNRE changes its screens, or builds a vendor app.

**Must-have:** **Proof that cannot be faked, and clean branding.** FQI photos only from in-app capture with server time and GPS, no gallery or metadata edits. The consumer countersigns personally. No scheme name, PM image or MNRE or State emblem in the product's name, domain or logo.

---

## D. Society Khata (Maharashtra housing-society books under the 2026 Rules). **Score 7/10, no veto**

**Checking the brief's claims:**
- **Confirmed:** the Maharashtra Co-operative Societies (Amendment) Rules 2026 were notified 18 Jun 2026 and gazetted 22 Jun 2026. They insert **Chapter XI-B, "Co-operative Housing Societies"**, into the 1961 Rules. There is a **12% interest rule on dues**, a **sinking fund of at least 0.25%** and a **repair and maintenance fund of at least 0.75%** a year ([TaxGuru](https://taxguru.in/corporate-law/maharashtra-overhauls-co-operative-housing-society-rules.html); [KS&K](https://ksandk.com/real-estate/maharashtra-co-operative-societies-amendment-rules-2026/); [FPJ](https://www.freepressjournal.in/mumbai/mumbai-housing-society-queries-mcs-rules-2026-bring-major-changes-to-society-charges-flat-transfers); secondary).
- **Not confirmed or conflicting:**
  - Whether the 12% is "simple" and a cap (FPJ says "fixed 12%").
  - **The fund base.** Most sources say construction cost; a Pune report says budget estimate.
  - The Form J, Y-4, Y-5 and Y-6 details.
  - Build all four from the gazette text, not from blogs.

**Licences:** none. The statutory audit stays with the panel auditor under MCS Act s.81. Society accountants are unregulated, unless they are CAs, in which case ICAI rules apply to them, not to us.

**Blockers:** none. Design constraints:
1. **No automatic retroactive recalculation.** Whether the 12% rule reaches arrears that accrued before 18 Jun 2026 is a legal question for the committee and its adviser. The interest rule must be configurable, keyed to a committee resolution, with the rule date shown.
2. **The Y-6 recovery pack is an export.** It contains the certified ledger (certified by the society's officers, never by us), the resolution template and the statutory form. **No merits advice and no "legal notice" product.** Recovery under s.101 runs before a quasi-judicial Registrar, so the 45-Din unauthorised-practice line from cycle 1 applies.
   - The same goes for Y-5 heir transfers: templates only. Succession disputes go to the society's advocate.
3. **Members' data:** names, flats, dues (financial), nominees (third parties), heirs, and video-meeting attendance and recordings.
   - **The society is the fiduciary**; we and the accountant are processors.
   - **No defaulter broadcasts by default.** Publishing defaulter names to all members or WhatsApp groups is a DPDP purpose question and a defamation risk. Show dues only to the member concerned and the committee.
4. **Money:** the society's own bank account and UPI QR only. Reconcile from uploaded bank statements, not Account Aggregator; we are not an eligible FIU.
5. **Consumer law:** a housing society buying software for a non-commercial purpose **can be a "consumer" under CPA 2019**. A liability cap can then be tested as an unfair contract term, and online sales to societies attract the E-Commerce Rules (grievance officer, clear pricing, the Dark Patterns Guidelines from 1 Jan 2027).

**Compliance at launch (about ₹40–60k on top of the baseline):**
- Processor terms signed by the society (committee resolution) and by accountants.
- Consumer-grade ToS with fair terms.
- A grievance officer.
- A rule table built from the gazette.
- A Marathi notice template for members.
- WhatsApp only to members who opted in.

**Residual risk:**
- A wrong interest or fund computation leads to a member dispute before the Registrar or a consumer forum, naming the society and possibly us.
- The model bye-laws differ from society to society.

**Must-have:** **The committee decides; the gazette is the source.** The interest and fund rules are set by committee resolution, shown with their rule dates, with no automatic retroactive 12% recalculation. The society is the data fiduciary under signed processor terms. Defaulter information goes only to the member concerned and the committee.

---

## E. Suchna (DPDP legacy-notice sender and consent ledger). **Score 6/10, no veto**

**Checking the brief's claims:**
- **s.5(2) is right.** For consent given before commencement, the fiduciary must send a notice "as soon as it is reasonably practicable" and may keep processing until the person withdraws ([DPDPA s.5](https://www.dpdpa.com/dpdpa2023/chapter-2/section5.html)).
  - Sources conflict on whether failing to send forfeits that transitional cover.
  - **s.5 itself, and Rule 3 on notice content, start on 13 May 2027.** The duty therefore runs from then plus a reasonable time, not now.
- **s.6(10) is right:** the fiduciary must prove that it gave notice and that consent was given.
- **The penalty is overstated.** ₹250 Cr is the cap for failing **security safeguards**. **A notice or consent failure falls under the residual cap of up to ₹50 Cr.** This is from my reading of the Schedule, not re-checked this cycle. Do not sell on "₹250 Cr".
- **Consent manager:** registration has been open from 13 Nov 2026. Applicants must be companies incorporated in India with **net worth of at least ₹2 Cr**, adequate capacity and an **independently certified interoperable platform**. A consent manager is the data principal's **single point of contact** across fiduciaries ([KS&K](https://ksandk.com/data-protection-and-data-privacy/dpdp-consent-manager-framework-india/); [Mondaq](https://www.mondaq.com/building-the-consent-layer-consent-managers-under-the-dpdp-rules-2025/1832140); secondary).
  - **A per-business, white-label processor tool is not a consent manager**, provided it never becomes a cross-business account for data principals.

**Blockers:** none, if Suchna stays a processor. Design constraints:
1. **No cross-business data-principal account.** No "Suchna wallet" or dashboard where a person manages consents across companies, and the product is never marketed as a "Consent Manager".
   - Each business's preference page is white-labelled on the business's own domain or sub-domain.
2. **Channels belong to the business and follow their own rules.**
   - SMS goes through the **business's** DLT header and template. The legacy notice is a service message to existing customers, though whether it qualifies as a **service-implicit** template is unverified, so confirm with an operator.
   - **WhatsApp only to customers who opted in to that business.** Legacy customers often have not, and Meta's policy applies regardless of DPDP. Use email or SMS for the rest.
3. **Notice text is the business's own or its counsel's.**
   - We supply a template library reviewed by a law firm, with a disclaimer, and no "legal advice".
   - **No referral fees to law firms.** BCI rules on solicitation and fee-sharing, and conflicts of interest, make paid referrals to advocates unsafe. Co-marketing without commissions is fine.
4. **A ledger that still allows erasure.** Keep the personal data in a separate vault. The hash-chained ledger holds only salted hashes and event metadata.
   - On erasure (s.12), delete the PII and the salt. The ledger then still proves that "a notice of version X was sent and a choice was recorded" without identifying anyone.
   - Without this, a hash-chained ledger of personal data conflicts with erasure.
5. **Processor duties of our own:** Rule 6 safeguards (encryption, access control, **logs kept for 1 year**), breach notice to each fiduciary within hours, deletion at the end of each contract, sub-processor list.
   - **Lenders' regulator rules flow down to us.** NBFC and insurance-broker customers bring RBI and IRDAI outsourcing and IT-vendor due diligence: audits, ISO 27001 or SOC 2 expectations, and the right to inspect.
   - That is a heavy load for a solo founder selling to the best-paying segment.

**Compliance at launch (about ₹1–2 lakh one-time, ₹1–3 lakh a year if ISO 27001 is pursued):**
- Processor DPA template.
- Notice templates reviewed by a law firm (₹40–80k).
- Security policy set and a pen-test.
- A DLT and WhatsApp channel guide for customers.
- Cyber and PI cover sized for client claims.

**Residual risk: the highest liability in this cycle.**
- A failed or unprovable notice campaign, or a ledger defect, exposes the client to Board proceedings (up to ₹50 Cr), and the client then claims against us.
- A breach of 10 lakh customers' contact data held for many fiduciaries.
- Crowded, funded competitors (commercial).

**Must-have:** **Stay a processor, not a consent manager.** White-label, per-business pages with no cross-business account. Send only through the business's own DLT SMS, email, or WhatsApp where that business has the customer's opt-in. Notice text owned by the business or its counsel. Personal data kept apart from the hash ledger so erasure works.

---

## Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Theka Desk | 7 | No | Holds tied to evidence and the contract: each "hold ₹X" cites the set-off clause or the direct payment made, is capped at the statutory exposure and carries an MSE 45-day warning; masked bank numbers and UANs, no Aadhaar or biometrics; data from exports only | For most private factories the State is the appropriate government. Do the state OSH rules carry the same 15-day principal-employer wage duty (Central r.98(8)) and the end-February return (r.72(5))? And what does the notified Form XVII actually contain? |
| B. Naya TDS Desk | 8 | No | Official rails only: official FVU output unaltered, Form 130 only from TRACES (downloaded by the CA), no stored or automated TRACES or e-filing logins, every tax-code mapping confirmed by the CA | Do Protean's FVU licence terms allow server-side use by a SaaS vendor? Can any part of Form 130 be prepared outside TRACES under Rule 215? |
| C. Surya Seva Desk | 7 | No | Proof that cannot be faked: in-app capture with server time and GPS, no gallery or metadata edits, the consumer countersigns personally; no scheme name, PM image or MNRE or State emblem in branding | Will the FQI module accept Aadhaar-eSigned consumer declarations? Does MNRE restrict third-party tools or vendors' service providers? (Also: the file-naming rule is unconfirmed) |
| D. Society Khata | 7 | No | Rules set by committee resolution with the gazette as source and rule dates shown, no automatic retroactive 12% recalculation; the society is fiduciary under signed processor terms; no defaulter broadcasts | Does the 12% rule cover arrears accrued before 18 Jun 2026, is it simple interest, and is the fund base construction cost or budget? (gazette text) |
| E. Suchna | 6 | No | Stay a processor: white-label, per-business pages with no cross-business account; send only via the business's own DLT SMS, email or opted-in WhatsApp; notice text owned by the business or counsel; personal data apart from the hash ledger | Could a white-label preference and rights page used by many businesses be treated as an unregistered consent manager? Can legacy notices go by SMS on service-implicit DLT templates without fresh consent? |

**Overall view:**
- None of the five needs a licence and none earns a veto.
- **B** is the cleanest: official rails, with the professional filing.
- **A, C and D** are clean once their specific traps are designed out: the MSMED interest on holds and the state-versus-central rules (A); fake-proof evidence and scheme branding (C); retroactive interest and defaulter publicity (D).
- **E** carries the most liability: it sells compliance proof itself, its best-paying buyers are regulated lenders, and the messaging channels have their own consent rules.
- **Two claims in the brief need correcting:** "Form 130 generation" (it must come from TRACES), and "₹250 Cr" as the notice penalty (the residual cap is ₹50 Cr).

---

## Round 2 — A2 and C2

**Read:** /Users/rajakumar/ventures/research/cycle4-pivot.md in full. Same lens and calibration as round 1. I made 3 new searches: OSH Code s.55(3); whether the FQI declaration accepts OTP or e-signing; and ICAI clause (11) on CAs running another business. Changes that only adopt my round-1 must-haves are not credited again.

### A2. Theka Passport (one monthly compliance file per contractor, reused across its sites). **Score 7/10 (unchanged). Veto: No.**

**What is right in the pivot:**
- **s.55(3) is confirmed in substance.** If the contractor fails to pay "within the prescribed period" or pays short, the principal employer is liable for the full or unpaid wages and recovers by deduction from amounts payable or as a debt. Under s.55(4), the government may also pay out of the contractor's licence security ([Corporate Professionals](https://www.corporateprofessionals.com/articles/contractor-principal-employer-duties-obligations-and-vicarious-liabilities-under-labour-codes/); [TaxClue on ss.55–56](https://www.taxclue.in/blog/section-55-56-osh-code-2020-contractor-wages-and-experience-certificate/); [KS&K](https://ksandk.com/labour-employment/contract-labour-licensing-osh-code/); secondary).
- **So the liability applies wherever the Code applies, but the "prescribed period" comes from the appropriate government's rules.** Central r.98(8) gives 7 + 15 days. States may differ, and some have not yet prescribed one.
- The capped, cited hold and the MSMED warning are my round-1 must-have, adopted. The per-state rules engine is too.

**What the passport changes, and why the score does not rise:**
- The network model turns a site tool into a **multi-party data system**. One contractor's ECR is establishment-wide: it lists every worker at every client site.
- Shared naively, each principal employer would see other clients' workers, wages and headcounts. That is a DPDP necessity and purpose problem, and a breach of commercial confidence between competing plants.
- If we use the passport data for our own purposes (badges, benchmarks, scoring), **we become a data fiduciary**: one who determines purpose and means "alone or in conjunction" (DPDP s.2(i)), with direct statutory exposure instead of only contractual exposure.
- These are design problems, not blockers. But they offset the gains, so the score holds at 7. **If the build lets us use contractor data for our own purposes, or shares unpartitioned ECRs, I would score it 6.**

**Design constraints for the build:**
1. **Roles.**
   - The **contractor** is the data fiduciary for its workers' data in its passport.
   - **Each principal employer** is the fiduciary for the site view it receives. Its basis is the statutory flow: the contractor's wage notice to the principal employer under r.93, and the principal employer's own s.55(3) liability.
   - **We are a processor for both.** We make no own-purpose use: no cross-contractor or cross-employer analytics, no marketing to workers or contractors from passport data, no sale of scores.
2. **Partition by site and by worker.**
   - A site sees only the workers deployed at that site that month (matched to its gate list or work order), their wage, PF and ESIC lines, and the contractor's licence and challan status.
   - **A site never sees** other clients' names, worker lists, wage rates, headcounts, invoices or hold decisions.
   - Show establishment-wide ECR and ESIC totals only as "filed/paid on [date]", never as full files.
3. **The contractor controls sharing.** It grants and revokes each site's access, and every access is logged.
   - After revocation, a site keeps what it already received for its own statutory record and inspection retention. Nothing new flows.
4. **Workers get a notice from the contractor**, as the employer, in their language. It says their wage, PF, ESIC and bank details go to the principal employer where they are deployed, for wage-compliance checks. We provide the template in Hindi, Marathi, Tamil, Gujarati and Kannada.
   - Minimise as in round 1: UAN and bank numbers masked after matching (only a hash and the last 4 digits kept), no Aadhaar, no biometrics. Gate data is reduced to worker IDs and counts.
5. **The "verified" badge is the contractor's own factual statement**, generated from its data with dates. For example: "uploads complete Jan–Oct 2026; challans matched at sites that confirmed".
   - **It is not "certified compliant" by us.**
   - No public directory, ratings or rankings of contractors.
   - **No site's hold or release decision, and no negative flag, is ever shown to another site.** A shared blacklist would invite defamation claims and breach DPDP purpose limits.
   - The badge expires automatically when uploads lapse.
6. **No cross-employer wage aggregates or benchmarks.** Pooling wage data across competing employers invites antitrust concern about wage coordination. Each site's analytics use only its own data.
7. **Holds** are capped and cited, with the MSMED 45-day warning (as adopted). Udyam status comes from the contractor's uploaded Udyam certificate, never from scraping the Udyam portal. **The hold decision is recorded as the principal employer's, never automated.**
8. **The wage-default clock follows the appropriate government.** Where the state has not prescribed a period, show "period not yet prescribed under [State] rules; Central r.98(8) timing for reference only".
9. **Files only as downloaded from the EPFO and ESIC portals**, with format and TRRN sanity checks. No portal logins, stored or used.
10. **WhatsApp reminders** (on the 5th and 8th) only after the contractor opts in on first opening its link. A principal employer typing in a contractor's number is not the contractor's opt-in. Before opt-in, send by SMS on a DLT template or by email.
11. **White label.**
    - The consultant is the principal employer's processor and we are a **sub-processor**. **The principal employer's processor agreement must name us**: white-labelling cannot hide a sub-processor from the fiduciary.
    - **A consultant who is a CA in practice cannot resell the software at a margin without ICAI Council permission.** Clause (11) of Part I of the First Schedule bars "any business or occupation other than the profession" without permission, and ICAI treats regular trading as "business" ([TaxGuru](https://taxguru.in/chartered-accountant/fo-trading-allowed-ca-practice.html); [Taxmann on Schedule I](https://taxmann.com/post/blog/professional-other-misconduct-under-schedule-i-ca-cs-cma-amendment-act); secondary). A CA may bill a professional fee for the audit service and pass the tool cost through at cost.
    - Advocate-consultants are likewise barred from business (BCI Rule 47).
    - Non-CA PF and ESIC consultants may resell freely.
12. **Annual-return pack** built from the notified form of the appropriate government. Central Form XVII's "Part III" is still unverified. The user files.

**Compliance at launch (about ₹60k–1 lakh one-time; insurance ₹30–60k a year):**
- Free-account terms for contractors (with processor terms in which the contractor is the fiduciary).
- Site processor agreement.
- Consultant reseller and sub-processing agreement (with the CA and advocate restriction clause).
- Worker-notice templates in 5 languages.
- Privacy notice and grievance contact.
- Field-level encryption, role-based access, access logs, CERT-In logging.
- GST registration.
- PI cover sized for wrongful-hold and wage-error claims.

---

### C2. Surya Seva (the installer's file desk: applications, defects and visits on a clock). **Score 7/10 (unchanged). Veto: No.**

**What is right in the pivot:**
- In-app capture only, no stamped overlays, no scheme branding, no portal login, and no Aadhaar or bank numbers stored. All of these were my round-1 must-haves, adopted, and already credited.
- Keeping the DISCOM delay log with dates is a sound evidentiary idea.
- Not tying the product to the subsidy lowers commercial risk. It is legally neutral.

**What is still wrong, and why the score does not rise:**
- **Countersigning by OTP conflicts with what the portal asks for.** Reports on the FQI module say the vendor downloads the **portal-generated declaration** ("Update and Download Undertaking"), prints it on letterhead, **signs and stamps it**, and has the **consumer sign it as acknowledgement** before uploading ([Energetica](https://www.energetica-india.net/news/national-portal-issues-fqi-defect-rectification-guidelines); [SolarQuarter](https://solarquarter.com/2026/10/06/mnre-sets-15-day-defect-rectification-deadline-for-pm-surya-ghar-vendors/); secondary).
  - The only consumer OTP approval I found is for the **vendor–consumer agreement, in the consumer's own portal login**, not for the FQI declaration ([Energetica, consumer approval](https://www.energetica-india.net/news/mnre-makes-consumer-approval-of-agreements-mandatory-on-pm-surya-ghar-portal)).
  - **An OTP click in our app is not the consumer's signature on that document**, and it is not an IT Act s.3A electronic signature either.
  - Shipped as an equal alternative, it invites rejected uploads, or worse: staff entering their own phone number.
- The free **offline** phone tool weakens capture integrity: there is no server time when offline.
- Escalation letters are legitimate as administrative correspondence, but they must not drift into legal notices or consumer forum complaints.
- **If OTP ships as a substitute signature, I would score it 6.**

**Design constraints for the build:**
1. **Capture integrity.**
   - App camera only; device time and server time both recorded; GPS with mock-location detection; device-integrity check where available; serial in frame; original kept with its hash; no overlays; **no gallery imports for proof**.
   - **The free offline tool follows the same rules.** Offline captures are marked "device time; synced at [server time]" and are rejected or flagged if the clock drift exceeds a set limit.
2. **The consumer signs the portal-generated declaration** (wet ink), photographed or scanned in the app on the spot. We never alter the portal's text and never render a "signature image".
   - OTP is allowed only as additional evidence ("acknowledged via OTP to +91-XXXXX on [date/time]"), unless MNRE's FQI manual expressly accepts electronic acknowledgement.
   - The OTP goes only to the consumer's mobile **as registered on the portal application**, never a number typed in by the vendor's staff.
   - Use Aadhaar eSign only if the portal accepts it.
3. **OTP messages:** SMS through our own DLT registration (we would be the principal entity, about ₹6k), or a WhatsApp authentication template sent only when the consumer requests it. Show the consumer a short notice with the OTP.
4. **The DISCOM delay log is evidence.** Entries are time-stamped, each with a source: an in-app capture of the portal screen, or "manual entry" flagged as such.
   - Edits after 24 hours require a logged reason.
   - Export it as the vendor's own record for MNRE. We make no claim against the DISCOM ourselves.
5. **Escalation letters stay administrative.**
   - Factual templates addressed to the DISCOM's grievance cell or nodal officer, sent by the vendor.
   - No "legal notice" language and no threats.
   - **No consumer forum (CGRF) or Ombudsman complaints drafted by the vendor through us.** Those are the consumer's own forums under Electricity Act s.42(5)–(6).
   - Name no individual officers; refer to the office and file number.
6. **Branding** as in round 1: no "PM", "Surya Ghar", "Muft Bijli", PM photo, MNRE logo or State Emblem; nothing that copies the scheme's visual identity; a "not affiliated with MNRE or the National Portal" line.
   - **No domain or page that resembles the National Portal**, which invites phishing complaints.
   - "Surya Seva" as a generic word is acceptable.
7. **The maintenance register must not mis-sell paid service.**
   - Visits mark which work falls under the **free 5-year comprehensive O&M** in the model agreement. The tool must not generate paid AMC invoices for covered work. Charging for work already owed is an unfair trade practice under CPA 2019 for the vendor, and we would be the tool that billed it.
   - The AMC renewal list is for use only after the free period ends.
8. **Household data:** the vendor is the fiduciary and we are the processor.
   - The QR complaint page collects the minimum, shows a notice in the household's language, and never shows the address or photos publicly.
   - **Marketing to households** (AMC offers) needs the vendor's separate consent capture and WhatsApp opt-in. Service-visit notices may go to households that use the complaint channel.
9. **No portal login or scraping.** The vendor uploads through its own Vendor Main login.

**Compliance at launch (about ₹45–75k one-time on top of the baseline; insurance ₹20–40k a year):**
- Vendor processor terms.
- Household notice in 5 languages.
- DLT entity and OTP template registration.
- Branding clearance.
- A written evidence-integrity specification (the capture rules above).
- ToS with a liability cap.
- GST registration.

---

### Round 2 summary

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| A2. Theka Passport | 7 | No | Roles fixed (contractor and each site are fiduciaries, we are processor with no own-purpose use); each site sees only its own workers and lines, never other clients' data, holds or flags; the badge is the contractor's dated factual statement; CA and advocate consultants do not resell | Which states have prescribed the s.55(3) "prescribed period" and the annual-return form? And will contractors accept a partitioned passport in place of sending each client full ECRs? |
| C2. Surya Seva | 7 | No | Signature integrity: in-app capture (including offline, with drift checks); the consumer signs the portal-generated declaration in wet ink; OTP only as extra evidence to the portal-registered number; delay log sourced and immutable; administrative escalation only; no scheme branding | Does MNRE's FQI manual accept any electronic consumer acknowledgement (OTP or eSign) in place of a wet signature? |
