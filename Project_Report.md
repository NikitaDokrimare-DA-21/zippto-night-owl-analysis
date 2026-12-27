# Zippto Night Owl – Project Analysis Report

## 1. Project Overview
This project analyses Zippto's midnight-to-4 AM order performance to understand customer behaviour, delivery performance, and profitability.

**Analysis Period:** September 28 – November 23, 2026  
**Night Order Definition:** 12:00 AM – 3:59 AM IST  
**Tools:** PostgreSQL, SQL, Power BI

## 2. Data Cleaning and Quality Checks
- Removed 3,702 duplicate order rows.
- Standardised city names.
- Converted UTC timestamps into IST.
- Excluded test orders from business analysis.
- Analysed delivered orders and linked refund records to original orders.

## 3. Business Questions – Key Findings

| Metric | Result |
|---|---:|
| Night orders | 29,343 |
| Total eligible orders | 173,726 |
| Night order share | 16.89% |
| Night AOV | ₹475.08 |
| Day AOV | ₹575.30 |
| Night contribution margin/order | -₹22.78 |
| Day contribution margin/order | ₹97.17 |
| Night repeat customer rate | 85.72% |
| Night on-time delivery rate | 80.31% |
| Day on-time delivery rate | 66.58% |
| Night refund rate | 2.72% |
| Day refund rate | 1.81% |

### City-wise Night Contribution Margin per Order

| City | CM per Order |
|---|---:|
| Hyderabad | -₹53.96 |
| Gurugram | -₹52.41 |
| Mumbai | -₹10.43 |
| Bengaluru | -₹2.68 |

## 4. Experiment Analysis

The free-delivery experiment showed:

- Control: 0.6501 night orders per assigned user.
- Free Delivery: 0.7467 night orders per assigned user.
- Relative lift: +14.85%.
- Statistical significance: p < 0.001.
- Approximate 95% confidence interval for the difference: 0.0670 to 0.1262 orders per assigned user.

The experiment indicates a statistically significant increase in night orders. However, increased orders do not automatically mean higher profitability.

## 5. Business Recommendations

1. Avoid expanding free delivery across all night orders until its impact on contribution margin is evaluated.
2. Review rider and store operating costs in Hyderabad and Gurugram.
3. Focus on improving profitability in Bengaluru, which has the smallest loss per order.
4. Monitor night refund rate and contribution margin regularly.
5. Run smaller city-level experiments before making large-scale changes.

## 6. Deliverables

- **SQL Analysis:** https://drive.google.com/file/d/17EqMiOiIEp360Renog_-7OmBcmwWkp4h/view?usp=sharing
- **Power BI Dashboard:**  https://pbixtohtml.varnitsingh.com/d/et4id35xiy
- **CFO Memo: ** https://docs.google.com/document/d/1jUj1-ctBStB9I4RT64tRlPWazrFkdGDFxKY_BJjeSho/edit?usp=sharing

## 7. Conclusion

Night orders contribute 16.89% of eligible orders and have a strong repeat customer rate. However, night operations currently generate a negative contribution margin of ₹22.78 per order. The business should focus on improving unit economics before expanding night-time promotions.
