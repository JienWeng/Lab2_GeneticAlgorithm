<p align="center"><img src="docs/banner.svg" alt="AI Labs" width="100%"></p>

<p align="center">
![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white) ![scikit--learn](https://img.shields.io/badge/scikit----learn-models-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-regression-1f6feb?style=flat-square) ![status](https://img.shields.io/badge/status-archived-6b7280?style=flat-square) ![year](https://img.shields.io/badge/year-2024-0ea5e9?style=flat-square)
</p>

> **Archived coursework.** Kept public as a record of my undergraduate work at UTAR. It is read-only and no longer maintained.

Two lab assignments from the Artificial Intelligence course (June 2024 trimester).

## Lab 2: Genetic algorithm for the Travelling Salesman Problem

Notebook: [`Lab2/genetic_algorithm_tsp.ipynb`](Lab2/genetic_algorithm_tsp.ipynb)

A salesperson must visit every city once and return home by the shortest route. The notebook solves it with a genetic algorithm built from scratch:

```mermaid
flowchart LR
    A[Random routes<br/>initial population] --> B[Fitness<br/>1 / route distance]
    B --> C[Parent selection<br/>random · tournament · proportional]
    C --> D[Crossover]
    D --> E[Mutation<br/>swap cities]
    E --> F[Survivor selection]
    F -->|next generation| B
    F --> G[Best route]
```

- `City` and `Fitness` classes compute distances and route fitness.
- Three parent-selection methods are implemented and compared: random, tournament and fitness-proportional.
- Test sets: [`cities50.txt`](Lab2/cities50.txt) and [`cities500.txt`](Lab2/cities500.txt).

<p align="center"><img src="Lab2/final_plot.png" alt="GA result plot" width="70%"></p>

## Lab 3: Predicting daily Covid-19 deaths in Malaysia

Notebook: [`Lab3.ipynb`](Lab3.ipynb)

Supervised regression on Malaysia's public Covid-19 data (cases, deaths, ICU and PKRC quarantine-centre files) for **1 Jun 2021 to 1 Jan 2022**.

**Pipeline:** filter the date range, group and merge the datasets, check a correlation heat map, drop highly correlated features, explore with scatter, bar and line plots, standardise, then train and tune five models with `RandomizedSearchCV`.

| Model (before tuning, test set) | R² | MAE |
|---|---:|---:|
| **Random forest** | **0.897** | **23.97** |
| XGBoost | 0.884 | 25.35 |
| Multiple regression | 0.767 | 40.27 |
| Neural network | 0.699 | 39.64 |
| Support vector regression | 0.022 | 75.70 |

Tree ensembles clearly beat the linear model and the small neural network on this data. Tuning mattered most for SVR, which went from R² 0.02 to 0.75. Figures are copied from the notebook's saved outputs.

## Run it

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow jupyter
jupyter notebook
```

Run `Lab3.ipynb` from the repository root so it finds the CSV files.

## Files

```
Lab2/genetic_algorithm_tsp.ipynb   GA for the TSP
Lab2/cities50.txt, cities500.txt   city coordinates
Lab2/final_plot.png                result plot
Lab3.ipynb                         Covid-19 death prediction
cases_malaysia.csv, deaths_malaysia.csv, icu.csv, pkrc.csv   public Malaysian Covid-19 data
```

The course brief and the group lab report were removed before publishing, because they belong to the course and include classmates' details.
