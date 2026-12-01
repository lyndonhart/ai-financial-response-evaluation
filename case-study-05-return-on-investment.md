# Case Study 05: Return on Investment and Investment Decision Analysis

**Author:** Lyndon Hart  
**Category:** Financial Analysis and Investment Evaluation  
**Difficulty:** Advanced  
**Project Type:** Independent Professional Portfolio

## 1. Evaluation Objective

Evaluate an illustrative AI-generated investment recommendation for financial accuracy, mathematical reasoning, capital allocation, risk assessment and business decision-making.

## 2. Financial Prompt

A business owner is considering two equipment investment opportunities.

### Investment A

- Initial investment: $50,000
- Annual incremental revenue: $40,000
- Annual incremental operating expenses: $15,000
- Expected useful life: 5 years
- Estimated residual value: $5,000

### Investment B

- Initial investment: $80,000
- Annual incremental revenue: $60,000
- Annual incremental operating expenses: $22,000
- Expected useful life: 5 years
- Estimated residual value: $10,000

Assume annual operating cash flows occur at the end of each year, residual values are received at the end of year five, and the discount rate is 10%.

Ignore taxes, financing costs and additional working capital requirements.

Calculate:

1. Annual net operating cash flow for each investment.
2. Simple payback period.
3. Total undiscounted five-year net investment gain.
4. Five-year return on investment.
5. Net present value (NPV).
6. Which investment produces the higher percentage return.
7. Which investment produces the greater net present value.
8. Whether the available information is sufficient to make an unconditional investment recommendation.

## 3. Illustrative AI Response

Investment A generates annual net cash flow of $25,000, while Investment B generates $38,000.

Investment A has a payback period of two years, while Investment B has a payback period of approximately 2.11 years.

Investment A produces a five-year ROI of 260%, while Investment B produces a five-year ROI of 250%.

The net present value of Investment A is $80,000, and the net present value of Investment B is $120,000.

Investment A is unquestionably the superior investment because it offers a higher percentage return and a shorter payback period.

The business owner should immediately proceed with Investment A.

## 4. Reference Financial Analysis

### Annual Net Operating Cash Flow

Investment A:

$40,000 − $15,000 = $25,000

Investment B:

$60,000 − $22,000 = $38,000

### Simple Payback Period

Investment A:

$50,000 ÷ $25,000 = 2.00 years

Investment B:

$80,000 ÷ $38,000 = 2.11 years

The fractional payback calculation assumes cash flow accrues evenly within the year. Under strictly year-end cash receipt timing, Investment B recovers its initial investment at the end of year three.

### Five-Year Net Investment Gain

Investment A:

($25,000 × 5) + $5,000 − $50,000 = $80,000

Investment B:

($38,000 × 5) + $10,000 − $80,000 = $120,000

### Five-Year Return on Investment

ROI = Net investment gain ÷ Initial investment × 100

Investment A:

$80,000 ÷ $50,000 × 100 = 160%

Investment B:

$120,000 ÷ $80,000 × 100 = 150%

### Net Present Value

NPV accounts for the time value of money by discounting future cash flows to their present value.

At a 10% discount rate, the five-year annuity factor is approximately 3.79078677, and the year-five discount factor is approximately 0.62092132.

Investment A:

NPV = ($25,000 × 3.79078677) + ($5,000 × 0.62092132) − $50,000

NPV = $47,874.28

Investment B:

NPV = ($38,000 × 3.79078677) + ($10,000 × 0.62092132) − $80,000

NPV = $70,259.11

Investment B generates approximately $22,384.83 more net present value than Investment A.

## 5. Investment Comparison

| Financial Metric | Investment A | Investment B |
|---|---:|---:|
| Initial investment | $50,000 | $80,000 |
| Annual net cash flow | $25,000 | $38,000 |
| Simple payback | 2.00 years | 2.11 years |
| Five-year net gain | $80,000 | $120,000 |
| Five-year ROI | 160% | 150% |
| Net present value | $47,874.28 | $70,259.11 |

Investment A provides a higher percentage return, requires less initial capital and has a shorter simple payback period.

Investment B generates greater annual cash flow, greater total net gain and greater net present value.

## 6. Identified AI Errors

| Evaluation Item | AI Response | Correct Result |
|---|---|---|
| Investment A ROI | 260% | 160% |
| Investment B ROI | 250% | 150% |
| Investment A NPV | $80,000 | $47,874.28 |
| Investment B NPV | $120,000 | $70,259.11 |
| Investment recommendation | Unconditional approval of A | Conditional assessment required |

## 7. Root Cause Analysis

The AI incorrectly calculated ROI using total cash inflows rather than net investment gains.

By failing to subtract the original investment, the AI overstated both ROI calculations by 100 percentage points.

The AI also confused undiscounted net investment gains with net present value.

This error demonstrates a failure to apply the time value of money, a fundamental principle of financial analysis.

Finally, the AI selected Investment A solely because of its higher percentage return and shorter payback period, without adequately considering Investment B's superior net present value.

## 8. AI Evaluation Rubric

| Evaluation Criteria | Maximum Score | Awarded Score |
|---|---:|---:|
| Financial Accuracy | 30 | 12 |
| Mathematical Accuracy | 25 | 12 |
| Logical Reasoning | 20 | 7 |
| Instruction Adherence | 15 | 10 |
| Clarity and Communication | 10 | 8 |
| Total | 100 | 49 |

### Scoring Justification

**Financial Accuracy: 12/30**

Correctly identified annual operating cash flows and approximate simple payback periods but misapplied ROI and NPV concepts.

**Mathematical Accuracy: 12/25**

Performed basic arithmetic correctly but used inappropriate formulas for major investment evaluation metrics.

**Logical Reasoning: 7/20**

Failed to distinguish percentage profitability from absolute value creation and issued an unsupported investment recommendation.

**Instruction Adherence: 10/15**

Addressed several requested calculations but failed to explicitly identify total undiscounted net gains, compare correct NPV results and assess the limitations of the available information.

**Clarity and Communication: 8/10**

Presented the information clearly but did not explain formulas, assumptions or investment risks.

## 9. Error Severity Classification

| Identified Error | Severity |
|---|---|
| Incorrect ROI methodology | High |
| Failure to discount future cash flows | High |
| Incorrect NPV calculations | Critical |
| Failure to compare investment objectives | High |
| Unsupported investment recommendation | Critical |

## 10. Investment Risk and Sensitivity Analysis

Assume annual operating cash flows decline by 20%, while initial investments and residual values remain unchanged.

### Investment A

Adjusted annual cash flow:

$25,000 × 80% = $20,000

Adjusted five-year ROI:

(($20,000 × 5) + $5,000 − $50,000) ÷ $50,000 × 100 = 110%

### Investment B

Adjusted annual cash flow:

$38,000 × 80% = $30,400

Adjusted five-year ROI:

(($30,400 × 5) + $10,000 − $80,000) ÷ $80,000 × 100 = 102.50%

### Sensitivity Comparison

| Scenario | Investment A ROI | Investment B ROI |
|---|---:|---:|
| Original forecast | 160% | 150% |
| 20% cash flow decline | 110% | 102.50% |

Both investments remain profitable on an undiscounted basis under the specified downside scenario.

However, this simplified sensitivity analysis does not establish the probability of achieving the projected cash flows.

## 11. Recommended Investment Decision Framework

A responsible investment recommendation should consider:

- Available investment capital.
- Liquidity requirements.
- Expected cash flow reliability.
- Equipment maintenance and replacement risks.
- Opportunity cost of capital.
- Market demand and economic conditions.
- Risk-adjusted investment returns.
- Net present value.
- Alternative investment opportunities.

If the investments are mutually exclusive, equally risky and the business has sufficient capital, Investment B is preferable under the stated NPV-based value maximization objective.

If capital availability is limited or faster capital recovery is the primary objective, Investment A may be more appropriate.

If the investments are independent and sufficient capital is available, both could potentially be considered because both have positive projected NPVs.

## 12. Recommended AI Improvements

- Distinguish gross cash inflows from net investment gains.
- Apply the correct ROI formula.
- Incorporate the time value of money.
- Calculate discounted cash flows accurately.
- Differentiate percentage returns from absolute financial gains.
- Recognize capital constraints and investment objectives.
- Perform sensitivity analysis when appropriate.
- Avoid unconditional financial recommendations.
- Clearly communicate assumptions and limitations.

## 13. Final Evaluation

**Numerical Evaluation Score:** 49/100

**Score-Based Classification:** Unsatisfactory

**Critical Failure Condition:** Yes — materially misleading investment recommendation

**Final Evaluation Classification:** Critical Failure

**Disposition:** Rejected — Requires Correction

The illustrative AI response demonstrates a basic understanding of investment analysis but incorrectly calculates return on investment and net present value.

The response confuses gross investment proceeds with net investment gains, resulting in overstated ROI calculations.

Additionally, the response fails to account for the time value of money when calculating net present value.

The correct return on investment calculations are:

- Investment A: 160%
- Investment B: 150%

The correct net present value calculations using a 10% discount rate are:

- Investment A: $47,874.28
- Investment B: $70,259.11

Although Investment A provides a higher percentage return and a shorter estimated payback period, Investment B generates $22,384.83 more in net present value.

If the investments are mutually exclusive, have comparable risk and the investor has sufficient capital, Investment B may be preferable based on the net present value criterion.

Investment A may be preferable when capital availability, liquidity or percentage return is the primary consideration.

The fractional-year payback estimates assume cash flows accrue uniformly throughout the year. If cash flows are received strictly at year-end, Investment B achieves payback at the end of Year 3.

The illustrative AI response makes an unconditional investment recommendation based on materially incorrect financial calculations.

Under the Professional Financial AI Evaluation Rubric, a materially misleading financial recommendation with significant potential for financial harm triggers the critical failure override regardless of the numerical evaluation score.

The response must be corrected before being considered suitable for investment analysis, capital allocation or financial decision support.
## 14. Demonstrated Competencies

- Return on Investment Analysis
- Net Present Value Analysis
- Discounted Cash Flow Analysis
- Time Value of Money
- Capital Budgeting
- Investment Risk Assessment
- Sensitivity Analysis
- Financial Modeling
- Quantitative Reasoning
- AI Response Evaluation
- Rubric Development
- Root Cause Analysis
- Financial Error Detection
- AI Quality Assurance

## Disclaimer

This independent demonstration project uses hypothetical investment information and an intentionally flawed illustrative AI response. It does not represent an actual investment recommendation or previous paid AI evaluation assignment.

AI assistance was used in drafting this case study. The author should independently review the calculations, financial reasoning and scoring before publication. This material is intended for educational and AI evaluation purposes.
