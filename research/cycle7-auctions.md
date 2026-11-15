# Cycle 7 research: public asset auctions and disposals (2026-11-15)

Angle: India publishes a large, steady flow of sale notices. Buyers and their advisers read them, check them and do the
bid maths by hand. This report looks for software that does that reading. It does not propose running auctions.
"(unverified)" means one secondary source or my own estimate. Pages that blocked fetching are noted.

## The flow of notices (sourced)
- **PSB property auctions (BAANKNET only):** 1,24,798 auctions held from 1 Jul 2024 to 10 Jun 2025. Only 18,361
  (≈15%) succeeded. Successful bids were worth ₹15,731 Cr over 12 months, about 3× the old e-Bkray portal
  ([Business Standard](https://www.business-standard.com/amp/industry/banking/property-e-auctions-for-psbs-triple-under-baanknet-125072301367_1.html)).
  So most lots come back again at a lower reserve. More than 1,22,500 properties moved to BAANKNET at launch in
  Jan 2025 ([News on AIR](https://www.newsonair.gov.in/govt-launches-revamped-portal-baanknet-for-e-auction-of-properties)).
  Private banks, NBFCs, housing-finance firms and ARCs mostly sell elsewhere. Their volume is not counted here.
- **SARFAESI cases:** 2,15,709 cases referred in FY25 (₹1.03 lakh Cr involved), with 31.5% recovered (RBI Trend and
  Progress, via [Business Standard](https://www.business-standard.com/finance/news/recovery-under-ibc-improves-to-nearly-37-per-cent-in-fy25-despite-fewer-cases-125122900840_1.html); RBI text not opened).
- **IBBI liquidation sales:** IBBI's public list holds 10,239 liquidation auction notices. Each row gives the debtor,
  auction date, reserve price, asset type, EMD date and a PDF ([IBBI list](https://ibbi.gov.in/liquidation-auction-notices/lists)).
  Since Oct 2025 a liquidator can no longer sell the company as a going concern
  ([Taxmann](https://www.taxmann.com/post/blog/ibbi-deletes-sale-as-a-going-concern-provisions-from-cirp-and-liquidation-rules)).
- **Scrap and surplus:** Railways sold ₹6,641.78 Cr of scrap in FY25 and ₹6,813.86 Cr in FY26, all by e-auction on
  IREPS ([Statesman](https://www.thestatesman.com/india/indian-railways-surpasses-scrap-sale-target-earns-₹6813-86-crore-in-fy-2025-26-1503583734.html);
  [Hans India](https://assets.thehansindia.com/karnataka/scrap-sale-fetches-sw-railway-a-record-breaking-revenue-of-rs-188-cr-961579)).
  MSTC says it sells about ₹2,000 Cr of scrap and surplus a year (MSTC e-auction page, from a search snippet;
  [MSTC](https://www.mstcindia.co.in/MSTC_Static_Pages/frontpage/E-AUCTION.htm)). MSTC's FY25 MoU target was 95,511
  e-auctions across all categories ([Ministry of Steel MoU sheet](https://steel.gov.in/sites/default/files/mou_target%20english.pdf); a target, not an actual).

## Who is paid for this job today
- **Per-property help, published prices:** CityAir lists "Basic Assistance ₹4,999 — document review, auction calendar
  alerts, bid-form checklist"; "Standard ₹14,999 — site visit coordination, legal summary, bid filing support"; and
  "5% of reserve" to buy on the client's behalf ([CityAir listing](https://cityair.in/auction-plot-for-sale-in-dwarka-new-delhi-by-central-bank-of-india-140584.html)).
  This is direct proof that auction buyers pay per lot for document reading.
- **Memberships:** Auction Bazaar sells free and paid tiers. Paid tiers add daily alerts, encumbrance search reports and
  legal analysis ([Gumroad page](https://auctionbazaar.gumroad.com/l/membership); prices not visible). eAuctionsIndia
  returned 403; its pricing is unverified.
- **Lawyers:** one guide puts a title search at ₹15,000–25,000, a 30-year chain check at ₹20,000–35,000 and an
  advocate's legal opinion at ₹25,000–50,000 ([Ambak](https://ambak.com/blog/?p=854); unverified blog).
- **Funded players:** Hecta runs a marketplace for repossessed property with "a bouquet of defined due-diligence
  services" ([press release](https://business-standard.com/content/press-releases-ani/hecta-provides-a-new-outlook-for-banks-repossessed-properties-122100600756_1.html)).
  It has raised about $150k angel money ([Bouncewatch](https://bouncewatch.com/company/hecta); unverified). 4Closure
  (bankauctions.in / foreclosureindia) is itself an STQC-certified e-auction provider for banks
  ([about](https://bankauctions.in/about-us)).
- **Scrap side:** buyers pay MSTC to register. That is ₹3,000 a year or ₹10,000 lifetime plus GST
  ([Corpseed](https://corpseed.com/knowledge-centre/mstc-registration);
  [older MSTC page](https://mstcindia.co.in/MSTC_Static_Pages/BANK_NPA/Registration%20procedure/NPA%20REGD%20PROC.htm)).
  Customs auctions charge ₹10,000 + GST for 10 years ([MSTC customs](https://mstcecommerce.com/auctionhome/customs/welcome.jsp)).
  BigMint sells auction-result intel, such as SAIL rail auctions, only in "select subscription packages"
  ([BigMint](https://www.bigmint.co/insights/detail/india-sales-rise-sharply-at-sails-commercial-rails-auctions-while-prices-stay-firm-232411)).

## Free government tools (kill check)
- **BAANKNET** is free. It lists PSB properties and handles registration, KYC, bidding and payment. It is run by PSB
  Alliance, owned by 12 PSBs ([IBBI FAQ](https://ibbi.gov.in/uploads/psb_alliance/FAQ%20for%20PSB%20Alliance%20(As%20on%2021.07.2025).pdf)).
  It does not check title, dues, litigation or bid economics. It covers PSBs only.
- **MSTC** emails all registered buyers about upcoming e-auctions across India
  ([Corpseed](https://corpseed.com/knowledge-centre/mstc-registration)). That kills a plain "alerts" product for scrap.
- **IBBI** publishes every liquidation notice free (above). Verdict: free portals list and run the sale. Nobody free
  reads the annexures, links repeat auctions or works out the price to bid.

## How documents are obtained lawfully
- SARFAESI sale notices must be published in newspapers before the sale. There is a 30-day gap under Rules 8(6) and 9(1)
  ([Indian Kanoon](https://future.indiankanoon.org/doc/70473079/)). Lenders also post them on their own websites
  (2016 amendment; my reading, verify).
- What we use: the PDFs a buyer or adviser forwards (email or WhatsApp), lenders' own public notice pages, IBBI's
  public list, and seller-hosted MSTC catalogues. For example, the Indian Bureau of Mines posts its own
  ([IBM catalogue](https://ibm.gov.in/writereaddata/files/174247388267dc0a9ae3f17Lot_No_39_Auction_Catalogue.pdf)).
  We also read MSTC alert emails that the trader auto-forwards from their own inbox.
- What we do not do: scrape BAANKNET, aggregators or IREPS against their terms, or solve captchas. Encumbrance
  certificates and e-Courts searches sit behind captchas. The user's advocate pulls them, as they do today. The software
  reads the result. We ask PSB Alliance for a data feed later.

---

## Idea 1 (rank 1): Nilami Desk — diligence and bid desk for auction-property advisers
**Pitch:** forward a sale notice and get a lot pack in minutes. It holds the deadlines, the possession status, the stated
dues and encumbrances, the earlier auctions of the same property, red flags in the notice and an all-in maximum bid.
The advocate or consultant signs it and sells it to their client.

- **Payer:** auction-property consultants (CityAir type), advocates who do title work for auction buyers, and repeat
  investors and small developers. Consultants and advocates are paid per property and serve many clients.
- **Buyer count:** not sourced. A floor is about 18,000 winning PSB buyers a year (above). Each lot has several
  bidders doing checks. I found no count of consultants. Estimate 3,000–8,000 advisers active in auctions
  (unverified).
- **Paid today:** ₹4,999 document review and ₹14,999 legal summary per property (CityAir, above). ₹15,000–50,000 for
  title work (Ambak, unverified). Paid memberships with "legal analysis" (Auction Bazaar).
- **Unit volume:** about 1.25 lakh PSB auctions a year (BAANKNET), plus private-lender and ARC sales (not counted) and
  about 10,000 IBBI notices to date. Estimate: 2–4 lakh lot packs a year at a ₹799–999 list price. That is ₹20–40 Cr a
  year at full share, before adviser plans (estimate).
- **Money moves on the outcome:** EMD is about 10% of reserve (₹2.07 L on a ₹20.70 L flat;
  [CityAir](https://cityair.in/auction-plot-for-sale-in-dwarka-new-delhi-by-central-bank-of-india-140584.html)). A
  buyer who cannot complete loses it. A buyer who misses a defect buys a lawsuit. A notice defect can void the sale. The
  Supreme Court ruled on sale-notice duties again in 2025
  ([Verdictum](https://www.verdictum.in/court-updates/supreme-court/m-rajendran-v-kpk-oils-and-protiens-india-pvt-ltd-2025-insc-1137-sarfaesi-rules-notice-of-sale-secured-creditor-1592230)).
- **Existing tools and why they are beatable:** aggregators list and alert. CityAir and Auction Bazaar sell human help at
  ₹5k–15k a lot. Hecta is small. Banks state they do not certify title, and buyers often cannot see the papers before the
  sale ([Business Standard](https://www.business-standard.com/article/pf/yes-auctioned-properties-are-cheaper-but-do-your-homework-on-legal-issues-119111801560_1.html)).
  Nobody sells software to the adviser. A pack costs a fraction of a human review and is ready in minutes.
- **Kill check:** BAANKNET is free but does not do diligence (passes). Landeed (funded title search,
  [$8.3M seed](https://www.business-standard.com/article/companies/property-data-start-up-landeed-raises-8-3mn-in-seed-round-funding-123012400486_1.html))
  is one feature away. It is excluded from our list for lender panels, but it is a real threat.
- **What free AI can't copy:**
  1. A lot memory across months. It links re-auctions of the same property and shows reserve cuts. This matters
     because about 85% of auctions fail.
  2. A fixed check list run on every notice. It covers symbolic vs physical possession, stated dues, the 30-day and
     publication rules, the reserve against the circle rate, TDS above ₹50 lakh, state stamp duty, and the
     25%-then-balance payment calendar.
  3. Reading the EC and court-search PDFs the advocate pulls, then marking each page it relied on.
  4. A watchlist of 100+ lots with WhatsApp deadline alerts.
  5. A white-label pack on the adviser's letterhead, with an audit trail.
- **Price:** ₹799 per pack for investors. ₹3,999 a month for advisers, with 10 packs included and ₹299 each after.
  White-label is included.
- **First 100 buyers:**
  1. Bank-auction consultants found on Google Maps or Justdial, and the listing sites above. Offer free packs to resell.
  2. DRT bar associations in the main DRT cities, where SARFAESI lawyers work.
  3. YouTube and Telegram communities of bank-auction investors.
  4. Home-loan DSAs who fund auction buys.
  5. A free "check one notice" page as the hook.
- **Licence line:** we do not run auctions (that needs bank empanelment; 4Closure is STQC-certified). We do not broker,
  so no "5% of reserve" buying. Agent registration under RERA may apply to that (unverified). The advocate gives any legal
  opinion. Our software only flags.
- **Top risks:**
  1. Users are lumpy. Investors buy a few lots a year, so revenue rests on advisers.
  2. Key checks (EC, e-Courts) are captcha-gated and user-run, and title deeds are often unseen, so diligence stays
     partial.
  3. Landeed, aggregators or BAANKNET could add AI summaries, and Hindi and regional newspaper OCR will be noisy.

## Idea 2 (rank 2): Lot Desk — scrap and surplus lot reader for MSTC and IREPS buyers
**Pitch:** reads each public auction catalogue (railways, PSUs, customs, defence surplus) and turns every lot into grade,
tonnes, location, inspection and lifting windows, EMD, GST/TCS and penalty terms. It matches lots to the trader's grades
and yard, and computes a bid ceiling from the trader's own price sheet. After a win it tracks lifting deadlines and
ground-rent penalties.

- **Payer:** scrap traders, recyclers, condemned-vehicle buyers and e-waste recyclers. E-waste buyers hold their own CPCB
  authorisation, which is not ours to hold.
- **Buyer count:** not found (unverified). Estimate 5,000–15,000 active registered buyers.
- **Paid today:** MSTC registration of ₹3,000 a year or ₹10,000 lifetime (access, not software). BigMint paid packages
  for auction prices. Tender-alert sites with scrap keywords ([Tender18](https://www.tender18.com/all-india-tenders/keyword-tenders/motor-parts-scrap-tenders); price not found).
  No published per-lot reading service was found.
- **Unit volume:** ₹6,642–6,814 Cr of railway scrap a year, about ₹2,000 Cr through MSTC, and a 95,511 MSTC e-auction
  target. Lot counts are not sourced.
- **Kill check:** MSTC's free email alerts kill plain alerts. BigMint owns price intel. What is left is the reading
  and the bid maths.
- **Lawful access:** seller-hosted catalogue PDFs and MSTC alert emails from the trader's own inbox. IREPS terms must be
  checked before any automated reading.
- **What free AI can't copy:** reading 100+ lots per catalogue across sellers every day, applying a trader's standing
  price sheet and freight, and tracking post-win deadlines.
- **Price:** ₹2,999 a month per yard. Pool ≈ ₹18–54 Cr at full share (estimate).
- **First 100:** scrap clusters (Mandi Gobindgarh, Alang/Bhavnagar, Mayapuri, Kurla), the Material Recycling Association
  of India, and traders' WhatsApp groups.
- **Top risks:**
  1. Thin proof that traders pay for software. They are cash- and WhatsApp-native.
  2. BigMint and free MSTC alerts sit close to the core.
  3. Catalogues give "approximate" quantities sold "as is where is", and results are mostly not public, so the bid
     maths stays rough.

## Ranking
1. **Nilami Desk.** It matches the GeM pass shape best:
   - the documents are public by law;
   - the reading is heavy and repeats on every notice;
   - advisers are already paid per property, with published ₹4,999 and ₹14,999 prices;
   - EMD is at stake on every bid;
   - no funded software incumbent serves the adviser.
   Its gaps are an unsourced adviser count and captcha-gated checks.
2. **Lot Desk.** It has a big money flow but weak proof of payment, close incumbents and low-SaaS buyers. I expect the
   panel to cap it near 5.

Not chosen:
- IBBI liquidation buyers: about 10k notices, a small pool, and going-concern sales are gone.
- DRT recovery-officer sales: volume not found.
- A sale-notice defect checker for borrowers' advocates: a possible later module of Nilami Desk.
