# Cycle 2 — Export Realisation Desk (B2): validation kit

Panel round 2: 6.83 / 7.0 (vc 7, user 7, cfo 7, legal 8, growth 6, redteam 6). Not built: the remaining objection is
evidence that can only come from real buyers. If the checks below pass, re-run the panel with the results and build.

## What the product would do
For an export-focused CA firm with 20+ exporter clients: import the files the CA already gets each month (AD bank
EDPMS / pending-export statement, DGFT IRM / eBRC Excel, ICEGATE or CHA-software shipping-bill export, GSTR-1 6A), keep a
ledger per shipping bill (realisation deadline under the right RBI rule version, Rule 96B IGST-refund clawback exposure,
IGST refund status, RoDTEP), match remittances to bills (the CA confirms each match), produce the DGFT eBRC bulk sheet and
the quarterly EDPMS ≤₹10 lakh declaration drafted for the exporter to sign, and a monthly CA-branded "money stuck" report.
Price: ₹2,499/month for 20 active exporters + ₹99 each; ₹999 tier for ≤8.

## Week-1 test (founder, ~5 days)
1. **Find 30 export-focused CA firms** in two clusters (e.g. Tiruppur and Surat): ask 10 exporters in each cluster "who does
   your GST refund and eBRC?"; ICAI branch office-bearers; Export Promotion Council (Texprocil, SRTEPC, EEPC) member
   circulars and webinars.
2. **Interview 10 of them** (30 minutes each):
   - How many exporter clients? How many have open EDPMS bills or stuck IGST refunds right now?
   - Which files do you already receive monthly from each client (bank EDPMS statement? DGFT IRM file? shipping bills)?
     Do you need the client's DGFT login to get the IRM file?
   - What do you do today when a bill shows "open" after the money came? How long does it take? Do you bill for it?
   - Would you pay ₹2,499/month for 20 exporters if it saved that work and gave a branded monthly report? Would you prepay a quarter?
3. **One real month:** ask one willing CA for one exporter's anonymised files; run them through a spreadsheet prototype of the
   ledger and show the "money stuck" list.

## Pass bars (all three)
- ≥ 6 of 10 CAs have ≥ 20 exporter clients and already receive the bank EDPMS/IRM files without the client's portal login.
- ≥ 3 of 10 agree to prepay one quarter (₹7,497) for a pilot.
- The one-month run finds at least one bill or refund the CA had not flagged.

If they pass: update /Users/rajakumar/ventures/research/cycle2-pivot.md with the evidence, re-score with the panel, then build
(same stack as Nivida; reuse its accounts, consent, outbox, billing, deploy kit).
