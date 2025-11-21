# Yan-Diomande-Scout-Report
⚽ Yan Diomande - Football Scouting Report Generator ⚽
This project provides a comprehensive data-driven scouting report for a football player named Yan Diomande, leveraging match log data and scouting percentile data. The analysis includes performance metrics, rolling form trends, statistical comparisons against positional peers, and various visualizations to provide a holistic view of the player's strengths, weaknesses, and tactical fit.

📋 Table of Contents
Introduction
Data Sources
Analysis Overview
Key Findings
Visualizations
Setup and Usage
Dependencies
License
Acknowledgements

Introduction
This is a scout analysis report of RB Leipzig player Yan Diomande. The youngster is makign waves in the Bundesliga and widely being considered among the elite upcomign new talent

Data Sources
The analysis uses two primary CSV files from FBref

Yan Match Logs.csv: Contains per-match performance statistics for Yan Diomande.
Yan Scouting.csv: Provides percentile rankings for various statistics, comparing Yan Diomande to other attacking midfielders/wingers.
These files are  located in the /content/ directory when running the Colab notebook. They are also uploaded to this git repository

Analysis Overview
The notebook performs the following key steps:

Data Loading & Initial Cleaning: Raw CSV files are loaded into Pandas DataFrames. Headers are cleaned, and relevant data rows are extracted.
Column Renaming & Normalization: Columns are renamed to a consistent, more readable format, and duplicate column names are handled to ensure uniqueness.
Numeric Conversion: All statistical columns are rigorously converted to numeric types, with non-numeric values coerced to NaN.
Per-90 Metrics Calculation: Key performance indicators (KPIs) are calculated on a 'per 90 minutes' basis to standardize comparison across matches of varying lengths.
Rolling Averages: 5-match rolling averages for key performance metrics are computed and visualized to show recent form.
Scouting Profile Preparation: The percentile data is cleaned and filtered to focus on key stats for a player in Diomande's position.
Player Similarity (Nearest Neighbors): Utilizes StandardScaler and NearestNeighbors to find matches most similar to the player's latest performance, based on per-90 stats.
Textual Scouting Summary: Generates a narrative summary of the player's top strengths, areas for improvement, and unique selling points based on percentile rankings.
Visualizations: Creates a variety of plots (radar charts, bar charts, line plots, scatter plots, heatmaps, clustering) to visually represent the player's performance and trends.
Key Findings
The generated report for Yan Diomande highlights:

Role: Attacking Midfielder / Winger.
Strengths: Elite in Progressive Carries, Successful Take-Ons, Interceptions, Goal-Creating Actions, Blocks, and Shot-Creating Actions (all 90th+ percentile).
Development Areas: Below average in Passes into Final Third, Passes into Penalty Area, Shots Total, and Progressive Passes.
Tactical Fit: Best suited as an advanced midfielder or wide playmaker. Valuable for teams building through half-spaces, linking midfield to attack. Needs focus on improving passing into dangerous areas and shot volume.

Visualizations
The notebook generates a diverse set of visualizations, including:
Rolling 5-Match Form: Trends of key per-90 metrics over recent matches.
Radar Chart: Visualizes percentile rankings across multiple stats.
Pizza Chart: A polar bar chart for percentile rankings.
Match Impact Bars: Goals + Assists vs xG + xAG per match.
xG vs Goals / xAG vs Assists: Scatter plots comparing actual output to expected values.
Creator vs Progressor: Scatter plot for Key Passes vs Progressive Passes.
Percentile Profile Bar Chart: Horizontal bar chart of all key percentiles.
Match-by-Match Performance: Line plots for per-90 metrics over time.
Cumulative Contribution: Cumulative sum of goals, assists, xG, xAG, SCA over time.
Carry vs Pass Threat: Trends of combined carrying and passing threat scores.
Actual vs Expected Goal Contributions: Bar chart comparing G+A per 90 to xG+xAG per 90.
Influence Score Over Time: A custom weighted influence metric trend.
Pass Progression Profile: Bar chart for passing progression percentiles.
Volume vs Efficiency Scatter: e.g., Touches per 90 vs SCA per 90.
Attacking Style Spider: Composite radar for different aspects of play (Finishing, Creativity, Carrying Threat, etc.).
Match Influence Sparkline/Heat Grid: Visualizing performance consistency and intensity.
Match Archetype Clustering: Identifying different types of performances using K-Means.
Regression: xG per 90 vs Goals per 90 trend.

Setup and Usage
Prerequisites
Python 3.x
Jupyter Notebook or Google Colab environment
Dependencies
Install the required Python packages using pip:

pip install pandas numpy matplotlib scikit-learn reportlab

Getting Started
Clone the repository (or download the notebook):
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
Place Data Files: Ensure Yan Match Logs.csv and Yan Scouting.csv are in the same directory as the notebook (or /content/ if using Colab).
Open and Run the Notebook: Open the yan_diomande_scouting_report.ipynb (or similar) notebook in Jupyter or upload it to Google Colab. Run all cells in sequence.
View Report: A PDF report (Yan_Diomande_Full_Scouting_Report.pdf) will be generated and saved in the /content/ directory (or the notebook's directory if run locally). Individual visualizations will also be saved to /content/yan_all_viz/.

Dependencies
pandas
numpy
matplotlib
scikit-learn (for StandardScaler, NearestNeighbors, KMeans, LinearRegression)
reportlab (for PDF generation)

License
This project is created by Dev Das but open-sourced under the MIT License for thers to collaborate. See the LICENSE file for more details and pls give credit to FBref as data source

Acknowledgements

Data inspired by and structured similarly to data found on FBRef.com.
Thanks to the developers of pandas, numpy, matplotlib, scikit-learn, and reportlab for their excellent libraries
