# Cycle 1 panel review: legal (Indian technology lawyer)

**Date:** 2026-11-14
**Lens:** can a solo founder with no licence run this legally, and what compliance is needed from day one?
**Method:** I read the shortlist and the legal parts of the three source reports, then checked the rules that decide each idea (about 12 searches plus fetches of RBI, Meta, TRAI and law-firm pages). Where I could not reach a primary text, the source is marked *(secondary)*. This is a screening opinion for go/no-go, not formal legal advice. Each idea needs a ₹15–40k review of its ToS and privacy notice before launch.

---

## 1. Rules that apply to every idea (verified status as of 14 Nov 2026)

| Rule | What is in force now | What it means for us |
|---|---|---|
| **DPDP Act 2023 + DPDP Rules 2025** | Rules notified 13/14 Nov 2025. Rules 1, 2 and 17–21 (the Board) apply now. Rule 4 (consent managers) applies from about 13 Nov 2026. **Rules 3 and 5–16 (notice, consent, security, breach, children, retention) apply from 13 May 2027** ([SCC Online](https://www.scconline.com/blog/post/2025/12/26/digital-personal-data-protection-rules-2025-key-highlights/); [Storyboard18](https://www.storyboard18.com/amp/digital/breaking-govt-notifies-final-dpdp-rules-sets-staggered-rollout-with-key-obligations-for-data-fiduciaries-84201.htm)). MeitY's early-2026 plan to cut 18 months to 12 was **not notified**. Only an Oct 2026 Removal of Difficulties Order (wording fixes to ss. 9(1) and 10) was issued ([SS Rana](https://ssrana.in/articles/meity-plans-to-cut-short-dpdp-compliance-timeline-and-notify-cross-border-restrictions-for-sdfs/); [KS&K](https://ksandk.com/data-protection-and-data-privacy/dpdp-act-rules-2026-compliance-deadline/); [India Briefing](https://www.india-briefing.com/news/dpdp-removal-of-difficulties-order-2026-consent-data-audit-47274.html/), secondary) | Any launch now hits full DPDP duties within 6 months, so build to DPDP from day one. **Until May 2027, IT Act s.43A and the SPDI Rules 2011 still apply, and a sole proprietorship counts as a "body corporate".** Health and medical data is "sensitive personal data" there, so collecting it needs **written (electronic) consent**, a privacy policy and "reasonable security practices". This matters for B and E. |
| **IT Act + IT Rules 2021, as amended 10 Feb 2026 (in force 20 Feb 2026)** | Intermediary due diligence: published terms, a grievance officer, takedown timelines. The 2026 amendment requires **prominent labels and provenance metadata on "synthetically generated" audio, video and images**, and puts duties on providers of SGI tools ([SS Rana](https://ssrana.in/articles/government-notifies-information-technology-amendment-rules-2026/); [Business Today](https://www.businesstoday.in/technology/story/govt-tightens-rules-on-ai-generated-content-mandates-labels-and-faster-takedowns-515505-2026-02-10)) | It hits A (AI video invites, user pages) and B (synthetic voice). **CERT-In Directions (28 Apr 2022)** apply to all five ideas: report incidents within 6 hours and keep logs for 180 days in India ([CERT-In](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf), not re-checked). |
| **TRAI TCCCPR** | **Feb 2025 amendment:** promotional calls only from 140-series numbers, service and transactional calls from 1600-series numbers, and telemarketing from ordinary 10-digit numbers banned ([TRAI PR 11/2025](https://cms.trai.gov.in/sites/default/files/2025-02/PR_No.11of2025.pdf); [JSA](https://www.jsalaw.com/wp-content/uploads/2025/02/JSA-Prism-Telecommunications_February-2025_TCCCPR-amendments.Final_.pdf)). **TRAI's 10 Jul 2026 clarification:** the 1600 series is only for RBI/SEBI/IRDAI/PFRDA-regulated entities and government ([TRAI PR 91/2026](https://trai.gov.in/sites/default/files/2026-07/PR_No91of2026.pdf); [SCC Online](https://www.scconline.com/blog/post/2026/07/18/trai-clarifies-1600-and-140-series-number-framework/)). **Third Amendment, finalised 18 Sep 2026:** an A2P call is any call "initiated by software or an automated platform", including artificial voice. Senders must **declare the activity and their full set of calling numbers to the telco, recorded on DLT; undeclared calls are treated as UCC**. A termination charge of up to ₹0.05/min applies. The rules phase in at 30, 60 and 90 days after gazetting, with the A2P declaration at 60 days, so it is live now or within weeks. Escalating penalties run up to disconnection and a 1-year blacklist ([TRAI PR 119/2026](https://www.trai.gov.in/sites/default/files/2026-09/PR_No119of2026.pdf) (scanned PDF, read through secondary sources); [PolicyEdge](https://www.policyedge.in/p/trai-finalises-new-spam-rules-covering-ai-detection-robocalls-and-consumer-appeals); [IndiaLaw](https://www.indialaw.in/blog/food/trai-anti-spam-rules/)) | Decisive for B. It matters for the others only if they add SMS (DLT entity and template registration) or voice. |
| **RBI payment aggregation** | Under the PA Directions of 15 Sep 2025, a PA is an entity that "facilitates aggregation of payments made by customers to the merchants ... and **subsequently settles the collected funds** to such merchants". A payment gateway (PG) provides "technology infrastructure ... **without any involvement in handling of funds**" and "shall not fall within the scope" of the Directions (para 4(i), 4(j), 10(g)) ([RBI MD](https://rbi.org.in/SCRIPTs/BS_ViewMasDirections.aspx?id=12896)) | **A static or dynamic UPI QR or intent link (`upi://pay?pa=<host VPA>`) that pays the host's own UPI ID is not PA activity.** We never collect or settle funds, and the payer's UPI app does the routing, so we are not even a PG. Collecting our own fees as a **merchant** of Razorpay or Cashfree (including UPI AutoPay e-mandates) needs no licence. The line we must not cross: pooling money in our account, splitting or forwarding it, or "collecting on behalf of" hosts, suppliers or clinics. Prepaid credit packs usable only for our own service are **closed-system PPIs**, which need no RBI authorisation ([RBI PPI MD 2021](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12156), not re-checked). |
| **Consumer Protection (E-Commerce) Rules 2020 + Amendment Rules 2026** | Grievance officer: acknowledge within 48 h, resolve within 1 month. The **2026 amendment (gazetted 9 Sep 2026) makes the 2023 Dark Patterns Guidelines binding and requires a yearly self-audit and a displayed compliance certificate**, plus the "prior price" rule for discounts ([IndiaLaw](https://www.indialaw.in/blog/consumer/consumer-protection-e-commerce-amendment-rules-2026/); [Khaitan ERGO](https://www.khaitanco.com/sites/default/files/2026-09/Ergo_E-Commerce%20Amendment%20Rules_18%20September%202026.pdf); commencement reported as 1 Jan 2027, unverified) | Applies to **A and B** (consumer sales online). B2B tools (C, D, E) sell for a commercial purpose and are largely outside the Consumer Protection Act. |
| **Meta WhatsApp terms** | **Business Platform Terms s.4.7 (updated 23 Sep 2026):** providers of AI/ML technology, "including LLMs, generative AI platforms, general-purpose AI assistants", are strictly barred from accessing the platform directly or indirectly. A business may still use an AI provider as its solution provider ([Meta terms](https://www.facebook.com/legal/Meta-Terms-for-WhatsApp-Business-Platform)). **Business Messaging Policy (23 Sep 2026):** you may message a person only if **they gave you their number and opted in to receive your messages**. Do not use WhatsApp for telemedicine or health information where the law prohibits it. Escalation to a human is required for automation ([WhatsApp policy](https://whatsappbusiness.com/policy/)) | None of the five ideas is an "AI provider" on WhatsApp if the AI stays on the web and WhatsApp carries only notifications. **The opt-in rule is the real constraint. It breaks D's design (see below).** |
| **GST on our own fees** | Registration is compulsory above ₹20 lakh aggregate turnover for services (₹10 lakh in special-category states). Inter-state service suppliers below the threshold are exempt (Notif. 10/2017-IT) ([TaxHeal](https://taxheal.com/notification-no-102017-integrated-tax.html), secondary). SaaS attracts 18%. Exports to NRIs paid in foreign currency are zero-rated (LUT once registered). | Consumer ideas can wait for the threshold. **B2B ideas (C, D, E) should register voluntarily from day one**, because buyers want a GSTIN invoice for input tax credit. Cost: free registration plus about ₹1.5–2.5k/month for a CA to file returns. |
| **Advocates Act 1961** | Only enrolled advocates may practise law (ss. 29 and 33). Courts read "practice" broadly to include advice and drafting. **Bar Council of Maharashtra & Goa served a s.45 notice (up to 6 months' jail) on the advisory platform "Society First" on 2 Sep 2026** ([LiveLaw](https://www.livelaw.in/news-updates/bar-council-of-maharashtra-goa-warns-platform-against-giving-legal-advice-without-advocate-enrolment-548350)). A legal-tech case (*Prashant Upadhyay v. BCI*) is pending ([SupremeToday](https://supremetoday.ai/clash-of-traditions-high-court-scrutinizes-legal-tech-platforms-as-former-justice-questions-supreme-courts-foundational-verdicts-20250912103010a69fb3), secondary) | Decisive for D. A minor framing issue for C. |

**Baseline launch kit for any of the five (one-time ₹35–75k, then about ₹4–8k/month):**
- **Private limited company** (SPICe+, about ₹8–15k; annual compliance ₹25–50k). Do not run B or D as a sole proprietorship, because personal liability is unlimited.
- ToS, privacy notice and data-processing terms reviewed by a lawyer (₹15–40k).
- A named grievance officer (the founder is fine).
- Trademark filing (₹4,500 per class with the small-entity fee).
- CERT-In-ready logging.
- Meta Business Verification (free).
- Cyber/PI insurance once revenue starts (₹15–50k a year).

---

## 2. Idea by idea

### A. Nimantran: wedding invite, RSVP and shagun page. **Score 8/10, no veto**

**Payments: the researchers are right that a QR to the host's own VPA is not payment aggregation.** No funds touch us and there is no settlement. Under paras 4(i), 4(j) and 10(g) of the RBI PA Directions we are outside the regime. The risks are elsewhere.

**Blockers:** none that need a licence.

**Compliance at launch (about ₹40–70k one-time on top of the baseline):**
1. **Consumer E-Commerce Rules:** show the legal entity name, address and grievance officer (48-hour acknowledgement, 1-month resolution); a refund policy; all-inclusive prices; the "prior price" rule on festival discounts. **Dark patterns:** no fake "muhurat prices rise tonight" timers and no pre-ticked premium add-ons. Yearly self-audit certificate once the 2026 amendment starts.
2. **IT Rules intermediary duties.** Hosts publish photos, names and venues on our domain, so we need a user agreement, a takedown and abuse channel, and timelines. **If any invite uses generative AI** (AI-made couple portraits, cloned voices, AI-generated scenes), the 2026 SGI rules require a **visible "AI-generated" label plus embedded provenance metadata**. Plain template animation of real photos is the gray zone that ordinary editing may fall within.
3. **Copyright:** use only licensed or royalty-free music (no film songs, so no IPRS/PPL exposure), licensed fonts and licensed deity art. In practice this is the most likely legal claim (₹1–5k/month for a stock library).
4. **DPDP:** the RSVP form collects guests' names, phones and headcounts. The family itself is exempt (personal or domestic purpose, s.3(c)(i)), but **we are a fiduciary for anything we do for ourselves**. Show a one-line notice on the RSVP form, use guest data only for that event, never market to guests without separate opt-in, and auto-delete 90 days after the event.
5. **Page privacy:** an unlisted URL, `noindex`, and an optional PIN. A public page with an address and dates invites burglary.
6. **GST** is due only above ₹20 lakh, but **resellers (card printers) will want GST invoices**, so register when the reseller channel starts.

**Residual risk:**
- **Shagun fraud:** a fake page, or a hijacked one, showing a fraudster's VPA. Guests are not our consumers, but s.79 safe harbour depends on due diligence, and it is a reputational risk.
- Copyright notices about music.
- Religious-sentiment complaints about template imagery (rare).

**Veto:** No.

**Must-have legal feature:** **Host-verified shagun QR.** The VPA is entered only by an OTP-verified host. The UPI deep link goes straight to that VPA, and the page carries a "Money goes directly to <name>'s UPI ID. Nimantran never receives or holds it" line and a "report this page" button. Changing the VPA re-triggers OTP and notifies the host. This one feature keeps us outside PA and holds down the fraud risk.

---

### B. Roz: daily AI check-in call for elderly parents. **Score 4/10, no veto, but it is the hardest to launch cleanly**

**Blockers:**
1. **Wrong consenting party.** The paying child cannot consent for a mentally competent parent. The parent is the data principal (DPDP s.6), and the parent receives the calls (TRAI consent). Mood and medicine answers are **health data**. Until 13 May 2027 that means SPDI Rule 5 **written consent**, which a voice "yes" from a basic-phone user may not satisfy on its own. **For a parent with dementia, only a lawful guardian can consent** (DPDP s.9; Rules on persons with disability). A child without guardianship papers cannot.
2. **TRAI Third Amendment (A2P).** Every AI or robo call must come from numbers **declared to the telco and recorded on DLT**. Otherwise it is UCC, with escalating KYC and disconnection penalties. **The 1600 series is closed to non-BFSI companies (TRAI clarification of 10 Jul 2026)**, and the plan to call from a "familiar caller ID" is not available. Telcos now run AI spam-flagging (action on 3 complaints in 10 days plus an AI flag), so a daily robocall to elders risks being tagged or blocked. That is a legal and an operational kill risk.
3. **"Scam shield" scope:** it must **never** monitor, record or intercept the parent's other calls or SMS, and must not install a monitoring app. That would be interception under the Telecommunications Act 2023 and the IT Act ss.43/66/69 and would bring criminal exposure. Self-reported Q&A only.

**Compliance at launch (about ₹60k–1.2 lakh one-time, ₹5–10k/month):**
- Pvt Ltd plus insurance.
- An Indian-licensed CPaaS (Exotel or similar) that files the **A2P declaration and DLT entry**, with entity DLT registration of about ₹6k. Plivo- or Twilio-style foreign routing will not work for Indian termination.
- Recorded consent artefacts kept for the life of the service plus the limitation period.
- A notice in the parent's language (DPDP s.5(3)).
- An "AI call" disclosure at the start of every call.
- Retention limits on voice recordings.
- A DPA with the STT/TTS/LLM vendors and no training on recordings.
- "Not an emergency service; call 112" in the ToS, in every child onboarding, and in the escalation messages.
- **Consumer E-Commerce Rules and Dark Patterns:** easy cancellation (no subscription trap).
- UPI AutoPay or card e-mandates only through a licensed PA, with pre-debit notices handled by the PA.
- NRI payments through a PA-CB (export of services, zero-rated).

**Residual risk:**
- Missed-emergency or missed-scam claims. Consumer commissions can strike down unfair exclusion clauses under CPA 2019, so the disclaimer is not a full shield.
- Elder-abuse optics if a child uses it to surveil a parent.
- Telco blocking.
- A medicine-adherence feature drifting into medical advice. Keep it non-diagnostic, with no dosage talk; otherwise telemedicine and medical-device questions arise.

**Veto:** **No, conditionally.** It can be run without a licence. I would veto any design that relies on the child's consent, calls from undeclared numbers, or monitors the parent's communications.

**Must-have legal feature:** **A first-call consent flow addressed to the parent, in their language.** "This is an automated call from Roz, arranged by <child>. We will ask about your day and share a summary with <child>. Press 1 to agree, 9 to stop at any time." The flow records the keypad consent and follows up with an SMS/WhatsApp confirmation link, so the consent is written. No data reaches the child until this is done.

---

### C. BidSaathi: GeM and tender bid-preparation copilot. **Score 8/10, no veto (the cleanest)**

**Blockers:** none. It is B2B, needs no licence, and the user uploads documents the user already holds.

**Compliance at launch (about ₹30–50k one-time on top of the baseline):**
1. **Portal terms (GeM/CPPP):** **upload-only**: no scraping, no captcha bypass on CPPP, and never logging in with sellers' GeM credentials. Circumventing access controls risks IT Act s.43 and portal bans for the seller. I could not retrieve the current GeM Terms of Use (gem.gov.in/termsCondition), so this is the open item. The GTC grants GeM rights over seller submissions; it says nothing that restricts the seller from analysing its own downloaded bid. ([GeM GTC](https://assets-bg.gem.gov.in/resources/pdf/GTC_on_GeM_v1.10_31Jan19.pdf), old version.)
2. **The document vault is the main data risk.** It holds proprietors' PAN, Aadhaar, bank and ITR records. Store **masked Aadhaar only**, encrypt at rest, follow CERT-In, honour DPDP access and erasure requests, and sign a DPA with the LLM vendor (no training on data).
3. **Advice boundary.** Phrase output as "requirements extracted from page X of your bid", not as a legal or procurement opinion. Cap liability at fees paid. That cap is enforceable B2B because the Consumer Protection Act excludes commercial-purpose buyers.
4. **Consultant plan:** the consultant is the fiduciary for its clients' data and we are its processor, so we need processor terms. **No cross-client data use, and a conflict warning when two clients on one consultant account open the same bid.** Bidder documents are visible to rivals inside GeM, and shared consultants raise collusion optics under GeM terms and the Competition Act s.3(3)(d).
5. **GST registration** from day one. **WhatsApp reminders** only to users who opted in.

**Residual risk:**
- A missed clause leads to a lost bid and an angry customer. This is commercial rather than regulatory, and the cap plus page citations contain it.
- Commission to GeM consultants is fine. Revenue share to CAs in practice may be restricted by the ICAI Code (see D).

**Veto:** No.

**Must-have legal feature:** **Page-cited output with a "verify before you submit" banner and a liability cap at fees paid**, accepted at sign-up.

---

### D. 45 Din: MSE late-payment recovery and ODR case pack. **Score 5/10, no veto, but needs redesign before launch**

**Blockers:**
1. **Unauthorised practice of law.** A tool that sells a **₹1,499 "ODR case pack"** and a **"pre-ODR notice"** for each matter is drafting claims for a quasi-judicial forum (MSEFC conciliation and arbitration) for a fee. Under the broad reading of ss. 29 and 33, and given the BCMG's s.45 notice to Society First in Sep 2026, that is the kind of activity a State Bar Council challenges.
   - Self-help software is defensible: the supplier signs and sends its own statement of account, and the supplier fills its own ODR form. A paid "legal notice" product is not.
   - Note: the ODR portal reportedly **requires no notice before filing** ([CalcGuru](https://calcguru.in/?p=9719), secondary), so the "notice" step is commercially optional anyway.
2. **WhatsApp opt-in breaks the design.** The buyers (the supplier's customers) never gave their number to us and never opted in to our WABA. Sending reminders to them from our number breaches the Business Messaging Policy, with a risk of number ban and quality downgrade.
   - Fix: send **from the supplier's own number**. Either use click-to-chat or share-sheet from the supplier's WhatsApp, or use the supplier's own WABA through Embedded Signup with us as Tech Provider. Use email for formal steps.
   - SMS would require the supplier as principal entity on DLT with registered templates.
3. **Accuracy of statutory claims.** Traders (NIC 45–47) and medium enterprises cannot file. A Udyam date after the supply, or the wrong agreed days, makes the "statutory interest" and "your 43B(h) disallowance" lines **wrongful demands** sent in the supplier's name.

**Compliance at launch (about ₹60k–1 lakh one-time, including a written UPL opinion from disputes counsel at ₹25–75k):**
- Rename and re-scope: "statement of account / payment reminder / ODR data export". **Nothing labelled "legal notice"**, no opinion on the merits, and no per-matter legal-document pricing. Fold the export into the subscription.
- **Eligibility gate** (Udyam micro or small, non-trader, supply after registration) before any MSMED or 43B(h) language appears.
- Optional handoff to independent advocates whom the supplier pays directly. No referral fee and no fee-sharing, because BCI rules bar advocates from soliciting (Rule 36) and from paying non-advocates or lending their name to a lay agency.
- **UPI links only to the supplier's own VPA or own PA account.** Never collect into our account (that would be PA activity). No invoice-discounting or lending tie-ups unless we comply as a Lending Service Provider under RBI's Digital Lending Directions.
- DPDP: we are processor for the supplier, and Tally data includes individual proprietors' details, so we need processor terms.
- GST registration.
- **CA revenue share:** check the ICAI Code of Ethics (Chartered Accountants Act, First Schedule, Part I, clauses 2–3) before paying commission to CAs in practice. A CA reseller plan, where the CA buys the plan and bills its own clients, is safer.

**Residual risk:**
- A Bar Council complaint from local lawyers, the most likely source.
- A buyer disputes a wrongful demand.
- The supplier blames us for a damaged relationship.

**Veto:** **No, conditionally.** It needs no licence once redesigned. **As currently pitched (per-pack ₹1,499 legal case packs, "pre-ODR notice", reminders from our WhatsApp number), I would not launch it.**

**Must-have legal feature:** **Supplier-sent, supplier-signed messages only.** Every reminder goes from the supplier's own WhatsApp or email after a one-tap approval. It is worded as a business statement of account, never a "legal notice", and is gated by the MSE eligibility check before any statutory-interest wording appears.

---

### E. OPD on WhatsApp: clinic token queue and recall. **Score 7/10, no veto**

**Blockers:** none. **It is not telemedicine**: the Telemedicine Practice Guidelines 2020 govern a registered medical practitioner (RMP) consulting remotely ([MoHFW](https://www.mohfw.gov.in/pdf/Telemedicine.pdf), not re-checked). **It is not a clinical establishment**: registration under the Clinical Establishments Act or a state act is the clinic's duty. No ABDM integration is required.

**Compliance at launch (about ₹30–50k one-time on top of the baseline):**
1. **The researchers' claim that "no clinical data" means a small DPDP surface is only half right.** A patient's name and phone plus *which doctor*, a visit time and a follow-up date reveal health information (a gynaecologist, psychiatrist or skin/VD clinic).
   - Treat it as **SPDI now**: electronic consent at the QR scan, a privacy policy and reasonable security. Treat it as DPDP personal data from May 2027.
   - **The clinic is the data fiduciary and we are its processor.** Clinic sign-up must include processor terms.
   - **Never reuse patient numbers across clinics or for our own marketing.** Doing so makes us a fiduciary and breaks Meta's opt-in rule.
2. **Children:** paediatric tokens are booked on a parent's phone. DPDP's verifiable parental consent rule (from May 2027) has a health-services carve-out for clinical establishments. Rely on it only for queue purposes.
3. **WhatsApp:** queue messages inside the 24-hour patient-started window are fine. **Recall reminders weeks later need an explicit opt-in** at token time ("Remind me for follow-up? Yes/No") and a STOP option. Keep content generic ("your follow-up at Dr X's clinic is due"), with no diagnosis. Never let doctors send prescriptions or advice through the bot, because that is telemedicine and Meta s.3 territory.
4. **NMC advertising and solicitation rules for doctors:** no patient-facing ratings, rankings or "find a doctor" directory, and no promotional broadcasts on the clinic's behalf. "Doctor running late" and recalls to the doctor's own patients are fine.
5. **Pricing:** the "₹1 per token" prepaid packs are closed-system PPIs (no RBI authorisation), provided they are usable only for our service. Subscriptions go through a licensed PA. GST registration.

**Residual risk:**
- A data leak from the public live-status page. Show token numbers only, never names.
- Meta number-quality throttling of the single shared number.
- A clinic over-messaging patients under our number.

**Veto:** No.

**Must-have legal feature:** **A consent and notice screen at QR scan, in the patient's language.** "<Clinic> uses <Product> to manage your token. Name and phone only. Delete anytime: reply STOP." The recall opt-in is separate and unticked by default. Clinic-signed processor terms go with it, and the system stores no clinical fields.

---

## 3. Where I part ways with the researchers
- **A:** "Near-zero regulatory risk" is right on RBI. It misses shagun-VPA fraud, intermediary duties, the 2026 synthetic-content labels and music copyright.
- **B:** The TRAI point is correct. The researchers miss that **the parent, not the paying child, must consent (in writing for health data until May 2027)**, that the 1600 series is unavailable, and that telco AI spam-tagging is a live threat to a daily robocall.
- **D:** "Show disclaimers and recommend CA review" understates the risk. **The paid case pack and notice are the legal exposure, and messaging buyers from our number breaks Meta's opt-in rule.**
- **E:** "No clinical data stored" does not mean no health data. Visiting a named specialist is health-revealing.
- **All:** The DPDP clock is 13 May 2027 for core duties. That is inside the 3–6-month revenue window, so DPDP-grade consent and notice should be in the MVP, not a v2.

---

## 4. Summary table

| idea | score | veto | must-have for MVP | biggest open question |
|---|---|---|---|---|
| A. Nimantran | 8 | No | Host-verified shagun QR: OTP-verified host's own VPA, a "money goes directly to <name>, we never hold it" line, a report-page button | Do template-animated photo invites count as "synthetically generated information" needing labels under the Feb 2026 IT Rules, or only true generative-AI content? |
| B. Roz | 4 | No (conditional: veto if it relies on the child's consent, undeclared numbers, or monitors the parent's calls/SMS) | A parent-addressed first-call consent in their language (AI disclosure, keypad "1 = agree / 9 = stop", SMS confirmation) before any data reaches the child | Will telcos' AI spam-tagging under the Sep 2026 TCCCPR amendment let a declared daily A2P call reach elders unflagged, and does keypad plus SMS consent satisfy SPDI "written consent"? |
| C. BidSaathi | 8 | No | Page-cited output plus a "verify before you submit" banner and a liability cap at fees paid; upload-only, no portal scraping | The current GeM/CPPP Terms of Use on third-party tools and automated access (not retrievable today), and conflict rules for consultants serving rival bidders |
| D. 45 Din | 5 | No (conditional: do not launch the per-pack "legal case pack / pre-ODR notice" and our-number WhatsApp design) | Supplier-sent, supplier-signed statements of account (never "legal notice") from the supplier's own WhatsApp/email, behind an MSE eligibility gate | Would a State Bar Council treat a paid ODR claim-pack generator as practice of law under ss. 29/33/45 (*Upadhyay v. BCI* pending), and can CAs in practice take our revenue share under the ICAI Code? |
| E. OPD on WhatsApp | 7 | No | A QR-scan notice and consent screen (name and phone only, STOP to delete), a separate unticked recall opt-in, clinic-signed processor terms, no clinical fields | Is token-plus-doctor identity "medical records and history" under the SPDI Rules (needing written consent now), and does DPDP's health carve-out for children cover a processor acting for the clinic? |

**Overall view:** none of the five needs a licence. **C, A and E** can launch legally in two weeks on a standard kit (Pvt Ltd, privacy notice, consent screen, grievance officer, GST). **D** must drop "legal notice" framing and messaging from our own number. **B** carries the heaviest day-one compliance (TRAI A2P declaration plus parent-side written consent) and the most liability.

---

## Round 2 (pivot)

**Read:** /Users/rajakumar/ventures/research/cycle1-pivot.md. Same persona and lens. I made 2 new searches (GeM payment terms and GeM incident policy). The rule base from round 1 still applies. I give credit only where a change actually removes a legal objection. Changes that only adopt round-1 must-haves I had already assumed earn nothing extra.

### C2. GeM Bid Desk (consultant operating system). **Score 7/10 (down from 8), no veto**

**What improved (legally):** upload-only intake, page-cited extraction, the "verify before you submit" banner and the liability cap are all kept. They were my round-1 must-have, so they hold the score; they do not raise it. Caching the extraction by bid number is fine, because a GeM bid document is the buyer's published document, not client data.

**What is still wrong, or newly wrong (five new legal surfaces):**

1. **Post-award grievance and escalation pack.**
   - *Safe as long as it stays administrative.* Buyers must pay within **10 days of the CRAC**, with **penal interest at 1% a month, prorated** (Finance Ministry OM of July 2020, via [StaffNews](https://www.staffnews.in/2020/07/charging-of-interest-on-delayed-payments-in-government-e-marketplace-gem.html) and [ABCAUS](https://abcaus.in/msme/charging-interest-delayed-payments-msmes-gem.html); 2026 wording not re-checked). GeM's Incident Management Policy treats delays after the scheduled CRAC date as a "deviation" ([GeM IM Policy v14.1](https://assets-bg.gem.gov.in/resources/pdf/incident_management_policy_v14.1.pdf)). A pack that assembles order, CRAC, invoice and an interest computation for a **GeM incident or a CPGRAMS complaint** is a support ticket, not practice of law.
   - *The 45 Din problem returns* the moment the pack becomes an **MSEFC/ODR claim or a "legal notice" to a government buyer**. A consultant who is not an advocate, using our tool to draft quasi-judicial claims for a fee, is the Advocates Act ss. 29/33/45 exposure I flagged for D. Cap the pack at GeM incident, CPGRAMS and an "ODR data export". It must not be a drafted claim.
2. **Consultant billing.**
   - We are invoicing software, and **the consultant is the supplier**. Invoices go in the consultant's name and GSTIN with the Rule 46 CGST fields; unregistered or composition consultants issue a bill of supply. E-invoicing (IRN) applies only above ₹5 crore AATO (from memory, not re-checked), which few consultants reach.
   - The UPI link must pay **the consultant's own VPA or own PA account**. If we collect the client's fee through our Razorpay account and pass it on, that is PA activity under the 15 Sep 2025 Directions.
   - Because we never collect the consideration, we are not a GST e-commerce operator with TCS duties.
   - Tax correctness stays the consultant's responsibility: put a disclaimer in the ToS.
3. **The vault of seller KYC-type documents is now multi-party.**
   - For consultant-managed sellers, **the consultant is the data fiduciary and we are its processor**. We need a processor agreement with each consultant and a notice template the consultant gives its clients. For self-serve sellers, we are the fiduciary.
   - Sole-proprietor sellers' PAN, bank statements and ITRs are personal data, and **bank details are SPDI "financial information"**. Until 13 May 2027 that needs written (electronic) consent from the seller itself; the consultant's say-so is not enough.
   - **Aadhaar: masked only.**
   - **Never store GeM passwords or OTPs.** GeM's IM policy treats fake or benami credentials as grave incidents, and holding credentials makes us the honeypot.
   - Role-based access per consultant staff member, audit logs, CERT-In 6-hour reporting now, DPDP 72-hour breach notice from May 2027.
   - Delete on offboarding (for example, 30 days after the consultant–client link ends).
4. **WhatsApp expiry alerts repeat D's opt-in flaw.**
   - Alerts to the consultant are fine. Alerts to the **seller-client are not**: the consultant typed in that number, and the client never gave it to us or opted in to our number (Meta Business Messaging Policy, Sep 2026).
   - Sending "prepared by <consultant>" messages from our number also invites display-name and impersonation problems.
   - Fix: a one-tap client opt-in (OTP or "START" via a wa.me link) at invitation, or the consultant's own WABA through Embedded Signup with us as Tech Provider.
5. **Price memory with several clients on the same bid is a competition and confidentiality risk.**
   - The design expects one consultant serving several rival sellers on the same bid (that is why the cache exists).
   - Reusing client A's L1 price and rank to advise client B, or showing both clients' prices on one bid, is (a) a breach of client confidence unless each client consents, and (b) **bid-rigging optics under Competition Act s.3(3)(d)**. The 2023 amendment's hub-and-spoke proviso extends the presumption to a party that "participates in furtherance" without being a competitor: that is the consultant, and arguably the tool.
   - Needed: a same-bid conflict flag, no cross-client price fields visible on the same bid, and opt-in aggregation only.
6. **Branding.** GeM's IM policy lists "impersonation / unauthorised use of brand name/logo" as a grave incident ([GeM IM policy](https://admin.gem.gov.in/news/admin/showFile/IMPolicyupdatedversion13.11573137252.pdf)). **Do not lead the product name with "GeM" and never use GeM's logo.** Use a descriptive form such as "Bid Desk, for GeM sellers", with a "not affiliated with GeM" line.

**Veto:** **No.** No licence is needed and every issue above is fixable by design and contract. The score falls by one because the product now holds far more third-party data, sends messages to people who have not opted in, and comes close to quasi-judicial drafting.

**The one change that would raise it to 8:** **a client-invite flow in which each seller client accepts once by OTP on their own phone.** That single step gives (i) DPDP and SPDI consent for the vault, bank documents included, (ii) WhatsApp opt-in for alerts, and (iii) an explicit yes or no on whether their prices may feed the consultant's price memory. It fixes items 3, 4 and 5 in one screen.

### A2. Nimantran for printers (B2B2C reseller). **Score 7/10 (down from 8), no veto**

**What improved (legally):**
- **The video is now optional and watermarked, not the product.** That cuts the exposure to 2026 synthetic-content labelling and the music-copyright risk. This is a real improvement.
- Most revenue is now B2B credit sales to printers, which sit largely outside the Consumer Protection Act. Printers are mostly GST-registered, so invoice them with GST and they claim ITC. Register for GST now.
- Prepaid printer credits usable only for our pages are **closed-system PPIs** (no RBI authorisation), provided they are not transferable, not redeemable for cash, and not usable for third-party goods.
- My round-1 must-have (the OTP-verified host's own VPA) is adopted.

**What is still wrong, or new because of the printer layer:**

1. **VPA substitution.** The pitch says "the printer creates a family's page". If the printer can type or change the shagun UPI ID, the must-have is defeated: a dishonest printer or an employee can swap in their own VPA on 500 guests' phones. The VPA must be entered and changed **only by the host, on the host's phone, by OTP**.
2. **Guest-data harvesting.** For a printer, every guest phone number collected by RSVP is a sales lead. DPDP treats the printer as a business, so the family's domestic exemption does not cover it. If the printer can see or export guest lists, we are enabling misuse of data we collected under our own notice.
   - Printer access must end at design and wording. The host owns the RSVP dashboard and guest contacts.
   - The reseller terms bind the printer to processor-style limits: use data only for that order, no export, delete on hand-over.
3. **Elder approval on WhatsApp has the same opt-in flaw.** The printer types in the elder's number, and the elder never opted in to our number.
   - Fix: send the approval link from the printer's or the host's own WhatsApp (share sheet), or make the elder's first tap an opt-in.
   - The host's OTP verification is a valid opt-in for the host's own number.
4. **We still owe the family.** Under CPA 2019 s.2(7), a person who uses a service with the buyer's approval is also a "consumer". The family can therefore sue us as well as the printer over a broken page or a wrong date. End-user terms still need to be accepted at the host's claim step. Direct sales at ₹699 remain fully under the E-Commerce Rules, the 2026 amendment and the Dark Patterns Guidelines.
5. **Printer-uploaded content.** Printers routinely reuse copied card art, deity images and film songs. To keep s.79 safe harbour, the reseller agreement and the user agreement must prohibit infringing content, there must be **no free audio upload** (licensed library only), and there must be a takedown channel.
6. **Smaller items.**
   - The tracked "make yours" link: count clicks in aggregate only, with no identification of guests.
   - Mundan and birthday pages carry children's photos: no profiling or ad targeting (DPDP s.9(3)).
   - State the ₹399–699 resale price as a recommendation, not a contractual minimum. Resale price maintenance is negligible risk at our size, but it is avoidable.

**Veto:** **No.** No licence is needed; these are product and contract fixes. It is one point lower than A because the printer becomes a third party between us and the family, in the money path (the VPA) and the data path (guest lists), until the hand-over is designed.

**The one change that would raise it to 8:** **a host-claim hand-over step.** The printer builds the page, and the host then claims it by OTP on their own phone. That claim accepts the end-user terms and gives the WhatsApp opt-in. From then on only the host can set or change the shagun VPA and see guest RSVPs and phone numbers; the printer keeps rights over design and wording only.

### Round 2 table

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| C2. GeM Bid Desk | 7 | No | Client-invite OTP flow: each seller gives its own consent (vault incl. bank docs), WhatsApp opt-in, and a price-memory choice. Plus no GeM credentials stored, masked Aadhaar, a same-bid conflict flag, and a product name/logo not implying GeM affiliation | Does the 2023 hub-and-spoke proviso to Competition Act s.3(3) expose a consultant (and its tool) that prepares rival bids on the same GeM bid? Does the current GeM GTC/IM policy restrict consultants running seller accounts? (GeM ToU still not retrieved) |
| A2. Nimantran for printers | 7 | No | Host-claim hand-over: the host OTP-claims the page, and only the host sets the shagun VPA and sees guest RSVPs/phones; the printer edits design and wording only | Under DPDP, is the printer a data fiduciary for family and guest data, needing its own notice? Will small Tier-2 printers actually sign and keep reseller data terms? |

**Round 2 view:** both pivots stay licence-free, but each adds a third party (consultant or printer) between us and the people whose data and messages we handle. Each scores 7 now and reaches 8 only with a consent-and-hand-over step on the end user's own phone.
