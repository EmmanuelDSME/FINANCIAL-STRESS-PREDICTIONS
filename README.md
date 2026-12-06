# FINANCIAL-STRESS-PREDICTIONS
📊 Dataset Description (data_dictionary.csv)

​The dataset captures customer-level snapshots across four primary feature groups:

​Identifier:

​ID: Unique customer snapshot identifier (ID_XXXXXXXXXX

​Customer Profile & Activity:

​Demographics & Tier: age, gender, region (e.g., Central Zone), smartphone ownership flag, segment (e.g., MVC), earning_pattern (e.g., Monthly Earner).

​Engagement: arpu (Average Revenue Per User) and x_90_d_activity_rate (proportion of active days in the past 90 days).

​6-Month Transaction Behavior (m1_ to m6_):

Tracked across 7 distinct transaction channels—paybill, merchantpay, transfer_from_bank, mm_send (P2P sent), received (P2P received), deposit (cash-in), and withdraw (cash-out)—each summarized monthly by:

​*_volume: Transaction count

​*_total_value: Cumulative monetary value

​*_highest_amount: Maximum single transaction value

​Counterparty diversity: *_companies, *_merchants, *_banks, *_recipients, *_senders, *_agents

​Account Balances (m1_ to m6_):

​m1_daily_avg_bal through m6_daily_avg_bal: Average daily mobile money balance across the 6-month window.

​Target Variable:

​liquidity_stress_next_30d: Binary label (1 = customer experiences liquidity stress in the next 30 days, 0 = no liquidity stress).

​🛠️ Machine Learning Workflow

​Exploratory Data Analysis (EDA): Examine class balance of liquidity_stress_next_30d, balance depletion curves from M6 to M1, and behavioral differences across earning_pattern and segment.

​Data Cleaning & Preprocessing: Impute missing behavioral/counterparty values, handle skewed monetary distributions, and encode categorical profile variables.

​Temporal & Behavioral Feature Engineering:

​Balance Trajectories: Month-over-month balance changes (m1_daily_avg_bal - m2_daily_avg_bal), 6-month balance volatility, and drawdown ratios.

​Cash Flow Netting: Net inflows (received + deposit + transfer_from_bank) vs. outflows (paybill + merchantpay + mm_send + withdraw) per month.

​Recency vs. Historical Ratios: Compare M1 spending/withdrawal velocity against the M2–M6 rolling average to detect sudden liquidity crunches.

​Model Development & Optimization: Benchmark tree-based and linear classifiers (Logistic Regression, LightGBM, XGBoost, CatBoost) with cross-validation and threshold tuning.

​Evaluation & Interpretation: Assess performance using ROC-AUC, PR-AUC, F1-Score, and Log-Loss, utilizing feature importance/SHAP plots to surface key early-warning indicators of liquidity stress.

​🚀 Expected Deliverables

​Well-documented Jupyter Notebook detailing EDA, feature engineering, modeling, and validation.

​Visualizations illustrating balance erosion and transaction shifts preceding liquidity stress.

​Model comparison benchmarks and justification of the chosen architecture.

​Summary of key behavioral insights and business recommendations.

