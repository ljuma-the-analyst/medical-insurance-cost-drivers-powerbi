# Medical Insurance Cost Drivers & Risk Segmentation

Interactive Power BI dashboard analyzing medical insurance cost drivers, risk segmentation (smoking & BMI), and regional claim trends.

![Medical Insurance Cost Drivers & Risk Segmentation Dashboard](dashboard_preview.png)

## Project Overview
Medical Insurance Cost Drivers & Risk Segmentation is an interactive Power BI dashboard analyzing how smoking status, body mass index (BMI), age, and geography shape individual medical insurance charges. Built on a 16:9 canvas with dynamic slicers (`smoker`, `Age Band`, and `region`), it moves beyond overall averages to isolate the specific risk profiles driving total portfolio claims.

## Objectives & Aims
* Identify the primary demographic and behavioral drivers behind billed medical insurance charges.
* Segment policyholders into actionable risk tiers using smoking status and BMI thresholds.
* Compare regional and age-band claim patterns to support underwriting and broking reviews.

## Ethical Considerations
* Analysis uses aggregated/de-identified policyholder records with no personally identifiable health information (PHI) exposed in the repository.
* Risk segments are intended for actuarial and cost-driver interpretation rather than discriminatory exclusion.

## Key Findings
* Smoking status combined with elevated BMI (`>= 30`) creates the sharpest upward shift in average and total charges.
* Lifecycle progression across `Age Band` (`0–29`, `30–44`, `45–59`, `60+`) compounds baseline cost exposure.
* Regional variation is visible across `region` slices and map bubbles, warranting localized provider and benefit checks.

## Recommendations
* Target preventive wellness and smoking-cessation programs toward high-BMI smoker cohorts.
* Review benefit design, deductibles, and network tiers for segments showing disproportionate claim share.
* Pair descriptive Power BI monitoring with renewal and utilization reviews ahead of scheme pricing cycles.

## Tools & Methodology
* **BI & Visualization:** Microsoft Power BI Desktop (16:9 canvas layout, KPI cards, clustered column chart with conditional gradient formatting, multi-series line chart, Bing Maps bubble visuals, and interactive slicers).
* **Data Modeling & DAX:**
  * Calculated columns for lifecycle grouping (`Age Band`: `0–29`, `30–44`, `45–59`, `60+`) and combined risk segmentation (`Risk Segment` based on smoking status and a BMI threshold of `30`).
  * Measures for portfolio totals and averages (`Total Charges`, `Avg Charges`), high-risk subgroup cost (`Obese Smoker Avg Charges`), and cost share (`Obese Smoker % of Charges`).
* **Dataset:** Medical cost dataset covering policyholder demographics (`age`, `sex`, `bmi`, `children`, `smoker`, `region`) and billed medical charges.
  * Data access: [Source workbook](https://1drv.ms/x/c/e68053963b8bf089/IQD910AjAVJpRIZe_OAI6nJZAVNVZHAzeOKdYEA94hQtPEE?e=HQtaau)

## How to View
* **Quick preview:** View the embedded `dashboard_preview.png` above.
* **Interactive file:** Download `Medical Insurance Cost Drivers and Risk Segmentation.pbix` from this repository and open it in Power BI Desktop.
