# Warehouse Weekly Business Review

An interactive portfolio project that demonstrates how a distribution network can review outbound fulfillment, inbound receiving, warehouse financials, and IT service desk performance. The dashboard uses synthetic data for eight fictional distribution centers over 26 fiscal weeks in FY2025.

## Explore the dashboard

- Filter by fiscal week or fiscal month, region, facility, and reporting period.
- Select a facility in the scorecard to carry that filter across all reporting pages.
- Hover over a KPI to see the green and yellow boundaries and whether a facility override applies.
- Select Reno in W52 to see how its 95.3% on-time shipping SLA is rated yellow under its local thresholds while counting toward a three-week streak below target.

## KPI and reporting logic

Facility-specific thresholds take precedence over network defaults. Volume targets scale by facility and period length. Network rates use the underlying totals, and open IT tickets reflect the end-of-period backlog.

## Run locally

Download `index.html` and open it in a browser. The charts, filters, and embedded dataset run in the browser with no external dependencies.
