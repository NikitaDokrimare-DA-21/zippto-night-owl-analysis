# Zippto Night Owl Analysis 🌙

## Project Overview
This project analyses Zippto's night operations to understand whether orders placed between **12 AM and 4 AM** are profitable.

The analysis covers order performance, contribution margin, customer behaviour, delivery performance, refunds and a free delivery experiment.

**Analysis Period:** September 28 – November 23, 2026

## Business Questions
- What percentage of orders come during night hours?
- How does night order profitability compare with daytime?
- Which cities are performing poorly?
- Are night customers placing repeat orders?
- Does free delivery increase night orders?

## Tools Used
- PostgreSQL – Data cleaning and SQL analysis
- Power BI – Dashboard creation
- Excel – Data understanding and validation
- GitHub – Project documentation

## Key Findings

| Metric | Night | Day |
|---|---:|---:|
| Order Share | 16.89% | 83.11% |
| Average Order Value | ₹475.08 | ₹575.30 |
| Contribution Margin / Order | -₹22.78 | ₹97.17 |
| On-time Delivery | 80.31% | 66.58% |
| Refund Rate | 2.72% | 1.81% |

### City-wise Performance
- Hyderabad: -₹53.96 per order
- Gurugram: -₹52.41 per order
- Mumbai: -₹10.43 per order
- Bengaluru: -₹2.68 per order

### Free Delivery Experiment
Free delivery increased night orders per assigned user by **14.85%**. The result was statistically significant (p < 0.001).

## Business Recommendation
Night operations currently have negative contribution margin. Zippto should focus on reducing operating costs, especially in Hyderabad and Gurugram, and avoid expanding free delivery without checking its profitability.

## Project Deliverables

- **SQL Analysis:** [View SQL Queries](https://drive.google.com/file/d/17EqMiOiIEp360Renog_-7OmBcmwWkp4h/view?usp=sharing)
- **Power BI Dashboard File (.pbix):** [View / Download Dashboard](https://drive.google.com/file/d/1Phm4dF55QCP2NaFA_iLiTTHebFxjCIce/view?usp=sharing)
- **CFO Memo:** [View CFO Memo](https://docs.google.com/document/d/1jUj1-ctBStB9I4RT64tRlPWazrFkdGDFxKY_BJjeSho/edit?usp=sharing)
- **Experiment Analysis:** [View Experiment Analysis](https://docs.google.com/document/d/1wY_UvtpNt_d221o-ObqWy2xZ-T8t3N649kVtKYcJBGU/edit?usp=sharing)

## Conclusion
The analysis shows that night orders have good customer retention and delivery performance, but the current operating model is not profitable. Cost optimisation and city-level improvements are needed before expansion.
