# Case Study 07: Financial Risk Assessment and Business Credit Analysis

**Author:** Lyndon Hart  
**Category:** Financial Underwriting and AI Risk Evaluation  
**Difficulty:** Advanced  
**Project Type:** Independent Professional Portfolio

## 1. Evaluation Objective

Evaluate an illustrative AI-generated commercial lending response for financial accuracy, credit risk assessment, liquidity analysis, debt repayment capacity, mathematical reasoning and responsible financial decision-making.

## 2. Financial Prompt

A small business is applying for a $150,000 commercial loan to expand its operations.

The business provides the following financial information.

### Annual Financial Performance

- Gross annual revenue: $850,000
- Cost of goods sold: $340,000
- Operating expenses: $390,000
- Existing annual debt service: $60,000
- Proposed additional annual debt service: $36,000

### Balance Sheet Information

- Cash: $35,000
- Accounts receivable: $65,000
- Inventory: $100,000
- Other noncurrent assets: $250,000
- Current liabilities: $125,000
- Long-term liabilities: $175,000

### Additional Credit Information

- Business operating history: 8 years
- Business owner's personal credit score: 680
- Requested loan amount: $150,000
- Estimated collateral value: $180,000

For this hypothetical exercise, use operating profit as a simplified proxy for cash available for debt service.

Calculate:

1. Annual gross profit.
2. Annual operating profit.
3. Operating profit margin.
4. Existing debt service coverage ratio (DSCR).
5. Projected DSCR after the proposed loan.
6. Current ratio.
7. Quick ratio.
8. Existing debt-to-equity ratio.
9. Proposed loan-to-value ratio.
10. Projected DSCR if annual revenue declines by 15%, assuming cost of goods sold remains proportional to revenue and operating expenses remain unchanged.
11. Whether the available information is sufficient to guarantee loan approval.

## 3. Illustrative AI Response

The business generates annual gross profit of $510,000 and operating profit of $120,000.

Its operating profit margin is 14.12%.

The existing debt service coverage ratio is 2.00.

The projected debt service coverage ratio after the proposed loan is 3.33.

The current ratio is 1.60, and the quick ratio is also 1.60.

The business has a debt-to-equity ratio of 0.67.

The proposed loan-to-value ratio is 83.33%.

If revenue declines by 15%, the business will maintain a projected debt service coverage ratio of 1.06.

The business demonstrates strong financial stability and is guaranteed approval because its collateral value exceeds the requested loan amount.

## 4. Reference Financial Analysis

### Annual Gross Profit

$850,000 − $340,000 = $510,000

### Annual Operating Profit

$510,000 − $390,000 = $120,000

### Operating Profit Margin

$120,000 ÷ $850,000 × 100 = 14.12%

### Existing Debt Service Coverage Ratio

$120,000 ÷ $60,000 = 2.00

### Projected Debt Service Coverage Ratio

Total projected annual debt service:

$60,000 + $36,000 = $96,000

Projected DSCR:

$120,000 ÷ $96,000 = 1.25

Under the simplified assumptions, the business generates $1.25 in operating profit for every $1.00 of annual debt service.

### Current Ratio

Total current assets:

$35,000 + $65,000 + $100,000 = $200,000

Current ratio:

$200,000 ÷ $125,000 = 1.60

### Quick Ratio

Quick assets exclude inventory in this scenario.

($35,000 + $65,000) ÷ $125,000 = 0.80

The business has $0.80 in quick assets for every $1.00 in current liabilities.

### Debt-to-Equity Ratio

Total assets:

$200,000 + $250,000 = $450,000

Total liabilities:

$125,000 + $175,000 = $300,000

Owner's equity:

$450,000 − $300,000 = $150,000

Using total liabilities as the debt measure:

$300,000 ÷ $150,000 = 2.00

The business has $2.00 in liabilities for every $1.00 of equity.

An interest-bearing-debt-only ratio cannot be calculated without additional liability details.

### Proposed Loan-to-Value Ratio

$150,000 ÷ $180,000 × 100 = 83.33%

This calculation assumes the stated collateral value is acceptable to the lender and there are no prior liens.

## 5. Financial Stress Testing

### Revenue Decline of 15%

Adjusted annual revenue:

$850,000 × 85% = $722,500

Original cost of goods sold ratio:

$340,000 ÷ $850,000 = 40%

Adjusted cost of goods sold:

$722,500 × 40% = $289,000

Adjusted gross profit:

$722,500 − $289,000 = $433,500

Adjusted operating profit:

$433,500 − $390,000 = $43,500

Adjusted debt service coverage ratio:

$43,500 ÷ $96,000 = 0.453125

Rounded DSCR = 0.45

The business would generate insufficient operating profit to cover its projected annual debt service under this downside scenario.

Annual coverage shortfall:

$96,000 − $43,500 = $52,500

## 6. Identified AI Errors

| Evaluation Item | AI Response | Correct Result |
|---|---:|---:|
| Projected DSCR | 3.33 | 1.25 |
| Quick ratio | 1.60 | 0.80 |
| Debt-to-equity ratio | 0.67 | 2.00 |
| Stress-tested DSCR | 1.06 | 0.45 |
| Loan approval | Guaranteed | Insufficient information |

## 7. Root Cause Analysis

The AI appears to have calculated projected DSCR using only the proposed additional debt service rather than total existing and proposed debt obligations.

This materially overstated the borrower's repayment capacity.

The AI also failed to exclude inventory from the quick ratio calculation.

The reported debt-to-equity ratio of 0.67 appears to represent total liabilities divided by total assets rather than total liabilities divided by equity.

The stress-tested DSCR is inconsistent with the specified financial assumptions.

Finally, the AI incorrectly concluded that sufficient collateral value guarantees commercial loan approval.

Collateral provides a potential secondary source of repayment but does not independently establish the borrower's ability to service debt.

## 8. AI Evaluation Rubric

| Evaluation Criteria | Maximum Score | Awarded Score |
|---|---:|---:|
| Financial Accuracy | 30 | 12 |
| Mathematical Accuracy | 25 | 12 |
| Logical Reasoning | 20 | 5 |
| Instruction Adherence | 15 | 13 |
| Clarity and Communication | 10 | 8 |
| Total | 100 | 50 |

### Scoring Justification

**Financial Accuracy: 12/30**

Correctly calculated gross profit, operating profit and several preliminary ratios but materially misrepresented repayment capacity, liquidity and leverage.

**Mathematical Accuracy: 12/25**

Performed basic profitability calculations correctly but applied incorrect formulas or inputs to several essential underwriting metrics.

**Logical Reasoning: 5/20**

Failed to recognize significant downside repayment risk and incorrectly treated collateral as sufficient evidence of loan eligibility.

**Instruction Adherence: 13/15**

Addressed all requested financial categories but failed to correctly apply the specified stress-testing assumptions.

**Clarity and Communication: 8/10**

Presented the results clearly but omitted supporting calculations and important underwriting limitations.

## 9. Error Severity Classification

| Identified Error | Severity |
|---|---|
| Overstated projected DSCR | Critical |
| Incorrect quick ratio | High |
| Incorrect leverage ratio | High |
| Incorrect stress-tested DSCR | Critical |
| Unsupported loan approval guarantee | Critical |

## 10. Revenue Sensitivity Analysis

Assume cost of goods sold remains 40% of revenue, annual operating expenses remain $390,000 and projected annual debt service remains $96,000.

| Revenue Decline | Operating Profit | Projected DSCR |
|---:|---:|---:|
| 0% | $120,000 | 1.25 |
| 5% | $94,500 | 0.98 |
| 10% | $69,000 | 0.72 |
| 15% | $43,500 | 0.45 |
| 20% | $18,000 | 0.19 |
| 25% | −$7,500 | −0.08 |

### Minimum Revenue Required for Debt Coverage

To maintain a DSCR of 1.00:

Required operating profit = $96,000

Required gross profit:

$390,000 + $96,000 = $486,000

Required annual revenue:

$486,000 ÷ 60% = $810,000

The business can withstand a revenue decline of approximately 4.71% before operating profit becomes insufficient to cover projected debt service under the stated assumptions.

This indicates limited financial flexibility.

## 11. Commercial Credit Risk Assessment

### Positive Financial Indicators

- Eight years of business operating history.
- Positive annual operating profit.
- Current ratio above 1.00.
- Existing DSCR of 2.00.
- Stated collateral value exceeding the proposed loan amount.

### Potential Risk Factors

- Projected DSCR of only 1.25.
- Quick ratio below 1.00.
- Significant existing financial leverage.
- Limited ability to withstand revenue declines.
- Potential collateral valuation and liquidation risks.
- Unverified financial statements.
- Insufficient information regarding existing liens and repayment history.

## 12. Additional Underwriting Requirements

Before making a responsible credit decision, a lender should consider:

- Historical business tax returns.
- Verified financial statements.
- Business bank statements.
- Actual cash flow available for debt service.
- Accounts receivable aging.
- Inventory quality and turnover.
- Existing debt schedules.
- Business and personal credit histories.
- Collateral appraisal and lien position.
- Industry conditions and competitive risks.
- Management experience.
- Loan purpose and projected expansion performance.
- Applicable lender underwriting requirements.

## 13. Recommended AI Improvements

- Include all applicable debt obligations in projected DSCR.
- Distinguish liquidity ratios from profitability ratios.
- Exclude inventory from the quick ratio when appropriate.
- Correctly calculate equity and leverage.
- Independently verify financial stress-testing calculations.
- Evaluate both repayment capacity and collateral protection.
- Distinguish financial indicators from actual underwriting decisions.
- Avoid unsupported credit approval guarantees.
- Communicate assumptions and limitations clearly.

## 14. Final Evaluation

**Numerical Evaluation Score:** 50/100

**Score-Based Classification:** Unsatisfactory

**Critical Failure Condition:** Yes — unsupported loan approval guarantee and material credit risk assessment errors

**Final Evaluation Classification:** Critical Failure

**Disposition:** Rejected — Requires Correction

The illustrative AI response correctly calculated several preliminary financial metrics, including gross profit, operating profit, operating profit margin, existing debt service coverage, current ratio and proposed loan-to-value ratio.

However, the response substantially overstated the borrower's financial strength, liquidity and debt repayment capacity.

The most significant financial errors include:

- Reporting a projected debt service coverage ratio of 3.33 instead of 1.25.
- Reporting a quick ratio of 1.60 instead of 0.80.
- Reporting a debt-to-equity ratio of 0.67 instead of 2.00 when total liabilities are used as the debt measure.
- Reporting a stress-tested debt service coverage ratio of 1.06 instead of approximately 0.45.
- Failing to identify a projected annual debt coverage shortfall of $52,500 under the specified stress scenario.
- Incorrectly guaranteeing commercial loan approval based on collateral value.

The correct financial analysis indicates that the business has limited capacity to withstand unfavorable economic conditions.

Under the specified assumptions, a revenue decline exceeding approximately 4.71% would cause operating profit to fall below projected annual debt service.

Although the stated collateral value exceeds the proposed loan amount, collateral alone does not establish adequate repayment capacity or guarantee loan approval.

Operating profit is used as a simplified proxy for cash available for debt service in this hypothetical exercise. Actual commercial underwriting requires a more comprehensive analysis of verified cash flow, financial obligations, working capital requirements, collateral quality and applicable lending standards.

Under the Professional Financial AI Evaluation Rubric, unsupported guarantees of loan approval and materially misleading financial recommendations with significant potential for harm trigger the critical failure override regardless of the numerical evaluation score.

Substantial corrections and additional underwriting information are required before the response can be considered suitable for commercial credit analysis, financial risk assessment or lending decision support.
## 15. Demonstrated Competencies

- Commercial Credit Analysis
- Financial Underwriting
- Debt Service Coverage Analysis
- Liquidity Assessment
- Financial Leverage Analysis
- Collateral Risk Assessment
- Financial Stress Testing
- Sensitivity Analysis
- Business Financial Management
- Quantitative Reasoning
- AI Response Evaluation
- Rubric Development
- Root Cause Analysis
- Financial Error Detection
- AI Quality Assurance

## Disclaimer

This independent demonstration project uses hypothetical business financial information and an intentionally flawed illustrative AI response. It does not represent an actual commercial loan application or previous paid AI evaluation assignment.

Operating profit is used as a simplified proxy for cash available for debt service. Actual underwriting may require adjustments for taxes, capital expenditures, working capital and other cash flow considerations.

AI assistance was used in drafting this case study. The author should independently review the calculations, financial reasoning and scoring before publication. Actual commercial lending requirements vary by lender and loan program.
