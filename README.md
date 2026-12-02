# Airline Promotion Analytics

## Project overview

This project examines airline booking patterns and the performance of a **30-60-90 advance-purchase promotion**. The analysis was designed to compare booking behaviour across booking windows and travel periods, using booking-curve and sales-pickup metrics.

The work combines Python-based data preparation and analysis with Power BI reporting.

> **Confidentiality notice:** The underlying airline data, internal source files, and company-specific results are confidential and are not included in this public repository. This page describes the analytical approach at a high level. Any public demonstration should use independently generated synthetic data and must not be presented as actual company performance.

## Business question

How did booking patterns and sales activity differ before and after the launch of the 30-60-90 promotion, when comparing eligible bookings for equivalent travel periods and advance-purchase windows?

The analysis is descriptive. It is intended to examine patterns associated with the promotion, not to claim that the promotion alone caused any observed change.

## Promotion context

The analysis used **22 October 2026** as the promotion launch date. The promotion structure considered three advance-purchase bands:

- **DTF30:** 10% discount for bookings made more than 30 days before departure.
- **DTF60:** 15% discount for bookings made more than 60 days before departure.
- **DTF90:** 20% discount for bookings made more than 90 days before departure.

The exact eligibility rules and commercial terms should be treated as internal business information and confirmed with the data owner before any external reuse.

## Data and scope

The original analysis used internal airline booking and flight data. The working fields included:

- Departure and arrival airport codes
- Scheduled departure date
- Flight number
- Capacity
- Leg status
- Reservation class
- Sales / seat count
- Days to flight (DTF)
- Discount code

One record represented a booking or sales record associated with a flight and a number of days before departure, as represented in the source extracts. The precise grain and aggregation rules depend on the source tables and should be documented by the data owner before reproducing the analysis.

No original company dataset is published in this repository. The source data must not be uploaded without explicit authorization.

## Analytical approach

1. Prepare and filter the source data according to the approved business rules.
2. Derive booking date from scheduled departure date and days to flight.
3. Classify records into advance-purchase windows.
4. Separate observations into before-launch and after-launch sales periods.
5. Compare equivalent travel months and eligible booking windows.
6. Calculate and visualize load factor and daily pickup.
7. Review patterns by route or route segment where permitted.

See [`documentation/methodology.md`](documentation/methodology.md) for the detailed workflow.

## Key measures

- **Load Factor (LF %):** seats sold divided by available capacity, expressed as a percentage. The exact numerator and denominator must follow the approved company reporting definitions.
- **Daily Pickup:** change in bookings / seats sold over a defined daily interval. The calculation must use a consistent snapshot and aggregation grain.
- **Booking curve:** cumulative booking or load-factor progression as departure approaches, plotted against days to flight.

## Tools

- Python
- pandas
- Power BI
- Data cleaning, feature engineering, aggregation, and visualization

## Results and interpretation

The internal analysis included comparisons of booking curves and daily pickup across advance-purchase windows and travel periods. Company-specific numerical results and screenshots are intentionally omitted from this public description.

Any public chart accompanying this project should be generated from synthetic data or data explicitly approved for publication. Synthetic results must be labelled clearly and must not be represented as actual airline results.

## What I learned

This project provided experience in translating a commercial question into an analytical workflow, preparing large booking datasets, defining consistent comparison windows, building booking-curve and pickup metrics, and communicating findings through Power BI visuals.

## Confidentiality and attribution

This portfolio description summarizes the analytical approach at a non-confidential level. It does not include proprietary data, internal code, operational identifiers, or company-specific performance figures. The project should only be described as work performed by the author to the extent permitted by the employer and any applicable confidentiality agreement.
