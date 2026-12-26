# IPL Match & Performance Analysis (2008–2026)

An Exploratory Data Analysis (EDA) of **1,243 Indian Premier League (IPL) matches** across 19 seasons (2008–2026) using Python, Pandas, Matplotlib, and Seaborn.

## Project Questions
1. Does winning the toss actually lead to winning the match, and does batting vs. fielding first matter?
2. Which IPL franchises are the most consistent by win percentage?
3. Who are the biggest individual match-winners (*Player of the Match* awards)?
4. Which major IPL stadiums favor chasing vs. defending?
5. How has the chasing advantage shifted across IPL seasons from 2008 to 2026?

## Key Findings

### 1. Toss Decision Matters More Than the Toss Itself
- Winning the toss yields only a **51.4%** overall match win rate.
- However, captains who elect to **field win 54.4%** of matches, compared to **45.4%** when choosing to bat first.

![Toss Impact](images/toss_impact.png)

### 2. Most Consistent IPL Franchises (Min. 50 Matches)
- **Gujarat Titans** lead overall win percentage at **61.0%** (47 wins in 77 completed matches).
- Among legacy franchises with 250+ matches, **Chennai Super Kings (55.8%)** and **Mumbai Indians (54.0%)** top the table, followed by **KKR (51.4%)** and **RCB (51.2%)**.

![Team Win Percentage](images/team_win_percentage.png)

### 3. Top Individual Match-Winners
- **AB de Villiers (25)** holds the all-time lead for *Player of the Match* awards, ahead of **Chris Gayle (22)**, **Virat Kohli (22)**, and **Rohit Sharma (21)**.

![Top Player of the Match Winners](images/top_pom_players.png)

### 4. Stadium Chasing Bias (Min. 40 Matches)
- **Most chasing-friendly:** Sawai Mansingh Stadium (**64.7%** across 68 matches), M Chinnaswamy Stadium (**56.0%**), PCA IS Bindra Stadium (**55.7%**), Eden Gardens (**55.2%**), and Wankhede Stadium (**55.0%**).
- **Most defending-friendly:** MA Chidambaram Stadium (**46.9%** chasing win rate across 96 matches) and MCA Stadium Pune (**47.6%**).
- **Most balanced:** Narendra Modi Stadium sits at an exact **50.0%** split across 52 matches.

![Venue Chasing Bias](images/venue_chasing_bias.png)

### 5. Chasing Trends Across Seasons (2008–2026)
- Chasing peaked in **2016 (65.0%)** and dipped to lows in **2015 (42.9%)** and **2023 (45.2%)**, before rebounding to **62.5% in 2026**.

![Chasing Trend Over Time](images/chasing_trend_by_year.png)

## Data Cleaning Highlights
- Handled 25 missing `winner` entries by mapping Super Over winners from `eliminator` and labeling 9 abandoned matches as `No Result`.
- Standardized renamed franchises (e.g., *Delhi Daredevils* → *Delhi Capitals*, *Kings XI Punjab* → *Punjab Kings*, *Royal Challengers Bangalore* → *Royal Challengers Bengaluru*).
- Consolidated renamed and city-suffixed stadium entries (e.g., *Feroz Shah Kotla* → *Arun Jaitley Stadium*).

## Tools & Libraries
- **Python** | **Pandas** | **Matplotlib** | **Seaborn** | **Jupyter Notebook**

## Dataset Source
- [IPL Complete Dataset (2008–2026) on Kaggle](https://www.kaggle.com/datasets/biswajitbrahmma/ipl-complete-dataset-2008-2022) (built from Cricsheet match records).

## How to Run
1. Clone this repository: `git clone https://github.com/YOUR_USERNAME/ipl-cricket-analysis.git`
2. Open `analysis.ipynb` in Jupyter Notebook and run all cells.
