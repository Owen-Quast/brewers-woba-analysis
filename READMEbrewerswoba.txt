Can Teams "Create" Luck? Analyzing xwOBA Outperformance in MLB (2021–2025)
Expected statistics like xwOBA are built on average assumptions about batted ball outcomes. But some teams consistently beat those expectations year after year — while others just as consistently fall short. This analysis investigates whether that gap is luck or skill, what drives it, and which roster construction philosophies produce sustainable outperformance.

Project Goals

Measure the gap between actual wOBA and expected wOBA (xwOBA) for all 30 MLB teams across five seasons
Test whether any individual offensive metric — speed, contact rate, pull rate, etc. — predicts which teams beat their expected stats
Determine whether xwOBA outperformance is random year to year (luck) or persistent (skill)
Identify the roster construction and approach variables most associated with consistent outperformance
Use the Milwaukee Brewers and Chicago Cubs as a case study illustrating how approach changes drive the gap in opposite directions


Key Findings

xwOBA outperformance is not luck — it is statistically persistent year over year. Year-to-year correlations are significant in every consecutive season pair from 2021–2025 (p < 0.05 in all four pairs), with R² growing from 0.28 to 0.44. Nearly half of a team's 2025 xwOBA gap was predictable from their 2024 gap alone.
No single variable explains the gap on its own. Speed, contact rate, hard hit rate, pull rate, line drive rate, and strikeout rate are all individually insignificant. The effect is multi-dimensional.
Combined, five variables explain 16.9% of the variance — a meaningful signal given the complexity of team offensive outcomes. Line drive rate (coefficient: +0.353) and pull rate (coefficient: −0.040) are the strongest drivers. Teams that hit to all fields and generate line drives consistently beat xwOBA; pull-heavy teams consistently underperform it.
Speed is a negative predictor once other variables are controlled for. The FanGraphs team speed score loses its directional effect in the multi-variable model, suggesting raw speed without the right contact approach does not translate into xwOBA outperformance. Kansas City is the clearest example — highest speed score in the dataset, worst five-year wOBA gap.
The Brewers and Cubs are mirror images of each other. MIL's pull rate dropped from 0.402 to 0.374 between 2021 and 2025 while their wOBA gap improved from 0.000 to +0.008. CHC's pull rate spiked to 0.438 — among the highest in the league — while their gap collapsed from +0.007 to −0.008. The two lines cross in 2023, the exact year the roster construction philosophies diverged.
xwOBA has a systematic blind spot. The metric assumes average runner speed and average defensive positioning. Teams that are faster than average, hit to all fields, and avoid predictable pull tendencies will structurally beat xwOBA every year — not by luck, but by exploiting the model's assumptions.


Note: ATH (Sacramento Athletics) and COL appear as outliers in several charts. ATH has only one season of data (2025). COL's results are partly influenced by Coors Field park effects. Both are noted where relevant.


Analysis Structure
SectionDescription1Data pull and feature engineering — wOBA gap calculation, team averages, stability pivot2League-wide rankings — five-year average wOBA gap for all 30 teams3Single variable regressions — testing speed, contact rate, pull rate, and others individually4Multi-variable regression — combined model using Spd, Pull%, GB%, LD%, BsR5Year-over-year stability test — consecutive season correlations 2021–20256Speed vs wOBA gap scatter — visualizing the weak individual relationship7Stability grid — 2×2 panel showing R² growing from 0.28 to 0.44 over time8Key drivers scatter — LD% and Pull% against the five-year wOBA gap9MIL vs CHC case study — three-panel trajectory chart showing the divergence

Methodology
wOBA gap = actual wOBA − xwOBA per team per season. Positive values indicate outperforming Statcast expected production; negative values indicate underperformance.
xwOBA is FanGraphs' expected weighted on-base average, derived from exit velocity and launch angle. It assumes league-average outcomes on contact — average runner speed, average defensive positioning, average batted ball distribution. Teams that deviate from these assumptions in the right directions will systematically beat it.
Year-over-year stability is measured via linear regression of each team's wOBA gap in season N against season N+1. Statistical significance (p < 0.05) in all four consecutive pairs confirms the gap is not random variance.
Multi-variable regression uses scikit-learn LinearRegression with five features: FanGraphs speed score (Spd), pull rate (Pull%), ground ball rate (GB%), line drive rate (LD%), and baserunning runs (BsR). R² = 0.169.
All values are five-year team averages (2021–2025) unless otherwise noted. ATH excluded from multi-year averages where only 2025 data is available.

Data Source
FanGraphs team batting leaderboard (2021–2025 regular seasons) via pybaseball.

Tools Used

Python
pybaseball — FanGraphs data retrieval
pandas — data wrangling
matplotlib / seaborn — visualization
scipy.stats — single variable regressions
scikit-learn — multi-variable regression


Author
Owen Quast