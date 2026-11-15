# Cycle 3 research: professionals who serve many clients and already hold their data (India, as of 2026-11-14)

**Brief.** Find a job that one professional repeats for 20–500 clients in Excel and WhatsApp today. The job must carry a dated legal duty or sit on a money flow, and the professional must be willing to pay per client. Lessons from cycles 1–2: the passing idea sat on a money flow, was sold to a professional who serves many end customers **and already holds the data the product needs**, involved heavy workflow that free AI cannot copy, and had **proven per-unit spend**. Near-misses failed on "no proof the payer pays", "the channel does not hold the data", and "a free tool or AI-built clone already exists".

**Hard constraints.** Software only; a solo founder plus an AI coder can build it in about 4–6 weeks. No licence-gated activity: we never certify, audit, file as an agent, give legal opinions or sell insurance. No inventory. Revenue within 3–6 months.

**Excluded by the brief, or reviewed in cycles 1–2:** GeM/tender bid desk, RERA QPR desk, export realisation/eBRC, EPR, GMP, fire Form B, MSME late-payment chasing, CA notice desks for GST/IT notices, and generic practice-management suites. I also checked `cycle1-*.md` and `cycle2-*.md` and left out what they already covered or rejected: NGO 80G receipts and Form 10BD, the PF/ESI consultant desk, the pollution-consent tracker, trademark journal watch, valuer reports, the bank stock-audit desk, the insolvency claims desk, the housing-society audit desk, the panel-advocate Title Desk, and labour-code kits (`cycle2-distribution.md` "Considered and rejected"; `cycle1-smb-services.md` Idea 5; `cycle1-signals.md` Idea 6).

**Method and conventions.** I ran about 75 web searches and page reads on 2026-11-14. Every factual claim carries a URL and the source's date. "(accessed 2026-11-14)" means the page showed no clear date. **UNVERIFIED** marks a claim I found in only one weak source, or a page I could not open. Prices marked **proposed** and channel costs marked **estimate** are my own assumptions, not facts. Arithmetic marked **computed** is mine, done on the cited inputs.

---

## Part A — Screening: which professional workflows pass the cycle-1/2 filter

| Professional | Repeated per-client job | Dated duty / money flow | Already holds the data? | Tools today | Verdict |
|---|---|---|---|---|---|
| **CAs certifying foreign remittances (Form 146, formerly 15CB)** | One certificate per taxable outward remittance: nature of payment, Act vs DTAA rate, TRC and treaty forms, TDS, then upload to the e-filing portal | Every remittance; Form 145 must be filed **before** the money leaves; TDS due by the 7th. About **12 lakh 15CB per year** | Yes. The CA receives the invoice, agreement, TRC and bank form for every remittance | BDO's enterprise remittance product; CA tax suites show no confirmed module; Excel | **Idea 1, top pick** |
| **CAs serving FCRA-registered NGOs** | FC-4 annual return with a CA certificate; utilisation certificates for instalments; new FC-6F declaration | FC-4 due 31 Dec (revised format from FY26); FC-6F due **21 Jun 2027**; penalties of 30% of misused amounts. ₹22,974 crore in foreign contributions in 2024-25 | Yes. The CA audits the NGO's books and bank accounts | NGO-side tools (Sevastack, free) claim FC-4 tracking; I found no CA-side multi-NGO working papers | **Idea 2, top pick** |
| **Practising company secretaries (Rule 9B demat)** | PAS-6 share-capital reconciliation, half-yearly, per ISIN, certified by a practising CS or CA | Due 29/30 Nov and 30 May; penalty under s.450. 1 lakh+ unlisted issuers at NSDL alone | Partly. The CS holds the register of members; the RTA holds the BENPOS file | Generic ROC trackers (CSync, Gen Complaw); no PAS-6 reconciler found | **Idea 3** |
| **MSME subsidy consultants and CAs** | State incentive claims: interest subsidy, SGST reimbursement, capital assistance, filed every year for 5–10 years per unit | Gujarat paid ₹1,100 crore to 14,853 units in one release (Oct 2026); Maharashtra had ₹7,500 crore pending (Dec 2025) | Yes. Loan statements, GST returns and investment certificates | Discovery sites (startupgrantsindia); I found no claim-management software | **Idea 4** |
| **State-recognised "competent persons" (lifting machines, hoists, pressure plant)** | Periodic thorough examination and certificate per equipment item, per factory | Factories Act s.28 (6 months) and s.29 (12 months), with a register; certificates sell at ₹500–900 each | Yes. They hold each client's equipment list and past certificates | Paper and Excel; no Indian software found | **Idea 5 (wildcard)** |
| Advocates: cause lists and hearing dates | Daily cause-list tracking | Hearing dates | Partly | Free official eCourts app, CaseSync (free), Court Click, LawStar, VakeelSaathi from ₹499/month | Reject: free and crowded |
| Trademark agents: journal watch, renewals | Weekly journal watch; 4-month opposition window | Opposition deadline | Yes | Entermark, QuickCompany, Iolite, Intepat (also rejected in cycle 2) | Reject |
| Insurance POSPs and agents: renewals, claims | Renewal reminders; claim help | Policy expiry dates | Yes | Broker platforms give free apps (PBPartners and others); commissions cut after GST exemption | Reject: free tools, low willingness to pay |
| Insurance surveyors | Survey report within 15/30 days | Claim settlement | Yes | Insurers' own apps (Future Generali i-MoSS, HDFC ERGO); RAMP Global has an exclusive deal with IIISLA | Reject: buyer-controlled rails |
| CS: ROC annual-filing trackers | AOC-4, MGT-7, DIR-3 KYC | Annual dates | Yes | CSync from ₹1,600, Gen Complaw ₹20,000/yr, CSTrax, a Vercel-hosted "FirmComply" clone | Reject: crowded |
| Travel agents: TCS on overseas packages | 5%/20% TCS per booking | Quarterly TCS return | Yes | Budget 2026 cut TCS to a flat 2% from 1 Apr 2026, so most of the pain is gone | Reject |
| CAs: gratuity valuation under the labour codes | AS 15 / Ind AS 19 valuation per client | Year-end accounts | Partly | Actuarial firms; Patron quotes ₹5,000 for a small company | Reject: actuarial valuation still expected even for SMCs, so licence-adjacent |
| Maharashtra leave-and-licence agents | Rent agreement e-registration; renewal every 11–24 months | Agreement expiry | Yes | IGR portal; doorstep consumer services | Reject: no agent count; low willingness to pay (UNVERIFIED) |
| Loan DSAs, stock statements for bank limits | File tracking; monthly drawing-power statements | Loan money | Yes | Lender-owned rails | Reject: lending-adjacent (brief) |

Sources for the rejected rows are in Part D.

**What the screen shows.** The surviving ideas share one shape. **The professional signs or files something statutory, one unit at a time** (a certificate, a return, a claim). **The fee per unit is already being paid** today. **The inputs already reach the professional's inbox** for that reason. Nobody has built the multi-client working-paper layer, because each niche looks small from outside. Two of the five (Ideas 1 and 2) also have **a 2026 rule change that raised the cost of getting it wrong**: CBDT's August 2026 drive against 15CB issuers, and the June 2026 FCRA Rules with their 30% penalties.

---

## Part B — Five ideas

### Idea 1 — "Form 146 Desk": working papers, treaty-rate engine and portal file for CAs who certify foreign remittances

**One-line pitch.** For every outward remittance a CA certifies, the desk builds the defensible file:
- the nature of the payment;
- the Income-tax Act 2025 rate against the DTAA rate;
- the TRC and treaty-form validity check;
- grossing-up and the TDS amount;
- red-flag screens that mirror CBDT's 2026 verification drive;
- the Form 146 data ready for the e-filing portal, with a UDIN-stamped register.

Recurring monthly remittances (software subscriptions, royalties, consultancy) are copied forward in one click.

**The professional and count.**
- **CAs in practice:** 1,59,557 members held a certificate of practice and there were 98,967 registered firms, per Careers360's ICAI report ([Careers360, 2025](https://finance.careers360.com/articles/icai-student-and-member-report-2025)). Only a subset certify remittances; that subset is **not counted anywhere** (UNVERIFIED).
- **Concentration:** CBDT said "a large number of Form 15CB certificates were issued by a relatively small group of professionals" ([TaxGuru, 19.08.2026](https://taxguru.in/?p=1070660)). So heavy users exist, and that is both a sales target and a risk (see "Biggest risk").

**The repeated job and its dated duty / money flow.**
- **Volume.** About **12 lakh Form 15CB** (now Form 146) and **44–45 lakh Form 15CA** (now Form 145) were filed per year on average over the past five years, according to the Income Tax Department's notes on the new forms ([fn-146](https://www.incometaxindia.gov.in/documents/d/guest/fn-146); [fn-145](https://www.incometaxindia.gov.in/documents/d/guest/fn-145); figures read from the search-engine extract, because both pages block automated download, accessed 2026-11-14).
- **New forms from 1 Apr 2026.**
  - Form 145 replaces 15CA and Form 146 replaces 15CB under section 397(3)(d) of the Income-tax Act 2025 and Rule 220 of the Income-tax Rules 2026 ([Compliance Calendar](https://www.compliancecalendar.in/learn/form-145-and-146-replace-15ca-and-15cb-from-april-2026), accessed 2026-11-14; [SBNRI](https://sbnri.com/blog/nri-income-tax/form-15ca-cb-is-now-form-145-146-what-nris-need-to-know), accessed 2026-11-14).
  - **UDIN is now built into both forms** for real-time checking through the ICAI API ([TaxGuru, 13.08.2026](https://taxguru.in/income-tax/income-tax-form-no-145-erstwhile-15ca-introduced-udin.html)).
  - Form 145 must be filed **before** each qualifying remittance and given to the AD bank, now also electronically. Part C (above ₹5 lakh) needs the CA's Form 146. Treaty claims need the remittee's TRC and "Form 41" (same source; that Form 41 is the old Form 10F is my **UNVERIFIED** reading).
- **Why now: CBDT enforcement.**
  - October 2025: CBDT moved to plug a loophole in which companies sent forex abroad using tampered CA certificates and fake UDINs ([Business Standard, 03.10.2025](https://www.business-standard.com/finance/news/govt-forex-transfer-loophole-fraud-cbdt-tightens-oversight-125100300187_1.html); detail via [Angel One](https://www.angelone.in/news/market-updates/government-to-plug-loophole-exploited-for-illegal-forex-transfers), accessed 2026-11-14).
  - **18 Aug 2026:** CBDT began a nationwide verification of about **394 entities and 36 professionals who issued 15CB certificates** ([TaxGuru, 19.08.2026](https://taxguru.in/?p=1070660); [NewKerala, 05.11.2026](https://www.newkerala.com/news/a/income-tax-department-launches-nationwide-verification-suspicious-foreign-950.htm)).
  - The flags it named: remitters with no returns or tiny turnover; turnover out of proportion to remittances; "freight, software imports, consultancy" purposes; entities not at their declared address; certificates clustered in a few professionals. Every honest CA now wants a file showing due diligence.
  - ICAI and RBI signed an MoU for real-time UDIN verification by banks ([ICAI](https://icai.org/post/prc-rbi-mou-udin), accessed 2026-11-14).
- **The money flow is the remittance itself.** The bank will not release the payment without Form 145, and Form 145 Part C needs the CA's certificate. Every week the CA sits on the critical path of a client's payment.

**Who pays, and proof they pay today.**
- **The remitter pays the CA per certificate:**
  - ₹1,500–₹5,000 per transaction (ebizfiling, which notes that ICAI fixes no fee) ([ebizfiling](https://ebizfiling.com/blog/ca-certificates-types-charges-udin/amp/), accessed 2026-11-14);
  - Patron Accounting from ₹2,499 per remittance, with treaty-heavy cases quoted higher ([Patron](https://www.patronaccounting.com/foreign-remittance-certificate-15ca-15cb), accessed 2026-11-14);
  - IncorpX from ₹4,999 for a 15CA/15CB package ([IncorpX](https://www.incorpx.io/15ca-15cb-filing), accessed 2026-11-14).
- **Computed:** 12 lakh certificates × ₹1,500–5,000 ≈ **₹180–600 crore a year** in certification fees.
- **The CA, not the client, would pay us.** The CA already pays for tax software (Winman CA-ERP listed at ₹9,850, Saral IncomeTax ₹5,500, Gen Genius ₹6,000 renewal: [Techjockey comparisons](https://www.techjockey.com/compare/winman-ca-erp-vs-relyonsoft-saral-income-tax), accessed 2026-11-14) and for article-assistant time on each certificate.

**Existing tools and the gap.**
- **BDO India's "Remittance" product** has bulk beneficiary masters, DTAA-based rate suggestions, approval workflows, XML generation and Form A2 ([BDO](https://www.bdo.in/en-gb/services/bdo-digital/technology-products-and-solutions/compliance/remittance), accessed 2026-11-14). It is built for corporate treasury teams with CAs as approvers, has no public price, and does not target small CA firms.
- **Mass CA suites** (Winman, Saral, CompuTax, Genius) list no 15CA/15CB module in the listings I found (Techjockey, above). Whether they include one is **UNVERIFIED**.
- **The free government route** is the e-filing portal's offline utility: XML per party, zipped and uploaded ([ClearTax](https://cleartax.in/s/filing-e-form-15ca-and-15cb), accessed 2026-11-14; [Form 146 user manual](https://www.incometax.gov.in/iec/foportal/newformpage/forms/form146-UM?mobile-app=1), accessed 2026-11-14). It handles one form at a time and has no treaty logic, no document vault, no register and no red flags.
- **Fintech outward-remittance platforms** (Xflow, Karbon, EximPe) publish guides on 145/146; I found none that bundles certification ([Xflow](https://www.xflowpay.com/blog/what-is-form-15ca-and-15cb), [Karbon](https://www.karboncard.com/blog/15ca-15cb-filing-guide), accessed 2026-11-14). They could become referral partners.
- **ICAI's own tools** (UDIN app, Feb 2026; tax-audit dashboard) track UDINs, not working papers ([StudyCafe](https://studycafe.in/icai-launches-udin-mobile-application-and-comprehensive-user-manual-409608.html), accessed 2026-11-14).
- **AI-built clones:** none found for this niche (searched 2026-11-14).

**What free AI and tools cannot copy.**
1. **A per-client remittee master with validity windows.** TRC per tax year, treaty form, no-PE declaration, beneficial-ownership evidence, MLI/PPT notes, tied to each payment and re-used every month. A chatbot keeps no ledger.
2. **A treaty-rate table the CA can defend.** Country × income type (royalty, FTS/FIS, interest, dividend, business income) × the new Act's section, with the source paragraph stored. Surcharge and cess, grossing-up when the remitter bears the tax, and the date rule for INR conversion. The CA signs off, and the desk shows where each number came from.
3. **Red-flag screens built from CBDT's own published flags:** remittance-to-turnover ratio, round sums repeated to one remittee, a new remittee, purpose drift. The CA gets a due-diligence note in the file before signing.
4. **Portal-ready output.** Form 146 data in the offline utility's XML schema (schema availability for 146 is **UNVERIFIED**; it existed for 15CB). A certificate register with UDIN, the Form 145 Part C data sheet for the client, and a TDS-deposit (7th) and quarterly non-resident TDS return tie-out.
5. **Audit trail:** who prepared, who approved, which documents, which version. That is what a CA must produce if the department asks.

**Channel to the first 1,000 paying CAs, and its cost.**
- **BCAS's DTAA course** already runs a session titled "Issues in 15CB" ([BCAS 26th DTAA course brochure, Nov 2025](https://bcasonline.org/wp-content/uploads/2025/11/26th-DTAA.pdf)). BCAS also runs FEMA study circles (27.03.2026, [BCAJ](https://bcajonline.org/journal/learning-events-at-bcas-19/)). Sponsor or demo at these, plus CTC Mumbai and IFA India study circles ([IFA](https://ifaindia.in/ifa-study-circle-session/), accessed 2026-11-14). **Estimate:** ₹25,000–75,000 per event, 6 events ≈ ₹3 lakh.
- **ICAI's 183 branches** (ICAI's own count; other pages say 164 or 153: [ICAI About](https://resolve.icai.org/?p=4647), accessed 2026-11-14) hold CPE study-circle meetings. Pitch "due diligence for Form 146 after CBDT's drive" as a talk. **Estimate:** mostly free (time only).
- **Search.** "Form 146" is a new term (April 2026) that clients and CAs are searching now. Build a free Form 146 rate-check page that leads to a free trial. **Estimate:** ₹50,000–1 lakh in ads over 3 months.
- **Referral partners.** Fintech remittance platforms send their SME clients to "a CA using Form 146 Desk". **Estimate:** revenue share, no upfront cost.
- **Target:** 1,000 CAs × 10 certificates a month is about 1.2 lakh certificates a year, roughly 10% of national volume (**computed**). This is ambitious; a realistic first-year target is 200–300 firms.

**Price (proposed).**
- Free: 5 certificates a month.
- **₹999/month** for 25 certificates, then **₹39 per extra certificate**. That is 1–3% of the ₹1,500–5,000 fee.
- **₹2,999/month** unlimited, with 3 users and an approval flow.

**Build scope (5–6 weeks; Node 22 + SQLite, the Thokly/Nivida pattern).**
- Week 1: firm, users and roles; client, remitter and remittee masters; document vault with validity dates; Excel import of past remittances.
- Week 2: nature-of-payment classifier (RBI purpose code → income type → section → DTAA article); rate tables for the top 25 treaty partners, each line carrying its source paragraph; tax computation.
- Week 3: Form 146/145 Part C data model; XML generator per the utility schema; PDF working paper and certificate draft; UDIN register.
- Week 4: red-flag screens; copy-forward for recurring remittances; TDS deposit and 27Q-equivalent reminders.
- Week 5: billing (metered), audit log, exports, security review.
- Week 6: pilot with 5 CA firms on real (redacted) files.

**Biggest risk.** **Liability and trust.** If a suggested treaty rate is wrong, the CA is exposed, and the brand of a tool that "suggests rates" suffers. Mitigations:
- the CA always selects and confirms the rate, and the desk shows sources, never "advice";
- terms cap liability;
- rate tables start with the 25 most-used treaties only and are reviewed by a practising international-tax CA advisor.

Second risks:
- the department may add more pre-fill and validation, shrinking the value of the XML step (the red-flag and register layers remain);
- the heaviest current users may be exactly the issuers CBDT is investigating, so the product must sell on diligence, not throughput;
- fintechs could bundle panel CAs at a low price.

**Licence boundary.** We never issue Form 146, never e-sign, never file Form 145. The CA signs on the portal with their own credentials.

---

### Idea 2 — "FCRA Desk": FC-4, FC-6F and utilisation working papers for CAs who serve foreign-funded NGOs

**One-line pitch.** The CA uploads the NGO's FCRA bank statements and Tally export. The desk tags every foreign-contribution receipt and payment to donor, project, purpose and State/UT. It then:
- flags spending in undeclared States or purposes (30% penalties) and other exposures;
- produces the revised FC-4 tables, the CA-certificate draft and the one-time FC-6F declaration;
- runs one calendar for all the NGOs a CA serves, covering FCRA renewal and the income-tax RNPO/80G registration windows.

**The professional and count.**
- **Payer:** CA firms that audit and certify for FCRA NGOs. Every FC-4 with receipts or spending needs a CA certificate and audited accounts ([Patron](https://www.patronaccounting.com/fcra-fc-4-annual-return), accessed 2026-11-14). The number of such CA firms is **not counted anywhere** (UNVERIFIED).
- **End clients:** **14,455 active FCRA registrations**, while 22,498 have been cancelled and 15,206 have expired, out of 52,159 granted since 2012, per MHA data ([KNN, 09.07.2026](https://knnindia.co.in/news/newsdetails/economy/stricter-fcra-compliance-leaves-only-277-of-registered-ngos-with-active-licences)). GKToday gives 14,466 on 18.09.2026 ([GKToday, 19.09.2026](https://www.gktoday.in/fcra-ngos-halve-as-foreign-contributions-rise/)).
- **Wider base for the add-on:** 4,32,310 charitable and religious institutions registered with the Income Tax Department from AY 2018-19 to 2026-27 ([Dataful, 15.04.2026](https://insights.dataful.in/articles/how-indias-charity-tax-system-is-expanding-and-tightening-at-once)).

**The repeated job and its dated duty / money flow.**
- **Money:** ₹22,974 crore of foreign contributions in 2024-25, against ₹17,832 crore in 2015-16 ([GKToday, 19.09.2026](https://www.gktoday.in/fcra-ngos-halve-as-foreign-contributions-rise/)).
- **Cost of missing the return:** GKToday reports that **91.3% of cancellations were linked to failure to file annual returns** (same source). Missing FC-4 is the main way NGOs lose foreign funding.
- **FCRA Amendment Rules 2026, in force 22 Jun 2026** ([PSA Legal](https://psalegal.com/?p=12768), accessed 2026-11-14; [Drishti, 25.06.2026](https://www.drishtiias.com/daily-updates/daily-news-analysis/fcfr-amendment-rules-2026)):
  - registration is now **purpose-specific and State/UT-specific**, at ₹300 per extra purpose or State;
  - **existing associations must file Form FC-6F declaring purposes and geographies by 21 June 2027** (all ~14,450 NGOs, a one-time wave);
  - the **revised FC-4 applies from FY26** (so the return due 31 Dec 2026 is the first). It adds project-wise expense and administrative-cost disclosure, the **UDIN of the CA's certificate**, ultimate donors behind intermediaries, and the website, social-media handles and publications;
  - **Rule 14A:** renewal needs at least ₹10 lakh of foreign contribution used on the stated purpose over the preceding two financial years;
  - prior-permission instalments (FC-3BB) need **75% use of the previous instalment** and a **CA-certified utilisation certificate**;
  - **penalties** (S.O. 3287(E), 22.06.2026): ₹1 lakh or **30% of the amount misused or spent in an undeclared State/UT**, whichever is higher. Speculative investment costs 30% plus 100% of the returns.
- **FC-4 due date:** 31 December every year; the FY 2025-26 return is due 31 Dec 2026 ([Patron](https://www.patronaccounting.com/fcra-fc-4-annual-return), accessed 2026-11-14).
- **More may come.** The FCRA Amendment Bill 2026 (introduced 25.03.2026, now with a JPC) proposes a 20% cap on administrative spending and the vesting of FC-created assets in the government on cancellation ([Outlook Business, 15.07.2026](https://www.outlookbusiness.com/economy-and-policy/what-do-the-new-fcra-rules-mean-for-ngos-in-india); [Deccan Chronicle](https://www.deccanchronicle.com/southern-states/andhra-pradesh/fcra-bill-sent-to-jpc-it-seeks-tougher-compliance-from-foreign-funded-ngos-1978714), accessed 2026-11-14). KPMG flags project-wise reporting, detailed utilisation disclosures and higher penalty exposure ([KPMG Flash News, June 2026](https://assets.kpmg.com/content/dam/kpmgsites/in/pdf/2026/06/KPMG-Flash-News-FCRA-Amendments-2026.pdf), as summarised in search; I could not read the PDF itself). Commentary in the same results expects annual compliance work and costs to rise (**UNVERIFIED** attribution).
- **Add-on: the same CA's income-tax calendar for NPOs** under the Income-tax Act 2025:
  - existing 12A/12AB registrations became RNPO from 1.4.2026;
  - renewal must be filed at least 6 months before expiry;
  - RNPO validity is 5 years, or 10 years if income stayed at or below ₹5 crore, but **80G stays 5 years**, so the two expiry dates diverge ([Patron, 08.04.2026](https://www.patronaccounting.com/blog/section-332-transition-12a-12ab-to-rnpo-it-act-2025));
  - donation statement Form 113 and donor certificate Form 114 replace 10BD/10BE ([ITD FAQ](https://www.incometaxindia.gov.in/documents/d/guest/form-113-114-faqs), accessed 2026-11-14);
  - secondary sources conflict on form numbers for registration and audit (Taxscan says Form 104 replaces 10A, 10.04.2026, [Taxscan](https://www.taxscan.in/top-stories/income-tax-form-104-replaces-form-10a-new-npo-registration-process-explained-1444735); Patron says the forms are "unchanged"). That confusion is itself a reason to buy (**UNVERIFIED** which is right).

**Who pays, and proof they pay today.**
- NGOs already pay CAs for FCRA work. Patron sells full NGO compliance, including FC-4, **from ₹9,999 a year** ([Patron](https://www.patronaccounting.com/corporate-compliance-for-ngo), accessed 2026-11-14). FCRA training is a paid product too: ISI Delhi charged **₹3,000** for a February 2026 FCRA webinar ([ISI Delhi](https://isidelhi.org.in/online-webinar-on-decoding-fcra-regulations-and-best-practices/), accessed 2026-11-14).
- CA audit and certification fees per FCRA NGO are **UNVERIFIED**; I found no published figure.
- **Who pays us:** the CA firm, per NGO, passed through in its fee. Some larger NGOs may buy directly.

**Existing tools and the gap.**
- **Sevastack** (free NGO software) lists FC-4 tracking, foreign-contribution reports and reminders, and "sends utilisation figures to a CA for verification" ([Sevastack](https://donate.eklavyaindia.org/features), accessed 2026-11-14). **mGrant** lists FC/non-FC fund segregation and FC-4 data preparation ([mGrant demo](https://sunandan89.github.io/mgrant-nuo/), accessed 2026-11-14). NGO ERPs (ngopartner, The Future Corporate) list FCRA modules ([ngopartner](https://www.ngopartner.co.in/?p=1892), accessed 2026-11-14).
- **The gap.** These are NGO-side tools that assume the NGO keeps its books in them. None I found is a CA's multi-NGO working-paper desk. None mentions the 2026 rule items: FC-6F, purpose and State/UT tagging, the revised FC-4 project tables, Rule 14A and the 75% instalment test.
- **Free-tool risk is real.** Sevastack is free and AI-built NGO sites exist. Cycle 2 rejected the NGO 80G/10BD idea for exactly this reason. The defence is to sell to the CA (who holds every NGO's books, whatever tool the NGO uses) and to own the 2026 FCRA items.

**What free AI and tools cannot copy.**
1. **A transaction-level ledger across years.** Every FC receipt is linked to donor and ultimate donor. Every FC payment is tagged to project, purpose and State/UT, with a reviewer and evidence. FC-4, FC-6F, FC-3BB utilisation and Rule 14A are all queries on that one ledger.
2. **Exposure maths.** Spending outside the declared States or purposes × 30%, the admin share (against the proposed 20% cap), cash withdrawals and transfers. Shown per NGO, so the CA can qualify the certificate or tell the client.
3. **Multi-NGO operations** for one CA: one deadline board for 31 Dec FC-4, 21 Jun 2027 FC-6F, 5-year FCRA renewal, RNPO/80G windows (6 months before expiry), Form 113 (31 May) and the audit and return dates. The CA's UDIN goes into the right field.
4. **The CA reviews and keeps the file.** The desk does not file on the MHA portal.

**Channel to the first 1,000 paying NGO-units (about 100–200 CA firms), and its cost.**
- **Deadline webinars.** "Revised FC-4 for FY26 — due 31 Dec 2026" now, and "FC-6F before 21 June 2027" from January. Co-host with NGO finance trainers: FMSF runs finance, compliance and governance workshops for NGOs ([FMSF](https://www.fmsfindia.org.in/), accessed 2026-11-14); ISI Delhi runs paid FCRA webinars (above); Socio Research & Reform Foundation ran a 13.05.2026 workshop on the Income-tax Act 2025 and FCRA ([SRRF group post](https://groups.google.com/g/srrf-dialogue/c/FnEIl_tVbvE), accessed 2026-11-14). **Estimate:** ₹20,000–50,000 per co-hosted webinar, 8 webinars ≈ ₹3 lakh.
- **ICAI branches and BCAS charitable-trust study groups** (BCAS's NPO study group is **UNVERIFIED**). Time only.
- **Direct CA outreach.** Cold outreach to firms named as auditors in NGOs' public FC-4 filings. One example: CUTS International publishes its FC-4 ([CUTS FC-4 2024-25](https://cuts-international.org/PDF/FC-4_Return_2024-25.pdf)). **Estimate:** a part-time SDR for 3 months ≈ ₹1.5 lakh.

**Price (proposed).**
- **₹3,999 per NGO per year** for FC-4, utilisation and calendar; **₹1,999 one-time** for the FC-6F pack.
- CA plan: **₹14,999 a year for up to 5 NGOs**, then ₹2,499 per extra NGO.
- RNPO/80G-only calendar for non-FCRA trusts: ₹499 per trust per year.
- **Computed ceiling:** 14,466 NGOs × ₹3,999 ≈ ₹5.8 crore a year, plus ₹2.9 crore one-time from FC-6F. A small but well-defined market. The RNPO add-on widens it to the 4.3 lakh base.

**Build scope (5 weeks).**
- Week 1: CA firm with multiple NGOs; NGO profile (registration, purposes, States/UTs, validity, accounts); import of bank statements (SBI New Delhi FCRA account plus utilisation accounts; CSV/PDF) and Tally day book (Excel/XML).
- Week 2: tagging UI with rules (carry forward a payee's last project/State), donor and ultimate-donor register, FC asset register.
- Week 3: checks and exposure engine (State/purpose mismatch, 75% instalment test, Rule 14A ₹10 lakh test, admin share, cash and transfers); evidence attachments.
- Week 4: revised FC-4 data sheets (project-wise), CA certificate draft with a UDIN field, FC-6F worksheet with the fee computed, renewal activity-report template.
- Week 5: the deadline board (FCRA plus income-tax NPO dates), billing, audit log, pilot with 3 CA firms before 31 Dec 2026.

**Biggest risk.** **A small, politically exposed market.** The FCRA base has halved since 2015 (29,022 → 14,466; GKToday). The Amendment Bill (asset vesting, 20% admin cap) could shrink it further. CA firms serving NGOs are often small and price-sensitive.

Second risks:
- the MHA portal format can change late in the season (the revised FC-4 fields still need checking against the live form, **UNVERIFIED**);
- free NGO-side tools may add FC-6F.

Mitigations: ship before 31 Dec 2026; price per NGO; make the RNPO/80G calendar the bridge to the 4.3 lakh income-tax-registered base.

**Licence boundary.** We never sign the CA certificate, never file FC-4 or FC-6F, never advise on whether an activity is allowed. The CA and the NGO's chief functionary do that.

---

### Idea 3 — "PAS-6 Desk": half-yearly share-capital reconciliation for practising CSs under Rule 9B

**One-line pitch.** For every client company with an ISIN, the desk does the following:
- imports the RTA's holding file and the company's register of members;
- reconciles issued capital against NSDL, CDSL and physical holdings, per ISIN;
- lists demat requests pending beyond 21 days and capital changes in the half-year;
- checks the Rule 9B conditions (promoters' and directors' shares in demat, depository and RTA fees paid);
- produces the PAS-6 data sheet and the certificate draft, with a calendar for 29/30 Nov and 30 May.

**The professional and count.**
- **Payer: practising company secretaries** (and some CAs). ICSI has over 73,000 members, "more than 10,000" of them in practice (ICSI annual report FY 2024-25, via [Taxscan, 22.09.2025](https://www.taxscan.in/top-stories/icsi-annual-report-highlights-esg-push-governance-reforms-guidance-notes-and-easing-compliance-1433212)).
- **End clients:**
  - NSDL had **over 1,00,000 unlisted issuers by November 2025**, up from about 40,000 in FY23; CDSL went from about 20,000 to over 40,000. NSDL's CEO put the potential base at about 1.8 lakh companies ([Whalesbook, 26.12.2025](https://www.whalesbook.com/news/English/economy/Unlisted-India-Goes-Digital-100000-Companies-Embrace-Demat-in-Massive-Share-Revolution/694d902ee10c98d0788d4c7b), citing NSDL and CDSL data). The two depositories' counts may overlap (UNVERIFIED).
  - NSDL admitted 10,392 companies in Apr–Jun 2025 ([Basis Point](https://www.basispointinsight.com/Story/nsdl-april-june-net-profit-up-24--on-strong-revenue--market-share-gains_8220ca46e934.html), 2025) but only 4,446 in Q3 FY26 ([PSU Connect](https://psuconnect.in/financial/nsdl-delivers-15-4-percent-strong-growth-in-total-income-in-q3fy26-yoy-pat-rises-marginally-by-0-5-percent), 2026). New admissions have peaked; the stock of issuers that file PAS-6 keeps growing.

**The repeated job and its dated duty.**
- **Who must comply.** Rule 9B requires private companies that are **not small companies** (and not government companies) to demat all securities. "Small company" thresholds were raised to ₹10 crore paid-up and ₹100 crore turnover by G.S.R. 880(E) of 01.12.2025. **Holding and subsidiary companies can never be "small"** ([Taxmann](https://www.taxmann.com/post/blog/mca-raises-small-company-thresholds-to-rs-10-cr-capital-and-rs-100-cr-turnover), Dec 2025), so every private subsidiary with share capital is in scope.
- **Deadline waves.** The main deadline was 30.06.2025 ([FoxMandal](https://foxmandal.in/news/mca-extends-dematerialisation-deadline-for-private-companies/), 2025). Commentary gives **30.09.2026** for companies that were non-small on their 31.03.2025 accounts and **30.09.2027** for those that turn non-small on 31.03.2026 ([TaxGuru FAQ](https://taxguru.in/?p=1064489), as summarised in search, accessed 2026-11-14; the notification itself is **UNVERIFIED**). A new wave of ISIN onboarding arrives every year.
- **PAS-6.** It is due **every six months, within 60 days of the half-year end (29/30 Nov and 30 May), per ISIN, certified by a practising CS or CA**. The duty starts once the ISIN is obtained, even before any share is dematerialised. Default attracts **s.450 penalties: up to ₹10,000 plus ₹1,000 a day, capped at ₹2 lakh for the company and ₹50,000 per officer**. A default also blocks offers, ESOPs, buy-backs and transfers ([Maheshwari & Co., 03.08.2026](https://www.maheshwariandco.com/blog/rule-9b-dematerialisation-private-company-shares/); [LegalWiz, updated 03.04.2026](https://www.legalwiz.in/blog/form-pas-6-filing-in-india)).
- Whether one PAS-6 can cover several ISINs is **disputed** between sources (search summary, 2026-11-14). The MCA instruction kit is the authority ([MCA PAS-6 kit](https://www.mca.gov.in/content/dam/mca-aem-forms/instructionkits/Instruction%20Kit_PAS-6.pdf)).
- **Next due date: 29/30 Nov 2026**, 15 days from today. The product is realistic for the **30 May 2027** cycle.

**Who pays, and proof they pay today.**
- Companies already pay recurring fees to keep the ISIN alive. NSDL's annual custody fee for unlisted issuers is ₹11 per ISIN folio, **minimum ₹5,000** for nominal value up to ₹2.5 crore, rising to ₹75,000 ([NSDL fee schedule 01.03.2026](https://nsdl.com/nsdl/2026-07/NSDL_Fees_And_Charges_To_Issuers_01032026.pdf), per search summary). There are also recurring RTA costs (Whalesbook, above) and the professional's certification fee. The CS fee per PAS-6 is **UNVERIFIED**: I found service pages (SetIndiaBiz, IncorpX, Corpzo) but no published price that I could open.
- **Who pays us:** the CS firm, per company per half-year.

**Existing tools and the gap.**
- **Generic CS practice tools:** CSync (from ₹1,600; [Capterra](https://www.capterra.in/software/1095888/CSync), accessed 2026-11-14), Gen Complaw (from ₹20,000 a year; [Slashdot](https://slashdot.org/software/p/Gen-Complaw/), accessed 2026-11-14), CSTrax ([Capterra](https://www.capterra.com/p/10041231/CSTrax/), accessed 2026-11-14). Also a Vercel-hosted "FirmComply" clone ([atlasgrid-mu.vercel.app](https://atlasgrid-mu.vercel.app), accessed 2026-11-14). These track deadlines and filings; **none advertises a PAS-6 reconciliation from RTA files**.
- **Cap-table platforms** (EquityList, Treelife) write PAS-6 guides for startups ([EquityList](https://www.equitylist.co/blog-post/pas-6); [Treelife](https://treelife.in/compliance/pas-6-share-reconciliation/), accessed 2026-11-14) and cover venture-backed companies. The long tail of family-owned subsidiaries and mid-size private companies sits with local CS firms.
- **Free AI** can draft a certificate from numbers; it cannot reconcile a BENPOS file with a register of members across half-years.

**What free AI and tools cannot copy.**
- A **per-company capital ledger** (allotments, transfers, demat requests with dates) that carries over from half-year to half-year.
- **Deterministic reconciliation** of RTA files (formats vary by RTA) against the register.
- The **"non-small" pipeline:** watch each client's audited paid-up capital and turnover, and start the 18-month clock automatically.
- **Portfolio deadline board and late-fee estimator** across 20–300 companies.

**Channel to the first 1,000 paying companies (about 50–100 CS firms), and its cost.**
- **ICSI chapters and PCS study circles.** CPE is now 20 credits a year from 1.4.2026 ([LearnSignal](https://www.learnsignal.com/blog/icsi-cpe-requirements-2026/), secondary, 2026), so chapters need speakers. Pitch "PAS-6 after the Dec 2025 small-company change". **Estimate:** time only, plus ₹10,000–25,000 per sponsored session.
- **RTAs as referral partners.** Each RTA serves thousands of these companies and sends them the BENPOS file every half-year. A co-branded "send to your CS's PAS-6 Desk" import button. **Estimate:** revenue share.
- **PCS WhatsApp and Telegram groups** around each deadline. Free.

**Price (proposed).** **₹299 per ISIN per half-year**, or ₹4,999 a year for 25 companies. **Computed ceiling:** about 1 lakh issuers × 2 × ₹299 ≈ ₹6 crore a year.

**Build scope (4 weeks).** Company and ISIN masters; capital-history ledger; RTA file importers (top 5 RTA formats); reconciliation engine; Rule 9B checks; PAS-6 data sheet, certificate and covering letter; deadline board; billing.

**Biggest risk.** **Thin workflow at a low price.** RTAs could bundle a free reconciliation statement and a panel CS. If so, the desk is a feature, not a business. Second risk: MCA could pre-fill PAS-6 from depository data. A demand check is needed: ask 10 PCS how many PAS-6 they certify per cycle and what they charge.

**Licence boundary.** The CS or CA certifies and files. We never certify or file.

---

### Idea 4 — "Subsidy Claim Desk": state industrial-incentive claims for MSME subsidy consultants and CAs (Gujarat first)

**One-line pitch.** For each MSME unit a consultant or CA handles, the desk does the following:
- holds the sanction terms (scheme, taluka category, eligible investment, annual and lifetime caps, years left);
- imports term-loan statements and GSTR-3B data;
- computes each period's interest-subsidy and SGST-reimbursement claim within the caps;
- builds the department's claim pack and checklist;
- tracks every claim from filed to queried to sanctioned to paid, for 5–10 years per unit.

**The professional and count.**
- **Payer:** subsidy consultants and CAs who file incentive claims. ICAI's WIRC publishes CA-authored material on Maharashtra and Gujarat subsidy schemes ([WIRC: Industrial Subsidy Schemes, Maharashtra](https://old.wirc-icai.org/images/material/Industrial-Subsidy-Schemes-Maha-AS.pdf); [WIRC: Subsidy schemes](https://old.wirc-icai.org/images/material/Subsidy-schemes-AnkurSurana.pdf), undated; host unreachable on 2026-11-14). The ICAI MSME committee newsletter covers schemes too ([ICAI MSME newsletter, Jan 2026](https://msme.icai.org/wp-content/uploads/2026/01/Monthly-Newsletter-Volume-01-Series-09-Jan-2026-07-01-2026.pdf)). IndiaMART has a whole "Subsidy Consultation" category ([IndiaMART](https://m.indiamart.com/impcat/subsidy-consultation.html), accessed 2026-11-14).
- **The number of consultants is not counted anywhere (UNVERIFIED).**

**The money flow and dated duty.**
- **Gujarat.**
  - On 14.10.2026 the state paid **₹1,100.19 crore to 14,853 units** in one "single-click" release. Of that, **₹444.03 crore went to 11,052 MSME beneficiaries** and ₹290.42 crore to 3,591 textile units. It also dropped the bank-loan precondition and about 16 documents ([DeshGujarat, 14.10.2026](https://deshgujarat.com/2026/10/14/gujarat-govt-disburses-%E2%82%B91100-crore-in-incentives-to-14853-industries/)).
  - Ahmedabad district alone approved **3,283 interest-subsidy applications** and paid ₹62.83 crore in a year ([Lokmat Times, Mar 2026](https://www.lokmattimes.com/national/3283-msme-units-in-ahmedabad-granted-rs-6283-crore-interest-subsidy-gujarat-govt/amp)).
  - Scheme terms: interest subsidy of 5–7% by taluka, capped at ₹25–35 lakh a year for 5–7 years; applications by 04.10.2027 ([StartupGrantsIndia](https://www.startupgrantsindia.com/aatmanirbhar-gujarat-msme-interest-subsidy), accessed 2026-11-14). SGST reimbursement runs 5–10 years with annual claims ([StartupGrantsIndia](https://www.startupgrantsindia.com/gujarat-atmanirbhar-scheme-msme-industrial-incentives), accessed 2026-11-14).
  - Each claim needs bank certificates (Annexures A and B) for the claim period, a bank-certified term-loan statement, an affidavit, and bills ([Gujarat draft claim checklist, ic.gujarat.gov.in, 2024](https://ic.gujarat.gov.in/documents/commondoc/2024/Draft%20Application%20Form%20for%20Interest%20Subsidy%20Claim%20-%20AGLTS__New.pdf), per search extract).
  - The claim period and filing time limit per scheme are **UNVERIFIED**.
- **Maharashtra.**
  - About **₹7,500 crore of incentives was pending**, paid in 5–10% instalments, with nothing paid to MSMEs that financial year ([Navbharat Live, 07.12.2025](https://navbharatlive.com/maharashtra/nagpur/7500-crore-subsidy-pending-maharashtra-industry-ladli-scheme-impact-1453733.html)).
  - The new Industries, Investment and Services Policy 2025 was notified 31.12.2025 and runs to 30.12.2030 ([RSM, 13.02.2026](https://www.rsm.global/india/sites/default/files/media/RSM%20India/13-Feb-26/RSM%20India%20Newsflash%20-%20%20Maharashtra%20IIS%20Policy%202025%20-%20Key%20Highlights.pdf)). Its incentive is up to 100% of gross SGST on intra-state sales (ASC Group, secondary).
- **Other states:**
  - Andhra Pradesh: chambers seek about ₹5,000 crore of pending MSME incentives ([Construction World](https://www.constructionworld.in/policy-updates-and-economic-news/ap-chambers-seeks-rs.-50-bn-in-pending-msme-incentives/99800), 2026);
  - Tamil Nadu: units waited over a year ([NewsBytes](https://www.newsbytesapp.com/news/business/tamil-nadu-small-businesses-stuck-over-a-year-for-subsidies/tldr), 2026);
  - Telangana: ₹4,250 crore pending since 2016 (Jan 2025, [BizzBuzz](https://www.bizzbuzz.news/State/Telangana/govt-will-soon-clear-incentive-dues-to-inds-1348184));
  - Madhya Pradesh: cleared MSME dues up to 31.03.2026 ([NewKerala, 2026](https://www.newkerala.com/news/a/mp-cm-yadav-disburses-msme-incentives-scale-up-405.htm)).
- As cycle 2 found, the money is **owed by a government**, so acting on it risks no customer relationship.

**Who pays, and proof they pay today.**
- MSMEs pay consultants to file. IndiaMART listings show flat fees (₹1,000–50,000/month for project-finance and subsidy consultants; [IndiaMART](https://m.indiamart.com/impcat/subsidy-consultation.html)). Consultants advertise "milestone-based pricing" without rates ([R. Taparia](https://r-taparia.odoo.com/msme-subsidy-consultation), accessed 2026-11-14).
- **The usual success fee (% of subsidy) is UNVERIFIED.** I found no published figure. This is the weakest proof among the five ideas.

**Existing tools and the gap.**
- Discovery and eligibility sites (StartupGrantsIndia, publicservicesmap.in) list schemes.
- Consultants' own sites, including AI-built ones ([seedbid-final.vercel.app](https://seedbid-final.vercel.app/service-subsidy-advisory-gujarat.html), accessed 2026-11-14), sell services.
- **I found no claim-ledger software** for consultants: multi-year caps, period computations, status tracking.
- State portals (Gujarat's IFP, Maharashtra's MAITRI) accept applications; they do not keep the consultant's ledger.

**What free AI and tools cannot copy.**
- **A 5–10-year ledger per unit:** cumulative caps, per-year caps, eligible versus ineligible loans, SGST paid in cash per GSTR-3B, power-tariff and electricity-duty items.
- **Period-correct computations** from real bank statements.
- **Department-specific claim packs** and query handling.
- **Ageing of sanctioned-but-unpaid amounts,** which consultants need to chase and to bill success fees.

**Channel to the first 1,000 paying units (about 50–100 consultants and CA firms), and its cost.**
- **ICAI branches in Gujarat** (Ahmedabad, Surat, Vadodara, Rajkot; a new Morbi branch was announced in Nov 2025, [StudyCafe](https://studycafe.in/?p=399112)). Run a "how to claim under Atmanirbhar Gujarat before 04.10.2027" session. **Estimate:** ₹10,000–25,000 per session.
- **Industry associations** (GCCI, SGCCI and the like): member webinars (**UNVERIFIED** as partners).
- **Outreach to IndiaMART subsidy consultants in Gujarat.** **Estimate:** a part-time SDR, ≈ ₹1.5 lakh over 3 months.

**Price (proposed).** ₹2,999 per unit per year (all schemes for that unit), or ₹499 per claim filed. **Computed:** 1,000 units × ₹2,999 ≈ ₹30 lakh a year in Gujarat alone; other states add more.

**Build scope (6 weeks).** Scheme rule library for Gujarat's three main MSME incentives; unit sanction records; bank-statement and GSTR-3B importers; claim computation with caps; claim-pack PDFs and checklists; status pipeline with ageing; consultant success-fee invoices; then Maharashtra IIS 2025.

**Biggest risk.** **No proof yet that consultants pay for software, and the state's cash, not the claim's quality, decides when money arrives.** In Maharashtra, nothing was paid to MSMEs for months. Rules are state-specific, and each new state is a fresh rule build. Mitigations: start with Gujarat, which is paying (Oct 2026); price per unit, not on success.

**Licence boundary.** We never sign CA certificates or affidavits, never represent units before the department, never charge a success fee.

---

### Idea 5 (wildcard) — "Competent Person Desk": examination registers and certificates for state-recognised competent persons

**One-line pitch.** A field app and office desk for the engineers that state Directorates of Industrial Safety and Health (DISH) recognise to examine hoists, lifts, cranes, chains, ropes, tackles and pressure plant. It provides:
- an equipment register per client factory;
- due dates by rule;
- offline test capture with photos;
- certificates in the state's prescribed forms;
- automatic reminders to the factory before each re-examination.

**The professional and count.**
- **Who they are.** Competent persons are "recognised by respective CIFs/DISH of States/UTs" to test and examine lifting machines, chains, ropes and lifting tackles ([DGFASLI document](https://dgfasli.gov.in/public/Admin/Cms/AllPdf//6752d4936846d8.79470466.pdf), per search extract, accessed 2026-11-14). Delhi's labour department tells factories to check the validity of the competent person's "Certificate of Competency" ([Delhi Labour](https://labour.delhi.gov.in/hi/node/862), accessed 2026-11-14).
- **The number of competent persons is UNVERIFIED** (I found no national list).
- **End clients:** about **2.67 lakh factories** in ASI 2024-25 ([Business Today, 30.09.2026](https://www.businesstoday.in/latest/economy/story/asi-2024-25-manufacturing-workforce-crossed-21-million-factories-up-2-6-558882-2026-09-30)); 2,60,061 in 2023-24, 2,12,990 operating ([MoSPI factsheet](https://www.mospi.gov.in/uploads/publications_reports/publications_reports1790761607830_02ca8547-c087-4c5c-9826-5d58740ee63f_Factsheet_ASI_2024-25.pdf)).

**The repeated job and its dated duty.**
- **Factories Act 1948:**
  - **s.28:** every hoist and lift must be "thoroughly examined by a competent person at least once in every period of six months", with a register ([s.28](https://www.advocatekhoj.com/library/bareacts/factories/28.php));
  - **s.29:** lifting machines, chains, ropes and tackles must be examined "at least once in every period of twelve months", or at intervals the Chief Inspector sets, and "a register shall be kept" ([s.29](https://www.advocatekhoj.com/library/bareacts/factories/29.php)).
- **Forms:** in Maharashtra, Form 11 covers hoists and lifts, Form 12 lifting machines and tackles, Form 13 pressure plant (search summary of the Maharashtra Factories Rules, 1963, accessed 2026-11-14).
- **Transition risk:** the OSH Code replaced the Factories Act from 21.11.2025. Central rules were notified 08/09.05.2026 ([JSA, May 2026](https://www.jsalaw.com/wp-content/uploads/2026/05/JSA-Prism-Employment-May-2026-Central-Rules.Final_.pdf)). How the state rules carry over these intervals and forms is **UNVERIFIED**. That uncertainty is both a reason to buy and a risk.

**Who pays, and proof they pay today.** Factories pay per certificate or per tonne:
- ₹900 per certificate for crane fitness and ₹500 per piece for lifting-equipment testing ([Inspectta on IndiaMART](https://www.indiamart.com/inspectta/certification-services.html), accessed 2026-11-14);
- ₹1,250 per tonne for Form 11 load testing in Pune ([Aprar](https://m.indiamart.com/aprarindia), accessed 2026-11-14);
- a firm selling as a "Government-Authorised Competent Person (DISH, Maharashtra)" ([Maysar](https://m.indiamart.com/maysar-services/load-testing-services.html), accessed 2026-11-14).

Whether competent persons pay for software is **UNVERIFIED**.

**Existing tools and the gap.** I found no Indian software for competent persons (search, 2026-11-14). Global inspection apps (SafetyCulture and others) do not know the Indian forms or intervals.

**What free AI and tools cannot copy.** The register itself: equipment identities, safe working loads, history and due dates per factory. Also offline field capture, state-form certificates, and re-examination reminders that bring the next job back.

**Channel and cost.** Sellers on IndiaMART and TradeIndia; safety-equipment dealers; state safety associations (**UNVERIFIED**). **Estimate:** ₹1 lakh for 3 months of outreach.

**Price (proposed).** ₹15 per certificate generated, or ₹999 a month.

**Build scope (4–5 weeks).** Equipment registry, rule intervals by state, offline PWA capture, form templates for two states, reminders, billing.

**Biggest risk.** **Unknown buyer count and willingness to pay.** This is a field-service trade that runs on paper, and the OSH Code may change forms. It needs 10 interviews before anything else.

---

## Part C — Ranking and the top 2

The scores are my judgement (H = high, M = medium, L = low), set against the criteria reviewers rewarded and punished in cycles 1–2.

| Rank | Idea | Money flow / dated duty | Professional already holds the data | Per-unit spend proven today | Free tool / AI clone risk | Heavy workflow | Why now (2026) | Channel the founder can reach | Build fit (4–6 wk) | Main weakness |
|---|---|---|---|---|---|---|---|---|---|---|
| **1** | **Form 146 Desk** | **H**: every remittance; bank blocks without 145/146 | **H** | **H**: ₹1,500–5,000 per certificate × ~12 lakh/yr | **L-M**: BDO is enterprise-only; none for small CAs | **H**: treaty engine, vault, red flags, XML, register | **H**: new forms with UDIN (Apr 2026); CBDT drive (Aug 2026) | **H**: BCAS/CTC/IFA study circles, ICAI branches, search on a new term | **H** | Liability optics; the concentrated issuers are under scrutiny |
| **2** | **FCRA Desk** | **H**: 31 Dec FC-4 (revised), 21 Jun 2027 FC-6F, 30% penalties; ₹22,974 crore FC | **H** | **M**: NGO compliance packages from ₹9,999/yr; paid FCRA trainings | **M**: free NGO-side tools exist; none CA-side or covering 2026 items | **H**: transaction tagging and exposure maths | **H**: Rules 22.06.2026 | **M**: NGO finance trainers, ICAI, direct to auditors | **H** | Small, shrinking, politically exposed base (14.5k) |
| 3 | PAS-6 Desk | **H**: half-yearly with s.450 penalties | **M**: CS has the register, RTA has BENPOS | **M**: ISIN and RTA fees proven; CS fee unverified | **M** | **M** | **M**: Dec 2025 threshold change; next wave 30.09.2027 | **H**: ICSI chapters, RTAs | **H** | Thin; RTAs may bundle |
| 4 | Subsidy Claim Desk | **H**: ₹1,100 crore in one Gujarat release; ₹7,500 crore pending in Maharashtra | **H** | **L-M**: consultants exist; fees unverified | **L** | **H** | **M**: new MH policy Dec 2025; Gujarat deadline 04.10.2027 | **M** | **M**: state rule builds | State cash delays; no proof consultants pay for software |
| 5 | Competent Person Desk | **M-H**: 6/12-month statutory exams | **H** | **M**: ₹500–900 per certificate | **L** | **M** | **M**: OSH Code transition | **L-M** | **H** | Buyer count and willingness to pay unknown |

**Top pick 1 — Form 146 Desk.** It is the only idea that meets all five cycle-1/2 tests with sourced numbers:
- **money flow:** the client's foreign payment cannot leave without the certificate;
- **the professional already holds the data:** invoices, agreements and TRCs arrive at the CA for every certificate;
- **proven per-unit spend:** ₹1,500–5,000 per certificate across about 12 lakh certificates a year;
- **heavy work free AI cannot do:** a defensible treaty file, a document ledger, red flags and portal-ready output, all re-used monthly;
- **a 2026 forcing event:** UDIN on the new forms and CBDT's drive against careless certifiers.

Distribution runs through study circles where 15CB is already a session topic. **Validate first:** 10 CA interviews (BCAS and CTC members). Pass bar: at least 6 certify ≥10 remittances a month, at least 5 say they would pay ₹999/month after seeing the red-flag file, and at least 2 agree to a paid pilot.

**Top pick 2 — FCRA Desk.** It has the sharpest dated trigger in this round:
- the first revised FC-4 is due **31 Dec 2026**;
- **every** FCRA NGO must file **FC-6F by 21 Jun 2027**;
- penalties of 30% of the misused amount now apply.

Most cancellations come from missed returns (91.3%), and the CA already holds every input. It is a smaller market, so price per NGO and use the income-tax RNPO/80G calendar to reach the wider 4.3 lakh trust base. **Validate first:** 10 CAs who certify FC-4. Pass bar: at least 6 have ≥5 FCRA clients, and at least 3 pre-pay the FC-6F pack.

**Alternates.** If the panel calls FCRA too small or too political, swap in **PAS-6 Desk**. It is the cleanest build and has the clearest certifying professional, but it is thin and needs an RTA partner to be safe. **Subsidy Claim Desk** has the biggest money flow but the weakest proof that the payer pays for software; it needs 10 consultant interviews before it can go to the panel.

---

## Part D — Considered and rejected (with sources)

| Candidate | Why rejected |
|---|---|
| Advocates: cause lists and hearing dates | Free and crowded. The official eCourts app builds an advocate's cause list across a court complex ([App Store](https://apps.apple.com/in/app/id1260905816), accessed 2026-11-14). CaseSync is free with calendar sync ([Play Store](https://play.google.com/store/apps/details?id=com.casesync)). Court Click fetches cause lists by enrolment number ([App Store](https://apps.apple.com/in/app/court-click/id6529546511)). LawStar, Provakil, and VakeelSaathi from ₹499/month ([Decipher](https://decipherconsultancy.in/product-vakeelsaathi.html)). |
| Trademark agents: journal watch, renewals | Rejected in cycle 2. Entermark (Enterslice) markets AI monitoring for attorneys ([Tribune](https://www.tribuneindia.com/news/business/entermark-rolls-out-trademark-monitoring-software-for-attorneys-corporates-and-startups)); QuickCompany watch ([QuickCompany](https://quickcompany.in/trademarks/watch)); Iolite; Intepat ([Intepat, 12.03.2026](https://www.intepat.com/blog/trademark-watch-in-india-guide)). |
| Insurance POSPs and agents: renewals | Broker platforms give POSPs free apps (PBPartners, launched 2021: [pbpartners.com](https://pbpartners.com/llms.txt)). Distributor commissions were cut after the GST exemption of 22.09.2025 ([CalcGuru](https://calcguru.in/?p=2796), secondary). Low willingness to pay. |
| Insurance surveyors and loss assessors | Insurers build their own surveyor apps (Future Generali i-MoSS: [Cafemutual](https://cafemutual.com/news/press-news/5131-future-generali-india-insurance-launches-app-for-motor-claim-surveys); HDFC ERGO: [Autocar Pro](https://www.autocarpro.in/news-national/hdfc-ergo-introduces-aitech-for-automating-motor-claim-settlements-77625)). RAMP Global has an exclusive digitisation deal with IIISLA ([Autocar Pro](https://www.autocarpro.in/news/ramp-global-and-iiisla-to-digitise-automotive-insurance-claim-reporting-and-management-in-india-116258)). |
| Bank-panel valuers | Rejected in cycle 2. Valocity serves lenders and valuers ([Valocity](https://valocityglobal.com/india)); an AI-built clone already outputs SBI/Union Bank formats ([ValuPro on Lovable](https://valupro.lovable.app/)). |
| CS: ROC annual-filing trackers | Crowded: CSync ₹1,600, Gen Complaw ₹20,000/yr, CSTrax, CA Cloud Desk from ₹3,000, Complinity (ICSI MoU), and a Vercel clone (sources in Idea 3). |
| NGO donor receipts / Form 113–114 (ex-10BD/10BE) | Rejected in cycle 2. Free Sevastack ([features](https://donate.eklavyaindia.org/features)); DanaMojo; a Lovable clone ([DonorKite](https://friendly-project-verse.lovable.app/80g-donation-receipt-software)). Only the CA-side FCRA angle survives (Idea 2). |
| Travel agents: TCS on overseas packages | Budget 2026 cut TCS to a flat 2% from 01.04.2026 ([Taxscan](https://www.taxscan.in/top-stories/budget-2026-govt-slashes-tcs-on-foreign-tours-education-remittances-to-2-1442570), Feb 2026). |
| Labour-law consultants, payroll bureaus | Rejected in cycles 1–2. INDPayroll has a CA/consultant programme with multi-organisation management and ECR/ESI exports ([INDPayroll](https://www.indpayroll.com/solutions/ca-firms)); Digiliance does multi-site registers ([Digiliance](https://digiliance.in/product/labour-law-compliance)). Central labour-code rules came on 08–09.05.2026 ([Trilegal](https://trilegal.com/knowledge-repository/trilegal-update-labour-codes-move-closer-to-full-implementation-takeaways-from-the-newly-notified-central-rules/)); state rules still vary. |
| Gratuity and leave valuation for CA clients (labour codes) | Real trigger: ICAI FAQ of 26.12.2025 treats the labour-code increase as past service cost ([Taxmann](https://www.taxmann.com/post/blog/icai-asb-issues-faq-on-accounting-impact-of-new-labour-codes)); TCS booked ₹2,128 crore ([Whalesbook](https://www.whalesbook.com/news/English/Economy/India-Incs-Gratuity-Shock-New-Labor-Code-Fuels-Liability-Surge/698479c4bf48f011a29c78ee)). But the projected unit credit valuation is still expected even for SMCs ([TaxClue](https://taxclue.in/blog/smc-exemptions-accounting-standards-appendix-xii)), and actuaries are regulated under the Actuaries Act 2006. That makes it licence-adjacent. Patron quotes ₹5,000 per small company ([Patron](https://www.patronaccounting.com/actuarial-valuation/delhi)). |
| Maharashtra leave-and-licence agents | Real volume (about 9 lakh agreements a year in Pune alone, an industry estimate: [PropNewsTime](https://propnewstime.com/latestnewsstories/Mjc1MzI=/maharashtra-registration-department-considers-district-wide-processing-of-tenant-agreements-across-sub-registrar-offices-in-pune)). But I found no count of service providers and no software spend, and the renewal reminder is easy to clone. |
| Lower or nil TDS certificates (Form 13 → Form 128) | A fresh application each year on TRACES ([Busy](https://busy.in/tds/form-13-is-now-form-128-lower-or-nil-tds-certificate-guide/)), but I found no volume data. Parked. |
| Loan DSAs; borrowers' monthly stock statements | Lending-adjacent, excluded by the brief. Bank stock-audit desk rejected in cycle 2. |
| Freight forwarders; architects' approvals | Not researched deeply. Forwarders overlap the excluded export and customs area. Architects work through state online building-permission systems (the dominance of those portals is **UNVERIFIED**). |

---

## Part E — Open items to verify before the panel (week 1)

1. **Form 146 Desk**
   - Download the e-filing offline utility for Form 146 and confirm a public XML/JSON schema and bulk handling.
   - Read the official CBDT press release of 18.08.2026 (not just TaxGuru's summary).
   - Check whether ICAI has issued 2026 guidance on due diligence for Form 146.
   - Interview 10 CAs (BCAS/CTC/IFA): certificates per month, fee, and current tooling.
   - Confirm that "Form 41" is the successor of Form 10F.
   - Confirm whether Winman, Saral or CompuTax ship a 146 module.
2. **FCRA Desk**
   - Check the live revised FC-4 form on the MHA portal (field list) and the FC-6F form.
   - Confirm the S.O. 3287(E) penalty text.
   - Find the CA certification fee range for FC-4.
   - Interview 10 FCRA-certifying CAs.
   - Approach FMSF or ISI Delhi for a co-hosted webinar before 31.12.2026.
   - Settle the income-tax form numbering (Form 104/105 vs 10A/10AB) from the Rules text.
3. **PAS-6 Desk**
   - Settle single-form vs per-ISIN filing from the MCA kit.
   - Get the 30.09.2026/30.09.2027 deadlines from the notification.
   - Collect BENPOS samples from 3 RTAs.
   - Interview 10 PCS (PAS-6 count per cycle, fee).
   - Ask 2 RTAs whether they bundle PAS-6.
4. **Subsidy Claim Desk**
   - Get the claim period and time limit for each Gujarat scheme (read the IFP guidelines).
   - Get the consultants' fee model (interview 10 in Ahmedabad and Surat).
   - Check whether claims need a CA certificate.
5. **Competent Person Desk**
   - Find a list or count of recognised competent persons in Maharashtra and Gujarat.
   - Check the OSH Code state-rule forms and intervals.
   - Run 10 interviews on willingness to pay.
