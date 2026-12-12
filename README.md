# ClubFlow

A clickable prototype of a college club budget and expense approval platform, designed to look like a commercial SaaS finance product.

Coordinators request budgets and log expenses, Sub-Coordinators review and verify, and Faculty make the final decision. All data is mock data. There is no backend and no real authentication.

## Features

- **Three roles** with their own menus and dashboards: Coordinator, Sub-Coordinator, Faculty. A demo role switcher lets you move between them.
- **Approval workflow** with a progress tracker: Submit, Review, Faculty decision, Budget allocated.
- **Statuses:** Draft, Submitted, Under Review, Correction Required, Approved, Partially Approved, Rejected.
- **Rules enforced:** a reason is required to send back, reject or partially approve. Approvals cannot exceed the unallocated college budget. Every decision asks for confirmation.
- **Expenses:** only for funded events, never above the remaining balance, and no verification without a receipt.
- **Vendor comparison:** Faculty select a vendor with a reason. The lowest price is never auto-selected.
- **Reports:** allocated vs spent, club-wise share, event-wise spending, monthly trend, utilisation meter, and Copy CSV.
- **Budget health:** green, amber and red thresholds that Faculty can edit.
- **Audit trail and notifications** created by each workflow step.
- **Light and dark themes** (remembered), responsive layout with a slide-out menu on phones.
- **Indian Rupees (₹)** with Indian digit grouping.

## Calculation rules

| Value | Formula |
|---|---|
| Allocated | Sum of approved amounts |
| Spent | All expenses except returned ones |
| Remaining | Allocated − Spent |
| Utilisation | Spent ÷ Allocated |
| Unallocated | College budget − Total allocated |

## Sample data

College budget of ₹25,00,000 for 2026–27, six clubs (Code Collective, Rangmanch Cultural, Velocity Sports, RoboForge, Quill Literary, Aperture Photography), 12 requests covering every status, 11 expenses and 2 vendor comparisons. One event has ₹50,000 allocated and ₹45,000 spent (90%).

## Run it

Open `clubflow.html` in any modern browser. No build step is needed.

## Tech

Single HTML file with vanilla JavaScript, CSS and inline SVG charts. All state changes go through one layer, so a real API could replace it later.

## Roadmap

- Guided tutorial for each role
- Budget reallocation between events
- Separate Approval Management screen
- Multi-line request form with document upload
- Coordinators adding vendor quotes

## Note

This is a demo. Actions are simulated and nothing is sent to a server.