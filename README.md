# Data Cleaning & Visualization Project — Students Performance

A Python data-analysis project that cleans the **Students Performance** dataset and visualizes how factors such as gender and parental education relate to student exam scores.

Developed as part of an online internship project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#objectives)
3. [Dataset](#dataset)
4. [Tech Stack](#tech-stack)
5. [Project Structure](#project-structure)
6. [Installation & Setup](#installation--setup)
7. [How to Run](#how-to-run)
8. [Workflow](#workflow)
9. [Visualizations](#visualizations)
10. [Output](#output)
11. [Key Insights](#key-insights)
12. [Future Improvements](#future-improvements)
13. [Author](#author)

---

## Project Overview

Raw data is rarely ready for analysis. This project walks through a complete data-preparation pipeline: loading the data, inspecting it, removing duplicates, handling missing values, treating outliers, engineering a new feature, and visualizing the results. The cleaned dataset is then exported for further use.

## Objectives

- Explore and understand the structure of the dataset
- Remove duplicate records
- Handle missing values (median for numeric, mode for categorical columns)
- Detect and treat outliers using the IQR method
- Create a `total_score` feature from the three subject scores
- Visualize score distribution and the effect of gender and parental education
- Save a clean dataset (`Cleaned_StudentsPerformance.csv`)

## Dataset

**File:** `StudentsPerformance.csv`

| Column | Description |
|---|---|
| `gender` | Student's gender |
| `race/ethnicity` | Student's group |
| `parental level of education` | Highest education level of the parents |
| `lunch` | Type of lunch (standard / free-reduced) |
| `test preparation course` | Whether the student completed the prep course |
| `math score` | Score in math |
| `reading score` | Score in reading |
| `writing score` | Score in writing |

**Engineered column:** `total_score` = math + reading + writing

> Place `StudentsPerformance.csv` in the same folder as the script before running.

## Tech Stack

- **Python 3.8+**
- **pandas** – data loading and cleaning
- **NumPy** – numerical operations
- **Matplotlib** – plotting
- **Seaborn** – statistical visualizations
- **Google Colab** (optional) – the script was originally created in a Colab notebook

## Project Structure

```
project/
│
├── copy_of_projecet1.py              # Main analysis script
├── StudentsPerformance.csv           # Input dataset
├── Cleaned_StudentsPerformance.csv   # Output (generated after running)
└── README.md
```

## Installation & Setup

1. **Clone or download** this repository.

2. **Install the dependencies:**

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. **Add the dataset** (`StudentsPerformance.csv`) to the project folder.

## How to Run

### Option A: Locally

```bash
python copy_of_projecet1.py
```

> **Note:** The last section of the script uses `google.colab`, which only works inside Google Colab. When running locally, delete or comment out the final block (from `from google.colab import files` to the end), otherwise you will get an `ImportError`.

### Option B: Google Colab

1. Open the notebook in [Google Colab](https://colab.research.google.com/drive/1UkGTgBDfKWQiOG5ZSSIwakDQgwiAaxl0).
2. Run all cells.
3. When prompted, upload `StudentsPerformance.csv`.

## Workflow

| Step | Task | Method |
|---|---|---|
| 1 | Import libraries | pandas, numpy, matplotlib, seaborn |
| 2 | Load dataset | `pd.read_csv()` |
| 3 | Explore data | `head()`, `info()`, `isnull().sum()` |
| 4 | Remove duplicates | `drop_duplicates()` |
| 5 | Handle missing values | Median (numeric), mode (categorical) |
| 6 | Treat outliers | IQR method: values beyond Q1 − 1.5×IQR and Q3 + 1.5×IQR are clipped |
| 7 | Feature engineering | `total_score` = sum of three subject scores |
| 8–11 | Visualization | Histogram, bar plots, correlation heatmap |
| 12 | Export | Save to `Cleaned_StudentsPerformance.csv` |

## Visualizations

1. **Total score distribution** – histogram with a KDE curve showing how scores are spread.
2. **Gender-wise performance** – bar plot comparing average total score by gender.
3. **Parental education vs. performance** – bar plot of average total score by parents' education level.
4. **Correlation heatmap** – shows relationships between math, reading, writing, and total scores.

## Output

Running the script produces:

- Four charts displayed on screen
- `Cleaned_StudentsPerformance.csv` – the cleaned dataset with the new `total_score` column
- Console messages confirming completion

## Key Insights

> Fill in after running the script with your actual results. Examples of what to look for:

- Which gender has the higher average total score?
- Does a higher level of parental education correspond to higher student scores?
- How strongly are math, reading, and writing scores correlated?

## Future Improvements

- Add more visualizations (e.g., by lunch type or test preparation course)
- Perform statistical tests to check whether differences are significant
- Build a predictive model for student performance
- Refactor the script into reusable functions
- Remove the Colab-specific code so the script runs anywhere

## Author

**Your Name**
Online Internship Project
[Your Email / LinkedIn / GitHub]

---

*If you found this project useful, feel free to give it a star!*
