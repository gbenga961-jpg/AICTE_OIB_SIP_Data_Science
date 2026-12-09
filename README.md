# AICTE OIB-SIP Data Science Internship

This repository documents my work, practical learning, and project submissions for the **AICTE Oasis Infobyte (OIB-SIP) Data Science Internship Program**.

The internship provides hands-on experience in data analysis, data preprocessing, exploratory data analysis (EDA), visualisation, and machine learning through five practical assignments.

## Internship Objectives

- Develop practical Python programming and data science skills.
- Learn to clean, prepare, and analyse datasets.
- Apply exploratory data analysis and data visualisation techniques.
- Understand and implement machine learning algorithms.
- Evaluate model performance and communicate findings.
- Build a structured and reproducible project portfolio.

## Projects

| No. | Project | Description | Status |
|---|---|---|---|
| 01 | Iris Flower Classification | Exploratory analysis and machine learning classification of Iris flower species. | Completed |
| 02 | Unemployment Analysis with Python | Analysis of unemployment trends, regional differences, and changes during the COVID-19 period in India. | Completed |
| 03 | Car Price Prediction | Analysis and prediction of car prices using machine learning. | Completed |
| 04 | SMS Spam Detection | Text preprocessing, TF-IDF feature extraction, and machine learning classification of SMS messages. | Completed |
| 05 | Sales Prediction | Analysis and prediction of sales using machine learning. | Upcoming |

---

## Project 1: Iris Flower Classification

**Objective:** Explore the Iris dataset and develop machine learning models to classify flowers into their respective species using their measurements.

**Dataset:** The built-in Iris dataset from Scikit-learn, containing 150 observations, three flower species, and four measurement features.

### Work Completed

- Loaded and inspected the dataset.
- Examined data structure, distributions, and descriptive statistics.
- Checked data quality and missing values.
- Performed exploratory data analysis and visualisation.
- Examined relationships and correlations between numerical features.
- Prepared training and testing datasets.
- Trained and evaluated Logistic Regression, K-Nearest Neighbours (KNN), and Decision Tree classifiers.
- Compared model performance using accuracy, confusion matrices, classification metrics, and stratified five-fold cross-validation.

### Key Findings

- All three models achieved **93.33% test accuracy**, correctly classifying 28 of the 30 test observations.
- Logistic Regression and KNN both achieved a mean cross-validation accuracy of **95.83%**.
- Logistic Regression was selected as the preferred model because it achieved the same test accuracy as the alternatives while offering a relatively simple classification approach.
- The classification errors occurred between Versicolor and Virginica; Setosa was correctly classified in the test results.

### Limitation

The test-set results were examined during model comparison and selection. Therefore, the test set does not represent a completely independent final evaluation of the selected model. The relatively small dataset also limits how broadly the results can be generalised.

**Notebook:** [01_iris_data_exploration.ipynb](task_01_iris_classification/notebooks/01_iris_data_exploration.ipynb)

---

## Project 2: Unemployment Analysis with Python

**Objective:** Explore unemployment trends in India using two datasets, examining regional patterns, monthly changes, rural–urban differences, and changes across the pre-COVID and COVID periods.

### Datasets

The analysis used two datasets:

1. `Unemployment in India.csv`
2. `Unemployment_Rate_upto_11_2020.csv`

The datasets have different structures and coverage periods. The first includes rural and urban observations, while the second provides monthly regional observations without a rural–urban split.

### Work Completed

- Loaded and inspected both datasets.
- Investigated missing values, blank records, duplicates, and data types.
- Standardised date fields and validated date ranges.
- Examined unusual values and potential outliers using the Interquartile Range (IQR) method.
- Analysed unemployment distributions and descriptive statistics.
- Investigated regional and monthly unemployment patterns.
- Compared rural and urban unemployment using matched region-month observations.
- Examined relationships between unemployment, estimated employment, and labour participation rate.
- Compared descriptive averages across selected pre-COVID and COVID periods.

### Key Findings

- The unemployment distributions in both datasets were positively skewed, indicating that relatively high unemployment observations extended the distributions towards the upper end.
- In the second dataset, Haryana had the highest regional mean unemployment rate, while Meghalaya had the lowest.
- April and May 2020 showed a pronounced increase in average unemployment rates in the second dataset.
- In 355 matched region-month observations, the urban unemployment rate was higher on average than the rural rate by approximately **2.78 percentage points**.
- The pooled correlations between unemployment rate and labour participation rate, and between unemployment rate and estimated employment, were weak.
- The descriptive comparison showed higher average unemployment during the selected COVID-period observations than during the selected pre-COVID period.

### Limitations and Considerations

- The two datasets have different structures and coverage periods; their overall averages should not be treated as directly equivalent.
- Estimated employed values are counts, not unemployment rates.
- Regional averages are not population-weighted national estimates.
- Correlation does not establish causation.
- The observed changes during the COVID period do not, by themselves, establish that COVID-19 caused every change.
- Potential outliers were investigated rather than automatically removed.
- The raw CSV datasets are not included in this public repository. They remain local; anyone reproducing the analysis will need to obtain their own copies.

**Notebook:** [02_unemployment_analysis.ipynb](task_02_unemployment_analysis/notebooks/02_unemployment_analysis.ipynb)

---

## Project 3: Car Price Prediction

**Objective:** Analyse used-car listing data and develop machine learning regression models to predict selling prices based on vehicle characteristics.

**Dataset:** Vehicle dataset from CarDekho, containing 4,340 records and eight original columns. The dataset was obtained from [Kaggle – Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho).

### Work Completed

- Loaded and inspected the dataset, examining its structure, data types, descriptive statistics, and data quality.
- Investigated missing values, duplicate records, unusual values, and categorical inconsistencies.
- Removed 763 exact duplicate records, leaving 3,577 observations for analysis.
- Performed feature engineering by extracting vehicle brands and calculating car age using 2020 as the reference year.
- Conducted exploratory data analysis to examine selling-price distributions, fuel-type differences, and the relationship between car age and selling price.
- Examined numerical correlations and addressed the redundancy between vehicle year and engineered car age.
- Prepared numerical and categorical features using a Scikit-learn preprocessing pipeline with one-hot encoding.
- Split the data into training and testing sets using an 80:20 ratio.
- Trained and evaluated Linear Regression and Random Forest regression models.
- Compared model performance using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).
- Examined Random Forest feature importance, prediction residuals, actual-versus-predicted values, and errors across selling-price ranges.
- Applied five-fold cross-validation to assess model performance across multiple training subsets.

### Key Findings

- Removing 763 exact duplicate records reduced the dataset from 4,340 to 3,577 observations.
- The selling-price distribution was strongly positively skewed, with a skewness value of approximately **5.45**.
- Vehicle age and kilometres driven showed negative correlations with selling price, while vehicle year showed a positive correlation.
- Random Forest outperformed Linear Regression on the test dataset across all three evaluation metrics.
- Random Forest achieved a test MAE of approximately **₹158,390.45**, RMSE of **₹364,646.56**, and R² of **0.5872**.
- The three most important encoded features were transmission type, car age, and kilometres driven.
- Prediction errors were substantially larger among higher-priced vehicles, although some of the higher-price groups contained relatively few observations.
- Five-fold cross-validation produced a mean R² of approximately **0.6531**.

### Limitations and Considerations

- The dataset does not provide a unique listing identifier; therefore, identical records were treated as duplicates during cleaning, although they could represent separate genuine listings.
- Car age was calculated using 2020 as a reference year because a specific listing date was not available.
- The dataset does not include all factors that may influence selling prices, such as detailed vehicle condition, exact model variants, and maintenance history.
- Some categorical features contain rare categories, which may limit the model's ability to learn reliable patterns for those categories.
- The test-set performance was less favourable than the average cross-validation performance; this difference should be considered when interpreting model generalisation.
- Feature importance indicates the model's reliance on encoded features, not causal relationships.
- The results are based on the available dataset and should not be treated as guaranteed market valuations.

**Notebook:** [03_car_price_prediction.ipynb](task_03_car_price_prediction/notebooks/03_car_price_prediction.ipynb)

**Dataset source:** [Kaggle – Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)


---


---

## Project 4: SMS Spam Detection with Machine Learning

**Objective:** Develop machine learning classification models to distinguish spam messages from legitimate messages (ham) using text preprocessing and TF-IDF feature extraction.

**Dataset:** UCI SMS Spam Collection dataset, containing 5,574 English SMS messages:
- 4,827 ham messages (86.60%).
- 747 spam messages (13.40%).

**Note:** Although the official internship task is titled Email Spam Detection, the supplied dataset contains SMS messages. Therefore, this project evaluates SMS spam classification and does not establish performance on email data.

### Work Completed

- Loaded and validated the SMS Spam Collection dataset.
- Investigated discrepancies in the initial data-loading results and verified the complete 5,574 records.
- Examined class distribution and message-length characteristics.
- Conducted exploratory text analysis, including word-frequency and token investigations.
- Preprocessed message text and investigated messages that became empty during the initial preprocessing process.
- Split the dataset into training and testing subsets.
- Applied Term Frequency–Inverse Document Frequency (TF-IDF) to transform text messages into numerical features.
- Developed two classification models: Multinomial Naive Bayes and Logistic Regression.
- Evaluated model performance using accuracy, precision, recall, F1-score, and confusion matrices.
- Applied five-fold cross-validation to examine model performance across different training subsets.
- Compared model results and documented limitations and recommendations.

### Model Evaluation Results

The following results were obtained on the held-out test dataset:

| Evaluation Metric | Multinomial Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 97.31% | 97.67% |
| Spam Precision | 100.00% | 100.00% |
| Spam Recall | 79.87% | 82.55% |
| Spam F1-score | 88.81% | 90.44% |

### Cross-Validation Results

Five-fold cross-validation produced the following mean scores:

| Evaluation Metric | Multinomial Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 96.61% | 96.08% |
| Spam Precision | 99.78% | 98.05% |
| Spam Recall | 74.93% | 72.25% |
| Spam F1-score | 85.55% | 83.15% |

### Key Findings

- The dataset contained an imbalanced class distribution, with ham messages representing 86.60% and spam messages 13.40%.
- Both models achieved strong test-set classification performance.
- Both models achieved 100% spam precision on the held-out test set.
- Logistic Regression achieved higher test accuracy, spam recall, and spam F1-score than Multinomial Naive Bayes.
- Multinomial Naive Bayes achieved higher mean cross-validation scores across the reported evaluation metrics.
- The difference between the test-set and cross-validation results highlights the importance of evaluating model performance across multiple data splits.

### Limitations and Considerations

- The dataset contains SMS messages, not email messages; the findings should not automatically be generalised to email spam detection.
- The dataset has an imbalanced class distribution, which makes accuracy alone insufficient for evaluating classification performance.
- The models were evaluated using a particular dataset and experimental setup; performance on new messages may differ.
- The cross-validation and held-out test results provide different perspectives on model performance and should be interpreted together.
- The project is an educational machine learning exercise and does not represent a production-ready spam filtering system.

**Notebook:** [04_sms_spam_detection.ipynb](task_04_spam_detection/notebooks/04_sms_spam_detection.ipynb)

**Dataset source:** [UCI Machine Learning Repository – SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

## Tools and Technologies

The projects use or may use the following tools and technologies as the internship progresses:

- **Programming:** Python
- **Development environment:** Jupyter Notebook, VS Code
- **Data manipulation:** Pandas, NumPy
- **Data visualisation:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn
- **Version control:** Git and GitHub

## Repository Structure

```text
AICTE_OIB_SIP_Data_Science/
│
├── docs/
│
├── notebooks/
│
├── task_01_iris_classification/
│   └── notebooks/
│       └── 01_iris_data_exploration.ipynb
│
├── task_02_unemployment_analysis/
│   ├── data/
│   │   └── raw/                 # Local datasets; not committed
│   └── notebooks/
│       └── 02_unemployment_analysis.ipynb
│
├── task_03_car_price_prediction/
├── task_04_spam_detection/
├── task_05_sales_prediction/
│
└── README.md
```

*Note: The structure will be expanded as the remaining projects and their supporting files are completed. The local `.venv` environment and private raw datasets are not part of the public repository.*

## Learning Outcomes

Through these projects, I am developing practical experience in:

- Python programming for data science.
- Data inspection, cleaning, and preprocessing.
- Exploratory data analysis and statistical interpretation.
- Data visualisation and communicating analytical findings.
- Machine learning model training and evaluation.
- Comparing models and interpreting their limitations.
- Organising projects and maintaining version control with Git and GitHub.





**Completed: 4 of 5 projects**
This repository will be updated as I progress through the remaining internship assignments.