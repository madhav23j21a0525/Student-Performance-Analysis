# Project 02 — Student Performance Analysis

A data analysis project examining what drives student exam performance, using the [Students Performance in Exams dataset (Kaggle)](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams). Built as a data analyst engagement for a school principal: understand which factors affect grades, flag at-risk students, and deliver actionable recommendations.

## Contents

- `student_performance_analysis.ipynb` — full analysis notebook (EDA, 5 factor-analysis questions, 6 visualisations, at-risk segmentation, and the Principal's Report)
- `StudentsPerformance.csv` — source dataset (1,000 records)
- `chart1_boxplot_parental_education.png` … `chart6_scatter_reading_vs_math.png` — exported chart images

## Dataset

1,000 student records with the following fields: `gender`, `race/ethnicity`, `parental level of education`, `lunch` (standard / free-reduced), `test preparation course` (completed / none), and scores out of 100 in `math`, `reading`, and `writing`. No missing values or duplicates.

## What's Inside the Notebook

1. **Data Exploration & Cleaning** — shape, dtypes, nulls, 5-line dataset summary
2. **Factor Analysis** — 5 guiding questions on parental education, test prep, subject correlation, gender, and score distribution
3. **Visualisations (6 charts)** — box plot, bar chart, correlation heatmap, grouped bar chart, histogram, scatter plot
4. **At-Risk Student Segmentation** — students scoring below 50 in any subject, broken down by test prep, lunch type, gender, and parental education
5. **Principal's Report** — 3-sentence executive summary, 5 key findings, 3 actionable recommendations, plus a short note on the most impactful recommendation

## Key Takeaways

- Test preparation course completion is the single strongest actionable lever — it lifts scores in all three subjects.
- Socio-economic status (lunch type) and parental education level both correlate strongly with at-risk rates.
- Gender shapes *which* subject a student excels in (Math vs. Reading/Writing) rather than overall risk.

## How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook student_performance_analysis.ipynb
```

## Author

Prepared as a Data Analyst deliverable for Project 02 (Week 4).
