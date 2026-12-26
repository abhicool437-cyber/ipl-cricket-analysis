# The Hidden Psychology of the IPL (2008–2026)

An end-to-end Exploratory Data Analysis (EDA) of **1,243 Indian Premier League matches** and **ball-by-ball deliveries** across 19 seasons (2008–2026) using Python, Pandas, Matplotlib, and Seaborn.

---

## Part 1: Myth vs. Reality (Deep-Dive Story Insights)

### 1. The Playoff Switch: Who Steps Up Under Knockout Pressure?
- **Biggest Playoff Riser:** Kolkata Knight Riders (50.6% league → 66.7% playoffs, +16.1%).
- **Steepest Playoff Drop:** Delhi Capitals (47.7% league → 18.2% playoffs, -29.6%).

![Playoff Switch](images/playoff_switch.png)

### 2. The Captain's Herd Mentality at the Toss
- Captains' preference for fielding first peaked in **2026** at **83.6%** of tosses (winning **57.4%** of those matches that season).

![Toss Herd Mentality](images/toss_herd_mentality.png)

### 3. The IPL Clutch Index (Nail-Biters: ≤10 Runs, ≤2 Wickets, or Super Overs)
- Across **165** last-over thrillers, **Royal Challengers Bengaluru** lead the Clutch Index at **58.8%** (20/34), while **Kolkata Knight Riders** sit at **38.6%** (17/44).

![Clutch Thriller Index](images/clutch_thriller_index.png)

### 4. "200 Is the New 160": The Impact Player Era Scoring Explosion
- 200+ totals peaked in **2026**, reaching **44.2%** of all innings (65 totals of 200+), with an average 1st-innings score of **193.0**.

![200+ Scoring Explosion](images/scoring_explosion_200_plus.png)

### 5. Who Owns the Death Overs (Overs 16–20)?
- **Most Economical at the Death (Min. 50 Overs):** SP Narine (**7.25** economy, 84 wickets).
- **Most Death-Over Wickets:** B Kumar (**118** wickets at **9.30** economy).

![Death-Over Bowlers](images/death_over_bowlers.png)

---

## Part 2: Core IPL Benchmarks (2008–2026)

- **Toss Decision Impact:** Winning the toss yields a **51.4%** overall win rate, but choosing to **field wins 54.4%** vs. **45.4%** when batting first.
- **Franchise Consistency (Min. 50 Matches):** **Gujarat Titans (61.0%)** lead overall, while **CSK (55.8%)** and **MI (54.0%)** top legacy franchises with 250+ matches.
- **Top Match-Winners:** **AB de Villiers (25)** leads all-time *Player of the Match* awards ahead of **Chris Gayle (22)**, **Virat Kohli (22)**, and **Rohit Sharma (21)**.
- **Venue Bias (Min. 40 Matches):** **Sawai Mansingh Stadium (64.7%)** heavily favors chasing, while **MA Chidambaram Stadium (46.9%)** favors defending and **Narendra Modi Stadium** sits at an exact **50.0%** split.

![Toss Impact](images/toss_impact.png)
![Team Win Percentage](images/team_win_percentage.png)
![Top Player of the Match Winners](images/top_pom_players.png)
![Venue Chasing Bias](images/venue_chasing_bias.png)
![Chasing Trend Over Time](images/chasing_trend_by_year.png)

---

## Data Cleaning & Methodology
- Recovered Super Over winners from the `eliminator` column and labeled 9 abandoned matches as `No Result`.
- Standardized renamed franchises (*Delhi Daredevils* → *Delhi Capitals*, *Kings XI Punjab* → *Punjab Kings*, *Royal Challengers Bangalore* → *Royal Challengers Bengaluru*) and consolidated renamed/city-suffixed stadiums.
- Applied accurate cricket rules for ball-by-ball death-over metrics (excluding Super Overs, counting only legal balls for overs bowled, and excluding run-outs from bowler wickets).

## Tools & Dataset
- **Stack:** Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook
- **Dataset:** [IPL Complete Dataset (2008–2026) on Kaggle](https://www.kaggle.com/datasets/biswajitbrahmma/ipl-complete-dataset-2008-2022) (Cricsheet records)

## How to Run Locally
1. Clone this repository: `git clone https://github.com/abhicool437-cyber/ipl-cricket-analysis.git`
2. Download `ipl_match_ball_by_ball_data.csv` from Kaggle into the project folder (excluded from Git due to file size).
3. Open `analysis.ipynb` in Jupyter Notebook and run all cells.
