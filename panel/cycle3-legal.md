# Cycle 3 panel review: legal (Indian technology lawyer)

**Date:** 2026-11-14
**Lens:** can a solo founder with no licence run this legally, and what compliance is needed from day one?
**Method:** I read /Users/rajakumar/ventures/research/cycle3-shortlist.md and the legal parts of cycle3-incumbents.md, cycle3-professionals.md and cycle3-services.md. I then ran 9 searches on the rules that decide each idea. Where I could not reach a primary text, the source is marked *(secondary)*. Rules I verified in earlier cycles today are reused and not searched again: DPDP dates, statutory e-signatures under IT Act s.5/3A, Meta's opt-in rule, TRAI TCCCPR, RBI's payment-aggregator line, and GST thresholds. This is a screening opinion, not formal legal advice. I did not look at the researchers' rankings.

---

## 1. Rules that apply to all five
- **DPDP:** core duties start **13 May 2027**. Until then, IT Act s.43A and the SPDI Rules apply, and bank or financial details are sensitive data that need written consent. In all five ideas we are the **processor** for a professional or dealer, who is the fiduciary. Processor terms, India hosting, CERT-In 6-hour reporting and 180-day logs apply throughout.
- **Statutory signatures:** where a law requires a signature, only a DSC or Aadhaar eSign counts (IT Act ss. 3A/5). The professional signs on the government portal with their own credentials. **We never sign and never hold portal passwords.**
- **ICAI rules on lead-gen and referral fees (affects A, C, D):** ICAI has said it is "not permissible for members to list themselves with ... Application based service provider Aggregators" ([TaxGuru on the ICAI announcement](https://taxguru.in/chartered-accountant/cas-cannot-list-with-application-based-service-provider-aggregators-icai.html), secondary). A referral arrangement with fee payments was held to be misconduct under **Item (2) of Part I of the First Schedule** (Chartered Accountants Act) ([TaxGuru, ICAI DC ruling](https://taxguru.in/chartered-accountant/securing-business-via-international-entity-members-professional-misconduct-icai.html)). Selling **software to CAs** is fine. **Routing client leads to CAs for a per-lead fee is not.**
- **WhatsApp:** message each person only after that person opts in. A professional's opt-in does not cover their clients.
- **GST on our fees:** all five are B2B, so register from day one and charge 18% on SaaS. For E, any government fee we pass through must be handled as a "pure agent" amount (CGST Rule 33), shown separately and charged at cost.
- **Baseline kit:**
  - Pvt Ltd company (₹8–15k, then ₹25–50k a year).
  - ToS, privacy notice and processor terms drafted by a lawyer (₹15–40k).
  - Trademark filing (₹4,500 per class).
  - PI/E&O and cyber cover once revenue starts (₹20–60k a year).
  - A CA for GST returns (₹1.5–2.5k a month).

---

## 2. Idea by idea

### A. Remit Desk (Forms 145/146, Form 41 and non-resident TDS for CA firms). **Score 8/10, no veto**

**Is a rules engine that suggests DTAA rates and red flags permissible? Yes.**
- Form 146 replaced 15CB from 1 Apr 2026 under s.393 of the Income-tax Act 2025. **Only a CA registered on the e-filing portal, whom the taxpayer has assigned, can issue it**, and both forms now carry a **UDIN for real-time checks through ICAI's API** ([TaxGuru](https://taxguru.in/income-tax/income-tax-form-no-145-erstwhile-15ca-introduced-udin.html); [Form 146 user manual](https://www.incometax.gov.in/iec/foportal/newformpage/forms/form146-UM?mobile-app=1); [ITD Form 146 FAQs](https://www.incometaxindia.gov.in/documents/d/guest/form-146-faqs)).
- Software that helps the CA prepare is not "practice". The opinion and the signature are the CA's.

**Where liability sits:**
- **The signing CA carries the statutory penalty.** Section 463 of the 2025 Act carries forward s.271J: ₹10,000 "in respect of each incorrect report or certificate" ([Indian Kanoon, s.463](https://future.indiankanoon.org/doc/139483459); [ITD on s.271J](https://incometaxindia.gov.in/w/section-271j); secondary on exact wording). It also carries ICAI disciplinary exposure for lack of due diligence.
- **The CBDT drive of 18 Aug 2026** (394 entities, **36 professionals**) targets CAs who certified remittances for shell entities ([SCC Online](https://www.scconline.com/blog/post/2026/08/20/income-tax-department-verification-suspicious-foreign-remittances/)).
- **Our liability is contractual only, toward the CA.** It is contained by a cap at fees, by showing sources, and by the CA's explicit choice of every rate.

**Blockers:** none. Design constraints:
1. **The CA decides; the engine suggests.** Each rate shows the Act section, the treaty article and the stored paragraph. Beneficial ownership, PE, MLI/PPT and TRC validity are **checklists the CA answers**, not conclusions we draw.
2. **Red flags are disclosed, never "cleared".** The tool must not suggest how to restructure a remittance so it escapes CBDT's flags. If CBDT ever finds an abusive certificate prepared in the tool, a feature like that would make it evidence against us.
3. **No UDIN generation, no portal login, no filing.** Record and verify the UDIN; the CA files Form 146 under their own credentials. The remitter files Form 145.
4. **No lead funnel to CAs.** A free "Form 146 rate check" page is fine as marketing. Routing remitters to subscribing CAs for a fee breaches ICAI Item (2) and the aggregator rule.
5. **Data:** remitters can be individuals (LRS-type payments), and remittees' TRCs and Form 41s contain foreign individuals' data. DPDP applies to processing in India, and SPDI applies to financial details. Use processor terms with the CA firm, and collect documents by expiring, OTP-gated links.

**Compliance at launch (about ₹40–70k on top of the baseline):**
- A practising international-tax CA reviews the top-25 treaty tables (₹25–50k, recurring at each change).
- ToS cap at 12 months' fees, with no reliance on suggested rates.
- PI insurance.
- An audit log of who selected which rate, and when. This protects the CA as well as us.

**Residual risk:**
- A wrong table entry leads to a ₹10,000 penalty or ICAI action against the CA, followed by a claim against us. Contained.
- Reputational risk if a CA caught in a CBDT drive used the desk.

**Veto:** No.

**Must-have legal feature:** **The CA selects and confirms every rate.** Each suggestion shows its source paragraph. Treaty conditions (TRC, Form 41, no-PE, beneficial ownership) are CA-answered checklists. The rate choice is logged with time and user, and the UDIN is recorded and verified, never generated.

---

### B. EO Desk (EPCG and Advance Authorisation export obligations, and EODC, for DGFT consultants and CA firms). **Score 8/10, no veto**

**Licensing for EODC filings:**
- No licence is needed to be a DGFT consultant, or to sell them software.
- **Filings belong to the IEC holder.** It applies online through its own DGFT account and DSC or Aadhaar eSign.
- **The redemption certificate must be signed by a professional.** For EPCG redemption, "Appendix 5C duly signed by CMA/CA/CS"; for Advance Authorisation, Appendix 4H. DGFT now onboards certifying professionals online, and they "digitally sign and submit certificates using their online DGFT accounts" with a DSC ([TaxGuru on DGFT](https://taxguru.in/?p=860400); [HBP 2023 Chapter 5](https://content.dgft.gov.in/Website/HBP2023_Chapter05.pdf); secondary on exact flow).
- Representation before customs (duty demands, bond or legal undertaking cancellation) is for the exporter or an authorised representative under Customs Act s.146A. **The tool represents no one.**

**DGFT and customs data handling:**
- No statute stops an exporter or its consultant from giving a software vendor its own authorisation, shipping-bill and duty data. It is mostly business data, though sole-proprietor exporters' data is personal data.
- **Uploads only.** No scraping of DGFT or ICEGATE, and **no storage of the IEC holder's DGFT or ICEGATE credentials**. Consultants often hold these informally; our tool must not.
- The rule that only ICEGATE-paid duty counts towards EODC (TN 15/2026-27, per the researchers) means duty challans must come from ICEGATE exports, never be re-keyed.

**Blockers:** none.

**Compliance at launch (about ₹30–50k on top of the baseline):**
- Processor terms with consultants and CA firms.
- An EO engine that shows the version of each rule it applies, with the source date. Notably, automatic EO extension ended 31 Aug 2026; average-EO reliefs are listed by product group.
- **The certificate draft is a draft for the CA, CMA or CS**, who signs it in their own DGFT account. We never pre-sign or "auto-submit".
- Interest rates configurable, with the source cited.

**Residual risk: the largest money-at-stake in this cycle.** A missed block-wise EO date or a wrong average-EO computation means the exporter pays customs duty plus interest under s.28AA, often in lakhs. That leads to a claim against the consultant, then against us.
- Contain it with the cap, "data as of" stamps, alerts at 6/3/1 months, and required human confirmation of every authorisation's parsed terms.

**Veto:** No.

**Must-have legal feature:** **A human confirms every authorisation's parsed terms.** Each obligation (EO value and quantity, block dates, average EO) is confirmed by the consultant and shown with its rule version, before any alert or EODC pack relies on it. The pack is a draft for the professional's own DGFT signature, never a submission by us.

---

### C. GST Rescue Desk (registration, suspension, cancellation and revival for tax practitioners). **Score 7/10, no veto**

**GST practitioner rules:**
- Under s.48 CGST and Rule 83, an enrolled GST practitioner (GSTP), on the taxpayer's authorisation, may file returns and registration-related applications. Appearing before officers is limited to s.116 authorised representatives (CA, advocate, CMA, CS, enrolled GSTP, relative or employee, and others).
- **Software that prepares packs for these professionals needs no enrolment.** The public "can it be revived?" page must not represent or file for anyone.

**Taxpayer login and OTP:**
- The lawful route is GSTN's **taxpayer-consented API through a GSP–ASP pair**. The taxpayer authorises the ASP by OTP; sessions last 6 hours to 30 days by some accounts; consent can be revoked.
- Since June 2025, GSTN **emails and SMSes the taxpayer with the ASP's name, the GSP and the validity** whenever an ASP obtains consent ([Taxmann](https://www.taxmann.com/post/blog/gstn-to-launch-otp-alerts-and-access-controls-for-asp-data-use); [Tally on ASP consent](https://tallysolutions.com/gst/gst-asp-consent-what-is-it-and-how-will-it-work-for-taxpayers/); secondary).
- **Never store GST portal usernames or passwords.** Handing credentials around is itself a breach of portal security norms and a large liability if leaked.

**Lawful sources for GSTIN status data:**
- **Public APIs offered through GSPs** return basic taxpayer details, and reportedly filing status, without consent ([Ginesys](https://www.ginesys.in/blog/gst-public-api-empowering-taxpayers-real-time-compliance-and-data-accuracy); [FinAGG developer portal](https://developer.gsp.finagg.in/); secondary; which endpoints are public is inconsistent across sources).
- **Scraping the captcha-protected public search is not lawful** (IT Act s.43; portal terms). The researchers already rule it out.
- DPDP: 76.9% of GSTINs are proprietorships, so names and addresses are personal data. Data GSTN publishes under law is arguably exempt (s.3(c)(ii)), but practitioners' client lists remain processor data.

**Blockers:**
1. **The lead funnel.** The "second funnel" routes rescue cases to subscribing practitioners **for a per-lead fee**. For CA subscribers that is the ICAI aggregator and referral-fee problem (Item (2), Part I, First Schedule). For advocates it is BCI Rule 36 solicitation. Taxpayers' data passed to practitioners also needs the taxpayer's own consent.
   - **Drop the per-lead fee.** Sell only the software subscription. A free, non-paid directory or a "share with your accountant" export is safer.
2. **Data-feed dependency.** The product needs a signed contract with a GSTN-licensed GSP (per-call fees unverified) before launch. Without it, the watchlist cannot be lawful.

**Compliance at launch (about ₹40–80k plus GSP fees):**
- GSP contract and ASP onboarding.
- An OTP-consent flow that shows the taxpayer our name.
- Revocation honoured immediately.
- Processor terms with practitioners.
- REG-04 and REG-21 reply drafts marked as drafts for the authorised representative.
- Revival maths showing the rule and date for the three-year bar and the late-fee and interest tables.

**Residual risk:**
- A missed 90-day revocation window or three-year bar becomes a lost registration, then a claim against the practitioner and us. Contained by the cap and dated alerts.
- GSTN changes its API terms.

**Veto:** No, provided the per-lead-fee funnel is removed.

**Must-have legal feature:** **Lawful data only.** GSTIN status comes through a contracted GSP's public API. Taxpayer data comes only through GSTN's OTP consent with our ASP name shown. No stored portal credentials, no scraping, and no paid lead routing to CAs.

---

### D. FCRA Desk (FC-4, FC-6F and utilisation working papers for CAs serving foreign-funded NGOs). **Score 7/10, no veto**

**The rule:**
- The FCRA Amendment Rules 2026 were notified 22 Jun 2026 ([PRS review](https://prsindia.org/files/bills_acts/bills_parliament/2026/FCRA_2026_Rules_and_Regulations_Review.pdf); [ICNL briefer](https://www.icnl.org/wp-content/uploads/India-FCRA-Amendment-Rules-briefer-final-Aug.-2026_Final_3-2.pdf); [TaxGuru](https://taxguru.in/corporate-law/fcra-amendment-rules-2026-10-major-compliance-changes.html); secondary).
- They add **FC-6F by 21 Jun 2027**, a revised FC-4 with **the UDIN of the CA's certificate**, ultimate donors, activity- and project-wise utilisation, and website and social-media disclosure. FC-3BB instalments need a CA certificate.
- **Correction to the shortlist:** the **20% cap on administrative expenses has been in the Act since the FCRA Amendment Act 2020** (s.8(1)(b)). It is not just a 2026 Bill proposal. The 2026 Rules widen what counts as "administrative". The cap is not re-checked this cycle, but the engine must apply it now.

**FCRA confidentiality and MHA sensitivities:**
- FCRA imposes no licence or confidentiality regime on a software vendor.
- But **MHA can inspect and seize accounts and records** (FCRA ss. 23–24), and FCRA cases often involve CBI or ED. **Our database can be the subject of production orders.** We need a lawful-request procedure, and clients must know that we will comply.
- The **s.7 ban on transferring foreign contribution to any other person (2020)** means the engine must **flag every outward grant or sub-grant as prohibited**, not just tag it.
- **Political sensitivity is a business risk, and a legal-process risk, more than a compliance block.**
  - Keep the product neutral: no advice on permissibility, no "how to avoid cancellation" content.
  - Host in India, with no foreign sub-processors for donor or beneficiary data.
  - **Never accept our fee from a foreign source** on an NGO's behalf. Bill the CA firm, or the NGO from its domestic or utilisation account.

**Donor and beneficiary data:**
- Donor names and addresses, many of them foreign individuals, are personal data. DPDP applies to processing in India.
- **Beneficiary-level data is not needed** for FC-4, FC-6F or utilisation. It can include children, religion or caste in some programmes, which makes it high-risk.
- **Collect project- and purpose-level figures only. Block beneficiary uploads.**

**Blockers:** none.

**Compliance at launch (about ₹40–60k on top of the baseline):**
- Processor terms with CA firms, plus an NGO acknowledgement.
- A policy for law-enforcement requests.
- UDIN recorded and verified for the FC-4 and FC-3BB certificates (never generated).
- Exposure maths (30% penalty, 20% admin cap, 75% instalment test, Rule 14A ₹10 lakh test) shown with the rule source.
- The CA and the chief functionary sign and file on the MHA portal. We never file.

**Residual risk:**
- Being named in an investigation file.
- The MHA portal changes its format late in the season.
- A shrinking client base, which is commercial rather than legal.

**Veto:** No.

**Must-have legal feature:** **Minimal, neutral data.** Store donor-level and project/purpose-level data only, with no beneficiary data. Flag every transfer of foreign contribution to another entity as prohibited under s.7. Never give an opinion on whether an activity is permitted. Have a written procedure for MHA, CBI or ED record requests.

---

### E. Transfer Desk (RC transfer and authorised-dealer compliance for used-car dealers). **Score 4/10; veto on the managed-transfer model as pitched; software-only variant 6/10, no veto**

**Motor Vehicles Act and CMVR dealer rules:**
- Since 1 Apr 2023 a dealer in registered used vehicles needs a **Form 29B authorisation certificate** (₹25,000, valid 5 years, issued digitally by the RTO).
- On taking possession, the dealer files **Form 29C** with the owner.
- The dealer keeps the trip register and inventory in prescribed forms. Sources disagree on whether these are Forms 29D/29E or 29E/29F ([Autocar Pro](https://www.autocarpro.in/news-national/morth-tightens-grip-on-used-vehicle-dealers-to-ensure-transparency-113707); [Professional Utilities](https://www.professionalutilities.com/authorisation-certificate-for-used-vehicle-dealership.php); secondary).
- The July 2026 **draft** (Form 29CA for dealer-to-dealer moves, a 6-month cap, transfers blocked on invalid RC, insurance or PUC) is **not notified** ([TeamLease RegTech](https://teamleaseregtech.com/updates/article/58087/draft-central-motor-vehicles-amendment-rules-2026/)).
- **Software for dealers needs no licence**, and we never take possession, so we are not a "dealer". But the dealer's statutory registers may have to be kept **on Vahan**. Our tool is a working copy and must not be sold as the legal register until the final rule says it can be.

**Is the RTO agent legal?**
- No central law licenses "RTO agents". MV Act s.93 licensing covers passenger and goods booking agents, not paperwork agents.
- Agents filling forms for owners are lawful. Some states and RTOs bar touts from their premises (state-specific, unverified).
- **The real problem is the informal payment.** The researchers themselves say part of the 10× premium "is informal payments at RTOs".
- **Prevention of Corruption Act s.9 (2018)** makes a **commercial organisation** liable if a **person associated with it** (including an agent performing services for it) gives an undue advantage to a public servant to obtain or retain business for it. The only defence is "adequate procedures" ([Ropes & Gray](https://www.ropesgray.com/en/insights/alerts/2018/08/key-amendment-to-indias-anti-corruption-legislation-has-significant-implications-for-multinationals); [Luther](https://www.luther-lawfirm.com/uploads/tx_fwluther/ME_Amendment_to_the_Indian_Prevention_of_Corruption_Act_v2.pdf); [Khaitan](https://khaitanco.com/thought-leadership/prevention-of-corruption-amendment-act-2018–booster-for-the-honest-or-the-corruptPrevention%20of%20Corruption%20(Amendment)%20Act%202018%20–%20Booster%20for%20the%20honest%20or%20the%20corrupt)). Directors with consent or connivance are liable under s.10.
- **A "managed transfer at a fixed ₹1,499" delivered through city agents, in a market where speed is often bought, makes our company the commercial organisation those agents act for.** A solo founder cannot build credible adequate procedures (audits, agent due diligence, monitoring) across RTOs.

**RC and challan data:**
- MoRTH's 2019 bulk-data policy was scrapped in 2020. A new **"Policy for Data Sharing from National Transport Repository" (18 Aug 2025)** reopens API and bulk access to defined recipients, who are treated as DPDP fiduciaries ([Mondaq on the MoRTH policy](https://webiis08.mondaq.com/india/data-protection/1679838/policy-for-data-sharing-ministry-of-road-transport-and-highways); [IFF](https://internetfreedom.in/less-than-2-for-your-name-and-home-address-how-vahan-and-sarathi-data-is-being-sold-online/); secondary).
- **Third-party "RC lookup" APIs that resell Vahan data are a known leak channel** (IFF reports records sold through apps and Telegram). Using them risks receiving unlawfully obtained data.
- **Use only data the dealer or owner enters**, or apply for access under the 2025 policy.

**Aadhaar and KYC of buyers and sellers:**
- The dealer has no statutory KYC duty beyond the forms. Owners do Aadhaar authentication for faceless transfer **on Parivahan**.
- We must **not perform Aadhaar authentication** (that needs AUA/KUA status), **not store full Aadhaar numbers** (masked copies only, per UIDAI practice under Aadhaar Act s.29), and collect ID copies only when a form needs them.
- Buyers and sellers are individuals. The dealer is the fiduciary and we are the processor; DPDP and SPDI rules apply.
- "Seller shield" status links must show only what the dealer recorded.

**Blockers:**
1. **The managed-transfer and agent marketplace** (PCA s.9 exposure, as above).
2. Third-party Vahan or challan lookup APIs.
3. Selling the tool as the statutory register before the final rule permits it.

**Compliance at launch for the software-only variant (about ₹35–60k on top of the baseline):**
- Processor terms with dealers.
- Masked-Aadhaar handling.
- OTP-gated document links for buyers and sellers.
- WhatsApp only after opt-in.
- No storage of the dealer's Vahan credentials.
- A rule library citing each notified rule; drafts labelled as drafts.
- Government fees passed through as a pure agent, or not touched at all.

**Residual risk (software-only):**
- A wrong state rule leads to a delayed transfer and a dealer complaint. Commercial.
- Seller challan liability if the dealer abandons a transfer. Commercial.

**Veto:** **Yes, for the managed-transfer model as pitched.** Running paid RTO transfers through agents, where informal payments are admitted to be part of the cost, carries unacceptable corporate criminal exposure under PCA s.9 for a solo founder. **No veto for a software-only desk**: dealer staff file on Vahan themselves, any agent is engaged and paid by the dealer directly, and we never broker agents or set "fixed price" outcomes.

**Must-have legal feature:** **Software only.** No agent marketplace, no fixed-price managed transfer and no fees collected for RTO work. Data comes only from what dealers and owners enter (no third-party Vahan lookups), with masked Aadhaar only.

---

## 3. Notes on the researchers' claims
- **A:** the "licence boundary" (we never issue, sign or file) is right. Add: no lead routing to CAs, and red flags that are disclosed, never "cleared".
- **C:** "public taxpayer-search data through a licensed GSP/ASP" is the right instinct. The **per-lead fee funnel** is the legal flaw.
- **D:** the 20% admin cap is current law (2020), not a pending Bill item.
- **E:** "legally grey" understates two things. Third-party Vahan lookups are a known leak channel, and managed transfers through agents engage **PCA s.9**.

---

## 4. Summary table

| idea | score | veto | must-have | biggest open question |
|---|---|---|---|---|
| A. Remit Desk | 8 | No | The CA selects and confirms every rate, with source paragraphs shown; treaty conditions are CA-answered checklists; rate choice logged; UDIN recorded and verified, never generated; no paid lead routing to CAs | Is the Form 146 offline-utility schema (XML/JSON) published, and will banks' real-time UDIN checks (ICAI–RBI MoU) flag certificates prepared outside a CA's own software? |
| B. EO Desk | 8 | No | The consultant confirms every authorisation's parsed EO terms, shown with the rule version before any alert or pack relies on them; the EODC certificate is a draft for the CA/CMA/CS to sign in their own DGFT account; no credential storage | Does a fees-capped limitation hold when a missed EO date costs an exporter duty plus s.28AA interest in lakhs? And has DGFT's online certifier flow (Appendix 4H) been extended to EPCG Appendix 5C? |
| C. GST Rescue Desk | 7 | No (if the per-lead-fee funnel is dropped) | Lawful data only: a contracted GSP's public API for status, GSTN OTP consent showing our ASP name for taxpayer data, no stored portal credentials, no scraping, no paid lead routing | Which GSTIN return-filing status endpoints are public (no consent) under current GSP terms, and at what per-call cost? |
| D. FCRA Desk | 7 | No | Donor- and project-level data only (no beneficiary data); every FC transfer to another entity flagged as prohibited under s.7; no permissibility opinions; written MHA/CBI/ED record-request procedure; India hosting | Will the revised FC-4 fields on the live MHA portal match the 2026 Rules before 31 Dec 2026, and how should a vendor respond to an FCRA s.23/24 production demand covering several NGOs' data? |
| E. Transfer Desk | 4 (software-only: 6) | **Yes for managed transfers via agents** (PCA s.9 corporate bribery exposure); No for software-only | Software only: no agent marketplace or fixed-price transfers, no third-party Vahan lookups, masked Aadhaar only, dealer staff file on Vahan themselves | Will the July 2026 draft (Form 29CA, 6-month cap) be notified, and will it let a private tool serve as the dealer's electronic register or require Vahan? |

**Overall view:** **A and B** are the cleanest, because the professional keeps the signature and we only prepare. **C** is clean once the paid lead funnel goes and a GSP contract is in place. **D** is clean but carries legal-process exposure tied to MHA. **E** as pitched carries real anti-bribery exposure, so it should be software-only or dropped.

---

## Round 2 — A2 Remit Desk

**Read:** /Users/rajakumar/ventures/research/cycle3-pivot.md in full. Same lens and calibration as round 1. I made 4 new searches: Form 128 under s.395 and buyer TDS under s.393(2); the PMLA notification for professionals; Form 41; and CA Act First Schedule Part I item (5).

**Score: 8/10 (unchanged). Veto: No.**

**Why the score holds and does not rise:**
- The core structure that earned the 8 is intact. The CA confirms every rate, the engine shows sources, red flags are disclosed and never "cleared", the UDIN is recorded and never generated, we do no filing or portal login, and there is no paid lead routing.
- Selling on diligence rather than throughput, and the "declined to certify" record, are genuine improvements in posture. But they repeat my round-1 must-haves, which were already credited.
- The four new parts add legal surface: the NRI property desk, editable vendor-declaration templates, fintech referrals and the public check. Each is manageable by design, but together they offset the gain. There is nothing that needs a licence and nothing a solo founder cannot run.

**What the new parts change (checked):**
- **NRI property-sale desk.** The lower or nil deduction application is now **Form 128 under s.395(1)**, read with Rule 213 of the Income-tax Rules 2026, filed on TRACES with the seller's PAN. The buyer's withholding duty is **s.393(2)**, the former s.195 ([ClearTax](https://cleartax.in/s/form-128-income-tax); [Sorting Tax](https://sortingtax.com/lower-withholding-certificate-section-395-income-tax-act-2025/); secondary).
  - **Sources conflict on the buyer's deposit mechanics.** One says no TAN is needed and a "Form 141" deposit applies from 1 Oct 2026; another says otherwise ([CalcGuru](https://calcguru.in/?p=2739), secondary).
  - **Do not hard-code the buyer-side process until it is checked against the Rules and CBDT.**
  - Property files carry the heaviest personal data in the product: sale deeds, PAN and Aadhaar of buyer and seller, passport or OCI details, bank accounts. FEMA questions on repatriation (NRO limits, the number of residential properties) are for the AD bank and the CA, not the tool.
- **The PMLA boundary for the CA.** Notification S.O. 2036(E) of 3 May 2023 makes practising CAs, CSs and CMAs **reporting entities when they carry out financial transactions for clients**, including **buying and selling of immovable property** and **managing clients' bank or securities accounts**. That brings KYC, record-keeping for 5 years, and reporting to FIU-IND ([Mondaq](https://www.mondaq.com/india/money-laundering/1372396/pmla-and-cas-inclusion-within-the-enforcement-ambit); [AZB](https://www.azbpartners.com/bank/notification-by-ministry-of-finance-under-prevention-of-money-laundering-act/); [TaxGuru](https://taxguru.in/chartered-accountant/professionals-covered-purview-pmla-act-2002.html); secondary).
  - Tax computation and certification alone are not covered.
  - **A CA who also handles the NRI's sale or proceeds is covered.** The desk must say so and must not be marketed as "end-to-end NRI property sale".
- **Form 41** replaced Form 10F. It is a statutory self-declaration under **s.159(8)(b)**, read with Rule 75, that the **non-resident files on the e-filing portal**, alongside a separate TRC ([ITD fn-41](https://www.incometaxindia.gov.in/documents/d/guest/fn-41); [Taxmann](https://www.taxmann.com/post/blog/opinion-old-vs-new-tax-rules-the-mandatory-filing-of-form-41-for-dtaa-benefits/); secondary). No template of ours can stand in for it.
- **Referrals and the public check.** Beyond Item (2) (fee-sharing), **Item (5)** of Part I of the CA Act's First Schedule treats a CA who "secures ... through the services of a person who is not an employee or partner" any professional business as guilty of misconduct. Items (6) and (7) bar solicitation and advertising ([TaxClue on items 5–7](https://www.taxclue.in/blog/first-schedule-chartered-accountants-act-1949-part-i-items-5-to-7-securing-work-soliciting-clients-and-advertising/), secondary).
  - So a fintech deal or public page that **steers remitters to a named CA** is a problem **even when the CA pays nothing**.

**Design constraints for the build:**
1. **Vendor-declaration template (no-PE and beneficial ownership).**
   - It ships **blank on facts**: no pre-ticked "we have no PE in India". The foreign vendor's authorised signatory fills it in and signs it.
   - The desk records the source of each document: uploaded by the vendor, uploaded by the remitter, or received through the direct vendor link. Every declaration is shown as **"payee self-declaration, not verified"**.
   - The remitter can edit the **cover email only**, never the declaration's factual fields after the vendor has signed. A declaration "signed" by the remitter on the vendor's behalf is blocked.
2. **Form 41 is a statutory e-filed form.** The desk collects the acknowledgement or a copy and checks the tax year and validity. It never generates a "Form 41 substitute". The TRC is checked separately, by period.
3. **"Declined to certify" record.**
   - It is internal to the CA firm, private and never shown to the remitter.
   - **No data is shared across firms**: no cross-firm payee or remitter blacklist and no "flagged elsewhere" signal. Sharing would breach the CA's confidentiality duty and the DPDP purpose limits, and invite defamation claims.
   - Keep it for the firm's documentation period (SQC 1, at least 7 years) and let the firm export it.
4. **Red-flag screens use only the firm's own data plus published CBDT criteria.** That includes "many remitters paying the same payee through this firm". No shared datasets, and no advice on restructuring a payment to avoid a flag (as in round 1).
5. **NRI property desk.**
   - Form 128 is the NRI's application on TRACES. The CA prepares the pack and the NRI, or the CA as an authorised user with their own login, files it.
   - **No storing of TRACES or e-filing credentials.**
   - Buyer TDS steps are shown with the rule and date. The buyer-side form and TAN requirement stay flagged until confirmed.
   - FEMA repatriation questions are shown as a checklist "for your AD bank", never as an answer.
   - A **PMLA notice** appears in the module: "If your firm buys or sells the property, or manages the client's money or accounts, you are a reporting entity under PMLA S.O. 2036(E)."
   - Masked Aadhaar only.
6. **Quarterly non-resident TDS tie-out.** It is built from uploads (challans, TDS return data or TRACES exports downloaded by the CA). No TRACES login automation and no stored deductor credentials. Differences go out as a list for the CA, never as an automatic correction filing.
7. **Free public check.**
   - Output is clearly **"information, not a Form 146 / certificate"**, with no field layout resembling Form 146, no UDIN field, and no signature block.
   - Every rate cites the Act section and treaty article, with the date.
   - Inputs are kept only for the session, or for 30 days if the user opts in.
   - **No CA directory, no "find a CA" button, and no CA names on PDFs produced for public users.** A CA-branded PDF exists only inside a signed-up CA's own workspace, for that CA's own clients.
8. **Fintech referral deals.**
   - **A fintech may refer CA firms to the software. We may not refer remitters to CAs**, with or without a fee (Items 2, 5 and 6).
   - No remitter or CA data goes to the fintech without that person's opt-in consent.
   - We never handle remittance funds, quote FX, or act as an agent of an AD bank or a PA-CB (cross-border payment aggregator).
   - Revenue share is for software subscriptions only.
9. **Remitter link.** Expiring, OTP-gated, sent only to the remitter's verified contact. It shows short end-user terms (information is for the CA; no reliance; the CA's certificate governs). Messages by email, or WhatsApp after opt-in.
10. **Rate engine.** As in round 1: the CA picks the rate; the choice is logged with user and time; the top-25 treaty tables are reviewed by a practising international-tax CA before launch and at each change, with the stored paragraph shown.
11. **Bank pack.** It contains only the CA-signed Form 146 PDF, the portal acknowledgement and the UDIN, with a covering note in the CA's name. We add nothing that a bank could mistake for our own attestation.
12. **Prepaid packs.** These are advance payments for our own service. GST at 18% is charged when the pack is sold (time of supply on advance); there is no cash refund outside the ToS; packs are not transferable. They fall outside RBI's PPI rules, as a closed system.

**Compliance at launch (about ₹60k–1.1 lakh one-time; insurance ₹25–60k a year):**
- Pvt Ltd company, plus ToS, privacy notice and processor terms reviewed by a lawyer (₹30–60k). The ToS cap liability at 12 months' fees, carve out fraud, and disclaim reliance for both the CA and the end user.
- Review of the treaty tables by an international-tax CA (₹25–50k, recurring).
- PI/E&O and cyber insurance.
- India hosting, CERT-In logging, a breach procedure, and processor terms in which the CA firm is the fiduciary. Until 13 May 2027, the written-consent clause for SPDI financial data lives in the CA's engagement letter.
- GST registration.
- A written policy that there are no paid leads and no CA referrals, applied to fintech contracts and the public page.
- The PMLA notice text and the FEMA "AD bank decides" text in the property module.

**Summary for the panel:** 8/10, no veto. A2 keeps the CA as the sole certifier and adds no licence-gated activity. The new parts (vendor declarations, the property desk, fintech referrals, the public check) are safe only with the constraints above: blank-fact templates, no CA routing, no cross-firm data, no stored credentials, and a PMLA notice. So the score holds rather than rises.
