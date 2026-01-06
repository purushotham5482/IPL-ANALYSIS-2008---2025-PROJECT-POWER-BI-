🏏 IPL Analysis & Statistics Dashboard (2008–2025)

📌 Project Overview

This project delivers a comprehensive data analysis of the Indian Premier League (IPL) from its inception in 2008 through the 2025 season.
By integrating historical match-level data with granular ball-by-ball records, the dashboard provides a 360-degree analytical view of team performance, player statistics, and tournament trends.

An interactive Power BI dashboard enables users to explore season-wise insights, standings, batting and bowling excellence, and overall league evolution.


📂 Dataset Description

The analysis is powered by the following datasets:

1. ball_by_ball_data.csv

Granular delivery-level data for every IPL match.

Key Fields:

Batter, Bowler

Runs (Batter, Extras, Total)

Wicket details (Wicket kind, Player out)

Over and Ball numbers

2. ipl_matches_data.csv

Match-level metadata for all IPL seasons.

Key Fields:

Match Date, Venue

Toss Winner & Decision

Match Winner

Result Type (Runs / Wickets)

Player of the Match

3. players-data-updated.csv

Detailed player information for enhanced visualization.

Key Fields:

Player full name

Batting & Bowling styles

Player images

4. teams_data.csv

Franchise-related information.

Key Fields:

Team names

Team short codes

Official team logos

5. IPL ANALYSIS (2008–2025) DASHBOARD PROJECT.pbix

Power BI file containing the complete data model and interactive visualizations.



📊 Key Features & KPIs

1️⃣ Tournament Standings & Points Table


Dynamic Points Table: Season-wise standings showing Matches Played (P), Wins (W), Losses (L), and Total Points

Net Run Rate (NRR): Advanced team efficiency metric used for ranking in tied scenarios

Stage-wise Progress: Tracks team movement across League Stage, Qualifiers, Eliminators, and Finals



2️⃣ Season Statistics



Tournament Roll of Honor

Title Winners & Runners-up (season-wise)

Total Teams and Matches per season

Venues used across cities and countries

Batting Powerhouse Metrics

Total Sixes & Fours per season

Total Centuries & Half-Centuries

Aggression and scoring trend analysis



3️⃣ Batting & Bowling Excellence

Orange Cap Tracker: Highest run-scorer per season with team details

Purple Cap Tracker: Highest wicket-taker per season with team details

Most Fours in a Season: Leading boundary hitter (4s)

Most Sixes in a Season: Leading boundary hitter (6s)



🛠️ Technical Stack & Architecture

Visualization Tool: Power BI Desktop

Data Modeling: Star Schema with ball-by-ball data as the Fact table and Players, Teams, and Matches as Dimension tables

Calculations: Complex DAX measures for NRR, points calculation, season champions, and runners-up

Data Cleaning & Transformation: Power Query used for handling null values and resolving historical team name changes (e.g., Delhi Daredevils → Delhi Capitals)



🎯 Project Highlights

End-to-end sports analytics solution covering 18+ IPL seasons

Interactive, filter-driven dashboards for dynamic insights

Demonstrates strong expertise in Power BI, DAX, and data modeling
