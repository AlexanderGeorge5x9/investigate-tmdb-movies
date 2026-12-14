# 🎥 TMDB 10,866 Movies — Box Office & Genre Investigation

> Exploratory analysis of 55 years of cinema budgets, inflation-adjusted revenues, ratings, and genres.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-EDA-150458?style=flat-square&logo=pandas&logoColor=white)

![🎥 TMDB 10,866 Movies — Box Office & Genre Investigation](assets/hero_visual.png)

## 📌 Overview
Investigates over 10,800 films from The Movie Database (TMDB) to uncover what separates commercial blockbusters from lower-grossing releases, tracking box-office growth and budget-to-revenue dynamics from 1960 to 2015.

## 📊 Key Metrics & Findings
| Metric | Value |
| :--- | :--- |
| **Total Movies Analyzed** | 10,866 (1960–2015) |
| **Adjusted Budget–Revenue Correlation** | r = 0.57 (moderate-to-strong positive correlation) |
| **Key Dimensions** | Inflation-adjusted budgets/revenues, runtimes, vote averages, and multi-label genres |

## 🏗️ Workflow Architecture
```mermaid
flowchart LR
    A[tmdb-movies.csv<br/>10,866 Films] --> B[Clean Zero Budgets,<br/>Duplicates & Pipe Genres]
    B --> C[Box Office Trends<br/>1960–2015]
    B --> D[Budget vs. Revenue<br/>Correlation r = 0.57]
```

## 🔧 Code Quality & Fixes Applied
- Added `.gitignore` and verified clean execution under Pandas 2.2.

## 📂 Repository Structure
```text
investigate-tmdb-movies/
├── assets/hero_visual.png
├── tmdb-movies.csv
├── investigate-tmdb-movies.ipynb
└── README.md
```

## 🚀 Quick Start
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook investigate-tmdb-movies.ipynb
```
