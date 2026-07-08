# Student Performance Analytics

Exploratory data analysis of a dataset containing exam scores for 1,000 students, examining how demographic and socio-economic factors relate to academic performance in math, reading, and writing.

## Overview

This project analyzes the Students Performance dataset to uncover patterns and relationships between student background characteristics and standardized test outcomes. The goal is to identify which factors are most strongly associated with academic performance and to present findings through clear visualizations and summary statistics.

## Dataset

The dataset (`StudentsPerformance.csv`) contains 1,000 records with the following fields:

| Column | Description |
|---|---|
| gender | Student gender (male/female) |
| race/ethnicity | Group classification (group A-E) |
| parental level of education | Highest education level attained by a parent |
| lunch | Type of lunch program (standard/free or reduced) |
| test preparation course | Whether the student completed a test prep course |
| math score | Score out of 100 |
| reading score | Score out of 100 |
| writing score | Score out of 100 |

## Objectives

- Explore score distributions across math, reading, and writing
- Examine the impact of test preparation courses on performance
- Analyze differences in scores by gender, lunch type, and parental education level
- Identify correlations between the three subject scores
- Summarize key insights with visualizations

## Project Structure

```
student-performance-analytics/
├── data/
│   └── StudentsPerformance.csv
├── notebooks/
│   └── analysis.ipynb
├── src/
│   └── analysis.py
├── outputs/
│   └── figures/
├── README.md
└── requirements.txt
```

## Installation

```bash
git clone https://github.com/<your-username>/student-performance-analytics.git
cd student-performance-analytics
pip install -r requirements.txt
```

## Usage

Run the analysis notebook:

```bash
jupyter notebook notebooks/analysis.ipynb
```

Or run the script directly:

```bash
python src/analysis.py
```

## Key Findings

- Students who completed the test preparation course scored higher on average across all three subjects.
- Parental level of education shows a positive association with student scores.
- Lunch type (a proxy for socio-economic status) correlates with performance differences.
- Math, reading, and writing scores are highly correlated with one another.

## Technologies Used

- Python 3
- pandas
- numpy
- matplotlib / seaborn
- Jupyter Notebook

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

Dataset originally sourced from Kaggle's "Students Performance in Exams" dataset.
