# Cycle 8: assisted-digital operators (kiosk angle)

Date: 2026-11-15. 16 web searches plus a few page reads. "(guess)" means my own estimate. "(unverified)" means a secondary source I could not check against the primary.

## Shared facts for both ideas

- **Operator count.** 5.67 lakh CSCs were working in Oct 2025. 4.41 lakh of them are at gram panchayat level ([PIB via NeGD, Dec 2025](https://negd.gov.in/wp-content/uploads/2025/12/Press-Release_Press-Information-Bureau5-1.pdf)). I found no sourced count of cyber cafés or "online form" shops.
- **Thin margins per unit.** Official CSC rate cards for NIOS forms pay ₹5–10 for form filling, plus a ₹9 service margin ([NIOS Allahabad](https://rcallahabad.nios.ac.in/page/faq-csc-table.html), [NIOS Chandigarh](https://rcchandigarh.nios.ac.in/page/faq-csc-table.html)). A Telangana MeeSeva caste certificate went from ₹45 to about ₹80 (year not confirmed) ([Deccan Chronicle](https://deccanchronicle.com/southern-states/telangana/telangana-govt-increases-mee-seva-charges-by-50-users-to-pay-more-1947988)). Private shops charge more: ₹150 a form in Bengaluru ([listing](https://jadudesk.pages.dev/services/online-form-filling/)), and ₹100–150 for a free state scheme in Mysuru ([Star of Mysore](https://starofmysore.com/cyber-centres-swindle-gruha-jyothi-applicants/amp)). **This is the main limit of the angle. Operators earn ₹10–150 per unit, so software can only charge ₹2–5 per unit.**
- **What operators already pay for software.** I found **no public price for any form-filling or pre-check tool sold to VLEs**. The nearest benchmark is IndiaMART billing software at ₹3,000–5,000 a year ([IndiaMART](https://m.indiamart.com/ubrosoft/software-development-services.html)). This is the same gap that sank earlier near-misses.
- **Channel.** The "VLE Society" YouTube channel has about 8.2 lakh subscribers and its own app ([vidIQ, Jun 2025](https://vidiq.com/youtube-stats/channel/UCSL0CW5Uz7l9GaZ6ubqMZlA)). "CSC VLE HELP" has about 2.4 lakh, aimed at "cyber cafe, csc, VLEs and Online Shops" ([vidIQ, Jul 2025](https://vidiq.com/youtube-stats/channel/UCaezphhne2u8WN6xOEjUUgA)).
- **CSC rules.** I could not find a public CSC SPV rule on third-party software. A secondary guide says sharing a CSC ID breaks the VLE agreement and can get the ID deactivated ([citizennest](https://www.citizennest.com/guide/csc-digital-seva-portal-errors-fix), unverified). Design rule: never take Digital Seva or portal logins.
- **Aadhaar.** UIDAI approved a rule in Dec 2025 that bars private entities from keeping Aadhaar photocopies. Entities that verify Aadhaar offline must register ([Biometric Update](https://www.biometricupdate.com/202512/india-to-ban-aadhaar-photocopying-as-uidai-moves-to-regulate-private-sector-verification); gazette text not seen). Design rule: masked Aadhaar only. Auto-redact any 12-digit number before storing. No biometrics. No authentication.
- **DPDP.** The Rules were notified 13–14 Nov 2025. Notice, consent and fiduciary duties apply from 13 May 2027 ([PIB](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf), [Legal500](https://www.legal500.com/firms/237811-saga-legal/c-india/news-and-developments/the-privacy-timer-starts-now-analysing-the-dpdp-rules-and-its-18-month-countdown)). The operator is the fiduciary and we are the processor. Delete files when the season or exam closes.

---

## Idea 1: Bima Jaanch, a crop-insurance enrolment pre-check for CSC VLEs

**Pitch.** Before a VLE submits a non-loanee PMFBY application, the app reads the farmer's papers and returns a green/red slip. It also keeps a season register, so a rejection does not cost the VLE his fee or his ID.

**Payer.** The VLE first. Later, possibly the insurer, which bears the cost of wrong approvals (see below).

**Buyer count.** There were 5.22 crore non-loanee applications in 2024-25 ([PIB, Aug 2025](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/aug/doc2025811604501.pdf)). These are "mainly enrolled through CSCs" ([Vajiram](https://vajiramandravi.com/current-affairs/crop-insurance-coverage-declines-fy24/), unverified). VLEs doing PMFBY: 1.0–2.4 lakh (guess: 3.1–3.7 crore CSC applications ÷ 150–300 each).

**What is paid today.** Insurers pay CSC-SPV a pre-agreed charge per farmer, per season. It is invoiced monthly ([operational guidelines](https://www.icicilombard.com/docs/default-source/default-document-library/prospectus-cum-operational-guidelines.pdf), fee table not read). An insurer's CSC training deck says ₹30 per *successful* enrolment and "no service charge … for rejected application" ([SBI General, ~Kharif 2019](https://content.sbigeneral.in/uploads/bc9a32d9bd8c486282e54dc827aa4aab.pdf); now 404, read via search index, current rate unverified).

**Money at stake.**
- Maharashtra rejected 4,30,443 applications in Kharif 2024, up from 2,85,468 in Kharif 2023. Reasons: government land, area larger than holdings, ineligible crops. Action was taken against 21 CSC operators ([ThePrint/PTI, Mar 2025](https://theprint.in/india/over-4-3-lakh-crop-insurance-applications-rejected-in-maharashtra-due-to-discrepancies-minister/2541626)).
- Another count, citing a Rajya Sabha reply of 1 Aug 2025: 4,67,441 rejected in Kharif 2024 and 1,26,830 in Rabi 2024-25. 174 CSC IDs were deactivated and 68 face criminal cases ([Oquilia](https://www.oquilia.com/news/maharashtra-pmfby-rejections-174-csc-ids-deactivated)).
- From Kharif 2026, Rajasthan cross-checks each application against the crop actually sown and the land records before approval. The insurer bears all liability for a wrong approval ([Rural Voice, Aug 2026](https://eng.ruralvoice.in/crop-insurance-policies-to-be-approved-only-after-verification-from-kharif-2026-rajasthan-government-issues-new-guidelines)).

**Existing tools, and why they are beatable.** NCIP and the free AIDE intermediary app handle enrolment ([Vajiram](https://vajiramandravi.com/current-affairs/crop-insurance-coverage-declines-fy24/)). State land records are being linked to NCIP, but some states lag ([IMPRI](https://www.impriindia.com/insights/national-crop-insurance-portal-ncip-2025/)). The checks run *after* submission, by insurers and states. Nothing on the VLE's side reads a 7/12 or khatauni, matches Hindi or Marathi names against the bank passbook, or flags area over holding before he submits.

**Kill check.**
- (a) If a state's NCIP pulls land records and checks area at entry, the core check is free there. Verify state by state and start where it lags.
- (b) Many Maharashtra rejections look like deliberate fraud, not mistakes. Honest VLEs' rejection rate is **unknown**. Ask 20 VLEs for last season's reverted and rejected counts before building.
- (c) Volume comes in two windows a year (Kharif and Rabi).

**Legal and data limits.** The VLE types into NCIP himself. We never act as an insurance intermediary or touch premiums. Masked Aadhaar only. Show the farmer a consent notice. Delete files after the claim season.

**What free AI can't copy.**
- Each season's notified crop and area lists, per state and tehsil, parsed from gazettes.
- Land-record formats from 6–10 states.
- Name matching across scripts.
- A per-VLE register that flags the same khasra insured twice.
- A feedback loop on rejection reasons.

**Price.** ₹3 per check, or a ₹499 season pack of 200 checks.

**Bottom-up pool.**

| Input | Value | Source |
|---|---|---|
| Non-loanee applications per year | 5.22 crore | PIB |
| Share through CSC | 60–70% | guess |
| Price per check | ₹3 | guess |
| **Ceiling at 100% share** | **₹9–11 Cr/yr** | arithmetic |
| Paying VLEs by year 2 | 3–5% of 1–2.4 lakh | guess |
| **Realistic, year 2** | **₹0.3–0.6 Cr/yr** | arithmetic |
| Upside if insurers pay ₹2–5 per application | ₹10–26 Cr ceiling | guess; slow enterprise sale |

**First 100 paying operators.**
1. Paid demo videos on VLE Society and CSC VLE HELP, timed two weeks before the Kharif deadline.
2. Free checks for the first 20 applications, then UPI top-up.
3. CSC district managers' WhatsApp groups in Rajasthan, where the new verification creates the fear (unverified that these groups exist at scale).
4. Insurer district coordinators, as a later second payer.

**Top 3 risks.**
1. The pool is small at realistic share.
2. NCIP or a state adds checks at entry.
3. Seasonal, policy-driven volume: a state can change the scheme (e.g. Maharashtra).

---

## Idea 2: Form Jaanch, a recruitment-form pre-check and candidate register for form shops

**Pitch.** For every live job notification, the app keeps a rule card: age on the cut-off date with category relaxations, qualification, and certificate dates and formats. It reads the candidate's marksheets and certificates. It fixes the photo and signature to spec. It prints a Hindi data slip that the candidate signs before submission. A register then brings the candidate back for admit card, result and document-verification work.

**Payer.** Cyber cafés, online-form shops and CSCs.

**Buyer count.** 5.67 lakh CSCs (above). Shops that fill exam forms regularly: 1–2 lakh (guess, no source).

**What is paid today.** Candidates pay shops ₹30–150 a form (sources above; also ₹100–150 at Panjab University, an old report: [Tribune](https://www.tribuneindia.com/news/archive/features/at-pu-cyber-cafes-students-paying-through-the-nose-259570)). The SSC charges ₹200 for a first correction and ₹500 for a second ([SSC notice](https://doc.ssc.nic.in/SecAudit/SSCFileServer/PortalManagement/UploadedFiles/Important_Notice_CGLE21_25012022.pdf), [Careers360](https://news.careers360.com/ssc-cgl-2024-application-correction-facility-begins-at-sscgovin-edit-tomorrow/amp)). I found no proof that shops pay for software.

**Money at stake.**
- RRB Group D 2025 drew 1,08,22,423 applications, for one exam ([FPJ](https://www.freepressjournal.in/education/rrb-group-d-recruitment-2025-over-108-crore-applications-received-mumbai-zone-records-highest-numbers)).
- RRB Allahabad rejected 3,942 NTPC applications, mostly for photo and signature faults ([Aglasem](https://news.aglasem.com/rrb-ntpc-status-2020-reportedly-3942-applications-rejected-by-rrb-allahabad/)).
- More than 18,000 UP PCS aspirants failed to submit forms correctly ([Elets](https://digitallearning.eletsonline.com/?p=84453)).
- Expired or unsupported category certificates are listed rejection reasons ([Coast Guard](https://joinindiancoastguard.cdac.in/cgcat/downloads/commonReasonForRejection)).
- The Delhi HC refused corrections claimed after the result, so the candidate bears the error ([LiveLaw, 2025](https://www.livelaw.in/amp/high-court/delhi-high-court/post-failure-claims-for-correction-in-exam-forms-not-entertainable-candidates-must-verify-details-delhi-high-court-513307)).

**Existing tools, and why they are beatable.**
- SarkariFilled offers autofill and a free eligibility check for candidates. No price is shown ([Peerlist](https://peerlist.io/prrince/project/sarkarifilled--autofill-govt-forms)).
- Free photo resizers and Sarkari-Result-style sites exist.
- None of them is built for the shop: batch work at last-date rush, a signed data slip, a register.

**Kill check.** Portals are moving to live photo capture and Aadhaar photo matching. A JEE Main 2026 guide says about 3–4 lakh candidates hit photo-mismatch errors (an estimate). It advises candidates *not* to use cyber cafés for the photo-capture step ([Collegedunia](https://collegedunia.com/news/e-301-jee-main-2026-registration-last-9-days-fix-aadhaar-photo-mismatch-and-live-capture-errors-before-nov-27-deadline)). That shrinks the photo job. Also, any chatbot can read one notification.

**Legal and data limits.**
- No portal automation. The SSC has warned of criminal action over remote access ([ThePrint](https://theprint.in/india/ssc-detects-remote-hacking-attempts-in-cgle-warns-of-strict-criminal-action/2745891)).
- No stored portal passwords.
- Masked Aadhaar only. Marksheets are deleted after the exam cycle.

**What free AI can't copy.**
- Maintained, versioned rule cards for hundreds of notifications a year.
- Each portal's photo and signature specs.
- A multi-exam candidate register with reminders that earn the shop repeat fees.

**Price.** ₹2 per form, or ₹249 a month.

**Bottom-up pool.** 1–2 lakh shops (guess) × 1,500 forms a year (guess) × ₹2 gives a **₹3–6 Cr/yr ceiling**. At 3–5% paying, the **realistic figure is ₹0.1–0.3 Cr/yr**.

**First 100 paying operators.** The same YouTube channels, plus free rule cards for each big notification (RRB, SSC, police) that push shops to the app. Telegram groups for "online form" shops (not sourced).

**Top 3 risks.**
1. No proof that shops pay for software.
2. Portals take over the photo step and add DigiLocker fetch.
3. Free tools and candidate-side apps.

---

## Ranking

1. **Bima Jaanch.** It is the only one with public proof that the operator **loses money on a rejection**: no fee for rejected applications, and 174 CSC IDs deactivated. The rules are getting stricter (Rajasthan, Kharif 2026). There is a credible second payer, the insurer, who carries the liability.
2. **Form Jaanch.** The volume is huge, but there is no proof of operator spend. Portals are absorbing the photo step, and the pool is the smaller one.

**Honest verdict for the panel.** The kiosk angle has big counts but thin unit margins. Both pools sit below the ₹5–12 Cr "too small" line at realistic share. If this angle continues, the payer to test is the **insurer or the state agency that bears the cost of a wrong application**, not the operator. That is a slower enterprise sale.
