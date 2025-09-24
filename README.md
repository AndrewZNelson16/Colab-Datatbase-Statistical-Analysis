# Colab-Datatbase-Statistical-Analysis
🏈 NFL Quarterback Performance Analysis
Final Project – PSY292: Introduction to Biobehavioral Statistics (Fall 2024)
This repository contains my final project submission for PSY292, where I analyzed NFL quarterback performance in relation to the colleges they attended. 
The project uses pandas, matplotlib, seaborn, and ANOVA testing to explore whether attending a Top 25 AP Poll college (2024) has a significant relationship with professional NFL passing yards.

📂 Repository Contents
Project_NFL.ipynb – Main Jupyter Notebook containing analysis and visualizations.
final_project.pdf – Final report submission.
screenshots/ – Supporting images of results and analysis.
Code for loading datasets, cleaning data, visualization, and statistical testing.


📊 Datasets
The datasets were used from Kaggle in CSV file form(below is displayed in PDF format)
Basic Stats:[Basic_Stats.pdf](https://github.com/user-attachments/files/22506502/Basic_Stats.pdf)
Career Stats (Quarterback Passing): [Career_Stats_Passing.pdf](https://github.com/user-attachments/files/22506505/Career_Stats_Passing.pdf)
Game Logs (Quarterbacks): [Game_Logs_Quarterback.pdf](https://github.com/user-attachments/files/22506507/Game_Logs_Quarterback.pdf)

⚙️ Methods
Data Loading & Cleaning
  - Merged NFL Basic Stats with Career Passing Stats on Player Id.
  - Removed missing values for college and passing yard statistics.
  - Filtered data to include only players from the Top 25 teams in the 2024 AP Poll.
Visualization
  - Created a scatter plot showing NFL passing yards by college attended.
  - Highlighted differences across colleges to identify trends in quarterback success.
Statistical Analysis
  - Conducted a one-way ANOVA test to test for statistical significance in passing yards among quarterbacks from different colleges.


📈 Results
The scatter plot suggested variation in passing yards across colleges, but not all colleges had large enough sample sizes.
The ANOVA test (F-statistic & p-value) determined whether the variation was statistically significant.
Conclusion: There was no strong statistical evidence that attending a Top 25 college directly predicted higher NFL passing yards.


