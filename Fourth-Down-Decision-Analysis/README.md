\# NFL Fourth-Down Decision Analysis 

\#\# Project Overview 

This project uses NFL play-by-play data from the 2022 through 2025 seasons to evaluate fourth-down decisions and develop a data-driven coaching decision chart. The analysis compares the expected value of going for it, attempting a field goal, and punting across different field positions and yards-to-gain scenarios. The objective is to provide a practical decision-support tool for coaches while estimating the potential competitive impact of conservative fourth-down strategies. 

\#\# Files in this folder 

\- Fourth\_Down\_Analysis.xlsx — Analytical workbook containing calculations, expected-value comparisons, revised chart 

recommendations, validation checks, and estimated legacy-policy cost.

- Fourth\_Down\_Decision\_Chart.pdf — Provisional coaching decision chart based on expected-points modeling.   
  \- Fourth\_Down\_Decision\_Memo.pdf — Written summary of the revised chart, methodology, recommendations, and estimated seasonal impact.   
  \- README.md — Documentation explaining the data, methodology, calculations, assumptions, and limitations. 

\#\# How to reproduce 

The analysis was completed using Microsoft Excel. 

\- The analysis began with the provided NFL play-by-play dataset covering the 2022 through 2025 seasons, including regular-season and playoff games. The data originated from nflverse and contained information about field position, yards to gain, play outcomes, expected points, and win probability. 

\- First, fourth-down plays were identified and separated into three categories: offensive plays where the team went for it, field-goal attempts, and punts. 

\- Next, conversion rates were calculated by grouping fourth-down attempts into six yards-to-gain categories: 1, 2, 3–4, 5–6, 7–10, and 11 or more yards. Field-goal make rates were estimated using  
kick-distance groupings, while punt values were estimated using observed expected-point outcomes. 

\- The model then calculated the expected points associated with each of the three fourth-down options. The basic calculations were: \- GO Expected Value 

\- EV(GO) \= P(Convert) × EP(Success) \+ P(Fail) × EP(Failure) \- Field Goal Expected Value 

\- EV(FG) \= P(Make) × EP(Made FG) \+ P(Miss) × EP(Missed FG) \- Punt Expected Value 

\- EV(PUNT) \= Estimated EP after the punt, using observed punt outcomes. 

\- For each combination of field position and yards to gain, the model selected the option with the highest estimated expected points. These recommendations were organized into a chart that the coaching staff could consult during games. 

\- The Excel workbook contains the formula-linked calculations, supporting inputs, and comparison tables needed to inspect the results. 

\#\# Objective and Modeling Assumptions 

Expected points were selected as the primary optimization objective because they allow different fourth-down decisions to be compared on a consistent scale. 

The model uses 11 field-position categories and six yards-to-gain categories, creating 66 decision states. 

To address limited observations, fourth-down conversion probabilities were adjusted toward broader distance-based conversion rates using a 40-observation smoothing weight. Field-goal probabilities were smoothed across neighboring kick-distance groups using a 30-observation weight. Expected-point outcomes were also adjusted toward nearby field-position results using a 25-observation weight. 

These adjustments were intended to reduce the effect of small samples and prevent unusual observations from dominating the recommendations. 

Field-goal attempts beyond an estimated 65-yard kicking distance were excluded from the model's available decisions. 

\#\# Validation and Sample Sizes 

Several checks were conducted to evaluate the reliability of the model.  
The analysis reviewed the number of observations supporting conversion rates and expected-value recommendations, confirmed that the chart covered the intended field-position categories, and examined decisions where the difference between the best and second-best option was relatively small. 

Recommendations with an expected-value difference below 0.25 expected points were identified as potentially sensitive to modeling assumptions. 

Some deep-territory situations had very few observed attempts. A conservative safeguard was applied when the original model recommended going for it deep in the team's own territory but fewer than 30 local attempts supported the recommendation. 

The original model's recommendation was preserved separately so that these adjustments could be reviewed. 

Sample sizes for individual decisions are available in the EV Comparison worksheet, and additional validation information is documented in the Validation Audit worksheet. 

\#\# Legacy Chart Cost Estimate 

The potential cost of the legacy decision-making approach was estimated by comparing expected-point outcomes under the revised chart with those under a simplified approximation of the legacy policy. 

The analysis weighted each decision difference by the historical frequency of the corresponding fourth-down situation. It then converted the accumulated expected-point difference into an annual figure for a hypothetical franchise. 

An empirical relationship between expected-points added and win-probability added was estimated using 8,002 eligible observations. The resulting coefficient was approximately 0.0267 win-probability units per expected point. 

The preliminary calculation indicated approximately 44.20 additional expected points per franchise-season before uncertainty adjustments. Applying realization factors of 25% and 75% produced an estimated range of approximately 0.30 to 0.89 expected wins per season. 

These realization factors are scenario assumptions rather than statistically estimated confidence limits. 

The estimate should not be interpreted as the verified cost of the actual legacy chart because the comparison uses a simplified policy  
approximation. It also assumes that historical league-wide outcomes provide a reasonable representation of potential future decisions. 

\#\# Limitations 

The analysis has several limitations. 

First, historical fourth-down decisions are not randomly assigned. Teams may be more likely to go for it under certain conditions, meaning observed outcomes may reflect team strength, game situations, or coaching decisions rather than the effect of the fourth-down choice alone. 

Second, the model primarily optimizes expected points rather than game-specific win probability. This can affect recommendations late in games when the score and remaining time become especially important. 

Third, some decision states have limited observations, requiring smoothing and conservative adjustments. 

Fourth, the model does not fully account for individual team personnel, kicking ability, opponent strength, weather conditions, or injuries. 

Finally, the legacy-cost calculation is based on an approximate baseline and an empirical relationship between expected points and win probability. It does not establish a causal estimate of wins lost under the actual historical chart. 

\#\# Data Sources and Requirements

- Week8\_fourth\_down\_pbp.xlsx — Historical NFL play-by-play data covering the 2022–2025 seasons, originally sourced from nflverse.  
- Legacy Fourth-Down Chart — Reference material used to develop an approximate baseline for comparing fourth-down decision strategies.  
- nflverse — https\://nflverse.nflverse.com/

The NFL play-by-play data used in this analysis was supplied for educational purposes and originated from nflverse. Redistribution permissions for the course-provided dataset have not been confirmed. The methodology, assumptions, calculations, and validation procedures are documented to support transparency and reproducibility.

\#\# AI use 

Substantive use: 

\> AI assistance was used to help organize the play-by-play data, develop Excel calculations, construct the expected-value comparisons, format the decision chart, and prepare the decision memo and README. 

The analysis was reviewed for consistency between the expected-value calculations and the recommended actions. Formula-linked calculations were added to Excel to make the results easier to inspect and reproduce. 

Potential issues involving limited sample sizes, aggressive deep-territory recommendations, field-position labels, and the interpretation of the legacy-cost estimate were identified and addressed or disclosed. 

The analytical package retains the model's assumptions and limitations so that another analyst can review the calculations and evaluate the recommendations.

