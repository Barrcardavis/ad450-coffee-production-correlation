## AD450 Coffee Production Correlation Analysis
### Overview
This project analyzes global coffee production data from 1990–2020 using Python, Pandas, Matplotlib, and Seaborn.

The objective is to aggregate coffee production data by coffee type, transform the data using matrix transposition, calculate Pearson correlation coefficients, and identify relationships between coffee production categories over a 30-year period.

### Learning Objectives
This project demonstrates the ability to:

Initialize a data science project using uv
Load and manipulate tabular data with Pandas
Aggregate production data by coffee type
Transform data using matrix transposition (.T)
Calculate Pearson correlation coefficients
Visualize relationships using a correlation heatmap
Interpret statistical relationships between production categories

### Dataset
The project uses:

Coffee_production.csv
The dataset contains worldwide coffee production records categorized by:

Country
Coffee Type
Annual production values from 1990/91 through 2019/20
Coffee categories analyzed include:

Arabica
Robusta
Arabica/Robusta
Robusta/Arabica

### Project Files
ad450-coffee-production-correlation/
│
├── Coffee_production.csv
├── coffee_production_analysis.ipynb
├── pyproject.toml
├── uv.lock
└── README.md

### Technologies Used
Python
Pandas
Matplotlib
Seaborn
Jupyter Notebook
uv

### Analysis Process
#### Part 1 – Data Aggregation
Production values were grouped by coffee type and aggregated across all countries to produce yearly totals from 1990/91 through 2019/20.

#### Part 2 – Data Transformation
The aggregated table was transposed using Pandas:

grouped_df.T
This transformed the dataset so that:

- Years became rows
- Coffee types became columns
The transformation prepared the data for correlation analysis.

#### Part 3 – Correlation Analysis
Pearson correlation coefficients were calculated using:

corr_matrix = transposed_df.corr()
This identified positive and negative relationships between coffee production categories.

#### Part 4 – Visualization
A Seaborn heatmap was created to visually display the correlation matrix.

sns.heatmap()

### Key Findings
#### Strongest Production Pair
Arabica/Robusta and Robusta/Arabica produced the strongest positive correlation.

Correlation coefficient:

0.826251
This suggests these production categories followed similar long-term trends throughout the 30-year period.

#### Weakest Production Pair
Arabica/Robusta and Robusta produced the weakest correlation.

Correlation coefficient:

-0.312663
This suggests the two categories were influenced by different production factors and did not consistently move together during the period analyzed.

### How to Run
Install dependencies:

uv sync
Start Jupyter:

uv run jupyter notebook
Open:

coffee_production_analysis.ipynb
Run all notebook cells to reproduce the analysis.

### Author
David A. Davis

North Seattle College

AD450 – Data Science Development

2026
