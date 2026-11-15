# Cycle 1, round 2: two reworked concepts for re-scoring (2026-11-14)

Round 1 result (6 panelists): no idea reached the 7.0 bar. Averages: C BidSaathi 6.00, A Nimantran 5.83, E OPD 5.67, D 45 Din 4.50, B Roz 3.83 (red-team veto). B and D are dropped.

The two reworked concepts below take the panel's round-1 objections and must-haves into account. Each change is tagged with the panelist who asked for it. Objections that are **not** solved are listed honestly at the end of each concept. Re-score each concept on its own merits.

---

## C2. GeM Bid Desk: the operating system for GeM consultants and frequent sellers

**What changed from C (BidSaathi):** it is no longer "an AI that reads a bid PDF". It is multi-client workflow software that a GeM consultant runs their whole practice on, from first bid to final payment. Bid reading is one module.

**Primary payer:** GeM consultants and facilitation firms (one consultant typically handles many seller clients). **Secondary:** frequent sellers who bid themselves.
- Consultant plan ₹2,999/month (up to 25 client companies), ₹5,999/month (up to 75). Analyses are metered (fair-use cap, then ₹49 each) [cfo].
- Seller pay-per-bid ₹199 by UPI, no yearly plan or lock-in [user: "a yearly plan means no"; Tender247 refund complaints].

**Modules**
1. **Client and document vault (per seller):** GST, Udyam, PAN, turnover certificates, ISO/BIS, OEM authorisations, experience/past orders, Make-in-India declarations, with **expiry tracking** and WhatsApp alerts before a certificate lapses.
2. **Bid intake:** upload the bid PDF (upload-only, no portal scraping [legal]). Extraction of the structured sections (EMD, ePBG, MII and MSE preference, dates, quantity, consignees) plus the hard part, **buyer-added ATC (additional terms)** [redteam, user]. Every requirement is **page-cited**, with a "verify before you submit" banner and liability capped at fees [legal]. Extraction is cached by bid number so a second client on the same bid costs nothing [cfo].
3. **Requirement checklist vs vault:** each requirement matched against each client's stored documents, giving go/no-go plus a "missing: X, Y" list and the exact upload checklist [vc, user].
4. **Corrigendum diff:** upload a corrigendum or new version; the desk shows what changed and re-checks every affected client [redteam must-have].
5. **Deadline calendar:** bid end, clarification dates, technical-evaluation windows, the 48-hour representation window after a technical rejection [user], with WhatsApp/email reminders to the consultant and the client.
6. **Post-award tracker (the money part):** order/contract, delivery dates, CRAC (receipt certificate), invoice and the buyer's payment deadline under the GeM terms (to be verified), ageing of unpaid orders, and a ready-to-file grievance/escalation pack for delayed payments [user: "my biggest GeM pain comes after winning: payment"].
7. **Consultant billing:** the consultant bills each client per bid or per month (GST invoice, UPI link, receipts), so the desk becomes the consultant's practice-management tool and is hard to leave.
8. **Outcomes and price memory:** for each bid, record the result, L1 price and rank (user-entered, from the public result); per-category price history across the consultant's own bids [redteam risk 2, vc "outcomes dataset"].
9. **White-label client report:** a PDF/WhatsApp summary "prepared by <consultant>" [growth must-have], plus a referral code.
10. **Languages:** English, Hindi and Gujarati output first [user].

**Accuracy gate before charging:** back-test on 50 real public GeM bids; at least 95% agreement with a human checklist on eligibility and documents, including ATC [vc, user].

**Why this answers the main round-1 objections**
- *"Free ChatGPT/TendersAgent already reads bids"* [redteam]: reading is a small part. Free tools don't hold a multi-client vault, diff corrigenda across clients, track CRAC and payments, or bill clients.
- *"Consultants see it as a threat"* [redteam, growth]: it is built for the consultant; the seller-facing output carries the consultant's brand.
- *"Users won't spread it"* [user]: distribution is consultant-led (direct outreach to GeM consultancies online, consultant WhatsApp/Telegram groups, YouTube GeM-training channels), not seller word of mouth.
- *"Platform risk: GeMAI"* [vc]: GeMAI answers questions inside GeM; it is unlikely to hold a consultant's multi-client workflow, billing or private vault. This risk is reduced, not removed.

**Unresolved (be honest)**
- Number of active GeM consultants and their willingness to pay ₹2,999/month is not yet measured (needs 10 consultant interviews).
- Share of MSE orders that come through bids (vs direct purchase) is unverified [vc].
- Price intelligence beyond the consultant's own bids needs public result data, which may be hard to collect.
- Building all ten modules is more than a 2-week MVP; the founder will build the full system (estimated 4–6 weeks) but can start selling modules 1–5 earlier.

---

## A2. Nimantran for printers: the digital add-on for every printed wedding card

**What changed from A:** it is no longer a ₹299 video app sold to families. It is a B2B2C tool for Tier-2 card printers, photographers and invite-video freelancers, who sell a "QR on the card → live wedding page" upsell.

**Payer:** the printer or freelancer buys prepaid credits (e.g. ₹149–199 per wedding page, cheaper in packs) and resells for ₹399–699 [redteam must-have, cfo "prepaid reseller credits"]. Families can also buy directly at ₹699 [cfo: ₹699 page as default].

**Product**
1. Printer creates a family's page in under 5 minutes [redteam]; the QR is printed on the physical card.
2. Native-quality wording per community (Hindi, Marathi, Gujarati, Telugu and others) with the full nimantrak family list; **the elder approves on WhatsApp** before it goes live; the page stays editable after the cards are printed (one live link) [user, vc].
3. **Per-function RSVP and headcount** (the numbers the caterer and tent house need), with a host dashboard and a caterer-ready summary [redteam].
4. Shagun QR from the OTP-verified host's own UPI ID only, a "we never hold money" line, report button [legal]; guest self-declared shagun register (honestly weak) [redteam].
5. A tracked "make yours" link on every guest view to measure the viral share [vc, growth].
6. The video invite is optional and free-watermarked, not the product [redteam].
7. Expansion to other family events (griha pravesh, mundan, birthdays) on the same page engine [vc].

**Timing:** families order invites for Jan–Feb 2027 muhurats during the mid-Dec to mid-Jan pause, so the selling window opens around 1 December [growth].

**Unresolved (be honest)**
- Will printers push a ₹199 add-on? Untested.
- Category ceiling (~₹50 Cr a year at 10% penetration) [vc] is unchanged unless other events take off.
- Wowsly, ChungDoi, Invitation.org and Weddingkart already offer RSVP pages [redteam]; the printer channel is the only real difference.
- Seasonality and one purchase per event remain.
