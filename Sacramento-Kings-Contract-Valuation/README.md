\# Sacramento Kings — Player Contract Valuation Analysis 

\#\# Project Overview 

This project uses 2018–19 Sacramento Kings player salary and performance data to evaluate the financial value of individual player contracts. The analysis compares each player's salary to their estimated performance value using Value Over Replacement Player (VORP). The objective is to identify which contracts generated the highest and lowest surplus value and evaluate how salary adjustments and player performance influence financial and roster management decisions.

\#\# Files in this folder 

\- Kings\_Contract\_Valuation.xlsx — Excel workbook containing the matched player salary and performance data, VORP valuations, surplus calculations, original contract rankings, adjusted salary calculations, adjusted rankings, and validation checks. 

\- Kings\_Valuation\_Analysis.pdf — Final memo to the Sacramento Kings' Chief Financial Officer summarizing the best and worst contracts, methodology, full surplus ranking, limitations, and recommendations.

\- README.md — Documentation explaining the data sources, dataset join, calculations, validation checks, and analytical limitations. 

\#\# How to reproduce 

The analysis was completed using Microsoft Excel.  

\- Open Kings\_Contract\_Valuation.xlsx in Microsoft Excel.

\- Review the Kings performance matched tab containing the 19 Sacramento Kings players and their salary and performance data. \- Review the Source and join notes tab for the data sources, matching decisions, and validation results. 

\- Match the salary records with Basketball-Reference player statistics using player names and player IDs. 

\- Correct differences in player names and select Sacramento-specific (SAC) statistics for players who played on multiple teams. \- Confirm the final dataset contains 19 players, with no missing or duplicate player IDs. 

\- Calculate each player's estimated value by multiplying VORP by the estimated \$6.71 million per VORP. 

\- Subtract each player's salary from his estimated value to calculate surplus value. 

\- Rank the players from highest to lowest surplus value. \- Review the adjusted salary calculations for players who spent only part of the season with Sacramento.  
\- Compare the original and adjusted rankings to determine how the salary adjustments affect the results. 

The main results should be approximately: 

\- Estimated value per VORP: \$6.71 million 

\- Best-value contract: Buddy Hield (+\$14.27 million) 

\- Second-best contract: De'Aaron Fox (+\$9.96 million) 

\- Third-best contract: Willie Cauley-Stein (+\$7.38 million) \- Worst original contract: Harrison Barnes (−\$23.44 million) \- Worst adjusted contract: Kosta Koufos (−\$10.08 million) \- Final matched players: 19 

\- Missing player IDs: 0 

\- Duplicate player IDs: 0 

\#\# Data sources and Requirements

\- Professor-provided 2018–19 Sacramento Kings salary ledger — Contains the player salaries used to evaluate the contracts. 

\- Basketball-Reference 2018–19 NBA Advanced Statistics — Provides player performance statistics, including VORP, Win Shares, games played, and minutes. 

https\://www\.basketball-reference.com/leagues/NBA\_2019\_advanced.html \- 2018–19 NBA salary cap — Used with the 41-win baseline and 2.7 wins-per-VORP assumption to estimate the dollar value of player performance. 

The salary data used in this analysis was provided for educational purposes, while player performance statistics were obtained from Basketball-Reference. Redistribution permissions for the underlying datasets have not been confirmed. Any public version of the analytical workbook must comply with the original data providers' terms of use. The methodology, calculations, and source references are documented to support transparency and reproducibility.

\#\# Dataset Join and Validation 

I used the 19-player salary ledger as the starting dataset and matched each player to the corresponding Basketball-Reference performance record. Player names were reconciled, and Basketball-Reference player IDs were used to identify the correct players. 

Some names were formatted differently between the datasets, including Bogdan Bogdanovic/Bogdan Bogdanović, Harry Giles III/Harry Giles, BJ Johnson/B.J. Johnson, and Skal Labissiere/Skal Labissière. These differences were corrected during matching. 

For players who were traded, I selected only their Sacramento (SAC) statistics instead of their combined season totals. Alec Burks appeared in the performance data but was excluded because he was not included in the original 19-player salary ledger.  
I performed three validation checks in Excel: 

Row count (COUNTA): Confirmed 19 matched players. 

Missing IDs (COUNTBLANK): Confirmed 0 missing player IDs. Duplicate IDs (COUNTIF): Confirmed 0 duplicate player IDs. 

These checks confirmed that the final dataset contained the expected number of players, with no missing or duplicate IDs. I also calculated adjusted salaries for selected players using Sacramento games played divided by 82 to see how partial-season participation affected the rankings. 

\#\# AI use 

Substantive use: 

\> I used ChatGPT to help organize the Excel analysis, understand the VORP calculations, check the player rankings, and document the dataset join. I reviewed the Excel formulas, matched player records, and validation results. I also used ChatGPT to help organize and draft the decision memo and README. 

