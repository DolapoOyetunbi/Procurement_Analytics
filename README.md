# Procurement Analytics | Power BI

## Overview

This project presents a procurement analytics solution built in Power BI for a fictional multi-property organization. It combines procurement spend, contracts, competitive bids, vendor performance, and local market benchmarks to support sourcing and contract-renewal decisions.

The report is designed to help procurement teams understand spending patterns, compare supplier proposals, evaluate vendor performance, and identify contracts that may warrant renegotiation.

All organizations, vendors, properties, transactions, and performance records are synthetic and intended for analytical demonstration.

## Business Questions

The report addresses five main procurement questions:

1. **Spend visibility:** Where is procurement spending concentrated across properties, vendors, and service categories?
2. **Contract benchmarking:** How do existing contract rates compare with local market benchmarks?
3. **Competitive bid evaluation:** How do supplier proposals compare on cost, service-level performance, and service quality?
4. **Vendor performance:** Which suppliers demonstrate stronger operational performance, and where are recurring service issues?
5. **Renegotiation opportunities:** Which active or pending-renewal contracts may offer cost-saving opportunities or require further review?

## Bid Evaluation

Supplier proposals are evaluated using three weighted components:

| Evaluation component | Weight |
|---|---:|
| Cost competitiveness | 40% |
| SLA performance | 35% |
| Service quality | 25% |
| **Total** | **100%** |

The cost component compares the proposed rate with the relevant market benchmark:

`Cost Score = MIN(1, Benchmark Cost / Proposed Cost)`

The score is capped at 100%, so proposals below the benchmark do not receive additional points that could outweigh service considerations.

SLA performance and service quality use historical vendor records dated **before the relevant procurement event**. This prevents subsequent work orders or feedback from influencing the assessment of an earlier bid.

New vendors without sufficient historical records are not automatically assigned poor performance scores. Their limited history should instead prompt separate supplier review and additional due diligence.

## Contract Renegotiation

The renegotiation analysis identifies contracts that may warrant attention based on the difference between current contract costs and local market benchmarks, together with operational performance.

Only contracts with **Active** or **Pending Renewal** status are considered eligible.

The prioritization logic is:

- **High:** Benchmark cost gap above 10%, combined with operational performance below the specified thresholds.
- **Review premium:** Benchmark cost gap above 10%, with strong operational performance.
- **Medium:** Benchmark cost gap above 5% and up to 10%.
- **None:** Benchmark cost gap of 5% or less.

Strong operational performance is defined as SLA compliance of at least 95% and a non-repeat work-order rate of at least 95%.

Potential annual savings are estimated as the positive difference between annual contract value and benchmark annual cost. These estimates represent theoretical opportunities, not realized savings. They do not account for switching costs, negotiation outcomes, transition expenses, or differences in service scope.

## Data and Technology

The project uses synthetic data covering:

- Properties and service categories
- Vendors and vendor-service relationships
- Procurement spend and contracts
- Procurement events and supplier bids
- Work orders and service feedback
- Local market benchmarks
- Capital projects and calendar dates

**Tools:** Power BI, Power Query, and DAX.

## Repository Contents

- `Procurement.pbix` — Power BI report and semantic model.
- `Data/` — Source CSV files used to build the model.
- `Screnshots/` — screenshots of the Power BI report.

## Getting Started

1. Download or clone this repository.
2. Open `Procurement.pbix` in Power BI Desktop.
3. Explore the report using the data already included in the PBIX.

The CSV files in `Data/` are included for transparency and to support future data refreshes. To refresh the model from these files, update the Power Query data-folder parameter (`pDataFolder`) to the local path of the repository's `Data` directory, then refresh the queries.

## Assumptions and Limitations

- All data is synthetic; findings illustrate an analytical approach and should not be interpreted as empirical procurement results.
- Market comparisons use the available local benchmark rates. Explicit inflation adjustments and property-specific adjustments for building age or other characteristics are not implemented.
- Bid evaluation weights, performance thresholds, and renegotiation rules are illustrative assumptions rather than universal procurement standards.
- Historical vendor performance is evaluated using records dated before the relevant procurement event. New vendors with limited history require separate review rather than being treated as poor performers.
- Benchmark-based savings estimates do not incorporate switching costs, negotiation outcomes, service differentiation, or implementation costs.
