# bgc_mdshoaibsiddiquei_spssproject
# Bank Loan Default Prediction and Borrower Segmentation

## Overview
This project predicts bank loan default risk and segments borrowers using **IBM SPSS Modeler**. By combining applicant profiles, payment histories, and account event logs across **600 unique loans**, it identifies high-risk borrowers early and groups customers into actionable risk segments.

## Problem Statement
Financial institutions often detect loan defaults only after missed payments accumulate, leading to higher credit losses and late recovery actions. Bringing together borrower demographics, repayment delays, and account alerts into a unified predictive workflow allows lenders to spot high-risk loans early and take proactive action.

## Objective
* Integrate and clean raw borrower, payment, and account event datasets into a single loan-level analytical dataset.
* Engineer domain-specific risk indicators (`Loan_to_Income`, `Delinquency_Score`, and `High_Risk_Flag`).
* Train and evaluate **CHAID** and **Neural Network** models to classify default risk and score current active loans.
* Segment borrowers into distinct behavioral groups using **K-Means** and **TwoStep** clustering.

## Datasets & Nodes Used
* **Datasets:** `loan_applicants.csv`, `loan_payments.csv`, `loan_payments_part2.csv`, `loan_events.csv`
* **Data Preparation & Integration Nodes:** Var. File, Data Audit, Distinct, Reclassify, Append, Aggregate, SetToFlag, Merge, Filter, Filler, Type
* **Feature Engineering & Exploration Nodes:** Derive (Formula, Conditional, Flag), Select, Table, Distribution, Histogram
* **Modeling & Evaluation Nodes:** CHAID, Neural Network, Analysis, K-Means, TwoStep

## Project Structure
```text
bgc_mdshoaibsiddiquei_spssproject/
├── loan_default_prediction.str
├── Loan_Default_Prediction_Problem_Statement.pdf
├── loan_default_prediction_step_by_step_documentation.pdf
├── loan_applicants.csv
├── loan_payments.csv
├── loan_payments_part2.csv
├── loan_events.csv
└── README.md
```
## Conclusion
The CHAID decision tree achieved 70.0% accuracy (outperforming the Neural Network baseline at 58.1%), identifying Loan_to_Income, credit_score, and event_type_Late_Notice as the primary drivers of default risk, while TwoStep and K-Means clustering organized the 600 borrowers into clear risk segments for portfolio management.

## Team Members
* **Md Shoaib Siddiquei** – BBA General, Bhawanipur Global Campus
* **Byapreeta Saha** – BBA General, Bhawanipur Global Campus
