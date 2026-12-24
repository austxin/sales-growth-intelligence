# Sales & Growth Intelligence

A browser-based decision-support prototype for evaluating whether recovering missed customer enquiries could justify an automation or follow-up investment. All starting values are fictional. Open `index.html` in a browser; no installation or AI service is needed.

## Overview
Set weekly unique missed enquiries, incremental recovery rate, conversion among recovered enquiries, contribution per sale, recurring solution cost, one-time setup cost, and the desired payback period. Contribution is revenue minus variable costs, not revenue or total company profit. Recovery must be incremental beyond normal follow-up.

## Calculations
- Recovered enquiries = missed enquiries × recovery rate.
- Expected incremental sales = recovered enquiries × conversion rate.
- Gross contribution = incremental sales × contribution per sale.
- Net recurring benefit = gross contribution minus weekly running cost.
- Break-even recovery = running cost ÷ (missed enquiries × conversion × contribution per sale).
- Target recovery = (running cost + setup cost ÷ target weeks) ÷ (missed enquiries × conversion × contribution per sale).
- Setup payback = setup cost ÷ positive net recurring benefit. No payback if the net recurring benefit is zero or negative.
- Zero denominators are reported as unavailable; recovery above 100% is infeasible.

## Benchmarks
The dashboard's Benchmarks tab shows break-even and target values for leads, sales, gross contribution, net benefit, recovery, and payback. The decision bands are fixed rules, not universal industry standards: LOSS, BREAK-EVEN, POSITIVE BUT SLOW PAYBACK, MEETS PAYBACK TARGET. Numerical thresholds change with the inputs. The 25% and 90% recovery scenarios are reference assumptions, not bounds on the user's base case or statistical intervals.

Default example: 12 missed enquiries per week, 60% incremental recovery, 20% conversion, ₹10,000 contribution, ₹3,000 weekly operating cost, ₹20,000 setup, 12-week target. Expected 1.44 extra sales, ₹14,400 gross contribution, ₹11,400 modeled weekly net benefit, 12.5% break-even recovery, 19.44% target recovery, 1.75-week modeled payback. These are assumptions, not observations.

## Limitations
Validate incremental recovery and orders with pilot evidence and a suitable baseline; avoid double-counting duplicate enquiries or normal follow-up. Simple payback assumes constant weekly benefit and ignores taxes, seasonality, ramp-up and discounting. No claim of causality or financial performance is made. No client data is included.

## Live chart
The recovery economics curve plots net weekly contribution after recurring costs across 0–100% incremental recovery. Markers update with input changes for the current expected recovery, break-even and target-payback recovery. Unreachable rates appear in the legend instead of outside the chart. The chart is sensitivity analysis, not a time-series forecast.

## Run locally
1. Choose **Code → Download ZIP** on this repository.
2. Extract the archive into a folder.
3. Open `index.html` in Chrome, Edge, Safari, or another modern desktop browser.
4. Change the illustrative inputs and review the chart and Benchmarks tab.

The public source does not make the owner's private hosted preview public. The dashboard uses no backend, external dependencies, or API calls.
