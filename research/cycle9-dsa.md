# Cycle 9: loan-file desk for DSAs and loan connectors

Researcher note, 2026-11-15. About 15 web searches plus page reads. "GUESS" marks an input I could not source. Company claims are marked "self-reported".

## Bottom line

One idea clears the ₹25 Cr bar on paper: **Lender-Fit File Desk**. It is a per-file tool that reads a borrower's papers and shows the eligible amount at each lender on the DSA's own panel. The pool is about ₹40–60 Cr a year at 100% share, but the inputs are partly guessed. The proof that buyers pay is real: DSAs already buy statement analysers and DSA CRMs at published prices. The field is crowded, though, and the aggregator apps give eligibility checks away free. I expect a panel score around 6.0–6.5. A second idea, a connector payout ledger, does not clear the bar (about ₹6 Cr). I fold it in as a feature.

## What the research found

### (a) How many DSAs, and how many loans

- No RBI headcount exists. Bankers told the press there are "lakhs of DSAs" ([Inc42, 2019](https://inc42.com/features/how-rbis-ban-on-dsas-for-loan-kyc-impact-digital-lending)).
- Andromeda has 25,000+ partners and 470 branches. It disbursed ₹1.08 lakh Cr in FY25: home loans about ₹48,000 Cr and LAP about ₹41,000 Cr ([Outlook Business](https://www.outlookbusiness.com/corporate/andromeda-crosses-rs-108-lakh-crore-in-loan-disbursals-in-fy25-eyes-rs-120-lakh-crore-in-fy26)).
- Ruloans disbursed ₹37,500 Cr in FY24 ([FinBox Research](https://research.finbox.in/newsletter/the-pattern/the-pattern-151-what-andromeda-s-shine-predicts-about-the-future-of-our-credit-universe/)). It says it has 30,000+ partners (self-reported, [Ruloans blog](https://www.ruloans.com/blog/?p=13764)).
- Earntra claims 1 lakh+ partners ([FinTech BizNews](https://fintechbiznews.com/fintech-digital-lending/earntras-disbursals-rs2bn-)). CP Advisor claims 6,500+ DSAs ([CP Advisor](https://cpadvisordigital.in/agent-request)). One blog claims 5 lakh active DSA partners, with no source given ([Ruloans blog](https://www.ruloans.com/blog/?p=14243), unverified).
- Lender side: at Home First, connectors brought in 77.6% of leads in Q4 FY26 ([Multibagg summary](https://www.multibagg.ai/market-pulse/articles/homefirst-q4fy26-93415); check against the transcript).
- Loans per partner: the ₹1.08 lakh Cr at Andromeda works out to about 4–5 lakh disbursals a year (GUESS: average tickets of ₹30 lakh for home loans, ₹40 lakh for LAP, ₹10 lakh for the rest). That is about 18 disbursed files per partner per year. Ruloans works out to about ₹1.25 Cr per partner per year.
- The partner rosters overlap, because many DSAs sign up with several aggregators. Many listed "partners" are lead-only connectors who never read a file.

### (b) What DSAs already pay for tools

- **Precisa** sells a bank-statement analyser at ₹100 per bank account, or ₹14,000 a year for 200 accounts (about ₹70 each). It has a "DSA Service" use case that pitches "catch a bad file before submission", and it claims 1,000+ clients ([Precisa pricing](https://precisa.in/pricing/)). **This is public proof that DSAs pay per file for statement reading.**
- **CypherZen (CypherSOL)** is built "for banks, NBFCs and loan DSAs". It shows bank-wise eligibility from average bank balance, bounces and existing loans. A listing shows a price from about $1,049 per user per year (unverified, [SaaSworthy](https://www.saasworthy.com/product/cypherzen/pricing)).
- **DSA CRMs:**
  - TatvaCRM is free for up to 3 users, then ₹449–999 per user per month, with a DSA toolkit for files, payout splits and disbursals ([Capterra](https://www.capterra.com/p/10043534/TatvaCRM/pricing/)).
  - DSA.OS costs ₹3,500–16,500 a month ([Softwarefinder](https://softwarefinder.com/crm/dsa.os)).
  - NeoDove claims 40,000+ users for its loan DSA CRM ([NeoDove](https://neodove.com/?p=84913)).
- **One-off kits:** DSA loan software is listed at ₹40,000 on IndiaMART ([IndiaMART](https://m.indiamart.com/websoftexsoftwaresolutions/finance-software.html)). A "Loan DSA toolkit" with FOIR calculators and bank-wise payout grids is sold online ([Superprofile](https://superprofile.bio/vp/loan-dsa-credit-consultant-toolkit)).
- **Enterprise analysers** (Perfios, FinBox, ScoreMe, Cart) sell mainly to lenders. I found no public DSA price for them.

### (c) Payouts and how the money moves

- Published ranges, as a share of the disbursed amount:

  | Product | Payout |
  |---|---|
  | Personal loan | 1–2.5% |
  | Business loan | 1–3% |
  | Home loan | 0.25–1% |
  | LAP | 0.75–2% |
  | Working capital | 0.75–2% |

  The lender pays only after disbursal, from its own margin. The borrower pays nothing ([MyMudra](https://www.mymudra.com/blog/dsa-commission-in-india)). Sources disagree by up to 2x, and the real rates are negotiated with each DSA.
- Payouts can be clawed back if the loan closes early (Ruloans blogs, unverified).
- Money per file: a ₹40 lakh LAP at 1% pays ₹40,000. A ₹30 lakh home loan at 0.4% pays ₹12,000. A ₹5 lakh personal loan at 2% pays ₹10,000. **A ₹149 tool fee is 0.4–1.5% of one payout.** A rejected or wrongly routed file earns nothing.
- Aggregators keep part of the lender payout before paying the sub-DSA. I found no published split.

### (d) The rules, and what a vendor may lawfully do

- **DSA conduct:** RBI's Housing Finance Company directions include a model code of conduct for DSAs ([RBI HFC Master Direction](https://website.rbi.org.in/documents/d/rbi/mdhfcupdatedason17072025)). Since 2019, a lender's own employee must certify KYC documents, not the DSA ([Inc42](https://inc42.com/features/how-rbis-ban-on-dsas-for-loan-kyc-impact-digital-lending)).
- **Digital Lending Directions, 8 May 2025:** only entities doing *digital* lending work *on behalf of a lender* are LSPs. Non-digital agents fall under the outsourcing rules. Multi-lender platforms must show the borrower **all** matching offers, without bias, from 1 Nov 2025 ([Vinod Kothari](https://vinodkothari.com/2025/05/digital-lending-directions-largely-a-consolidation-new-rules-on-multi-lender-platforms-and-lending-apps/); [RBI](https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12957)). **Design:** sell to the DSA as a back-office tool, have no contract with any lender, and show the ranked list only to the DSA. Then we should not be a lender's LSP. Get a lawyer's opinion. A borrower-facing "best lender" screen could trigger the multi-lender rule.
- **Credit bureaus:** since 2019, lenders may not give unregulated entities access to bureau data ([Business Standard](https://business-standard.com/article/companies/fintech-firms-in-a-spot-after-rbi-restricts-access-to-credit-data-119092800985_1.html)). Non-lenders can get access only as "specified users" ([BloombergQuint](https://www.bloombergquint.com/amp/business/rbis-new-rules-give-fintech-firms-wider-access-to-credit-data)), and the 2025 CIC Directions tighten those checks ([law.asia](https://law.asia/for-their-eyes-only/)). **Design:** we never pull reports. The borrower downloads their own free report ([CIBIL](https://www.cibil.com/freecibilscore)) and shares the PDF.
- **Account Aggregator:** only regulated entities can be FIUs. Even mutual-fund distributors are not eligible ([Sahamati FAQ](https://sahamati.org.in/faq/)). Neither a DSA nor we can receive AA data. **Design:** the borrower uploads the PDF statements.
- **DPDP:** the Rules were notified on 13 Nov 2025. The main duties apply from 13 May 2027 ([Bar & Bench](https://www.barandbench.com/view-point/meity-notifies-final-digital-personal-data-protection-rules-2025)). The DSA (or the lender) is the data fiduciary, and we are the processor. **Design:** host in India, delete files automatically after 90 days, and ship a consent template for the borrower.

### (e) Free tools that already do part of it (kill check)

- **Andromeda's OneAndro app** lets partners compare, apply and track loans across 30+ lenders, free ([Outlook Business](https://www.outlookbusiness.com/corporate/andromeda-crosses-rs-108-lakh-crore-in-loan-disbursals-in-fy25-eyes-rs-120-lakh-crore-in-fy26)).
- **Ruloans' Ruconnect** gives "instant eligibility checks" across 275+ lenders once a DSA has a code (self-reported, [Ruloans blog](https://www.ruloans.com/blog/?p=14025)).
- **Lenders** run their own statement analysis after login. Lendingkart has offered agents its own software since 2021 ([Inc42](https://inc42.com/?p=238617)).
- **Verdict: partial kill.** Free eligibility checks exist, but each covers only one aggregator's lender panel, and the aggregator takes a cut of the payout. I could not confirm whether these apps read the documents or just take typed-in income figures. The gap is for DSAs who hold their own direct codes at several lenders. They need to read the papers once and compare every lender they can reach.

## Idea 1: Lender-Fit File Desk

**Pitch:** Drop in a borrower's statements, ITRs, GST returns, salary slips and CIBIL PDF. In 3 minutes you get the eligible amount at every lender on your panel, why each lender says yes or no, that lender's document checklist, and a query tracker that runs until payout.

- **Payer:** DSAs who make up their own files, from one-person shops to 20-person firms with direct lender codes. A second payer is mid-size aggregators that would white-label it for their sub-DSAs.
- **Buyer count:** rosters are sourced but overlap: 25,000 (Andromeda), 30,000 (Ruloans), 1 lakh (Earntra), 6,500 (CP Advisor), and "lakhs" overall. I assume about **50,000 file-making DSAs who could pay** (GUESS).
- **Paid today:**
  - Statement reading costs ₹70–100 per account ([Precisa](https://precisa.in/pricing/)).
  - CRMs cost ₹449–16,500 a month (TatvaCRM, DSA.OS).
  - Toolkits cost up to ₹40,000 one-off.
  - Aggregators take a share of the payout in return for their free tools.
- **Money at stake:** ₹10,000–40,000 of payout per disbursed file. A file sent to the wrong lender costs weeks and the payout.
- **Existing tools, and why we can beat them:**
  - Precisa and CypherZen read statements, but they have no per-lender policy engine across GST, ITR and CIBIL together.
  - The CRMs do not read documents.
  - The aggregator apps lock the DSA into one panel.
- **Workflow free AI can't copy:**
  - Reading 3–6 accounts × 12 months of statements, including scanned ones.
  - Detecting EMIs and bounces, then matching them against CIBIL tradelines.
  - Applying each lender's own rules: which days it counts for average balance, its banking-surrogate multiplier, its GST-surrogate margin, its FOIR by income band, and its LTV by property type.
  - Combining co-applicants.
  - Keeping a versioned policy grid for each DSA (the DSA uploads the grids it receives from lender sales managers).
  - Keeping a file history through to payout.

  A chatbot can summarise one PDF. It cannot hold 30 lenders' current grids or reconcile a file end to end.
- **Price:** ₹149 per file (all applicants included), or ₹1,499 a month for 15 files. White-label at ₹75 per file. The first 5 files are free.
- **Bottom-up pool:**
  - Seat view: 50,000 DSAs (GUESS) × ₹12,000 a year = **₹60 Cr**.
  - File view: Andromeda has about 4.5 lakh disbursals (estimate). I assume that is about 15% of DSA-channel secured and business loans (GUESS), which gives about 30 lakh disbursals. At 1.5–2 files worked per disbursal (GUESS), that is 45–60 lakh files. At ₹100 realised per file, that is **₹45–60 Cr**.
  - Pure statement reading at Precisa's ₹70 sets the floor. Without the policy engine, the pool falls to about ₹30 Cr and becomes a price war.
- **First 100 paying DSAs:**
  - DSA YouTube trainers and WhatsApp/Telegram DSA groups, where toolkits already sell.
  - One white-label deal with a mid-size aggregator, such as CP Advisor with 6,500 DSAs or Dharya with 1,200 ([Dharya](https://dharya-finance.lovable.app/)).
  - Free credits for each DSA a user refers.
- **Top 3 risks:**
  1. Andromeda or Ruloans could add document reading to their free apps. They have the scale and the lender data.
  2. Lender policy grids are private, change monthly, and may be confidential under DSA agreements. So the library depends on DSAs uploading them, and it can go stale.
  3. Small DSAs pay little and leave quickly. Precisa's ₹70–100 anchors the price, and DPDP puts liability on sensitive financial files.

## Idea 2: Connector Payout Ledger (below the bar)

This would track each file from login to disbursal, then the payout received and the split owed to each sub-DSA, with tax deducted. It is useful, and money moves on the outcome. But only DSAs who run connector networks need it: about 10,000 (GUESS) × ₹6,000 a year = **₹6 Cr**. TatvaCRM already does payout splits. **It does not clear ₹25 Cr. I keep it as a feature of Idea 1.**

## Ranking

1. **Lender-Fit File Desk.** It is the only idea that clears ₹25 Cr. In its favour: proof that DSAs pay per file, high file volume, heavy document reading, and a payout that depends on the outcome. Against it, compared with the GeM pass: the policy data is private, not public; there are cheap incumbents (Precisa, CypherZen); and free aggregator apps cover part of the job. I predict a panel score of about 6.0–6.5. Before building, test with 20 DSAs whether they will (a) upload their lender grids and (b) pay ₹149 a file.
2. Connector Payout Ledger: rejected on pool size.
