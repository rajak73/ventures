# Cycle 4 — Theka Passport (A2): validation kit

Panel round 2: **6.67 / 7.0** (vc 7, redteam 6, growth 5, user 8, cfo 7, legal 7), no veto. Not built. Open points:
growth — each sale is still a factory deal and contractors cannot pull new sites; redteam — a contractor's own ECR upload
is editable, so the check must also use each plant's free EPFO principal-employer view; cfo — consultant price needs a
site minimum; legal/user — each site may see only its own workers' lines (one ECR lists workers at every client site),
take only the wage-run payment file (not full bank statements), never use passport data for our own badges/benchmarks.

## The product (if built)
Contractor keeps one monthly compliance file (ECR, ESIC challan, wage register, wage-run bank file, licence, work orders)
by a regional-language phone link; every client site sees only its own workers, a variance sheet (gate headcount vs UAN
vs ESIC vs wages paid vs minimum wage), the site's EPFO principal-employer view as a cross-check, a capped and cited
"release / hold ₹X" with an MSMED 45-day warning, a wage-default clock (OSH Code s.55(3); Central Rule 98(8) or state
rule), licence/work-order tracker, annual-return pack, inspection vault. Principal employer ₹499/active contractor/month
(₹2,999 site minimum); consultant white label at wholesale with a site minimum; contractors free.

## 30-day test (founder)
1. **One cluster** (Chakan/Talegaon, Manesar, or Sriperumbudur): list 30 mid-size plants (200–2,000 workers) and 10
   PF/ESIC consultants who audit contractors there.
2. **Interview 12 plant HR/admin heads and 6 consultants:** how many contractors; how they check PF/ESIC before paying
   today (Excel, EPFO view, a tool); have they ever paid a contractor's wages or dues; would they hold an invoice on a
   capped, cited variance; would they pay ₹499 per active contractor?
3. **Interview 10 contractors** who serve 2+ plants: how many portals/emails they upload to each month; would they keep
   one file if two of their clients asked for it?
4. **Concierge month:** for 2 plants, run the variance sheet by hand from one month's real (anonymised) files.

## Pass bars (all three)
- ≥ 4 of 12 plants agree to a paid pilot at ₹499 per active contractor (or a consultant commits 3 client sites).
- ≥ 6 of 10 contractors serve 2+ plants and already upload to 2+ systems or inboxes monthly.
- The concierge month finds at least one real gap (missing UANs, short ESIC, wages below minimum) the plant had not seen.

If they pass: add the evidence to research/cycle4-pivot.md, re-score with the panel, then build on the Nivida stack.
