Welcome to the MachineLearning602 wiki!

## FEATURE ENGINEERING

FOR THE PROJECT IN THIS COURSE I HAVE GATHERED AROUND 25 FEATURES BASED ON BASEBALL DATABASE.

### MY FEATURES INCLUDE-

away_wp: Away winning percentage - the percentage of games won by the away team.

run_differential: The difference between the total number of runs scored by a team and the total number of runs allowed by their opponents.

home_wp: Home winning percentage - the percentage of games won by the home team.

Batting_Average: A statistic that represents a batter's performance in baseball. It is calculated by dividing the total number of hits by the total number of at-bats.

innings_pitched: The number of innings a pitcher has pitched in a game or over a season.

Slugging_Percentage: A statistic that represents a batter's power in baseball. It is calculated by dividing the total number of bases earned by the total number of at-bats.

Times_On_Base: The total number of times a batter reaches base by any means, including hits, walks, and hit-by-pitches.

Error_differential_ratio: The difference between the total number of errors committed by a team and the total number of errors committed by their opponents.

Earned_Run_Average: A statistic that represents a pitcher's performance in baseball. It is calculated by dividing the total number of earned runs allowed by the total number of innings pitched, multiplied by nine.

On_Base_Percentage: A statistic that represents a batter's ability to reach base in baseball. It is calculated by dividing the total number of times a batter reaches base by the total number of plate appearances.

HomeRuns_per_9_Innings: A statistic that represents the average number of home runs allowed by a pitcher per nine innings pitched.

Sacrifice_Bunt_DP: A statistic that represents the number of times a batter successfully executes a sacrifice bunt, resulting in a double play.

Walk_plus_Hits_per_Inning_Pitched: A statistic that represents a pitcher's ability to prevent batters from reaching base. It is calculated by adding the number of walks and hits allowed by the pitcher and dividing by the number of innings pitched.

Strike_To_Walk_Ratio: A statistic that represents a pitcher's control in baseball. It is calculated by dividing the number of strikeouts by the number of walks.

home_team_wins: A binary feature that indicates whether the home team won the game or not.

temperature: The temperature in degrees Celsius (°C) at the time of the game.

wind: The wind speed in miles per hour (mph) at the time of the game.

Fan_Interference: An interference penalty committed by a fan during the game.

Field_Error: An error committed by a fielder during the game.

Batter Interference: An interference penalty committed by a batter during the game.

Catcher Interference: An interference penalty committed by a catcher during the game.

Grounded_Into_DP: The number of times a batter hits into a double play during the game.

Power_Finesse_Ratio: A statistic that represents a pitcher's style in baseball. It is calculated by dividing the number of strikeouts by the number of walks.

Sacrifice_Fly: A statistic that represents the number of times a batter successfully executes a sacrifice fly.

One of the interesting things observed was how wind and temperature affects the performance in baseball.

The analysis was based on home_team_wins calculated by differentiating home_runs, away_runs.

### ABOUT DATASET-

1.Dataset used is baseball which is huge-1.3 GB.Inning cannot be used as its base table and takes a very long time to run.This analysis is performed on by team_id and batter with respect to response. 

2.Slugging Percentage tells us the power of batter,Avg slugging tells team’s power of hitting.Understanding the database – On_1b /Single,Double,Triple.Confusing columns for some tables.

3. Home_team_wins is my response.My analysis compares when home team wins over away team.I used away_runs,home_runs for response.

### ANALYSIS INCLUDES -
1. CORRELATION OF PREDICTORS VS RESPONSE.

2. LINEAR REGRESSION MODEL , RANDOM FOREST , LOGISTIC , SVM.

3. P-value , T-score.

4.BRUTE FORCE.

5.MSD

6.WEIGHTED UNWEIGHTED GRAPH.

SQL Features help in analyzing , highest accuracy is gained from random forest which is 73.8 %.

                            OLS Regression Results                            
==============================================================================
Dep. Variable:         home_team_wins   R-squared:                       0.734
Model:                            OLS   Adj. R-squared:                  0.096
Method:                 Least Squares   F-statistic:                     1.151
Date:                Sun, 14 May 2023   Prob (F-statistic):              0.427
Time:                        00:04:06   Log-Likelihood:                -1.5027
No. Observations:                  35   AIC:                             53.01
Df Residuals:                      10   BIC:                             91.89
Df Model:                          24                                         
Covariance Type:            nonrobust                              


RESULT IMAGES- 

CORRELATION MATRIX OF FEATURES WRT AWAY_WP-

https://github.com/Mukta-glitch/MachineLearning602/blob/master/scripts/CORRELATION.PNG


MEAN_OF_RESPONSE-

https://github.com/Mukta-glitch/MachineLearning602/blob/master/scripts/Mean_of_response.PNG

REGRESSION-

https://github.com/Mukta-glitch/MachineLearning602/blob/master/scripts/Regression.PNG




