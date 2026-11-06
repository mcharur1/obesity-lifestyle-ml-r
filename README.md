# Which Lifestyle Habits Predict Obesity? Six Models Compared in R
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) 
![caret](https://img.shields.io/badge/caret-276DC3?style=flat-square) 
![Poisson](https://img.shields.io/badge/Poisson-Regression-E34F26?style=flat-square) 
![SVM](https://img.shields.io/badge/SVM-3_kernels-8E44AD?style=flat-square) 

Group project for *Applied Machine Learning and Predictive Modelling I* (FS26, MSc Applied Data Science & AI).
We analyse 2,111 survey records on eating habits, physical activity and lifestyle, and compare six modelling approaches, each answering a different question.

## Authors

| Name | GitHub |
|---|---|
| Margarita Arias | [@mcharur1](https://github.com/mcharur1) |
| Havva Seda Dülger | |
| Michael Ryan | |

## Models and targets

| Model | Target | R packages |
|---|---|---|
| Linear model | log(Weight) | stats |
| Generalised additive model (GAM) | log(Weight) | mgcv |
| Logistic regression (ROC-based threshold tuning) | Calorie monitoring (yes/no) | stats, pROC |
| Poisson regression | Main meals per day | stats |
| Support vector machine (linear, radial, polynomial kernels; cross-validated tuning) | Obesity level (7 classes) | e1071, kernlab, caret |
| Neural network (one hidden layer) | Obesity level (7 classes) | nnet, caret |

## Repository structure

```
├── data/Obesity.csv                 Raw dataset (unmodified)
└── report/
    ├── obesity-ml-report.Rmd        R Markdown source
    └── obesity-ml-report.html       Knitted report
```

## How to run

1. Open `report/obesity-ml-report.Rmd` in RStudio.
2. Install the packages:
   ```r
   install.packages(c("tidyverse", "caret", "e1071", "kernlab", "nnet", "mgcv", "pROC", "plotly"))
   ```
3. Click **Knit**. The data is read from `../data/Obesity.csv`.

## Team contributions

All three of us did exploratory data analysis, preprocessing, model comparison and reporting. Model work was split as follows:

- **Margarita Arias**: Poisson regression; SVM with kernel comparison and hyperparameter tuning.
- **Michael Ryan**: linear model; GAM.
- **Havva Seda Dülger**: logistic regression (including threshold tuning); SVM with kernel comparison and hyperparameter tuning; neural network (nnet) and its limitations.

## Data

Obesity Estimation Dataset, UCI Machine Learning Repository [1]. Please note that, according to the dataset documentation, most records were generated synthetically (SMOTE), so results describe this dataset and may not generalise to real populations.

[1] F. M. Palechor and A. De la Hoz Manotas, "Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico," *Data in Brief*, vol. 25, 2019.

## Generative AI usage

AI was mainly used for debugging R syntax errors and deepening classroom knowledge. It was not used to produce invented data, results or interpretations, or to write content from scratch. Details are in the report appendix.
