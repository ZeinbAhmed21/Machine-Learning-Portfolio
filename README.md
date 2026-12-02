# Machine Learning Portfolio

<p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&labelColor=2b2b2b&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&labelColor=2b2b2b&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/Portfolio-4b5563?style=flat-square&labelColor=2b2b2b" alt="Portfolio"></p>

The index of my machine learning work. Each project lives in its own repository and runs the full pipeline: cleaning, feature work, modelling, evaluation, and the business read at the end.

I care about the evaluation being defensible more than the model being fancy, so every project reports the metric that actually answers its question, not just accuracy.

## Projects

| # | Project | Type | Question it answers | Methods | Repo |
|---|---------|------|---------------------|---------|------|
| 1 | Bank Term Deposit Subscription | Classification | Will a client subscribe to a term deposit? | Logistic Regression, Naive Bayes, SMOTE, PCA, ROC, cross-validation | [Open](https://github.com/ZeinbAhmed21/Bank-Term-Deposit-Subscription-Prediction) |
| 2 | Audi Car Price Prediction | Regression | What is a used Audi worth, given its features? | Linear Regression, Decision Tree, Random Forest, IQR outlier removal | [Open](https://github.com/ZeinbAhmed21/Audi-Car-Price-Prediction) |
| 3 | BigMart Sales Customer Segmentation | Clustering | Which customer and sales groups exist in the data? | K-Means, DBSCAN, PCA, silhouette score | [Open](https://github.com/ZeinbAhmed21/BigMart-Sales-Customer-Segmentation) |

## What a project repository contains

- A notebook that runs start to finish: loading, EDA, cleaning, features, model, evaluation
- The comparison of the models that were tried, with the metric used to choose
- A short README: what the data is, what the result was, how to run it, and what the model does not do
- The findings written in plain language, not only in charts

## Skills shown across the projects

- **Supervised learning**: classification and regression, from baseline to tuned model
- **Unsupervised learning**: clustering and segmentation, with cluster quality measured
- **Evaluation**: cross-validation, ROC/AUC, and picking a metric that fits the problem
- **Data work**: missing values, outliers, encoding, scaling, class imbalance with SMOTE
- **Dimensionality**: PCA for both speed and interpretability

## Tools

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter Notebook

## License

See [LICENSE](LICENSE).
