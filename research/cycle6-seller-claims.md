# Cycle 6 research: outcome-paid recovery for online sellers

Date: 2026-11-15. Angle: money Indian online sellers lose to returns, fulfilment, fees and couriers, recovered for a share of what comes back.
Method: 16 web searches plus page reads. Primary sources were used where they could be fetched. **(U)** marks a number I could not verify, a vendor's own claim, or my own estimate.

## Bottom line

- Indian sellers already pay for **parts** of this job: packing-video software (₹499 to ₹7,999 a month), reconciliation subscriptions (from ₹10,000 a quarter), and claim filing bundled into 3PL fees. A pure outcome-fee claim desk barely exists in India. US services take 18 to 25%.
- The real constraint is the **clock**. Myntra, Ajio, Nykaa and Flipkart give roughly 24 to 72 hours, and Meesho gives 7 days. A product that waits for reports misses the window. A product that is present when the return parcel is opened does not.
- Amazon FBA-only recovery is mostly closed. Amazon now pays many claims automatically, the window is 60 days, and eVanik already claims 10,000+ Indian sellers.

## Shared facts

**What sellers pay today**
- eVanik: Amazon "Auto-Claim" reports, plans from ₹10,000 a quarter. It claims "₹1,098 Cr+ recovered" and "10,000+ sellers" (U, marketing) — https://www.evanik.ai/blog/how-to-claim-amazon-fba-reimbursements-india-2026 , https://www.evanik.ai/evanik-vs-browntape
- PSTCO: flat ₹5,000 + GST for reconciliation and claim support — https://sites.google.com/view/pstco/our-services/paymentfeesinventory-reconciliation-claim-support
- SW Cybernetics: success fee only, percentage not published — https://swcybernetics.in/knowledge-base/amazon-reimbursement-services-guide
- Eshopbox files return claims for its fulfilment clients on Amazon, Flipkart, Myntra, Nykaa and TataCliq, with an SLA of more than 85% filed on time — https://help.eshopbox.com/en/articles/11374141-eshopbox-claim-filing-service-policy
- DispatchO packing video costs ₹499 a month for 300 orders and ₹7,999 a month for 15,000 orders — https://www.techjockey.com/detail/dispatcho . EasyEcom EasyVMS ("required for Flipkart SPF, Myntra SPF and Amazon SAFE-T") and Unicommerce UniCapture are priced on quote — https://vms.easyecom.io , https://support.unicommerce.com/index.php/knowledge-base/cloud-vms/
- US benchmark: Getida takes 25% and Seller Investigators 18 to 25% — https://revenuegeeks.com/amazon/fba-reimbursement-tools , https://amplisell.com/blog-posts/best-amazon-reimbursement-services-for-fba-brands

**Claim windows**

| Platform | Window | Evidence | Source |
|---|---|---|---|
| Myntra | ~48 h | order-linked packing video, uncut, barcode visible | https://www.ginesys.in/blog/marketplace-claim-proof-requirements , https://unicommerce.com/blog/video-proof-ecommerce-sellers-claim-requirements/ |
| Ajio | 24–48 h | packing video mandatory in most disputed categories | Ginesys (above) |
| Nykaa | 24–72 h | packing images, batch/seal proof | Ginesys |
| Flipkart SPF | 48–72 h (Ginesys, Sep 2026); 14 days in an older 2022 FAQ (U); missing returns 120 days | Flipkart's own VMS is "mandatory" for SPF eligibility | Ginesys; https://cdn.pixelbin.io/v2/noisy-leaf-04a452/original/Marketplace-Content-University/MCU-Images/SPF/Flipkart-SPF-FAQs.pdf ; https://wareiq.com/resources/blogs/flipkart-video-management-system-vms/ |
| Meesho | 7 days from return receipt | one continuous unpacking video, reverse waybill image; claim-rate screening | https://inc42.com/buzz/meesho-sellers-protest-change-return-policy/ , https://sites.google.com/meesho.com/updated-alc/return-and-rto-tab |
| Amazon FBA | 60 days from the inventory-adjustment entry; automatic payouts since Nov 2024 | — | https://supplychain.amazon.com/support/reimbursements , https://www.helium10.com/blog/amazon-fba-inventory-reimbursement-policy-update/ |
| Amazon SAFE-T | US cut to 30 days (Feb 2026); India forum posts say 15 days from refund (U) | packing and unboxing video | https://myamazonguy.com/news/amazon-safe-t-claim-filing-window/ , https://sellercentral.amazon.in/seller-forums/discussions/t/83b98055-4b39-41c3-b358-8fada4ec6ea0 |
| Shiprocket weight | 7 (working) days, then the courier's weight is auto-accepted | packing weight and photo | https://www.shiprocket.in/knowledgebase/weight-dispute-manager , https://support.shiprocket.in/support/solutions/articles/43000607412-shiprocket-app-shipment-weight-terms-you-should-know |

**Seller counts**
- Amazon.in: 20 lakh sellers (Sep 2026) — https://press.aboutamazon.com/in/2026/9/amazon-indias-seller-base-grows-to-20-lakh-marking-strongest-growth-in-three-years
- Flipkart: "over 1.4 million sellers… including Shopsy" (Jan 2026) — https://stories.flipkart.com/announcement/flipkart-deepens-marketplace-governance-framework-to-strengthen-trust-accountability-and-platform-integrity
- Meesho: 706,471 annual transacting sellers (12 months to Sep 2025). About 77% of shipped orders are COD — https://www.hdfcsec.com/hsl.docs/Meesho%20Ltd%20IPO%20Note-202512021622101142058.pdf
- Meesho: 1.3 billion orders in the 9 months to Dec 2024 — https://investor.meesho.com/announcements/meesho-reports-strong-growth-in-indian-e-commerce-187-million-annual-transacting-users-place-1-3-billion-orders-in-9-months-ended-dec-24
- Shiprocket: 145K–150K+ active merchants (U, sources disagree). FY25 revenue was ₹1,632 Cr — https://www.angelone.in/news/ipos/shiprocket-narrows-fy25-loss-by-88-to-74-5-crore-ahead-of-ipo

**Lawful data access**
- Amazon SP-API covers India (marketplace A21TJRUUN4KGV) with the seller's OAuth consent — https://developer-docs.amazon/sp-api/docs/marketplace-ids . Amazon's 2026 BSA requires automated agents to identify themselves (secondary source), so browser bots are out — https://www.sellersprite.com/en/blog/amazon-bsa-agent-policy-2026
- Flipkart's seller API has a third-party OAuth "authorization code" flow through its Partner Dashboard. Sellers are told never to share self-access secrets. The page lists orders, shipments, listings and reports; I did not see returns there (U) — https://seller.flipkart.com/api-docs/FMSAPI.html
- Myntra, Ajio, Nykaa and Meesho: I found no public third-party API (U). Data comes from seller-downloaded reports and from the physical scan of the return parcel. We never hold passwords.

---

## Idea 1: Wapsi Desk (returns-claim desk with a receipt station)

**Pitch.** We set up a phone or webcam station with a barcode scanner. It records every dispatch and every return opening, keyed to the AWB. It starts each platform's claim clock the moment a return is scanned. It builds the claim pack in each marketplace's format and gets it filed before the window closes. We are paid only on approved credits.

**Payer.** Fashion, beauty and home sellers on two or more of Myntra, Ajio, Nykaa, Flipkart, Meesho and Amazon self-ship who handle 20+ returns a day. Also small 3PLs that process returns for many sellers.

**Buyer count.** 20 lakh Amazon sellers, 14 lakh on Flipkart and 7.06 lakh on Meesho (sources above). The target slice (20+ returns a day) is not published. My estimate is 15,000–40,000 sellers (U). Amazon says 600 sellers made ₹1 Cr in one festive sale — https://inc42.com/buzz/amazon-claims-600-sellers-made-inr-1-cr-during-great-india-sale (U, headline only).

**Paid today.** Video tools (DispatchO, EasyVMS, UniCapture) record but do not file. Eshopbox files, but only for its own fulfilment clients. Sellers otherwise use staff time.

**Money at stake (U, my model).** About a quarter of fashion orders are returned (Inc42 above). Take a seller doing ₹1 Cr a month in GMV and assume 1–3% of GMV is lost to wrong, damaged or missing returns. That is ₹1–3 lakh a month at stake. At 60% approval and a 15% fee, we earn ₹9,000–27,000 a month per seller. One Amazon.in seller reports a ₹26,000 loss on a single self-ship refund — https://sellercentral.amazon.in/seller-forums/discussions/t/ee2f2d20-139e-4b89-b1ce-ed8db9e92a19 . For the pool: 0.3–1% of Meesho's ~1.7 billion yearly orders at ~₹300 is ₹150–510 Cr a year at stake on Meesho alone (U).

**Existing tools and why they are beatable.** Video vendors sell seats, so filing stays manual and windows are missed. No one sells "filed before the clock ends, pay only on credit" across all six platforms.

**Kill check.**
- Amazon FBA pays automatically, so we skip FBA.
- Flipkart requires its own VMS for SPF eligibility. Our station must sit beside it. For Flipkart we do the clock and filing only.
- A Meesho post titled "how Meesho stopped putting the burden on sellers" may mean Meesho now absorbs wrong returns. It returned 403, so this is unverified and an open kill risk — https://www.meesho.io/blog/when-the-wrong-thing-comes-back-how-meesho-stopped-putting-the-burden-on-sellers
- Myntra, Ajio and Nykaa still put the evidence and the clock on the seller. That part survives.

**Lawful data.** The physical AWB scan at receipt (our own data). SP-API and the Flipkart partner OAuth flow with the seller's consent. Daily report exports where no API exists. Claims are submitted by the seller's staff from a one-tap prepared pack, or by our operator where the platform offers sub-user access (U, to verify per platform).

**What free AI can't copy.** The physical station with tamper hashes. A deadline engine per platform. Claim formatters per platform. A library of rejections and appeals. Settlement matching that proves each credit and bills it.

**Price.** 15% of approved credits, read from the settlement report line. Minimum ₹999 a month per station, waived in any month the fee goes above it. Collected by UPI AutoPay mandate.

**First 100 buyers.**
- A free "missed-money audit" from one 60-day returns export, showing the ₹ lost to expired windows.
- Surat, Jaipur, Delhi and Tiruppur seller WhatsApp groups. Meesho sellers already organise there (Inc42).
- A 20% revenue share for small 3PLs and account-management agencies.
- The founder installs stations himself for the first 20 sellers, all in one cluster.

**Top 3 risks.** (1) Platforms change the rules: mandatory VMS, claim-rate screening, "fair usage" rejections. (2) EasyEcom or Unicommerce add filing. (3) Low approvals or fee disputes lead to churn after the first month.

---

## Idea 2: Bilty Check (courier billing and COD audit for D2C brands)

**Pitch.** Every day we pull aggregator and courier bills and remittances. We match them to the weight and photo captured at packing. We dispute weight-slab, zone and rate-card errors inside the window, and we chase COD short or late remittances. We are paid on credits won.

**Payer.** Founders or ops heads of D2C brands shipping 3,000–50,000 parcels a month through Shiprocket, NimbusPost, Shipway, or direct contracts with Delhivery, Xpressbees, Ecom Express or Shadowfax.

**Buyer count.** Shiprocket has 145K–150K+ merchants (U). My estimate for brands above 3,000 parcels a month is 5,000–10,000 (U).

**Paid today.**
- Cointab sells reconciliation as a Shopify app (funding history unclear) — https://apps.shopify.com/cointab-reconciliation , https://www.cbinsights.com/company/cointab
- Busy offers shipping reconciliation — https://busy.in/ecommerce-reconciliation/shiprocket--delhivery-shipping-reconciliation-match-invoices--catch-overcharges/
- JetPost TrueWeight Shield (for 500+ orders a month) and Prozo bundle weight protection — https://thejetpost.in/trueweight-shield , https://www.prozo.com/logistics/weight-discrepancy-management/
- I found no published Indian contingency percentage.

**Money at stake.** Slab, zone and rate-card errors "eat 1.5–3 percent of logistics spend." 4–9% of AWBs get flagged for volumetric weight, and 30–50% of those are reversed when contested. COD exceptions run 0.4–1.2% of COD value and take 14–30 days to recover. All of these figures are vendor estimates (U) — https://www.terra-insight.com/insights/courier-last-mile-reconciliation-india/ . Pool (U): 1.5–3% of Shiprocket's ₹1,632 Cr is ₹24–49 Cr of leakage at one aggregator. That suggests a fee pool of perhaps ₹15–30 Cr market-wide, which is borderline small.

**Windows.** Shiprocket gives 7 days before auto-accept. Direct contracts give about 14 days from the re-weigh notice (Terra). Daily API pulls fit inside both.

**Kill check.** Shiprocket's Weight Dispute Manager is free — https://www.shiprocket.in/blog/weight-dispute-manager/ . This part survives only for brands that use several aggregators or direct contracts. Aggregators will not audit their own rate-card and COD errors.

**Lawful data.** Aggregator APIs using a token the brand creates (terms to be confirmed per aggregator). Invoice and remittance files via an auto-forward email rule (not a monthly upload). Shopify OAuth. Our own packing-station weight photo.

**What free AI can't copy.** Contract rate cards parsed into rules, matched AWB by AWB. A dispute clock. Weight evidence captured at the station.

**Price.** 20% of credits and COD recoveries won. The first 30-day audit is free.

**First 100 buyers.** A Shopify App Store listing, D2C founder communities, a free audit of one month's invoices, and logistics consultants.

**Top 3 risks.** (1) Aggregators improve their free tools. (2) Real leakage is only 0.3–0.9% (Terra's other figure), which would make the pool too small. (3) API terms, plus collecting a fee on credits paid into a wallet.

---

## Dropped

- **Amazon-only FBA reimbursement desk.** Amazon now auto-pays, the window is 60 days, and eVanik is already there (above).
- **Fee and commission reconciliation.** Crowded: eVanik, Browntape, EasyEcom, Unicommerce, Busy, TheEcomWay — https://theprint.in/ani-press-releases/the-rise-of-e-commerce-reconciliation-software-how-theecomway-is-helping-marketplace-sellers-gain-greater-financial-visibility/3008718/
- **TCS/TDS mismatch.** Not researched this cycle. It is likely covered by government credit statements and CAs (U).

## Ranking

1. **Wapsi Desk.** It has the bigger pool, and buyers already pay for half the job (video tools, 3PL filing). It also answers the "window expires before the data arrives" objection by being present at the parcel opening. One station can also capture dispatch weight, so Bilty Check can become a later module.
2. **Bilty Check.** Its data is clean and arrives through APIs, but the pool is borderline and a free aggregator tool overlaps it.

**Before the panel, run a test.** Get 10 sellers to export 60 days of returns and claim history. Count the ₹ lost to expired or rejected claims. Pass if the median is at least ₹50,000 a month. Also confirm whether Meesho still requires seller claims.
