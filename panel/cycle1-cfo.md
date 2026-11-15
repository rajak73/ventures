# Cycle 1 panel review: CFO / unit economics (2026-11-14)

**Panelist:** unit-economics and pricing analyst (Indian SaaS and consumer subscriptions).
**Question asked of each idea:** can a solo founder make the numbers work: gross margin per unit, CAC by channel, churn or repeat, payback, months to ₹1 Cr annual revenue, and cash needed before break-even?

I did not anchor on the researchers' rankings. I re-checked the cost inputs that move margins. One finding changes the shortlist's own "cross-cutting facts": **since 1 Oct 2026, customer-started WhatsApp chats are no longer free at scale.** That mostly hurts idea E.

---

## 1. Verified cost inputs (checked 2026-11-14)

| Input | Number used | Status and source |
|---|---|---|
| **WhatsApp service messages** (replies inside the 24-h window) | Free through 30 Sep 2026. **From 1 Oct 2026, 1,000 free per business phone number per month, then charged.** | Meta developer docs: https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing.md |
| **WhatsApp utility template inside the open window** | Was free from 1 Jul 2025. **Charged as "regular" from 1 Oct 2026.** | Same Meta page |
| Overage price for service and utility messages in India | ₹0.115 Meta base (my inference that service = utility rate). ₹0.145 through a reseller (AiSensy). | AiSensy, Oct 2026: https://m.aisensy.com/blog/whatsapp-pricing-update-october-2026/ ; Montymobile: https://montymobile.com/blogs/whatsapp-business-api-pricing-in-india-inr-rates-gst-and-the-2026-currency-migration-deadline |
| WhatsApp marketing template, India | ₹0.8631 Meta base; ₹1.09 through a reseller. Plus 18% GST. | baat.ai: https://baat.ai/blog/whatsapp-api-pricing-india ; AiSensy (above). Meta's INR rate card is a linked CSV I could not open. |
| WhatsApp Business Calling API | User-started calls are free. Business-started calls are billed per minute in 6-second pulses. **No India rate found.** | https://developers.facebook.com/documentation/business-messaging/whatsapp/calling/pricing/ |
| **Plivo India outbound voice** | **₹0.38/min**, 30-second pulse; number ₹200/month | https://www.plivo.com/voice/pricing/in/ |
| Exotel outbound voice | ₹0.80–1.00/min (estimate from a competitor); quote-based, with plan minimums from about ₹9,999 | https://edesy.in/blog/twilio-vs-exotel-india-cost-comparison-2026 ; https://prospeo.io/s/exotel-pricing-reviews-pros-and-cons |
| TRAI A2P termination charge | up to ₹0.05/min (from the researchers' source; not re-checked) | PolicyEdge, cited in the shortlist |
| **Sarvam STT** | ₹0.49/min pay-as-you-go (₹29.4/hour), billed per second; streaming costs the same | https://docs.sarvam.ai/api/getting-started/pricing.md |
| **Sarvam TTS, Bulbul v4 Flash** | The docs show ₹1.00 per 1K characters (₹10 per 10K). The ₹10 rate was a promotion that ended 12 Nov; the standard rate is ₹20 per 10K. **I use ₹2 per 1K to be conservative.** Bulbul v3 costs ₹3 per 1K. | Sarvam docs (above); https://runtimewire.com/article/sarvam-bulbul-v4-flash-pricing-launch |
| Sarvam LLM (105B) | ₹15 input / ₹60 output per 1M tokens | Sarvam docs (above) |
| Gemini 2.5 Flash-Lite | $0.10 input / $0.40 output per 1M tokens (third-party trackers; not checked on Google's page) | https://cloudprice.net/models/gemini-2.5-flash-lite |
| **Razorpay** | Standard plan 2% + 18% GST = **2.36%**, including UPI. International cards 3% + GST = 3.54%, plus an FX markup of about 0.5–1.5%. A 0.99% Subscriptions add-on is reported by one third party (**unverified**). | https://razorpay.com/blog/razorpay-payment-gateway-pricing-explained/ ; https://www.xflowpay.com/blog/razorpay-international-payment-gateway-charges ; https://learnwithhasan.com/payment-gateways/razorpay/ |
| Remotion video render | About $0.01–0.017 per minute of 1080p video on Lambda. The licence is free for companies with fewer than 4 people. | https://remotion.dev/docs/lambda/cost-example ; https://www.wireflow.ai/blog/remotion-pricing ; https://www.remotion.dev/docs/license/faq |
| India Meta ads | CPM ₹60–250, CPC ₹4–50, CPL ₹150–2,000 (agency estimate). B2B CPC runs 2–3× B2C. | https://upgrowth.in/facebook-advertising-pricing-models-2026/ |

**Competitor price anchors I checked**
- Clinic queues:
  - TOKENN sells 150 token credits for ₹149, about ₹1 per token ([Slashdot](https://slashdot.org/software/p/TOKENN/)).
  - cutQ charges ₹999/month flat ([cutQ](https://cutq.pages.dev/clinics)).
  - MedKyo charges ₹999/month, which **includes only 500 WhatsApp messages** ([Capterra](https://www.capterra.com/p/10043373/MedKyo/)).
  - Healthray charges ₹499 per user per month, billed yearly ([Healthray](https://healthray.com/pricing/)).
- Tenders:
  - Tenders Agent charges ₹2,999, ₹9,999 or ₹29,999 a year and has a free tier ([Capterra](https://www.capterra.com/p/10056461/Tenders-Agent/pricing/)).
  - One Tender247 user reports paying ₹12k ([Trustpilot](https://nz.trustpilot.com/review/tender247.com)).
- Receivables: CredFlow "Tally Lite" costs ₹4,999 a year ([Techjockey](https://www.techjockey.com/detail/credflow)). Elsewhere its pricing is listed as sales-led ([xpay](https://www.xpay.sh/saas-pricing/credflow/)).
- Invites: Celebrare's App Store in-app purchases run $4.99–9.99 per card or video (2024 listing, USD) ([App Store](https://apps.apple.com/us/app/-/id6517353724)).

**Common assumptions** (mine, used for every idea)
- FX is ₹88 per $1.
- **GST:**
  - Consumer prices include GST once the founder is registered, so ₹499 becomes ₹423 of net revenue.
  - B2B buyers (C, D) claim input tax credit, so GST is neutral for them.
  - **Doctors (E) supply exempt healthcare services and cannot claim input tax credit, so 18% GST is a real price increase for them.**
- **Fixed costs** exclude founder pay: ₹40k/month (₹60k for E because of field travel).
- "**₹1 Cr**" means ₹1 Cr annualised net revenue (MRR ≥ ₹8.33 lakh) for subscriptions, and trailing-12-month net revenue for A.
- **Founder pay:** add ₹50k/month × months to break-even to every cash figure if the founder draws a salary.
- **CAC, churn and ramp** are my planning assumptions, stated in each section. **They are not data.**
- The ramp model is at `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/ramp.py`.

---

## A. Nimantran: wedding invite, RSVP and shagun page. **Score 6/10**

**Unit economics per paid order**

| Line | ₹ | Arithmetic |
|---|---|---|
| Direct-channel gross (incl. GST) | 619 | Mix: 50% × ₹299 + 35% × ₹699 + 15% × ₹1,499 (assumed) |
| Reseller-channel gross | 369 | Mix: 60% × ₹199 + 30% × ₹499 + 10% × ₹999 (assumed wholesale prices) |
| Blended gross, 50/50 channels | 494 | |
| **Net of GST** | **419** | 494 / 1.18 |
| Payment gateway | 12 | 2.36% × 494 |
| LLM wording | ~2 | ~5k input + 2k output tokens. Under ₹0.2 on Flash-Lite; I allow for regenerations. |
| TTS voice-over | ~4 | 1,800 characters (with retakes) × ₹2 per 1K |
| Video render | ~5 | 3 renders × $0.017 × ₹88 |
| Free-user subsidy | ~15 | About 10 free cards per paid order × ₹1.5 |
| Refunds and support | ~25 | Assumes 5% refunds plus edit hand-holding |
| **Variable cost** | **~63** | **Gross margin about 85%** |
| Blended CAC | 150–300 | See channels below |
| **Contribution after CAC** | **~120–200** | Payback is on the first order |

**CAC by channel** (assumptions)
- Viral footer on free cards and pages: about ₹0–50 per order.
- Vernacular SEO: ₹20–80 per order after 4–6 months.
- Resellers: their margin (33–50%) is already in the wholesale price. On top of that, about ₹2–3k to recruit each reseller, spread over ~20 orders, is ₹100–150 per order.
- Meta/Instagram ads: CPC ₹5–30 and 1–3% click-to-paid gives **₹170–3,000 per order**. Ads are mostly loss-making against ₹419 net, so use them only for retargeting.

**Repeat:** about one purchase per event. A family's next event is 1–3 years away. Resellers repeat every season, so the reseller is the repeat customer.

**Path to ₹1 Cr:**
- ₹1 Cr ÷ ₹419 = **about 23,900 orders a year**. That is about 0.2% of a year's weddings, but it is **2,000 orders a month on average, with about 4,000 in peak months.**
- Seasonal model:
  - Launch Dec 2026; base order volume grows 10% a month (capped); Kharmas and Chaturmas months are troughs.
  - About 4,800 orders in year 1 and 15,000 in year 2.
  - **The first peak month at a ₹1 Cr run-rate is around month 24** (Nov 2028).
  - **Trailing-12-month revenue reaches ₹1 Cr around month 28–30.**
- **Cash before break-even: ₹2–5 lakh.** Every order makes a positive contribution, so the cash only carries fixed costs through the roughly 4 dead months (mid-Dec to mid-Jan, and Jul to Oct).

**Price anchors:**
- ₹299 for a video is credible. It sits between ₹99 freelancer statics and ₹1,500–5,000 studio videos, and below Celebrare's $5–10 in-app purchases.
- ₹699 for a page with RSVP and shagun has no direct anchor. Weddingkart's ₹5,999 is full-service, not a comparable product.
- ₹1,499 premium will sell thinly.

**Risks to the numbers:**
- **Support time is the hidden variable cost.** Elders ask for wording edits. Fifteen minutes per order × 24k orders is about 6,000 hours a year, or 3 full-time staff.
- Any per-guest WhatsApp API send destroys the margin. For example, 300 guests × ₹0.86 marketing = ₹258 per order.
- Android Play Billing would take 15–30%. Stay on web/PWA with UPI.

**Veto: No.** The unit margin is high and the cash need is low. The ceiling is volume and seasonality.

**Must-have for the MVP:**
- Make the **₹699 page the default paid tier**. Do not lead with ₹299.
- Reach guests **only through links the host forwards on WhatsApp** (no API sends).
- Resellers buy **prepaid credit packs** (for example 10 × ₹199), so we hold the cash before the season.

**Would raise the score:**
- Free-to-paid conversion of 5% or more in the Jan–Mar 2027 season.
- 30 or more resellers each doing 20 or more orders a season.
- Edits handled self-serve in under 5 minutes of support per order.
- Non-wedding occasions filling Jul–Oct.

**Would lower it:**
- A blended price below ₹350 because ₹99 freelancers anchor families.
- Paid ads turning out to be the only working channel.

---

## B. Roz: daily AI call to elderly parents, with a scam shield. **Score 4/10**

**Unit economics per parent per month**
- Usage: 30 calls × 3 min = 90 min.
- With a 30-second pulse, billed minutes are about 97.5.

| Line | India ₹499 (Plivo) | India ₹499 (Exotel) | Abroad $12 (Plivo) | Arithmetic |
|---|---|---|---|---|
| Net revenue | 423 | 423 | 1,056 | ₹499 / 1.18. Abroad: $12 × 88, assuming export of service is zero-rated (**legal panel to confirm**). |
| Telephony | 42 | 97 | 42 | 97.5 min × (₹0.38 + ₹0.05 TRAI) for Plivo; × ₹1.00 for Exotel |
| STT | 44 | 44 | 44 | 90 min × ₹0.49 |
| TTS | 27–90 | 27–90 | 27–90 | 45k characters × ₹2 per 1K. The low end assumes 70% of the fixed script is pre-rendered. |
| LLM | ~7 | ~7 | ~7 | About 380k input + 18k output tokens on a cheap model |
| Infra, WhatsApp/SMS alerts, support | ~35 | ~35 | ~75 | Weekly summary plus alerts. Abroad, the child's foreign number costs more per WhatsApp message. |
| Payment gateway | 12 | 12 | ~48 | 2.36% in India; about 4.5% on international cards |
| **Variable cost** | **167–230** | **222–285** | **243–306** | |
| **Gross margin** | **46–61%** | **33–47%** | **71–77%** | |

**Margin killer to avoid:** a hosted voice-agent platform at $0.05–0.10/min adds **₹396–792 a month**, which makes the India plan negative. The voice stack must be self-hosted (Plivo plus Sarvam plus your own orchestration).

**CAC by channel** (assumptions)

| Channel | CAC per payer |
|---|---|
| Founder network | ≈ ₹0, but only about 30 families |
| NRI associations | ₹500–1,500, with low volume (20–40 a month) |
| Referral (free month for both families) | about ₹450 in cost of service |
| Meta ads, India metros | CPC ₹10–30 → 3% trial → 30% paid = **₹1,100–3,300** |
| Meta ads to NRIs abroad (US/UK CPC $0.8–2, unverified) | **₹5,000–15,000** |
| **Blended** | **₹2,500–5,000** (researchers' plan implies ₹265–440, which I consider 5–10× too optimistic) |

**Churn:**
- Consumer elder care in India: I assume 8–10% a month.
- Drivers: novelty fading, parents ignoring robot calls, hospitalisation or death.
- GenWise shut down in 2025 because users would not pay.

**Payback and LTV:**
- **India:** contribution ₹233 → payback 11–17 months, against an expected life of about 11 months. **LTV/CAC is about 1.0. It does not pay back.**
- **NRI:** contribution about ₹780 → payback 8–13 months. LTV/CAC is about 1.4–2.2.
- **Blended:** contribution about ₹530 at ₹4k CAC → payback 7.5 months. LTV/CAC is 1.7.

**Path to ₹1 Cr:**
- Needs about 1,130 payers at a ₹740 blended net ARPU.
- With 200 gross adds a month at ₹4k CAC, ₹1 Cr ARR comes in **about month 13**, but needs **about ₹38 lakh of cash**. Monthly cash flow turns positive only in month 18.
- On a bootstrapped acquisition budget of ₹1.5 lakh a month, the base **plateaus at about 460 payers (≈ ₹41 lakh ARR) and never reaches ₹1 Cr.**
- An India-only version never turns cash-positive.

**Researchers' claims, checked:**
- Their cost estimate of ₹165–240 holds **only on Plivo-level telephony** and only with a self-hosted voice stack.
- The text-only ₹149 tier is an AI-first WhatsApp product, which Meta's s.4.7 bars. If Meta classes the daily check-in as marketing, it costs ₹0.86 × 30 = ₹26 a month. That is still cheap, but the policy risk is the real problem.

**Veto: No, conditional.**
- **The India ₹499 monthly plan as the main product cannot work** (LTV/CAC ≈ 1).
- An NRI-paid, annually prepaid product can work on unit margin.

**Must-have for the MVP:**
- Sell **annual prepay as the default** ($99 a year or ₹4,999 a year), so cash collected covers CAC on day one.
- **Hard-meter minutes:** a 3-minute cap and 1 retry per day.
- Run a **self-hosted voice stack at no more than ₹0.45/min telephony**, with the fixed TTS script pre-rendered.

**Would raise the score:**
- At least 40% of the 30-family pilot convert to *annual* paid.
- Day-60 answer rate at 80% or higher.
- An NRI CAC under ₹4,000 proven through a community channel.

**Would lower it:**
- A telephony quote above ₹0.60/min.
- Month-3 retention under 60%.
- TRAI declaration costs or 140-series caller IDs hurting answer rates.

---

## C. BidSaathi: GeM bid-preparation copilot. **Score 7/10**

**Unit economics**

Cost per bid analysis:
- Input: about 60k tokens of bid PDF and terms (ATC). Multi-pass extraction, verification and Hindi output bring it to about 150k input + 12.5k output tokens.

| Model tier | LLM ₹ per bid | Plus OCR ₹5 and 4 WhatsApp reminders ₹0.46 |
|---|---|---|
| Flash-Lite ($0.10 / $0.40) | 1.8 | **≈ ₹7** |
| Sarvam 105B (₹15 / ₹60) | 3.0 | **≈ ₹8.5** |
| Frontier ($3 / $15) | 56 | **≈ ₹62** |

**Caching the extraction by GeM bid number** splits the cost across every seller who opens the same bid. Only the company-specific eligibility match is per user.

Per paying account per month:

| Line | ₹ | Arithmetic |
|---|---|---|
| Blended ARPU, ex-GST | 900 | 50% pay-per-bid accounts at about 2.5 bids (₹500), 35% on ₹999, 15% consultants on ₹2,999. That mix gives ₹1,050, less discounts and a 30% reseller share. GST is neutral (ITC). |
| LLM and OCR | ~100 | About 12 analyses × ₹8.5 |
| Payment gateway | 25 | 2.36% × ₹1,062 (incl. GST) |
| WhatsApp reminders and hosting | ~20 | |
| **Variable cost** | **~145–190** | **Gross margin 79–84%** |
| Contribution | ~710 | |

**CAC by channel** (assumptions)

| Channel | CAC per paying account |
|---|---|
| Hindi YouTube and SEO (after about 6 months) | ₹200–600 |
| Google Search ads ("GeM bid", CPC ₹15–40 assumed) → 12% signup → 20% paid | ₹625–1,700 |
| Consultant resellers | about ₹300 up front, plus a 30% ongoing share |
| WhatsApp channels by category and state | ₹100–300 |
| **Blended** | **₹1,000–2,500** |

**Churn:** I assume 6–9% a month. Occasional bidders lapse after losing bids. Consultants churn less, about 3–4%.

**Payback and LTV:**
- Payback is **2–3.5 months**.
- LTV is ₹7.9k–10.1k, so **LTV/CAC is 3–7**.

**Path to ₹1 Cr:**
- Needs about 925 paying accounts at ₹900, or about 280 consultant plans.
- Ramp of 30 → 150 gross adds a month: **month 14**.
- Slow case (100 adds a month, then +3% a month, 9% churn, ₹2.5k CAC): **month 21**.
- **Cash before break-even: ₹2–5 lakh.** Monthly cash flow turns positive in month 5–9.

**Price anchors:**
- ₹199 per bid sits well below a consultant's ₹1,500 per bid and near BidAssist's $3.99 per document.
- It is about 0.04% of the ₹4.6 lakh average MSE order, so the value-to-price ratio is very high.
- **But ₹999/month (≈ ₹12k/year) is about 4× Tenders Agent's ₹2,999/year entry plan**, and free tiers exist. The subscription will face price pressure; pay-per-bid is the safer anchor.
- Customers are GST-registered businesses, so GST does not raise the price for them.

**Risk to the numbers:**
- **An "unlimited" plan on a frontier model loses money:** 40 bids × ₹62 = ₹2,462 against ₹999.
- An accuracy failure (a missed clause) means refunds and churn.

**Veto: No.**

**Must-have for the MVP:**
- **Meter per analysis.** Sell credit packs (for example 3 for ₹499) and fair-use caps: ₹999 covers 30 analyses a month and the consultant plan covers 150.
- **Cache the extraction by bid number** across users, so the marginal cost stays under ₹10.

**Would raise the score:**
- 15% or more of free first analyses convert to paid within 14 days.
- More than 8 analyses per paying account per month.
- 10 consultants each paying ₹2,999 by month 3.

**Would lower it:**
- Tender247, BidAssist or Tenders Agent bundling AI extraction free into ₹3k/year plans, forcing pay-per-bid below ₹99.
- An accuracy rate that requires a frontier model on every pass.

---

## D. 45 Din: late-payment recovery under the 45-day law. **Score 5/10**

**Unit economics per paying supplier per month**

| Line | ₹799 plan (50 invoices) | ₹1,999 plan (300) | CA plan ₹2,999 (25 cos.) | Arithmetic |
|---|---|---|---|---|
| WhatsApp reminders (utility) | 29 | 173 | 719 | Invoices × 5-step ladder × ₹0.115; for the CA plan, 25 × 50 × 5 |
| LLM letters and ODR chronology | 5 | 10 | 50 | |
| Payment gateway | 22 | 56 | 84 | 2.36% of the price incl. GST |
| Hosting and onboarding support (amortised) | 65 | 65 | 100 | Tally exports are messy |
| **Variable cost** | **121** | **304** | **953** | |
| **Gross margin** | **85%** | **85%** | **68%** (and only ₹120 per company) | |

- **ODR case pack at ₹1,499:** cost is about ₹45, so gross margin is about 97%.
- **The ODR pack's ceiling is small.** About 2.57 lakh cases were filed in ~8 years, which is about 32k a year nationally. At 100% share that is about ₹4.8 Cr a year.

**CAC by channel** (assumptions)

| Channel | CAC per paying supplier |
|---|---|
| CA partners | ₹500–1,500, plus a 20% revenue share |
| Cluster association events (₹10–30k per event → 5–10 payers) | ₹2,000–5,000 |
| SEO calculators | Low cash, but likely 1–2% conversion to paid |
| B2B ads (CPL ₹500–2,000 → 10–15% paid) | ₹3,300–20,000 |
| **Blended** | **₹3,000–6,000** |

**Churn:** I assume 5–8% a month. Suppliers who never dare send a reminder see no value and leave.

**Payback and LTV:**
- Contribution after the CA share is about ₹750 on a blended ₹1,000 ARPU.
- Payback is **5–8 months**. LTV/CAC is **1.6–3.1**.

**Path to ₹1 Cr:**
- Needs about 835 paying suppliers.
- Ramp of 15 → 80 adds a month, then +2% a month: **month 20 at best**.
- **Cash before break-even: about ₹10 lakh.** Monthly cash flow turns positive around month 13.
- Demand uncertainty is the widest of the five ideas, so month 20–36 is a fair range.

**Price anchors (the main problem):**
- CredFlow's reminder product costs ₹4,999 a year (≈ ₹417 a month), and Tally can already send reminders on WhatsApp.
- **₹799 a month is about 2.3× CredFlow** for the reminder layer. Only the legal and ODR wedge justifies the premium, and that wedge is used rarely.
- CredFlow moving into lending is a signal that reminder SaaS alone did not pay.
- The CA plan at ₹120 per company would cannibalise the ₹799 plan.

**Hidden cost and policy issue:** business-started WhatsApp messages to a *buyer's* accounts team need that recipient's opt-in. Make email the default, with WhatsApp only after opt-in, or the number's quality rating suffers.

**Veto: No.** The margins are fine; the problem is willingness to pay, which is unproven.

**Must-have for the MVP:**
- **Price on the outcome and the dated obligation, not on reminders.**
  - A tracker at ₹299–499 a month, under CredFlow's anchor.
  - The ₹1,499 ODR pack.
  - A **per-company annual "43B(h)/MSME-1 exposure report" for CAs (for example ₹2,999 a year)**, timed to tax-audit season.
- Cap the CA plan per company.

**Would raise the score:**
- 30% or more of pilot suppliers actually send step-2 reminders to a top-5 buyer.
- Measurable days-sales-outstanding (DSO) cut.
- CAs buying audit reports in volume before 31 Oct (tax-audit deadline).

**Would lower it:**
- Activation under 20%.
- The MSME Amendment Act delayed.
- Tally adding an interest and escalation ladder.

---

## E. OPD on WhatsApp: token queue and recalls for single-doctor clinics. **Score 5/10**

**The proposed pricing is broken by Meta's 1 Oct 2026 change.**
- The research assumes same-day messages are free. They no longer are: service messages beyond **1,000 per number per month** are charged, and in-window utility templates are charged.
- **With one shared number for every clinic, almost every message is paid.**

**Messages per token:**
- Token plus live link (1).
- "Two patients ahead" (2).
- "Your turn" (3).
- "Doctor running late" (sometimes a 4th).
- A recall template days later, for about 15% of patients.

**Cost per clinic at 1,300 tokens a month** (50 patients a day)

| Messages per token | @ ₹0.115 (Meta base) | @ ₹0.145 (reseller) | Cost per token |
|---|---|---|---|
| 2 | ₹299 | ₹377 | ₹0.23–0.29 |
| 3 | ₹448 | ₹566 | ₹0.35–0.43 |
| 4 | ₹598 | ₹754 | ₹0.46–0.58 |

**Margin by plan** (adding recalls, about ₹20 hosting and 2.36% gateway)

| Plan | Variable cost | Gross margin |
|---|---|---|
| ₹499, 1,500 tokens, 3 messages via reseller | ₹712 | **−43%** |
| ₹499, 1,500 tokens, 2 messages at Meta rate | ₹405 | 19% |
| ₹999 "unlimited", busy clinic (2,600 tokens, 3 messages via reseller) | ₹1,224 | **−22%** |
| **₹999 for 1,300 tokens, 2 messages at Meta rate** | ₹369 | **63%** |

- The **free tier** (300 tokens × 3 messages) costs ₹104–131 per clinic a month. 1,000 free clinics would cost about ₹1.2 lakh a month.
- **GST:** doctors cannot claim input tax credit, so ₹999 + GST costs them ₹1,179. Pricing GST-inclusive leaves ₹847 net.
- If each clinic connects **its own** WhatsApp number, it gets its own 1,000 free service messages. That cuts the 2-message cost to about ₹184, but onboarding is heavier.

**CAC by channel** (assumptions)

| Channel | CAC per paying clinic |
|---|---|
| Founder field sales in one Tier-2 city (travel plus a QR standee) | ₹500–800 cash, capped at about 25–40 clinics a month |
| Commission agents (medical reps) | ₹500–1,000 per activation, plus ₹100–300 trial cost |
| IMA meetings and doctor WhatsApp groups | ₹200–500 |
| **Blended** | **₹1,200–2,000** |

**Churn:** I assume 4–6% a month. The tool lives or dies with the receptionist's habit.

**Payback and LTV (repriced to ₹999 for 1,200–1,300 tokens):**
- Contribution about ₹630 → payback **2–3 months**. LTV/CAC is **5–8**.
- At the proposed ₹499 flat price, contribution is about ₹100 or negative, and it never pays back.

**Path to ₹1 Cr:**
- Needs about 835 clinics at ₹999.
- Ramp of 20 → 70 adds a month, then +2% a month, with 5% churn: **month 21**. Cash need is **about ₹3 lakh**, and monthly cash flow turns positive in month 7.
- At ₹499: **month 41 and never cash-positive (about ₹45 lakh burned).**

**Price anchors:** ₹999 is the ceiling (cutQ, MedKyo and Practo Ray all sit there with more features), and TOKENN sets about ₹1 per token. **MedKyo capping WhatsApp at 500 messages shows that competitors already meter.**

**Veto: No, but veto on the pricing as proposed** (₹499 flat, "unlimited" at ₹999, and a free tier with WhatsApp). Those cannot cover WhatsApp costs after 1 Oct 2026.

**Must-have for the MVP:**
- **Meter per token:** ₹999 for 1,200 tokens, then ₹0.75 per token, or prepaid ₹1-per-token packs.
- **Hard limit of 2 WhatsApp messages per token**; the free live web page carries the rest.
- No unlimited plan, and no free tier beyond a 14-day trial.

**Would raise the score:**
- 10 Tier-2 clinics paying ₹999 + GST after a trial.
- Measured cuts in "how many before me?" phone calls.
- Most clinics willing to connect their own number (the 1,000 free messages each).

**Would lower it:**
- Doctors anchoring at ₹1 per token (TOKENN), which leaves about ₹0.5 per token of contribution.
- Meta raising India utility or service rates again.
- Monthly churn above 7%.

---

## Cross-idea comparison (my model, same fixed costs)

| idea | net ARPU / order | gross margin | blended CAC | churn / repeat | payback | months to ₹1 Cr | cash before break-even (excl. founder pay) |
|---|---|---|---|---|---|---|---|
| A Nimantran | ₹419 per order | ~85% | ₹150–300 | one-off; resellers repeat each season | first order | ~24 (peak-month run-rate) / 28–30 (trailing 12 mo) | ₹2–5 lakh |
| B Roz | ₹423 India / ₹1,056 NRI | 46–61% / 71–77% | ₹2,500–5,000 | 8–10%/mo | 11–17 mo India; 8–13 mo NRI | ~13 only with ~₹38 lakh of spend; never if bootstrapped | ₹11–40 lakh |
| C BidSaathi | ₹900/mo | 79–84% | ₹1,000–2,500 | 6–9%/mo | 2–3.5 mo | 14–21 | ₹2–5 lakh |
| D 45 Din | ₹1,000/mo | ~85% (68% CA plan) | ₹3,000–6,000 | 5–8%/mo | 5–8 mo | 20–36 | ~₹10 lakh |
| E OPD | ₹999/mo repriced (₹499 as proposed) | 63% repriced (−43% to 19% as proposed) | ₹1,200–2,000 | 4–6%/mo | 2–3 mo repriced; never as proposed | ~21 repriced; 41 as proposed | ~₹3 lakh repriced |

**Overall view:**
- **C has the best numbers for a solo founder.** It is B2B and GST-neutral, its per-unit cost is near zero once cached, its price anchors are above ours, and it needs little cash.
- **A is cash-efficient but volume-bound and seasonal.**
- **E only works if repriced per token** after Meta's October 2026 change.
- **D's margins are fine but its willingness to pay is unproven** against cheap anchors.
- **B's margins are acceptable but its CAC and churn make it a funded play**, not a bootstrapped one.

---

| idea | score | veto | must-have for MVP | biggest open question |
|---|---|---|---|---|
| A. Nimantran | 6 | No: ~85% margin, payback on the first order, ₹2–5 lakh cash. The limit is volume and seasonality. | ₹699 page as the default paid tier. Guests reached only by host-forwarded links (no per-guest WhatsApp API sends). Prepaid reseller credit packs. | Can free-to-paid conversion and resellers deliver ~24k orders a year against ₹99 freelancers and free Canva, without support time eating the margin? |
| B. Roz | 4 | No, conditional: the India ₹499 monthly plan cannot work (LTV/CAC ≈ 1). Only NRI annual prepay can. | Annual prepay by default ($99 / ₹4,999). Minutes capped (3 min, 1 retry). Self-hosted voice stack at ≤ ₹0.45/min telephony. | Do parents keep answering after month 2, and can NRI CAC stay under ₹4,000 without paid ads? |
| C. BidSaathi | 7 | No | Per-analysis metering (credit packs; fair-use caps on ₹999 and consultant plans). Extraction cached by bid number so marginal cost stays under ₹10. | Will SMB bidders pay ₹199 a bid when Tenders Agent sells ₹2,999 a year with a free tier, and how many analyses does a paying account run each month? |
| D. 45 Din | 5 | No: margins are fine; willingness to pay is unproven. | Price on the outcome and dated obligation (₹299–499 tracker + ₹1,499 ODR pack + a per-company annual 43B(h)/MSME-1 report sold via CAs), not on reminders. Email-first to buyers. | Will suppliers actually escalate against their biggest buyer, and pay above CredFlow's ₹4,999/year and Tally's free reminders? |
| E. OPD on WhatsApp | 5 | No, but the proposed pricing is vetoed: ₹499 flat, "unlimited" and the free tier lose money after Meta's 1 Oct 2026 change. | Per-token metering (₹999 for 1,200 tokens, then ₹0.75 each). At most 2 WhatsApp messages per token; the web page does the rest. No unlimited plan, no free tier. | Will single-doctor clinics pay ₹999 + GST (they cannot claim input tax credit) for a queue-only tool when TOKENN charges about ₹1 per token? |

---

## Round 2 (pivot)

I re-ran the unit economics for the pricing in `/Users/rajakumar/ventures/research/cycle1-pivot.md`, using the same cost inputs, assumptions and fixed costs as round 1. I ran 3 new searches.
- **RDP sells a "GeM CRM" at ₹4,999/month including taxes**, licensed per login, not per client ([rdp.in](https://rdp.in/shop/product/gem-crm-yearly-subscription-1209?page=14)).
- IndiaMART lists e-tender consulting at ₹500/hour ([IndiaMART](https://m.indiamart.com/impcat/e-tendering-services.html)).
- **MakeMyCards includes QR codes free with every invite** ([MakeMyCards blog](https://makemycardsinvite.blogspot.com/2025/09/how-to-convert-your-traditional-wedding.html)).
- Printers list cards at ₹50–200 each ([WedMeGood](https://www.wedmegood.com/profile/Indera-Printers-646830), [WedMeGood](https://www.wedmegood.com/profile/MS-PRINTERS-441832)).
- Vendor RSVP packages cost ₹3,000–18,000 ([Happiffie](https://www.happiffie.com/hyderabad/digital-rsvp-organising-tracking-invitations); vendor claim).
- I found no published Wowsly price.

The models are in `/private/tmp/claude-501/-Users-rajakumar/86ffeb5c-200b-4a94-8f58-502130613c8d/scratchpad/round2.py`. CAC, churn and usage figures are still my assumptions.

### C2. GeM Bid Desk (consultant OS). **Score 8/10, conditional** (6 if the metering below is not adopted)

**Seat economics.** I assume one "analysis" is one bid extraction; matching that bid to each client costs about ₹1. Other costs per seat:
- Corrigendum re-checks: about ₹3 each, on 20% of bids.
- WhatsApp: 8 reminders per bid (4 to the consultant, 4 to the client) plus vault-expiry alerts, at ₹0.115 each.
- Payment gateway: 2.36%.
- Support: ₹150/month.

| Seat | Analyses used | Cost per new bid ₹4 | ₹8 | ₹20 | ₹60 |
|---|---|---|---|---|---|
| ₹2,999 (25 clients) | 100 | GM 72% | **61%** | 29% | −78% |
| ₹2,999 (25 clients) | 150 | 62% | 46% | −2% | −162% |
| ₹5,999 (75 clients) | 250 | 70% | **56%** | 16% | −117% |
| ₹5,999 (75 clients) | 400 | 55% | 34% | −30% | −243% |

- The ₹4–8 column is achievable if the fixed-format GeM bid sections (EMD, dates, MII/MSE preference, quantity) go through a **deterministic parser**, and the LLM reads only the buyer's added terms (ATC). That is about 2–8k tokens; a cached second pass adds little.
- The ₹20–60 column is what happens if a frontier model reads the whole bid on every pass to clear the 95% accuracy gate.
- Overage at ₹49 earns a 64–84% margin.
- Seller pay-per-bid at ₹199 costs ₹15–27 to serve, a gross margin of 86–92%.

**Per consultant account** (mix: 70% on ₹2,999, 30% on ₹5,999, plus about ₹300 of overage, which gives ₹4,200; seller pay-per-bid adds about 15%):

| Metric | Value |
|---|---|
| ARPU | about ₹4,800 per consultant-equivalent |
| Gross margin | about 62% |
| Contribution | about ₹2,980 |
| CAC (outreach, YouTube GeM-trainer sponsorships, trial LLM cost, 4–10 hours loading 25–75 client vaults) | ₹5,000–10,000 |
| Churn | 3–5%/month (vault, billing and calendar lock-in) |
| Payback | **2.5–5 months** |
| LTV/CAC | **4–10** (C in round 1: 3–7) |
| Accounts needed for ₹1 Cr | **about 175 consultants**, instead of about 925 seller accounts |
| Months to ₹1 Cr ARR | **17** (base: 5→20 adds/month) to **28** (slow: 3→12 adds, 5% churn, ₹10k CAC); both include 1 extra build month |
| Cash before break-even | **₹2.5–6 lakh**, excluding founder pay |

**What improved (real fixes to my round-1 objections):**
- Metering replaces "unlimited", and extraction is cached by bid number.
- The payer moved from occasional sellers (6–9% churn) to consultants, who use it every day.
- ARPU rose about 5×, so the plan needs about 5× fewer customers.
- The price has an outside anchor: RDP's GeM CRM at ₹4,999/month, and consultants billing about ₹1,500 per bid. ₹2,999 is only about 4% of the fees on 50 bids a month.
- The cheap tool anchor (Tenders Agent at ₹2,999/year) matters less, because the workflow, not bid reading, is what is sold.

**What is still wrong:**
- **The fair-use cap is not set.** At 25 or 75 clients per seat, real volume can reach 150–400 analyses a month. The 95% accuracy gate pushes toward expensive models. Together these can take the gross margin to zero (table above).
- Consultant count and willingness to pay are unmeasured. If only about 2,000 consultants are reachable, 175 seats is about 9% share.
- The 10-module, 4–6 week build delays revenue. Each unvalidated module is fixed cost.
- **The consultant-billing module must use the consultant's own UPI ID or gateway.** Routing client money through our gateway adds cost and payment-aggregator exposure.

**Veto: No.**

**One change that would raise the score:** pre-sell 10 consultant seats at ₹2,999 before building modules 6–10, and measure analyses per seat. If seats stay under 100 analyses at ₹8 or less per new bid, I would move to 9.

### A2. Nimantran for printers. **Score 5/10** (down from 6)

**Per order:**
- **Printer credit:** about ₹169 ex-GST (packs at ₹149–199). Variable cost is about ₹35: LLM ₹2, gateway on packs ₹4, OTP ₹0.5, hosting ₹5, WhatsApp digests to the host ₹2, optional video ₹2.5, support ₹15. **Contribution ₹134, gross margin about 79%.**
- **Direct ₹699:** ₹592 net, about ₹58 variable cost, about ₹250 CAC. Contribution about ₹284.
- **Blend (80% printer, 20% direct):** ₹254 net and ₹218 contribution per order, before printer CAC.

| Credit price | Net per order (blended) | Orders a year for ₹1 Cr | Trailing-12 ₹1 Cr | Cash needed |
|---|---|---|---|---|
| ₹99 | ₹198 | 50,600 | not within 5 years | n/a |
| **₹169** | ₹254 | **39,400** (A in round 1: 23,900) | **month 29–51** | **₹6–27 lakh** |
| ₹249 | ₹318 | 31,500 | month 36 | ₹12.5 lakh |

**Model assumptions:**
- Printers recruited 15→40 a month at ₹3,000–8,000 per active printer: travel, a sample kit, free starter credits and a paper-merchant agent's commission.
- 40 orders per printer a year (60 in the upside case), with 60% of printers retained each year.
- The seasonal index is the same as in round 1.
- You need **about 790 active printers** for ₹1 Cr.

**Printer payback:**
- It takes 22–60 printer orders, which is 1–1.5 wedding seasons.
- LTV/CAC is 1.3–4.5.

**What improved:**
- **Prepaid packs bring cash in before the season,** which is the change I asked for.
- Printers absorb the family hand-holding that I flagged as the hidden support cost.
- Elders approving wording before print reduces refunds.
- Per-order CAC is lower than with paid ads.

**What is still wrong:**
- **The page is now under-priced.** Printers resell at ₹399–699 and keep 60–75%. We take ₹149–199, so revenue per order fell about 40% against round-1 A. A ₹1 Cr year needs about 65% more orders and **about 790 active printers recruited in the field** by a solo founder.
- The printer channel moves CAC into field recruitment, which takes longer and needs more cash than in A (₹6–27 lakh against ₹2–5 lakh).
- MakeMyCards gives QR codes free with every invite, so printers will push for ₹99, which does not work (table above).
- Seasonality, one purchase per event and the category ceiling are unchanged.

**Veto: No.** Every order has a positive contribution and cash is collected in advance. The problem is time and scale, not the unit.

**One change that would raise the score:** charge **₹249 or more for the full page** (per-function RSVP, caterer summary, shagun), with a ₹99–149 basic page for price-sensitive printers. At a ₹399–699 resale, the printer still keeps ₹150–450. Prove it by having 20 printers pre-buy packs of 10 or more before 1 Dec. If attach rates reach 60 or more orders per printer a year, I would go back to 6–7.

| concept | score | veto | must-have | open question |
|---|---|---|---|---|
| C2. GeM Bid Desk | 8 (conditional; 6 without the metering in this row) | No | A hard cap of 100 analyses per ₹2,999 seat and 250 per ₹5,999 seat, then ₹49 each. A deterministic parser for the standard GeM sections, with the LLM reading only ATC, keeps each new bid at ₹8 or less. One extraction is shared across clients. Consultant billing uses the consultant's own UPI. | Are there enough reachable GeM consultants who will pay ₹2,999/month, and how many analyses does a seat really use? |
| A2. Nimantran for printers | 5 | No | Prepaid packs sold before the season, with the full page at ₹249 or more (basic page ₹99–149). Page creation in 5 minutes or less, so support cost stays near ₹15 per order. | Will printers pre-buy packs and attach the page to 15% or more of card orders when MakeMyCards includes QR codes free? |
