\# MLB Pitcher Durability and Contract Risk Assessment

\#\# Project Overview

This project uses historical MLB starting pitcher data to evaluate the durability risk associated with a potential multi-year contract extension for Marcus Steele, a fictional composite pitcher. The analysis establishes historical availability rates among pitchers with comparable ages and workload histories. The objective is to demonstrate how historical performance data, statistical comparisons, and sensitivity analysis can inform contract negotiations and financial risk management in professional sports.

\#\# Files in this folder

\- Pitcher\_Risk\_Analysis.xlsx — Excel workbook containing historical workload data, comparison cohorts, availability calculations, sensitivity analysis, and validation checks.  
\- Pitcher\_Risk\_Decision\_Memo.pdf — Analytical report summarizing historical availability rates, analytical limitations, risk assessment, and contract recommendations.  
\- README.md — Project documentation explaining the methodology, data sources, calculations, and reproducibility instructions.

\#\# How to Reproduce

The subject pitcher's workload history was provided by the instructor and  
represents a fictional composite pitcher rather than an actual MLB player.  
The comparable pitcher dataset was sourced from the Lahman baseball  
database, specifically the Pitching and People tables, accessed on August  
25, 2026\. The provided dataset contains 3,460 historical starting  
pitcher-seasons. The original dataset was restricted to pitchers between  
the ages of 22 and 40 who recorded at least 20 starts in the observed  
season.  
Observations from 2019 were excluded from the analysis because the  
shortened 2020 MLB season would distort next-season availability rates.

The analysis was completed in Microsoft Excel using the following steps:

1\. Import the subject pitcher history and comparable pitcher datasets  
into the Excel workbook.  
2\. Define availability as recording at least 28 starts in the following  
season.  
3\. Exclude 2019 observations and classify pitchers who did not appear  
in MLB the following season as unavailable.  
4\. Construct three comparison cohorts using age, current-season  
innings, and prior-season workload.  
5\. Calculate the sample size and number of available pitcher-seasons  
within each cohort.  
6\. Calculate availability rates by dividing the number of available  
pitcher-seasons by the total sample size of each cohort.  
7\. Conduct a sensitivity analysis using alternative availability  
thresholds of 25 and 30 starts.  
8\. Review the validation checks to confirm the consistency of the  
cohort calculations and reported results.

\#\# Availability Definition

Availability was defined as making at least 28 starts in the following  
season. This threshold was selected because it represents maintaining a  
substantial role in a starting rotation while allowing for occasional  
missed starts. Availability is used as a measure of participation rather  
than a direct measure of health or injury.

\#\# Comparison Cohorts

Three comparison cohorts were constructed to evaluate pitchers with  
increasingly similar characteristics to Marcus Steele.  
\- Age Matched: Ages 29–33; sample size 1,052; availability rate  
50.19%.  
\- Age and Workload Matched: Ages 29–33 and 198–238 current-season  
innings; sample size 351; availability rate 64.96%.  
\- Sustained Workload: Cohort 2 criteria and at least 190 prior-season  
innings; sample size 222; availability rate 65.77%.  
The sustained workload cohort was considered the most relevant comparison  
because it accounts for both Steele's age and his ability to maintain  
heavy workloads across consecutive seasons.

\#\# Sensitivity Analysis

The sensitivity analysis evaluated how changing the availability threshold  
affected the historical rates.

Comparison Cohort             25+ Starts  28+ Starts  30+ Starts  
Age Matched                     59.22%      50.19%      42.87%  
Age and Workload Matched        72.65%      64.96%      58.40%  
Sustained Workload              73.87%      65.77%      58.11%

Although the reported availability rates decreased as the threshold  
increased, both workload-matched cohorts consistently demonstrated higher  
availability than the broader age-matched population. This indicates that  
the overall conclusion remained consistent across the alternative  
availability definitions.

\#\# Analytical Limitations

The dataset is subject to survivorship bias because it only includes  
pitchers who recorded at least 20 starts in the observed season.  
Additionally, pitchers who sustained heavier workloads may have already  
demonstrated greater durability.

The analysis cannot distinguish between reduced availability resulting  
from injury, retirement, declining performance, demotion, or  
organizational decisions. It also does not incorporate individual medical  
history or evaluate cumulative durability risk across multiple contract  
years. Therefore, the results should be interpreted as historical base  
rates rather than individual injury predictions.

\#\# Data Sources and Requirements

- subject\_pitcher\_history.xlsx — Educational dataset containing the six-season workload history of Marcus Steele, a fictional composite pitcher.  
- pitcher\_comparable\_seasons.xlsx — Historical dataset containing 3,460 MLB starting pitcher-seasons and subsequent-season workload information, derived from the Pitching and People tables of the Lahman baseball database.  
- Lahman Baseball Database — Original source of historical MLB player statistics, accessed August 25, 2026\.

The datasets used in this analysis were supplied for educational purposes. Redistribution permissions for the course-provided datasets have not been confirmed. Any publicly distributed analytical files must comply with the original data providers' licensing requirements. The methodology, cohort definitions, calculations, and validation procedures are documented to support transparency and reproducibility.

\#\# AI use

Substantive use:  
\> ChatGPT was used to assist with developing the analytical methodology,  
constructing the Excel workbook and formulas, interpreting the results,  
and drafting and revising the decision memo and README. The analytical  
results were independently recalculated from the provided datasets and  
compared with the workbook outputs. Formula-driven calculations and  
validation checks were included in the workbook to support transparency  
and reproducibility.

