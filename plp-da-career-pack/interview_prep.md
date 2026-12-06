# Data Analyst Interview Preparation

## Part 1: Five Technical Questions

### 1. Explain a `LEFT JOIN` and when you would use it over an `INNER JOIN`.
A `LEFT JOIN` returns **all rows from the left table** and matching rows from the right table; where there is no match on the right, columns from the right table return `NULL`. An `INNER JOIN` only keeps rows that match in **both** tables. I use a `LEFT JOIN` when I must preserve the full population from the left table—for example, listing all registered users or branches alongside their transaction totals so inactive users or zero-sales branches are not accidentally dropped (often pairing `LEFT JOIN` with `WHERE right_table.id IS NULL` to find non-converting or inactive records).

### 2. How do you handle missing data in an analytics dataset?
First, I audit whether missingness is random or structural and inspect its share of rows. Depending on context:
* If a key identifier or critical metric is missing in a tiny fraction of rows and cannot be reliably inferred, I drop those rows and log the count in a cleaning log.
* For categorical fields like region or county, I standardise formatting and impute explicit labels (such as `"Unknown"`) when appropriate rather than silently distorting counts.
* For skewed numeric distributions (like transaction amounts or income), I prefer the **median** over the mean if imputing, and always document every cleaning decision so results stay reproducible.

### 3. When do you report the median instead of the mean?
I report the **median** whenever a distribution is **skewed or contains extreme outliers**—such as transaction values, order amounts, or user spend in mobile-money data, where a small number of high-value transactions pull the arithmetic mean upward. The median shows the middle (`50th` percentile) experience of a typical user or transaction, while reporting both mean and median (or IQR) together gives stakeholders a fuller picture.

### 4. What does a p-value mean in A/B testing or hypothesis testing?
A **p-value** is the probability of observing a difference at least as extreme as the sample result **assuming the null hypothesis ($H_0$) of no true effect is true**. A small p-value (for example, $p < 0.05$) means the result is unlikely to be pure random noise under $H_0$, so we reject $H_0$ and call it **statistically significant**. It does **not** prove $H_1$ with 100% certainty, nor does it measure practical business size on its own—so I always pair p-values with conversion rates, lift, and confidence intervals.

### 5. How would you investigate a sudden drop in sales or transaction volume?
1. **Check data & tracking first:** Confirm there is no ETL/pipeline failure, duplicate filtering bug, missing date partition, or broken event/payment gateway logging.
2. **Segment the drop:** Slice metrics by time (hourly/daily), region/county, product/category, acquisition channel, and customer cohort to see if the drop is isolated or broad.
3. **Isolate funnel & external factors:** Check traffic vs. conversion rate vs. average order/transaction value, and check for promotions ending, price/fee changes, payment outages, or seasonality.
4. **Quantify & propose action:** Summarize root cause, estimated revenue/volume impact, and immediate mitigation steps.

---

## Part 2: Two Behavioural Questions (STAR Method)

### 1. Tell me about a time you had to clean messy data or catch a data quality issue before sharing results.
* **Situation:** While building a fintech growth dataset across users and transactions, raw records contained duplicate IDs, inconsistent formatting, invalid non-positive amounts, and transactions dated earlier than a user's signup date.
* **Task:** As the analyst preparing the dataset for downstream SQL queries, KPIs, and retention analysis, I needed to audit quality systematically and prevent impossible or duplicate records from skewing growth metrics.
* **Action:** I built a reusable Python cleaning function (`clean_pesapap_tables`) that deduplicated primary keys, standardised text fields, removed invalid amounts and orphan/pre-signup records, loaded clean tables into SQLite, and returned a structured cleaning log detailing every row removed or adjusted.
* **Result:** Downstream SQL queries, RFM segments, cohort tables, and KPIs ran on a clean, auditable ledger with full traceability of every data-cleaning decision.

### 2. Describe a project where you had to turn data analysis into a clear recommendation for a stakeholder.
* **Situation:** For the PesaPap growth analytics capstone, leadership needed to evaluate mobile-money performance, retention, and an onboarding experiment (Control Group A vs. Simplified Onboarding Group B) to decide on next steps.
* **Task:** My goal was to combine SQL exploration, cohort/RFM analysis, and statistical testing into a clear recommendation that a non-technical stakeholder could act on quickly.
* **Action:** I ran a chi-square test and 95% confidence interval on the experiment groups alongside SQL and cohort retention checks, then translated the findings into a structured executive summary, Excel summary table, visual report, and presentation deck highlighting both expected lift and limitations.
* **Result:** The analysis provided a clear, evidence-backed recommendation on rolling out the simplified onboarding flow while monitoring post-launch retention, supported by transparent caveats on time horizon and data cutoffs.