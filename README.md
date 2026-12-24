# Sales & Growth Intelligence

A small decision-support project for evaluating whether recovering missed customer enquiries could justify an automation or follow-up investment. All example data is fictional.

## Initial model

Use one consistent period, such as a week. Measure unique missed enquiries (not duplicate calls), the incremental proportion recovered beyond normal follow-up, the conversion rate among recovered leads, and contribution per incremental sale (revenue minus variable costs).

- Expected incremental sales = missed enquiries × incremental recovery rate × conversion rate.
- Gross incremental contribution = expected incremental sales × contribution per sale.
- Net recurring benefit = gross incremental contribution − recurring solution cost.
- Break-even recovery rate = recurring cost ÷ (missed enquiries × conversion rate × contribution per sale), when the denominator is positive.
- Payback periods = setup cost ÷ net recurring benefit, when net benefit is positive.

## Fictional example

12 missed enquiries/week, 60% incremental recovery and 20% conversion, ₹10,000 contribution per sale: 1.44 expected incremental sales and ₹14,400 gross contribution per week. At 25% and 90% recovery, gross weekly contribution is ₹6,000 and ₹21,600. All rates are assumptions until measured.

This is scenario analysis, not a sales guarantee. A pilot should measure duplicate-free recovery, qualified leads, actual incremental orders, contribution and recurring costs before recommending purchase. No client data is included.

## Roadmap

1. Interactive scenario calculator with low/base/high assumptions.
2. Break-even and payback checks, including cases with negative benefit.
3. Document measurement definitions and validate against pilot outcomes.
