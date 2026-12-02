# Methodology — Airline Promotion Analytics

## 1. Objective

The objective was to examine booking patterns around the launch of a 30-60-90 advance-purchase promotion on **22 October 2026**.

The analysis focused on two questions:

1. How did booking-curve progression differ between the pre-launch and post-launch periods?
2. How did daily pickup differ across eligible advance-purchase windows?

This is a descriptive before/after analysis. It can identify differences in observed patterns, but by itself it cannot isolate the causal effect of the promotion from seasonality, schedule changes, capacity changes, route mix, or other commercial factors.

## 2. Source fields

The internal extracts used fields corresponding to:

| Field | Analytical use |
|---|---|
| `DSCNT_CODE` | Promotion / discount-code classification |
| `DEP_PORT`, `ARR_PORT` | Route construction |
| `SCH_DEP_DT` | Scheduled departure date |
| `FLT_NO` | Flight identification |
| `CAPACITY` | Available capacity |
| `LEG_STATUS` | Record-status filtering |
| `REZ_CLASS` | Reservation-class filtering |
| `TOTAL_SS_COUNT` | Sales / seat-count measure |
| `DAYS_TO_FLIGHT` | Advance-purchase timing |

The original source files are confidential and are not included in this public repository. The exact source-table grain and join logic should be confirmed against the authorized internal data dictionary before reproducing the analysis.

## 3. Data preparation

The working analysis applied the following filters:

- Keep records with `LEG_STATUS` in `FF` and `RZ`.
- Keep records where `DAYS_TO_FLIGHT >= 0`.
- Exclude records where `TOTAL_SS_COUNT` equals zero.
- Exclude reservation classes `X` and `O`.

Dates were parsed from the scheduled departure date. The booking date was derived as:

`BOOKING_DT = SCH_DEP_DT - DAYS_TO_FLIGHT`

A route identifier was constructed from departure and arrival airport codes. Route or segment groupings were then used for selected comparisons.

These rules describe the working analysis and should not be treated as a universal definition of airline sales data. They must be checked against the source system and business definitions before reuse.

## 4. Promotion classification

The launch date was set to **22 October 2026**.

The promotion bands considered were:

| Promotion code | Advance-purchase condition | Discount in the analysis |
|---|---:|---:|
| DTF30 | More than 30 days before departure | 10% |
| DTF60 | More than 60 days before departure | 15% |
| DTF90 | More than 90 days before departure | 20% |

For broader booking-window comparisons, the analysis grouped eligible records into:

- 31–60 days to flight
- 61–90 days to flight
- 91+ days to flight

The remaining records were outside these three target windows. Discount-code classification and DTF-window classification are related but not interchangeable: one describes the applied code, while the other describes the time remaining before departure.

## 5. Before / after definition

Sales period was derived from the booking date:

- **BEFORE:** `BOOKING_DT` is earlier than 22 October 2026.
- **AFTER:** `BOOKING_DT` is on or after 22 October 2026.

The comparison was designed to use equivalent travel months (for example, the same calendar travel month in different years) and eligible booking windows. This reduces some obvious differences in travel timing, although it does not remove all confounding factors.

## 6. Metrics

### Load Factor (LF %)

Load Factor represents the proportion of available capacity that has been sold:

`LF % = seats sold / capacity * 100`

The numerator and denominator must be aggregated at a compatible flight / departure-date grain. The precise cumulative-sales field and treatment of cancellations or status changes must follow the approved internal definition.

### Daily Pickup

Daily Pickup measures the change in bookings or seats sold between successive daily snapshots, or across the defined daily booking interval:

`Daily Pickup = current cumulative sales - previous cumulative sales`

A valid calculation requires consistent snapshot timing, flight identity, and treatment of cancellations and adjustments. Do not calculate pickup by subtracting values from incompatible aggregation levels.

### Booking curve

A booking curve shows cumulative sales or Load Factor as a function of days to flight. Curves can be compared by sales period, travel month, route segment, and advance-purchase window, provided that the same definitions and eligible populations are used.

## 7. Comparison design

The agreed comparison approach was:

1. Compare the same travel month across periods.
2. Include eligible sales based on the booking date and target DTF window.
3. Analyze the three windows: 31–60, 61–90, and 91+ days.
4. Compare Load Factor (%) and Daily Pickup.
5. Where appropriate, inspect route-level patterns separately rather than combining materially different routes without context.

This design improves comparability but remains observational. Capacity, schedules, route mix, seasonality, fares, competitor activity, and other campaigns may also influence booking patterns.

## 8. Visualization

The internal reporting workflow used:

- Before / after booking-curve overlays
- Daily Pickup comparisons by DTF window
- Route-level booking-curve views
- Monthly Load Factor summaries

For a public portfolio, reproduce these visual forms with synthetic or explicitly approved data only. Every synthetic chart must be labelled **Illustrative — synthetic data, not actual airline performance**.

## 9. Limitations

- The analysis is not a randomized experiment.
- Before/after differences do not establish causation.
- Comparability depends on consistent definitions of capacity, sales, booking date, and eligible records.
- The underlying data grain, source-table joins, and treatment of cancellations must be verified against internal documentation.
- Public materials must not reveal proprietary data, routes, operational identifiers, internal code, or non-public performance metrics.

## 10. Reproducibility and confidentiality

The original code and data are not included because they are internal company materials. This methodology is a non-confidential summary of the workflow. A separate public demonstration can be built using synthetic data and independently written code, clearly separated from the actual company analysis.
