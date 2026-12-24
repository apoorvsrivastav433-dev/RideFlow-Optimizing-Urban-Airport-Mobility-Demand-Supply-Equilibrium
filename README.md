# RideFlow: Optimizing Urban-Airport Mobility and Demand-Supply Equilibrium

An analysis of 6,745 Uber ride requests between Bangalore city and its airport. When a rider doesn't get a ride, is it because drivers cancel, or because no car is available? The answer splits almost perfectly by direction and hour: mornings fail on the city side through cancellations, evenings fail on the airport side through a shortage of cars.

## Data

6,745 requests, 11-15 July 2016. Public "Uber Request Data" extract (UpGrad/IIITB assignment, also on Kaggle). Columns: request id, pickup point (City or Airport), driver id, status, request timestamp, drop timestamp. The CSV isn't committed here; the notebook reads it from the Colab runtime.

## Approach

Parse timestamps, profile status counts, derive request hour, then rebuild the hourly status mix three times: all requests, City only, Airport only. That last step is what separates the two failure modes. No modelling, no imputation.

## Findings

58% of requests didn't complete.

| Status | Requests | Share |
|---|---|---|
| Trip Completed | 2,831 | 42.0% |
| No Cars Available | 2,650 | 39.3% |
| Cancelled | 1,264 | 18.7% |

Airport pickups fail on supply: 52.9% No Cars Available against 6.1% cancelled. City pickups fail on drivers: 30.4% cancelled against 26.7% No Cars Available.

The peaks (05:00-10:00 and 17:00-21:00) carry 59% of volume at 37.4% completion, against 48.6% off-peak. Inside that:

- Morning peak, City: 1,677 requests, 28.1% completed, 48.9% cancelled
- Morning peak, Airport: 426 requests, 89.7% completed
- Evening peak, Airport: 1,457 requests, 21.4% completed, 73.2% No Cars Available
- Evening peak, City: 436 requests, 75.7% completed

## Data quality

Driver id is missing on exactly the 2,650 No Cars rows, and Drop timestamp on exactly the 3,914 that never completed. Structural, not dirty, so left as is. Timestamps mix DD/MM and DD-MM; parse day-first, or 11/7/2016 reads as 7 November and the data looks like July to December instead of five days in July. Hours and every finding above are unaffected.

## How to run

Open in Colab, put the CSV in the runtime, update the read_csv path, run top to bottom. Needs pandas, numpy, matplotlib, seaborn.

## What I'd do next

Measure the gap per hour per direction instead of describing it. Test the two interventions the split implies, surge in the corridors feeding the city morning peak and driver incentives or airport queue priority in the evening, with a holdout and completion rate as the metric. Check driver-level cancellations, since Driver id is present on every assigned request.
