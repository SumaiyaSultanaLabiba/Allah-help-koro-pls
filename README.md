# bKash presents NSUCEC Cybernauts Datathon 2026

Salam.  
In this repository, I share my complete experience of participating in my very first Datathon. I am grateful to have joined a wonderful team, Signum, with one of the best team leaders and a supportive fellow. The journey was full of challenges, yet every time Allah guided us in miraculous ways — all praise belongs to Him.

Here, you will find the entire workflow of our industrial‑scale Datathon, documented step by step.

## Challenge: 
build a complete, production-grade churn prediction pipeline —not just a model.Every phase tests a distinct real-world engineering skill.

## Dataset:

ACCOUNT TYPES IN THE DATA

• Customer (85%)  —Retail wallet users —churn prediction target

• Merchant (10%)  —Businesses accepting wallet payments

• Biller   ( 5%)  —Utility companies receiving bill payments



## Full plan when the dataset arrives!!!

## 1) convert to parquet: 
it is better to take all three csv files (even KYC) in parquet using dask

## 2) load them in dask dataframes lazily 
(don't put .compute() unless showing the result)

## 3) whenever load data, 
use column pruning(only load cols you need) and partitioning

## 4) justify (in comment) 
why we have chosen dask over other tools like Spark, Polars etc.(Justify Dask over Spark: Dask is Python-native, zero JVM overhead, and works in notebooks — perfect for a datathon environment.)

## 5) find out the information 
in all 3 files (shape, columns, contents, missing values, .describe() etc)

## 6) clean the data and add churn column
(missing values, convert dtype of columns if required etc)

churn means inactive for 30 days. 'Churn' column might be in 0/1 binary form.

## 7) choose sample 
which we will use for the rest part (stratified sampling on entities might be an option)

## 8) save the sample 
permanently, as we are going to work on this (Document the sampling strategy for safe interactive EDA -4 points)

## 9) exploratory data analysis 
(can use plots, maps etc for better visualization)

## 10) Feature extraction:

--Clearly list all features (>=10, better 15) including recency, frequency, monetary, balance, type-ratio, tenure, service_diversity etc.

--Implement all features properly

--Mention proper reasoning behind considering every feature


## 11) Feature Engineering and Feature quality:

--Show the relation between different features (may use plots)

--find 80% most inportant features (use pareto curve)

--Show the skewness of features

--if the features are noticably skewed, we may transform the class from categorical to binary

--Skewness check: |skew| > 1 needs fixing

--log1p transform: fixes right-skewed data

--Winsorize: caps extreme outliers

--Zero-inflation flag: >20% zeros → add binary flag. Mention indicator flags with semantic rationale.

--Before/after plot: show distribution improved

--Build a table: Feature | Skew raw | Transform applied | Skew after. This is a must step, as mentioned in the workshop slide.


## 12) Detect all class imbalances:

  we may weight the classes accordingly, rather than treating all of them equally

--Quantify imbalance: explain why accuracy is the wrong metric (~5% churn rate: accuracy is useless here)

--class_weight: easiest fix, built into LGBM

--SMOTE: synthetic minority oversampling

--Undersampling: reduce majority class

--AUC / Precision@K: correct metrics for imbalance

--Build a table named 'Strategy comparison' like workshop slide

--Justify final choice in business terms: 'Missing a churner costs more than a false alarm, so we prefer higher recall → class_weight=balanced wins.'


## 13) train model on those selected features:

(Churn detection:'Churn' means inactive for 30 days as mentioned in the workshop)

--train a Logistic Regression as baseline — it shows comparison. LightGBM tuned will be the submission model.

--LightGBM: our main model — fast & accurate

--AUC-ROC: 40% of auto-score

--Avg Precision: 25% — handles imbalance

--Precision@K: 20% — top decile accuracy

--Recall@K: 15% — churn coverage

--Build a table on model comparision as in workshop slide: Model | AUC | AvgPrec |  P@10% | Lift


## 14) Hyper-parameter tuning: 

--Optuna: Bayesian optimization 

--n_trials=100: enough to converge well

--suggest_int/float: define search space

--Convergence plot: score vs iteration chart, report best parameters


--Before vs after show AUC improvement: Use n_trials=50 during the datathon to save time. Note default AUC vs tuned AUC — the improvement is to be shown.

--Decision: is hyperparameter tuning really needed? if yes, then which of the parameters to be tuned?? Explain.


## 15) Explainability:

--SHAP values: feature contribution per prediction. Show Shap values per Feature along with Direction (as a table in workshop slide)

--TreeExplainer: fast SHAP for tree models

--Beeswarm plot: summary of all features

--Dependence plot: one feature's effect

--Leakage audit: check for future data use

--Explain top drivers in plain business language; flag counter-intuitive ones

--Explain the top 3 SHAP features like: 'freq_30d has the highest impact — users with fewer monthly transactions are more likely to churn.'


## 16) Business recs:

--Decision rule with a lift estimate: flag top X% → take action

--Lift table: precision/recall at each threshold (workshop slide)

--Interventions: tied to SHAP insights

--5-slide deck: executive-ready presentation

Link every intervention to a SHAP insight: 'freq_30d is top driver → send re-engagement push notification to low-frequency users 2 weeks before predicted churn.'


## 17) Preparing the files:

a) predictions.csv: ACCOUNT_ID + CHURN_PROB

b) features.md: ≥10 features with rationales. Every feature needs a hypothesis in features.md like 'High recency_days → user disengaged → more likely to churn'.

c) notebook.ipynb: End-to-end runnable code  (or .py pipeline)

d) report.pdf: Model metrics tables + tuning convergence chart. report.pdf is solely a technical resource, containing all of our technical choices throughout the whole process.

e) explainability folder: shap_summary.png  +  dependence plots

f) presentation.pdf: 5-slide executive summary  (.pptx accepted)

  For presentation, at first briefly introduce the model and then show the above summary

   So this should be in two parts: Explanation and Business Recommendation

   i) Explanation of the whole process we followed

  --Rational justification for every decision in each phase in brief

   --Prove that our model is the best 😎

  Explanation should be in this direction: Output->Input

  ii) Business recommendation

   --Make a precise summary on how to deal with each type of customer/handle situations



## 18) Submission:

--Read the workshop slide, and the rulebook 

Ensure that 

--all files are prepared correctly

--all requirements are fulfilled accordingly

--all score metrics are followed properly




## Tips

--Maintain a continuous notebook containing all our thoughts, codes and everything that crossed our mind during the challenge.

-- It is better to take notes in comments/markdown as each portion in the notebook starts. Because as time grows, we may forget why we did any part.


## Timelines

--11 June to 13/14 June: primary online round

--19 June: Final onsite round




