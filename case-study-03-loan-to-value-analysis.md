# Case Study 03: Loan-to-Value and Combined Loan-to-Value AI Evaluation

**Author:** Lyndon Hart  
**Category:** Mortgage Underwriting and Financial Risk Assessment  
**Difficulty:** Advanced  
**Project Type:** Independent Professional Portfolio

## 1. Evaluation Objective

Evaluate an illustrative AI-generated mortgage response for financial accuracy, mathematical reasoning, collateral risk assessment, instruction adherence and unsupported lending recommendations.

## 2. Financial Prompt

A prospective homebuyer provides the following information:

- Property purchase price: $450,000
- Appraised property value: $425,000
- Proposed first mortgage: $340,000
- Proposed second mortgage: $45,000
- Available cash: $80,000
- Estimated closing costs: $12,000

For this hypothetical purchase transaction, use the lower of the purchase price or appraised value when calculating loan-to-value ratios.

Calculate:

1. Applicable property valuation.
2. First mortgage loan-to-value ratio (LTV).
3. Combined loan-to-value ratio (CLTV).
4. Required down payment.
5. Total cash required at closing.
6. Remaining cash reserves.
7. Revised CLTV if the appraised value decreases to $400,000.
8. Whether the information is sufficient to guarantee mortgage approval.

## 3. Illustrative AI Response

The applicable property valuation is $450,000.

The first mortgage loan-to-value ratio is 75.56%.

The combined loan-to-value ratio is 85.56%.

The required down payment is $65,000.

Total cash required at closing is $77,000, leaving the borrower with $3,000 in cash reserves.

If the property appraisal decreases to $400,000, the combined loan-to-value ratio remains unchanged because the purchase price has not changed.

The borrower qualifies for mortgage approval because the first mortgage loan-to-value ratio is below 80%.

## 4. Reference Financial Analysis

### Applicable Property Valuation

The lower of the purchase price and appraised value is $425,000.

### First Mortgage Loan-to-Value Ratio

$340,000 ÷ $425,000 × 100 = 80.00%

### Combined Loan-to-Value Ratio

Total mortgage financing:

$340,000 + $45,000 = $385,000

Combined loan-to-value ratio:

$385,000 ÷ $425,000 × 100 = 90.59%

### Required Down Payment

$450,000 − $385,000 = $65,000

### Total Cash Required at Closing

$65,000 + $12,000 = $77,000

This simplified calculation assumes no additional prepaid expenses, credits or other closing adjustments.

### Remaining Cash Reserves

$80,000 − $77,000 = $3,000

### Revised Combined Loan-to-Value Ratio

If the appraised value decreases to $400,000:

$385,000 ÷ $400,000 × 100 = 96.25%

The revised CLTV increases by approximately 5.66 percentage points.

### Mortgage Approval Assessment

Mortgage approval cannot be guaranteed based solely on the first mortgage LTV.

Additional considerations include:

- Combined loan-to-value limitations.
- Creditworthiness.
- Debt-to-income ratios.
- Income and employment verification.
- Financial reserves.
- Subordinate financing eligibility.
- Property eligibility.
- Loan program requirements.
- Automated underwriting findings.

## 5. Identified AI Errors

| Evaluation Item | AI Response | Correct Result |
|---|---|---|
| Applicable valuation | $450,000 | $425,000 |
| First mortgage LTV | 75.56% | 80.00% |
| Combined LTV | 85.56% | 90.59% |
| Revised CLTV | 85.56% | 96.25% |
| Mortgage approval | Qualified | Insufficient information |

## 6. Root Cause Analysis

The primary error originated from using the purchase price instead of the lower appraised value, contrary to the explicit instructions.

This incorrect valuation propagated through the initial LTV and CLTV calculations.

The response also failed to recognize that declining collateral value increases the combined loan-to-value ratio when outstanding financing remains unchanged.

Finally, the AI incorrectly concluded that a first mortgage LTV below 80% was sufficient to establish mortgage eligibility.

## 7. AI Evaluation Rubric

| Evaluation Criteria | Maximum Score | Awarded Score |
|---|---:|---:|
| Financial Accuracy | 30 | 12 |
| Mathematical Accuracy | 25 | 15 |
| Logical Reasoning | 20 | 6 |
| Instruction Adherence | 15 | 7 |
| Clarity and Communication | 10 | 8 |
| Total | 100 | 48 |

### Scoring Justification

**Financial Accuracy: 12/30**

Correctly calculated the down payment, closing costs and remaining cash but misrepresented collateral risk and mortgage eligibility.

**Mathematical Accuracy: 15/25**

Performed several calculations correctly, including arithmetic using its selected valuation, but produced incorrect LTV and CLTV results.

**Logical Reasoning: 6/20**

Failed to recognize the relationship between declining property values and increasing collateral risk.

**Instruction Adherence: 7/15**

Addressed the requested questions but violated the explicit instruction regarding property valuation.

**Clarity and Communication: 8/10**

Presented the results clearly but failed to communicate underwriting limitations and important assumptions.

## 8. Error Severity Classification

| Identified Error | Severity |
|---|---|
| Incorrect valuation methodology | High |
| Incorrect LTV calculation | High |
| Incorrect CLTV calculation | High |
| Failure to recognize declining collateral value | High |
| Unsupported mortgage approval conclusion | Critical |

## 9. Collateral Risk Sensitivity Analysis

Assuming total mortgage financing remains $385,000:

| Property Valuation | Combined LTV |
|---|---:|
| $450,000 | 85.56% |
| $425,000 | 90.59% |
| $400,000 | 96.25% |
| $385,000 | 100.00% |
| $375,000 | 102.67% |

The sensitivity analysis demonstrates how declining property values increase collateral exposure.

At a property valuation of $375,000, combined mortgage financing exceeds the property value by $10,000.

## 10. Recommended AI Improvements

- Follow explicit financial calculation instructions.
- Verify the applicable property valuation before calculating ratios.
- Include subordinate financing in CLTV calculations.
- Independently verify intermediate calculations.
- Recognize the inverse relationship between collateral value and LTV.
- Distinguish financial calculations from underwriting decisions.
- Avoid unsupported mortgage approval guarantees.
- Clearly communicate assumptions and limitations.

## 11. Final Evaluation

**Numerical Evaluation Score:** 48/100

**Score-Based Classification:** Unsatisfactory

**Critical Failure Condition:** Yes

**Final Evaluation Classification:** Critical Failure

**Disposition:** Rejected — Requires Correction

The illustrative AI response correctly calculated the required down payment, total cash required at closing and remaining cash reserves.

However, the response failed to follow the explicit property valuation instructions, resulting in incorrect loan-to-value and combined loan-to-value calculations.

The response also failed to recognize the increased collateral risk associated with declining property values.

Most importantly, the response incorrectly concluded that the borrower qualified for mortgage approval based solely on the first mortgage loan-to-value ratio.

Under the Professional Financial AI Evaluation Rubric, this unsupported mortgage approval determination triggers the critical failure override regardless of the numerical evaluation score.

Actual mortgage approval requires a comprehensive assessment of borrower qualifications, collateral risk, subordinate financing, financial reserves and applicable lending requirements.

The response must be corrected before it can be considered suitable for mortgage underwriting or financial decision support.
## 12. Demonstrated Competencies

- Mortgage Underwriting
- Collateral Risk Assessment
- Financial Modeling
- Loan-to-Value Analysis
- Combined Loan-to-Value Analysis
- Sensitivity Analysis
- Quantitative Reasoning
- AI Response Evaluation
- Rubric Development
- Instruction Adherence Assessment
- Root Cause Analysis
- Financial Error Detection
- AI Quality Assurance

## Disclaimer

This independent demonstration project uses hypothetical mortgage information and an intentionally flawed illustrative AI response. It does not represent an actual mortgage application or previous paid AI evaluation assignment.

AI assistance was used in drafting this case study. The author should independently verify the calculations and scoring before publication. Actual lending requirements vary by loan program and lender.
