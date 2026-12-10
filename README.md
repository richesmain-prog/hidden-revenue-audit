# Hidden Revenue Audit

A free one-page calculator for the income a commercial property already has the
capacity to earn — without adding a tenant.

Four streams, priced with 2026 public-market rates and screened against hard
gates:

- **Billboard ground lease** — by frontage traffic (AADT) and road class
- **Cell tower ground lease** — by site type
- **Rooftop solar lease** — per square foot of usable roof
- **EV charger hosting** — per stall, operator-funded

Each stream returns **GO**, **BLOCKED: reason**, or **UNKNOWN: what settles it**,
so nothing that fails a gate gets counted. The total is risk-adjusted net income,
capitalized at your cap rate — the same arithmetic behind "AI found $9.5M in
value," with the cap rate shown instead of hidden.

Print to PDF, or save and reload a property as JSON. Everything runs in the
browser; no account, no server, no data leaves the page.

**Estimates only.** Not an appraisal, not legal advice, not a zoning determination.
Rates are 2026 ranges from public sources; verify traffic counts and zoning
against your local DOT and county records before relying on any number.

## Sources for the rates

- Billboard ground rent: 2026 AADT ladder derived from 37,582 state DOT billboard
  permits; cross-checked against Lamar Advertising's FY2025 reported ground rent
  (~17% of billboard revenue, ~$4,870 per site per year).
- Cell tower ground leases: 2026 national ranges by site type.
- Solar roof leases: Lumen Solar Index Q2 2026 (1,849 bids and executed leases).
- EV host rent: public municipal staff reports and operator revenue-share terms.

Single file. No build step, no dependencies.
