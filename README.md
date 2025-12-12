\# Prediction on Breast Cancer Types



This is the Final project for BIOSTAT 625 at the University of Michigan.  

This repository contains code and report for building and evaluating statistical learning models to predict malignant vs. benign breast tumors from morphological features.



---



\## 1. Project overview



Breast cancer remains one of the most common cancers worldwide, and early, accurate diagnosis is crucial for patient outcomes. Using the \*\*Wisconsin Diagnostic Breast Cancer\*\* dataset, we investigated how well routinely collected morphological features from digitized tumor images can distinguish benign from malignant tumors.



Our goals were:



1\. Build interpretable and accurate prediction models for malignancy.

2\. Compare several supervised learning approaches:

&nbsp;  - Full (unpenalized) logistic regression  

&nbsp;  - Penalised logistic regression: \*\*LASSO\*\*, \*\*ridge\*\*, \*\*elastic net\*\*  

&nbsp;  - Non-linear model: \*\*random forest\*\*

3\. Assess model stability, variable selection consistency, robustness to measurement error, and the impact of missing data / imputation strategy.

4\. Explore clinically relevant probability thresholds and potential clinical utility via \*\*decision-curve analysis\*\*.



The full methodology and results are documented in `Report.pdf`.



---



\## 2. Data



\- \*\*Dataset:\*\* Wisconsin Diagnostic Breast Cancer  

\- \*\*Outcome:\*\*  

&nbsp; - `diagnosis` — factor with two levels: `B` (benign) and `M` (malignant)

\- \*\*Predictors:\*\*  

&nbsp; - 30 continuous morphological features (mean, standard error, and “worst” values of radius, texture, smoothness, concavity, etc.)

\- \*\*Pre-processing:\*\*

&nbsp; - Removal of non-informative ID variable

&nbsp; - Standardization (z-scoring) of all numeric predictors

&nbsp; - Stratified split into \*\*training (80%)\*\* and \*\*test (20%)\*\* sets, preserving class balance



The cleaned data used in the analysis is stored as `data.csv`.



---



\## 3. Methods



\### 3.1 Models



We fitted the following models on the training set:



1\. \*\*Baseline logistic regression\*\*

&nbsp;  - Standard logistic regression including all predictors.

2\. \*\*Penalised logistic regression\*\* using `glmnet`

&nbsp;  - \*\*LASSO\*\* (α = 1)

&nbsp;  - \*\*Ridge\*\* (α = 0)

&nbsp;  - \*\*Elastic net\*\* (α = 0.5)

&nbsp;  - Tuning parameter λ chosen by \*\*10-fold cross-validation\*\*

&nbsp;  - We considered:

&nbsp;    - `lambda\_min` (“weak” penalty, best CV deviance)

&nbsp;    - `lambda\_1se` (“mid” model, 1-SE rule)

&nbsp;    - a stronger penalty (`lambda\_1se+5` steps) as a very sparse model

3\. \*\*Random forest\*\* using `randomForest`

&nbsp;  - Trained only on predictors selected by the LASSO `lambda\_1se` model

&nbsp;  - 500 trees, `mtry ≈ sqrt(p\_selected)`



\### 3.2 Evaluation



\- Primary evaluation on the \*\*held-out test set (20%)\*\*:

&nbsp; - Accuracy, sensitivity, specificity

&nbsp; - Area under the ROC curve (\*\*AUC\*\*) via `pROC`

&nbsp; - Precision–recall curves and AUPRC (not all shown in README)

\- \*\*Repeated stratified 5-fold cross-validation\*\* on the training set:

&nbsp; - 5 folds × 20 repetitions = 100 train/validation splits

&nbsp; - Compared full logistic regression, LASSO (`lambda\_1se`), and random forest

\- \*\*Formal model comparison on test set:\*\*

&nbsp; - \*\*DeLong tests\*\* for pairwise AUC differences (correlated ROC curves)

&nbsp; - \*\*McNemar tests\*\* for paired differences in accuracy and specificity

\- \*\*Threshold selection for the final LASSO model:\*\*

&nbsp; - Fixed cutoff \*\*0.5\*\*

&nbsp; - \*\*Youden index\*\* (maximising sensitivity + specificity − 1)

&nbsp; - Smallest cutoff achieving at least \*\*95% sensitivity\*\*, then maximising specificity

\- \*\*Decision-curve analysis:\*\*

&nbsp; - Net benefit of LASSO vs “treat all” and “treat none” strategies for threshold probabilities 0.05–0.50

\- \*\*Stability and robustness analyses:\*\*

&nbsp; - \*\*Bootstrap resampling (B = 200)\*\* of the training set:

&nbsp;   - Refit LASSO (`lambda\_1se`), full logistic, and random forest

&nbsp;   - Evaluate test-set AUC and obtain bootstrap mean and percentile 95% CIs

&nbsp;   - Record LASSO variable selection frequencies

&nbsp; - \*\*Measurement-error simulations:\*\*

&nbsp;   - Added multiplicative Gaussian noise to the 10 most frequently selected predictors (e.g. `radius\_worst`, `texture\_worst`, `concave.points\_\*`, etc.)

&nbsp;   - Re-evaluated LASSO test-set AUC under moderate (10%) and larger (30%) noise

&nbsp; - \*\*Missing-data experiment:\*\*

&nbsp;   - Introduced approx. 5% \*\*MCAR\*\* + 5% \*\*MAR\*\* missingness across numeric predictors (MAR driven by `radius\_worst`)

&nbsp;   - Compared:

&nbsp;     - Complete-case LASSO

&nbsp;     - Mean-imputed LASSO

&nbsp;     - MICE-imputed LASSO

&nbsp;   - All tuned with 10-fold CV and evaluated on the original complete test set



---



\## 4. Key results



Numbers below are approximate; see `Report.pdf` for full tables and CIs.



\### 4.1 Test-set performance



\- All models achieved \*\*very strong discrimination\*\* (AUC ≈ 0.98–0.99).

\- \*\*Baseline logistic regression\*\*

&nbsp; - Accuracy ≈ \*\*0.965\*\*, AUC ≈ \*\*0.983\*\*

\- \*\*Penalised logistic models\*\*

&nbsp; - LASSO `lambda\_min` (“weak”): highest accuracy and specificity  

&nbsp;   - Accuracy ≈ \*\*0.982\*\*, Sensitivity ≈ 0.957, Specificity = 1.00, AUC ≈ 0.987

&nbsp; - LASSO `lambda\_1se` (“mid”): chosen as \*\*final model\*\*

&nbsp;   - Accuracy ≈ \*\*0.965\*\*, Sensitivity ≈ 0.936, Specificity ≈ 0.985, AUC ≈ \*\*0.988\*\*

&nbsp;   - Much \*\*sparser\*\* and more interpretable, with essentially \*\*no loss in AUC\*\*

&nbsp; - Ridge and elastic net had performance very similar to LASSO.

\- \*\*Random forest\*\*

&nbsp; - Accuracy ≈ \*\*0.939\*\*, AUC ≈ \*\*0.977\*\*

&nbsp; - No clear improvement over penalised logistic regression.



\### 4.2 Internal validation (repeated CV)



\- Mean AUC:

&nbsp; - LASSO (`lambda\_1se`) ≈ \*\*0.993\*\*

&nbsp; - Random forest ≈ \*\*0.992\*\*

&nbsp; - Full logistic regression ≈ \*\*0.981\*\*

\- Logistic regression also showed \*\*higher variability\*\* across folds (larger SD of AUC and accuracy), suggesting less stable generalisation.



\### 4.3 Statistical comparisons



\- DeLong tests and McNemar tests showed \*\*no statistically significant differences\*\* in AUC, accuracy, or specificity between LASSO, ridge, elastic net, and random forest on the test set.

\- Given similar discrimination but clearer sparsity / interpretability, we selected \*\*LASSO with `lambda\_1se`\*\* as the primary model.



\### 4.4 Variable selection and stability



\- The `lambda\_1se` LASSO model selected a small subset of predictors, including for example:

&nbsp; - `radius\_worst`, `texture\_mean`, `texture\_worst`,

&nbsp; - `concavity\_mean`, `concave.points\_mean`, `concave.points\_worst`,

&nbsp; - `smoothness\_worst`, `symmetry\_worst`.

\- Bootstrap selection frequencies indicated that variables such as \*\*`radius\_worst`\*\* and \*\*`texture\_worst`\*\* were chosen in >90% of bootstrap samples, highlighting them as highly stable and influential predictors.



\### 4.5 Robustness



\- \*\*Measurement error:\*\* injecting 10–30% multiplicative noise into the top 10 predictors led to only \*\*modest reductions in AUC\*\*, and the model still retained excellent discrimination.

\- \*\*Missing data:\*\* under ≈10% mixed MCAR + MAR missingness,

&nbsp; - Complete-case, mean-imputed, and MICE-imputed LASSO models all achieved \*\*AUC ≈ 0.986\*\*.

&nbsp; - Complete-case analysis had slightly higher accuracy but at the cost of discarding ~20% of subjects.



\### 4.6 Decision-curve analysis



\- Across threshold probabilities from \*\*0.05 to ~0.40\*\*, the LASSO model showed \*\*higher net benefit\*\* than both “treat all” and “treat none”.

\- This suggests that using the LASSO-based risk score to guide biopsy / further work-up could reduce unnecessary interventions while maintaining high sensitivity.



---



\## 5. Repository structure



```text

Prediction-on-Breast-Cancer-Types/

├── Report.Rmd      # Main R Markdown analysis script

├── Report.pdf      # Compiled report (knit from Report.Rmd)

├── data.csv        # Cleaned Wisconsin Diagnostic Breast Cancer dataset

├── refs.bib        # Bibliography for the report

├── .gitignore      # Files ignored by Git

└── README.md       # This file



