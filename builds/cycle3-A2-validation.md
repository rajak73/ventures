# Cycle 3 — Remit Desk (A2): validation kit

Panel round 2: **6.92 / 7.0** (vc 6, redteam 6.5, cfo 6, user 8, growth 7, legal 8), no veto. Not built. vc, cfo and
redteam all hold at 6–6.5 for one reason: no proof that CA firms will prepay per certificate. Only real buyers can give
that. If the checks below pass, re-run the panel with the results and build.

## What the product would do (v1 per redteam: modules 1–6 + free check)
For a CA firm that certifies foreign remittances (Forms 145/146 under the Income-tax Act 2025):
- an OTP-gated link for the **remitter** (who forwards the foreign vendor's TRC, Form 41 and no-PE papers);
- a payee master that copies forward and re-checks TRC/Form 41 validity, so a repeat payment takes about 2 minutes;
- nature of payment and section suggestions, and Act vs DTAA rates with the treaty paragraph shown, all **confirmed by the
  CA**, with the choice logged;
- CBDT red-flag screens that need a CA note and can never be "cleared", plus a "declined to certify" record;
- outputs: a diligence working-paper PDF, the Form 146 field sheet in portal order (plus the offline-utility file if its
  schema is public), the Form 145 Part C sheet, a bank pack, and a UDIN register (recorded, never generated);
- a free public "Form 146 rate & red-flag check" with a "send to my own CA" button.
Panel fixes to apply at build: price floor about ₹75 per certificate (cfo: 30 for ₹2,499, 100 for ₹6,999); the first repeat
for each trial payee free (growth); a vendor-papers chase tracker showing the fallback withholding rate if the papers miss
the payment date (user); legal's 12 constraints in panel/cycle3-legal.md "Round 2" (blank-fact vendor templates, no steering
of remitters to named CAs, no "declined" data shared across firms, no stored portal logins).

## 30-day test (founder)
1. **Find 40 certifying CA firms:** ICAI branch study circles (Mumbai, Pune, Delhi, Bengaluru, Chennai, Ahmedabad),
   BCAS/CTC/IFA international-tax groups, CAclubindia/TaxGuru readers, and SaaS/IT exporters' CAs.
2. **Interview 20 of them** (20 minutes each):
   - How many Form 146 certificates a month? What share are repeat payees?
   - How long does one take today, and where does the time go (chasing papers, treaty reading, portal entry)?
   - Did the CBDT August 2026 drive change how you document certificates?
   - Would you prepay 30 certificates for ₹2,499? Would you pass the cost to the client?
3. **Concierge pilot:** for 5 firms, prepare the working paper and field sheet for 3 real (anonymised) certificates each,
   using a spreadsheet and Word template, and time the CA's review.

## Pass bars (all three)
- ≥ 10 of 20 firms prepay a pack at ≥ ₹70 effective per certificate.
- ≥ 5 of 20 firms issue ≥ 20 certificates a month.
- In the concierge pilot, the CA's time per certificate falls by ≥ 50%, or the working paper catches at least one issue
  (expired TRC, wrong section, red flag) the CA had not noted.

If they pass: add the evidence to research/cycle3-pivot.md, re-score with the panel, then build on the Nivida stack
(reuse accounts, consent, vault, outbox, billing, audit, deploy kit).
