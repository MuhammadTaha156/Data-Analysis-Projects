# 🏏 IPL 2022 Match Data Analysis

## 📝 Project Overview
This project involves an Exploratory Data Analysis (EDA) of the Indian Premier League (IPL) 2022 season. By analyzing match-by-match data, this project aims to uncover key trends, team strategies, and standout individual player performances that defined the tournament. 

## 🛠️ Technology Stack
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`

## 📂 Dataset Description
* **File:** `IPL.csv`
* **Details:** The dataset contains comprehensive records of IPL matches, featuring columns such as:
  * **Match Details:** `date`, `venue`, `stage` (e.g., Group stage).
  * **Teams & Toss:** `team1`, `team2`, `toss_winner`, `toss_decision` (Bat/Field).
  * **Innings Data:** `first_ings_score`, `first_ings_wkts`, `second_ings_score`, `second_ings_wkts`.
  * **Results:** `match_winner`, `won_by` (Runs/Wickets), `margin`.
  * **Standout Performers:** `player_of_the_match`, `top_scorer`, `highscore`, `best_bowling`, `best_bowling_figure`.

## 💡 Key Highlights & Analysis Areas
Based on the exploratory analysis performed in the notebook, the project explores several fascinating aspects of the game:

1. **Top Bowling Performances:** Extracted the absolute best bowling figures of the tournament. The analysis highlights elite 5-wicket hauls from top bowlers, including:
   * **Jasprit Bumrah:** 5 wickets for 10 runs
   * **Wanindu Hasaranga:** 5 wickets for 18 runs
   * **Umran Malik:** 5 wickets for 25 runs
   * **Yuzvendra Chahal:** 5 wickets for 40 runs
2. **Batting Dominance:** Identifying the top scorers and highest individual scores across different matches and venues.
3. **Toss Strategy:** Analyzing toss decisions (whether teams chose to bat or field first) and observing how those decisions correlated with match victories.
4. **Venue Impact:** Examining match outcomes across major stadiums like Wankhede Stadium, Brabourne Stadium, and Dr DY Patil Sports Academy.

## 🚀 How to Run the Project
1. Clone this repository to your local machine.
2. Ensure you have Python installed along with the necessary data science libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`).
3. Open the `main.ipynb` file in Jupyter Notebook, JupyterLab, or VS Code.
4. Execute the cells sequentially to observe the data manipulations, filtering (like finding the max wickets), and insights.

---

*Enjoy exploring the stats behind one of the most exciting cricket tournaments!*
