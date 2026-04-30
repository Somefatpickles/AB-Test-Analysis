# A/B Test Analysis

## Overview

This project analyzes the results of an A/B test to determine whether a new variant of an e-commerce company's webpage should be deployed.

The goal is to apply statistical methods to evaluate whether observed differences between groups are meaningful or likely due to random variation, and to provide a clear recommendation based on the results.

---

## Business Question

**Does the treatment group perform significantly better than the control group in terms of conversion rate)?**

This analysis helps inform whether the proposed change should be adopted, further tested, or rejected.

---

## Dataset

The dataset includes user-level experiment data with the following key fields:

* Group assignment (Control vs Treatment)
* Conversion outcome (binary or metric-based)
* User-level observations from the experiment

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* SciPy / statistical testing libraries
* Jupyter Notebook

---

## Methodology

The analysis follows a structured experimental evaluation approach:

1. **Data Cleaning & Validation**

   * Checked for missing or inconsistent values
   * Verified group balance

2. **Exploratory Data Analysis (EDA)**

   * Group-level summaries
   * Conversion rate comparisons

3. **Statistical Testing**

   * Hypothesis formulation:

     * H₀: No difference between groups
     * H₁: Significant difference exists
   * Applied appropriate significance testing (e.g., z-test or t-test depending on metric type)
   * Evaluated p-values and confidence intervals

4. **Result Interpretation**

   * Assessed statistical significance
   * Evaluated practical significance (business relevance)

---

## Key Findings

* Conversion rates between groups were compared to determine directional impact.
* Statistical testing was used to evaluate whether observed differences were significant.
* Final conclusions were based on both statistical evidence and practical relevance.

*(See notebook for full calculations and outputs.)*

---

## Conclusion

This analysis demonstrates how controlled experiments and statistical testing can be used to guide product and business decisions. The results provide a data-driven recommendation on whether the proposed change should be implemented.

---

## Project Structure

```
AB-Test-Analysis/
│
├── Analyze AB Test Results.ipynb
├── README.md
├── ab_data.csv
```

---

## Future Improvements

* Extend analysis to include segmentation (e.g., user cohorts)
* Incorporate Bayesian A/B testing for probabilistic interpretation
* Automate reporting pipeline for repeated experiments
* Add visualization dashboard for stakeholders

---
