# Profit-Optimized Fraud Detection : Transaction Fraud Detection

A data science project that can help you to predict whether a transaction is a fraud or not. This kind of project is not only for fun, it can seriously save money from fintech companies.

<div align="center">
    <img alt="Transaction Fraud Detection" src="./reports/figures/display_readme.jpg" width="100%" height="300">
</div>

<br>

## 1. Business Problem 💳🚨

Blocker Fraud Company specializes in detecting fraudulent financial transactions made through mobile devices. Its core product, Blocker Fraud, automatically blocks suspicious transactions to protect customers from financial losses.

The company follows a performance-based service model, where revenue is directly tied to how accurately fraud is detected. Instead of charging a flat subscription fee, clients pay based on the outcomes produced by the fraud detection system.

To accelerate customer acquisition during its expansion in Brazil, Blocker Fraud adopted an aggressive and risk-heavy pricing strategy:

🟢 The company earns 25% of the transaction value when a fraudulent transaction is correctly detected.

🟡 The company earns 5% of the transaction value when a legitimate transaction is incorrectly flagged as fraud.

🔴 The company fully reimburses the customer when a fraudulent transaction is incorrectly classified as legitimate.

With this strategy, Blocker Fraud absorbs the financial risk of incorrect predictions while being highly rewarded for accurate fraud detection.

From the client’s perspective, this is a strong value proposition. Even with a high success fee, customers significantly reduce losses from fraud, and any failure by the detection system is fully compensated by Blocker Fraud.

From the company’s perspective, profitability depends entirely on the quality of the machine learning models. Higher model precision and recall directly increase revenue, while poor model performance can lead to substantial financial losses. Therefore, building a reliable and well-calibrated fraud detection model is critical to business success.

## 2. Business Assumptions 📊💡

Fraud prevention involves identifying fraudulent transactions or banking activities before they cause financial damage or harm institutional reputation.

Key assumptions include:

Financial fraud is unavoidable and occurs across both digital and physical channels.

Investment in fraud detection and security systems is steadily increasing.

According to Febraban’s 2020 Banking Technology Survey, fraud-related losses can reach R$ 1 billion, representing nearly half of annual investments in banking technology focused on information security.

These assumptions justify the need for advanced, data-driven fraud detection solutions.

## 3. Solution Strategy 🧠🤖

To address this problem, an end-to-end data science solution was developed using machine learning to classify transactions as fraudulent or legitimate, while keeping business impact as the primary objective.

Step 01. Data Understanding 📂

The dataset is collected and analyzed to understand its structure, quality, and limitations. Missing values are handled, and descriptive statistics such as mean, median, skewness, kurtosis, and standard deviation are computed to gain initial insights.

Step 02. Feature Engineering 🛠️

Business hypotheses are formulated to guide feature creation. New features are engineered to capture behavioral patterns that may help differentiate fraudulent transactions from legitimate ones.

Step 03. Data Filtering 🔍

Irrelevant columns and invalid records that do not align with business logic are removed. This includes identifiers or values that do not represent realistic transaction behavior.

Step 04. Exploratory Data Analysis 📈

Univariate, bivariate, and multivariate analyses are performed to understand data distributions, relationships, and patterns. The hypotheses defined earlier are tested to validate assumptions about fraud behavior.

Step 05. Data Preparation ⚙️

Data is transformed to improve model learning. This includes scaling, encoding categorical variables, and addressing class imbalance using appropriate resampling or weighting techniques.

Step 06. Feature Selection 🎯

Feature selection methods such as Boruta are applied to identify the most informative variables, reducing dimensionality and minimizing overfitting.

Step 07. Machine Learning Modeling 🤖

Multiple machine learning models are trained and evaluated using cross-validation to assess generalization performance on unseen data.

Step 08. Hyperparameter Tuning 🔧

The best-performing model is fine-tuned to optimize its performance, using the same evaluation metrics applied during model comparison.

Step 09. Model Evaluation & Conclusions ✅

The final model is tested on unseen data to assess real-world performance. Business-focused questions are answered to demonstrate the financial impact and reliability of the solution.

Step 10. Deployment 🚀

The trained model and supporting functions are packaged into a Flask API, enabling integration with production systems for real-time fraud detection.

## 4. Top 3 Data Insights

* #### All the fraud amount is greater than 10.000.

    **TRUE:** The values are greater than 10.000. But it's important to note that the no-fraud values is greater than 100.000 also.

    ![hypothesis2](reports/figures/hypothesis1.png)

* #### 60% of fraud transaction occours using cash-out-type method.

    **FALSE:** The fraud transaction occours in transfer and cash-out type. However they're almost the same value.

    ![hypothesis3](reports/figures/hypothesis2.png)

* #### Values greater than 100.000 occours using transfers-type method.

    **FALSE:** The majority transactions occours in trasnfer-type, however transactions greater than 100.000 occour in cash-out and cash-in too.

    ![hypothesis4](reports/figures/hypothesis3.png)

## 5. Machine Learning Applied

Here's all cross validation results of the machine learning models with their default parameters. The cross validation method is important to show the capacity of the model to learn.

#### Dummy Model

| Balanced Accuracy |  Precision  |    Recall   |      F1     |      Kappa     |
|:-----------------:|:-----------:|:-----------:|:-----------:|:--------------:|
|   0.499 +/- 0.0   | 0.0 +/- 0.0 | 0.0 +/- 0.0 | 0.0 +/- 0.0 | -0.001 +/- 0.0 |

#### Logistic Regression

| Balanced Accuracy |  Precision  |      Recall     |        F1       |      Kappa      |
|:-----------------:|:-----------:|:---------------:|:---------------:|:---------------:|
|  0.565 +/- 0.009  | 1.0 +/- 0.0 | 0.129 +/- 0.017 | 0.229 +/- 0.027 | 0.228 +/- 0.027 |

#### K Nearest Neighbors

| Balanced Accuracy |    Precision    |      Recall     |        F1       |      Kappa      |
|:-----------------:|:---------------:|:---------------:|:---------------:|:---------------:|
|  0.705 +/- 0.037  | 0.942 +/- 0.022 | 0.409 +/- 0.074 | 0.568 +/- 0.073 | 0.567 +/- 0.073 |

#### Support Vector Machine

| Balanced Accuracy |  Precision  |     Recall     |        F1        |      Kappa      |
|:-----------------:|:-----------:|:--------------:|:----------------:|:---------------:|
|  0.595 +/- 0.013  | 1.0 +/- 0.0 | 0.19 +/- 0.026 | 0.319 +/- 0.0373 | 0.319 +/- 0.037 |

#### Random Forest

| Balanced Accuracy |    Precision    |      Recall     |        F1       |      Kappa      |
|:-----------------:|:---------------:|:---------------:|:---------------:|:---------------:|
|  0.865 +/- 0.017  | 0.972 +/- 0.014 | 0.731 +/- 0.033 | 0.834 +/- 0.022 | 0.833 +/- 0.022 |

#### XGBoost

| Balanced Accuracy |    Precision    |      Recall     |       F1       |      Kappa     |
|:-----------------:|:---------------:|:---------------:|:--------------:|:--------------:|
|   0.88 +/- 0.016  | 0.963 +/- 0.008 | 0.761 +/- 0.033 | 0.85 +/- 0.023 | 0.85 +/- 0.023 |

#### LightGBM

| Balanced Accuracy |   Precision  |      Recall     |        F1       |      Kappa      |
|:-----------------:|:------------:|:---------------:|:---------------:|:---------------:|
|  0.701 +/- 0.089  | 0.18 +/- 0.1 | 0.407 +/- 0.175 | 0.241 +/- 0.128 | 0.239 +/- 0.129 |

## 6. Machine Learning Performance

The chosen model was **XGBoost** and it was tuned to improve their parameters and scores. Below there's a table with the capacity of the model to learn.

| Balanced Accuracy |    Precision    |      Recall     |        F1       |      Kappa      |
|:-----------------:|:---------------:|:---------------:|:---------------:|:---------------:|
|  0.881 +/- 0.017  | 0.963 +/- 0.007 | 0.763 +/- 0.035 | 0.851 +/- 0.023 | 0.851 +/- 0.023 |

It's possible to determinize the capacity of the model to generalize using unseen data. In other words, capcity of the model to classify new data as shown.

| Balanced Accuracy | Precision | Recall |   F1  | Kappa |
|:-----------------:|:---------:|:------:|:-----:|:-----:|
|       0.915       |   0.944   |  0.829 | 0.883 | 0.883 |

## 7. Business Results 💰📊

### Revenue from correctly detected fraudulent transactions (25%)

By accurately identifying fraudulent transactions, the company earns 25% of the transaction value, resulting in a total revenue of R$ 60,613,782.88.

### Revenue from false fraud alerts (5%)

When legitimate transactions are incorrectly flagged as fraud, the company still earns 5% of the transaction value, generating R$ 183,866.98 from these cases.

### Loss from missed fraudulent transactions (100% reimbursement)

For fraudulent transactions incorrectly classified as legitimate, the company fully reimburses the customer. This results in a total loss of R$ 3,546,075.42.

### What are the model’s Precision and Accuracy?

On unseen data, the model achieves a balanced accuracy of 91.5% and a precision of 94.4%, indicating strong reliability in identifying fraudulent transactions.

### How reliable is the model in detecting fraud?

The model is able to detect 76.3% ± 3.5% of fraudulent transactions during validation and successfully identifies 82.9% of fraud cases on unseen data, demonstrating strong generalization capability.

### Expected revenue when classifying 100% of transactions using the model

By applying the model to all transactions, the expected revenue reaches R$ 60,797,649.86. Without the model, the current approach generates zero revenue.

### Expected loss when classifying 100% of transactions using the model

Losses due to incorrect classifications amount to R$ 3,546,075.42. In contrast, the current manual or rule-based approach leads to losses of R$ 246,001,206.94.

### Expected profit when using the fraud detection model

With the machine learning model in place, the company can expect a net profit of R$ 57,251,574.44, compared to a loss of R$ -246,001,206.94 using the existing approach.

## 8. Conclusions ✅📌

Despite the dataset being extremely imbalanced, it was possible to perform comprehensive data analysis and build a high-performing machine learning model.

The results demonstrate that a well-designed data science solution can significantly improve fraud detection outcomes and generate substantial business value. By deploying this model, the company can expect a projected profit of R$ 57,251,574.44, highlighting the effectiveness of data-driven decision-making.

## 9. Lessons Learned 🧠📈

Even with highly imbalanced datasets, it is possible to build robust machine learning models when appropriate evaluation metrics and techniques are applied.

Models can successfully learn and detect patterns in classes that represent less than 1% of the total data, when business context and model evaluation are properly considered.

## 10. Next Steps 🚀🔮

Test additional business hypotheses to further refine fraud detection insights.

Apply advanced resampling techniques such as oversampling or undersampling to improve recall and overall model performance.

Deploy the model as a production-ready API using a cloud platform to enable real-time fraud detection and integration with business systems.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details
