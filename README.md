# Subscription-Customer-Churn-Revenue-Prediction
The business wants to identify customers likely to cancel within the next 30 days and estimate the revenue expected next month. The retention team can use churn-risk scores to prioritise customer outreach, service recovery or suitable retention offers.
- Churn: classification; target churn_next_30d; horizon is the next 30 days.
- Revenue: regression; target next_month_revenue_inr; horizon is the next month.
- Supervised learning learns from labelled examples (here, churn and revenue). Unsupervised learning finds patterns without target labels (for example, grouping customers by usage, tenure and spending).
- Baselines: predict the majority churn class from training data; predict the training-set mean for revenue.

Classification: Predicts a category or class. Here, 0 means the customer does not churn and 1 means the customer churns.

Regression: Predicts a continuous numerical value. Here, the model estimates next-month revenue in INR.
