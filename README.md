# Restaurant Customer Satisfaction & Sentiment Classification

## Project Overview

This project analyzes Yelp reviews from restaurants in Arizona to identify factors associated with positive and negative customer experiences.

The objective is to combine exploratory data analysis, natural language processing (NLP), and machine learning to better understand customer satisfaction and identify opportunities for operational improvement.

## Dataset Overview

- 100,000 review records in the original course dataset
- 3,512 Arizona restaurant reviews analyzed
- 208 restaurants represented
- 3,089 reviews used for binary sentiment classification

## Tools and Techniques

- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Logistic Regression

## Methodology

1. Imported and combined restaurant business and review datasets.
2. Filtered the data to include restaurants located in Arizona.
3. Conducted exploratory data analysis on customer ratings.
4. Identified common words and restaurant experience aspects in customer reviews.
5. Applied TF-IDF to transform review text into numerical features.
6. Developed a logistic regression classification model.
7. Evaluated model performance using an 80/20 stratified train-test split.

## Exploratory Data Analysis

Customer reviews were classified into three satisfaction groups:

- Negative: 1–2 stars
- Neutral: 3 stars
- Positive: 4–5 stars

![Review Rating Distribution](visualizations/review_rating_distribution.png)

Approximately 69% of the restaurant reviews were classified as positive, while 19% were negative and 12% were neutral.

## Customer Experience Analysis

Seven restaurant experience aspects were identified using keyword analysis:

- Food Quality
- Service
- Wait Time
- Order Experience
- Price/Value
- Atmosphere
- Management

![Customer Experience Comparison](visualizations/review_aspect_comparison.png)

Order experience and wait time showed the largest differences in mention frequency between positive and negative reviews.

## Machine Learning Model

A logistic regression model was developed to distinguish positive from negative customer reviews based on review text. Neutral reviews were excluded from the binary classification model.

TF-IDF was fitted on the training data and then applied to the test data to prevent information from the test set from influencing feature extraction.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Training Reviews | 2,471 |
| Testing Reviews | 618 |
| Majority-Class Baseline Accuracy | 78.64% |
| Logistic Regression Accuracy | 91.42% |
| Negative Review Recall | 87.12% |
| Negative Review F1-Score | 0.81 |
| Positive Review F1-Score | 0.94 |

![Confusion Matrix](visualizations/review_confusion_matrix.png)

The model correctly classified 565 of 618 test reviews, including 115 of 132 negative reviews.

## Key Findings

- Order experience was mentioned in 42.81% of negative reviews compared to 22.73% of positive reviews.
- Wait time was mentioned in 39.94% of negative reviews compared to 25.66% of positive reviews.
- Food quality was mentioned in approximately 80% of both positive and negative reviews.
- The classification model exceeded the majority-class accuracy baseline by approximately 12.78 percentage points.

## Business Recommendations

Based on the analysis, restaurants could:

- Review recurring ordering complaints and improve ordering processes.
- Monitor wait times and improve communication with customers.
- Analyze food-quality feedback to identify recurring concerns.
- Incorporate sentiment classification into customer feedback monitoring.

## Limitations

The analysis is based on a historical sample of Arizona restaurant reviews. Keyword mentions do not necessarily indicate dissatisfaction with a specific aspect.

## Data Source

This project uses a course-provided sample of the Yelp Academic Dataset.

## Python Analysis

[View the Jupyter Notebook](Restaurant_Customer_Satisfaction_Analysis.ipynb)

## Project Context

This project was completed as part of the Master of Science in Business Analytics program at Arizona State University.
