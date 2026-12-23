# Insurance-cost-statistics
What Drives Medical Insurance Charges? A Statistical Analysis
Question

Which factors are associated with higher insurance charges, and are the differences statistically significant?

Data
https://github.com/KanakSharma0308/Insurance-cost-statistics/blob/main/insurance.csv
data/insurance.csv: 1,338 records (1,337 after removing 1 duplicate) with age, sex, BMI, children, smoker, region and charges. Source: Machine-Learning-with-R-datasets, from Brett Lantz's Machine Learning with R. It is a simulated teaching dataset, so the findings do not describe a real insurer.

Methods

Descriptive statistics, 95% confidence interval, Welch t-test, Mann-Whitney U, ANOVA with Tukey HSD, Kruskal-Wallis, chi-square test, OLS regression (linear, log, interaction), HC3 robust errors, Breusch-Pagan test, 5-fold cross-validation.

Results
Mean charges: 13,279 (95% CI 12,629 to 13,929), right-skewed (skew 1.52).
Smokers' mean charges were 3.8x non-smokers' (32,050 vs 8,441; Welch p < 0.001, Cohen's d = 3.16).
Region: ANOVA was significant (p = 0.033) but Kruskal-Wallis was not (p = 0.20), so evidence for a regional difference is weak.
Sex and smoking were associated (chi-square p = 0.006), but the effect was very small (Cramer's V = 0.075).
Adding a BMI x smoker interaction raised adjusted R² from 0.749 to 0.840 and cut cross-validated RMSE from 6,105 to 4,867 (about 20%).
Each extra BMI point went with about 1,467 higher charges for smokers, versus 24 (not significant) for non-smokers.

Run
pip install -r requirements.txt notebook
jupyter notebook analysis.ipynb   # step-by-step version
python analysis.py                # or run as a script
