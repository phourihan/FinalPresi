# Project


``` python
import pandas as pd
import statsmodels.api as sm
import seaborn as sns
import re
import matplotlib.pyplot as plt





baseball = pd.read_csv("C:/users/Patri/Downloads/Teams (1).csv")

recent_years = baseball["yearID"].max()

cutoff_year = recent_years - 24 

teams_25 = baseball[baseball["yearID"] >= cutoff_year]

print(recent_years, cutoff_year)


print(teams_25.columns)


winners_25years = ( 
    teams_25.groupby("franchID", as_index = False)["W"]
            .sum()
            .sort_values("W", ascending = False)
)

top10 = winners_25years.head(10)

print(top10)


plt.scatter(top10["franchID"], top10["W"])

plt.show()
```
## In this code, I am only looking at the past 25 years of baseball, due to the fact that there is many eras which skews data. Also, I wanted to see the top 10 teams. 
    2024 2000
    Index(['yearID', 'lgID', 'teamID', 'franchID', 'divID', 'Rank', 'G', 'Ghome',
           'W', 'L', 'DivWin', 'WCWin', 'LgWin', 'WSWin', 'R', 'AB', 'H', '2B',
           '3B', 'HR', 'BB', 'SO', 'SB', 'CS', 'HBP', 'SF', 'RA', 'ER', 'ERA',
           'CG', 'SHO', 'SV', 'IPouts', 'HA', 'HRA', 'BBA', 'SOA', 'E', 'DP', 'FP',
           'name', 'park', 'attendance', 'BPF', 'PPF', 'teamIDBR',
           'teamIDlahman45', 'teamIDretro'],
          dtype='object')
       franchID     W
    18      NYY  2286
    14      LAD  2239
    25      STL  2179
    2       ATL  2152
    4       BOS  2145
    24      SFG  2052
    8       CLE  2046
    0       ANA  2034
    19      OAK  2030
    12      HOU  2029

![](readme_files/figure-commonmark/cell-2-output-2.png)

## teams with the most home runs

``` python
hr_by_team = teams_25.groupby("franchID")["HR"].sum().reset_index()
                

top10_hr = hr_by_team.head(10)

plt.scatter(top10_hr["franchID"], top10_hr["HR"])
```
## I wanted to compare the teams with the most homeruns to the teams with the most wins, in order to see if the visuals come out similar. 
![](readme_files/figure-commonmark/cell-3-output-1.png)

## Regression Model

print(teams_25.columns)

model_data = teams_25\[\[“W”, “HR”, “ERA”\]\].dropna()

x = model_data\[\[“HR”, “ERA”\]\]

x = sm.add_constant(x)

y = model_data\[“W”\]

ols_model = sm.OLS(y, x).fit()

print (ols_model.summary())

## Finally, I decided to fit this into a linear regression because I was curious to see what other coefficents are in play. 
