# Customer Churn Segmentation & Prioritization Model (Task 04)

## Recommendation Memo

### 1. Objective
Move from descriptive churn reporting to an explainable customer segmentation and rule-based churn-risk prioritization model so retention outreach targets the highest-risk accounts first.

### 2. Behavioral & Account Features Used
- **Tenure (`TenureMonths`)**: Captures early-life drop-off risk vs. long-term loyalty.
- **Support Friction (`SupportTickets`)**: Flags recurring service issues that drive dissatisfaction.
- **Billing & Contract Commitment (`MonthlyCharges`, `TotalCharges`, `ContractType`)**: Highlights price sensitivity and lower switching friction (such as month-to-month plans).

### 3. Customer Segments Summary (`segment_summary.csv`)
| Segment | Customers | Avg Risk Score | Max Risk Score | Avg Tenure (Months) |
| :--- | :---: | :---: | :---: | :---: |
| **New & High-Friction** | 4 | 82.50 | 90 | 3.75 |
| **Support-Struggling** | 3 | 61.67 | 75 | 11.33 |
| **Steady Core** | 3 | 36.67 | 40 | 18.33 |
| **Loyal High-Value** | 5 | 18.00 | 30 | 35.60 |

- **Risk Tier Distribution**: **6 High Risk** (60–100), **5 Medium Risk** (30–59), **4 Low Risk** (0–29).

### 4. Rule-Based Churn Risk Score (0–100) & Edge-Case Validation
- **Scoring Rules (capped at 100)**:
  - **Tenure**: `<= 3` months (+35 pts), `4–12` months (+20 pts), `13–24` months (+10 pts).
  - **Support Tickets**: `>= 4` tickets (+35 pts), `2–3` tickets (+20 pts), `1` ticket (+10 pts).
  - **Contract Type**: Month-to-month (+20 pts), One-year (+10 pts).
  - **Billing**: Top-quartile `MonthlyCharges` (+10 pts).
- **Edge Cases Checked**:
  - `0` rows with zero or negative `TenureMonths`
  - `0` rows with zero or negative `TotalCharges`
  - `5` rows with high support ticket volume (`>= 4` tickets)
  - `0` risk scores outside the valid `[0, 100]` range

### 5. Prioritized Recommendations
1. **Immediate Onboarding & Ticket Escalation for `New & High-Friction` (Avg Risk: 82.50)**: Assign priority support resolution within 24 hours and conduct a 30/60/90-day check-in for customers with short tenure and multiple tickets.
2. **Proactive Root-Cause Fix & Retention Offer for `Support-Struggling` (Avg Risk: 61.67)**: Audit repeat ticket drivers (`>= 4` tickets) and offer targeted account credits or plan guidance before renewal/cancellation.
3. **Contract & Habit Reinforcement for `Steady Core` & `Loyal High-Value`**: Encourage longer-term commitments where appropriate and protect high-tenure accounts with uninterrupted service quality.

### 6. Repository Contents
- `Untitled1.ipynb` — Google Colab notebook containing segmentation, churn-risk scoring, edge-case validation, and CSV export.
- `segment_summary.csv` — Aggregated segment metrics table.
- `customer_churn_sample (5).csv` — Input customer churn dataset used for analysis.
-
