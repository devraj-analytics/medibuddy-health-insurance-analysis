# MediBuddy Health Insurance Claim Analysis & Cost Prediction

## Project Overview
An end-to-end data analytics and machine learning project analyzing **1,338 unique health insurance policies** for MediBuddy. The analysis merges pre-policy health checkup records (`age`, `bmi`) with policyholder demographics (`sex`, `children`, `smoker`, `region`) to answer eight underwriting and wellness strategy questions, build an interactive Power BI dashboard, and train a tuned regression model to predict claim charges in INR.

## Business Questions & Key Findings
1. **Gender Impact:** Gender is not a constraint for policy extension (`50.5%` male vs. `49.5%` female; modest ~11% mean difference driven mainly by higher male smoking rates).
2. **Average Spend per Policy:** Mean claim is **₹13,270.42** (`SD = ₹12,110.01`), while the median claim is **₹9,382.03** due to right-skewed high-cost claims.
3. **Geographic Location:** Separate regional policy lines are unnecessary; Southeast's higher average (**₹14,735**) stems from higher smoker concentration (`25.0%`) and higher average BMI (`33.36`).
4. **Number of Dependents:** Weak direct correlation with claim charges (`r = 0.068`).
5. **BMI & Smoking Interaction:** Non-smokers maintain moderate claims across all BMI tiers (`~₹7,500–₹9,000`), whereas obese smokers (`BMI >= 30`) surge to **~₹41,558** on average.
6. **Smoker vs. Non-Smoker:** Smokers represent **20.5%** of policyholders but drive **49.5%** of total payout (**₹32,050** mean vs. **₹8,434** for non-smokers—a **3.8x** multiplier).
7. **Age Trend:** Age acts as a steady linear cost escalator (`r = 0.299`, adding ~₹257/year) across three distinct risk bands.
8. **Wellness Discount Strategy:** Offer **5%–10% onboarding/renewal discounts** to healthy-BMI non-smokers (`BMI 18.5–24.9`) and **milestone-based wellness rebates** for smoking cessation and weight management.

## Power BI Dashboard
### Page 1: Claim Cost Drivers & Policy Overview
![Dashboard Page 1](images/dashboard_page1_overview.png)

### Page 2: BMI Risk Tiers & Wellness Discount Strategy
![Dashboard Page 2](images/dashboard_page2_bmi_risk.png)

## Machine Learning Model Summary
* **Data Prep & Feature Engineering:** Deduplicated and inner-joined source tables on `Policy no.`, engineered `is_obese` (`BMI >= 30`) and `smoker × obese` interaction features, and scaled numeric inputs.
* **Validation & Tuning:** Evaluated Ridge Regression, Random Forest, and Gradient Boosting using 5-fold cross-validation and `GridSearchCV`.
* **Best Model (Tuned Gradient Boosting Regressor):**
  * **Test $R^2$:** `0.883`
  * **Test RMSE:** `₹4,264`
  * **Test MAE:** `₹2,415`

## Tools & Technologies
* **Python:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
* **Business Intelligence:** Power BI Desktop, DAX, Power Query