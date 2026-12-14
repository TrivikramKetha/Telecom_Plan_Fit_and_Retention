# Telecom Plan Fit and Retention

![Python](https://img.shields.io/badge/Python-3-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow-red)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)
![SQL](https://img.shields.io/badge/Database-SQLite-blue)

## Project Overview

UC05 – Telecom Customer Plan Fit and Retention is an end-to-end Data Analytics, Machine Learning and Deep Learning project designed to support telecom customer retention and subscription plan optimization.

The system predicts customer churn risk, identifies customer segments, forecasts next-month internet data consumption and supports customer retention decisions within a maximum review capacity of 8%.

The project combines data engineering, statistical analysis, business analytics and predictive modelling into a unified decision-support solution.

## Business Objectives

- Predict customers who are likely to churn within the next 30 days.
- Identify potential customer churn warning signs.
- Prioritize high-risk customers within the 8% review capacity.
- Analyze customer behaviour and subscription patterns.
- Identify customer segments using unsupervised learning.
- Predict future internet data consumption.
- Identify potential plan upgrade and downgrade opportunities.
- Evaluate hypothetical customer retention costs.
- Support human-supervised business decisions.

## Dataset Information

| Attribute | Description |
|---|---|
| Domain | Telecommunications |
| Expected raw records | 600,000 |
| Expected exact duplicates | 7,200 |
| Expected cleaned records | 592,800 |
| Original format | JSONL |
| Cleaned format | CSV |
| Data period | January–December 2025 |
| Classification target | churn_next_30d |
| Regression target | next_month_data_gb |

Actual record counts are verified during notebook execution.

### Dataset Features

- Customer ID
- Snapshot Month
- Region
- Plan Type
- Contract Type
- Customer Tenure
- Monthly Subscription Fee
- Data Allowance
- Internet Data Usage
- Voice Minutes
- Dropped Call Rate
- Average Download Speed
- Network Outage Duration
- Customer Support Contacts
- Bill Late Days
- Customer Satisfaction Score
- Source Channel
- Ingestion Batch ID

Customer identifiers, ingestion identifiers and future target values are excluded from predictive model inputs.

## Project Architecture

```mermaid
flowchart TD
    A[Raw JSONL Dataset] --> B[HTTP GET Data Intake]
    B --> C[Data Quality and Cleaning]
    C --> D[Cleaned CSV Dataset]
    D --> E[SQL Analysis]
    D --> F[Exploratory Data Analysis]
    F --> G[Business Analytics]
    G --> H[Statistical Analysis]
    D --> I[Data Preprocessing]
    I --> J[Churn Classification]
    I --> K[Deep Learning MLP]
    D --> L[Customer Segmentation]
    I --> M[Data Usage Regression]
    J --> N[Validation Model Selection]
    K --> N
    N --> O[Final Test Evaluation]
    O --> P[Top 8 Percent Review Queue]
    M --> Q[Customer Plan Suitability]
    P --> R[Business Cost Analysis]
    R --> S[Error Analysis]
    Q --> T[Business Decision Support]
    L --> T
    S --> T
    T --> U[Model Saving and Reporting]
```

## Project Implementation – 14 Phases

| Phase | Implementation |
|---|---|
| Phase 1 | Business Understanding |
| Phase 2 | Environment and GPU Setup |
| Phase 3 | Data Intake and Schema Validation |
| Phase 4 | Data Quality and Cleaning |
| Phase 5 | SQL Analysis |
| Phase 6 | Exploratory Data Analysis |
| Phase 7 | Business Analytics |
| Phase 8 | Statistical Analysis |
| Phase 9 | Machine Learning Classification |
| Phase 10 | Customer Segmentation |
| Phase 11 | Deep Learning |
| Phase 12 | Regression and Plan Suitability |
| Phase 13 | Final Model Evaluation |
| Phase 14 | Error Analysis and Reporting |

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Intake | Requests, JSONL, HTTP |
| Database | SQLite, SQL |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Model Persistence | Joblib |
| Development Environment | VS Code, Jupyter Notebook |
| Version Control | Git, GitHub |

## Data Preprocessing

The following preprocessing techniques are implemented:

- Exact duplicate removal
- Missing value identification
- Invalid numerical value handling
- Categorical label standardization
- Numerical data conversion
- Date and time conversion
- Median imputation
- Most frequent imputation
- One-hot encoding
- Standard scaling
- Feature selection
- Target leakage prevention

The original JSONL dataset is preserved, and the cleaned dataset is saved separately in CSV format.

## Exploratory Data Analysis

The project includes visual analysis of:

- Customer churn distribution
- Plan-wise churn rate
- Region-wise churn rate
- Contract-wise churn rate
- Monthly churn trends
- Revenue distribution
- Customer data utilization
- Customer satisfaction
- Network performance
- Customer support contacts
- Feature correlations

## Business Key Performance Indicators

| KPI | Description |
|---|---|
| Total Customers | Number of customers analyzed |
| Churn Rate | Percentage of customers who churned among known outcomes |
| Retention Rate | Percentage of customers who did not churn among known outcomes |
| Recorded Revenue | Total recorded monthly subscription fees |
| ARPU | Average recorded revenue per customer |
| Average Data Usage | Average internet data consumption |
| Customer Satisfaction | Average satisfaction score |
| Network Performance | Download speed and service quality |

## Statistical Analysis

Statistical techniques used in the project include:

- Descriptive statistics
- Correlation analysis
- Approximate 95% confidence interval
- Two-proportion Z-test
- Hypothesis testing
- Annual versus month-to-month contract churn comparison

Statistical associations are interpreted without assuming causation.

## Machine Learning Models

### Classification Models

Three classification models are developed and compared:

| Model | Purpose |
|---|---|
| Logistic Regression | Baseline churn prediction |
| HistGradientBoostingClassifier | Nonlinear churn prediction |
| Multilayer Perceptron | Deep learning-based churn prediction |

### Customer Segmentation

KMeans clustering is used to identify four customer segments based on customer characteristics.

Techniques used:

- Median imputation
- Standard scaling
- Elbow method
- KMeans clustering
- Principal Component Analysis
- Silhouette score
- Cluster profiling

### Deep Learning Architecture

```text
Input Layer
     |
Dense Layer – 64 Neurons (ReLU)
     |
Dropout – 30%
     |
Dense Layer – 32 Neurons (ReLU)
     |
Output Layer – 1 Neuron (Sigmoid)
     |
Customer Churn Risk Score
```

Training techniques:

- Adam optimizer
- Binary cross-entropy
- Class weights
- Early stopping
- Maximum 20 epochs
- Validation-based model evaluation

### Regression Models

| Model | Purpose |
|---|---|
| DummyRegressor | Median prediction baseline |
| HistGradientBoostingRegressor | Next-month data usage prediction |

Regression predictions support potential customer plan suitability analysis.

## Temporal Data Splitting

Instead of random splitting, the project follows a chronological data splitting strategy.

| Dataset | Period |
|---|---|
| Training | January–August 2025 |
| Validation | September–October 2025 |
| Testing | November–December 2025 |

Preprocessing is fitted using training data only for supervised models.

The final classification model is selected using validation performance rather than test performance.

## Model Evaluation Metrics

### Classification

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC using Average Precision
- Confusion Matrix
- Precision@8%
- Recall@8%

### Regression

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Clustering

- Silhouette Score
- Inertia
- Cluster Distribution
- Cluster Profiling

Actual model performance values are recorded in the executed notebook and generated model card.

## Customer Retention Strategy

The system ranks eligible customers according to their predicted churn risk.

```text
Customer Information
        |
Churn Prediction Model
        |
Churn Risk Scores
        |
Descending Risk Ranking
        |
Top 8% Customer Review Queue
        |
Human Verification
        |
Customer Retention Decision
```

The review queue identifies:

- Captured churners
- Missed churners
- Unnecessary contacts
- Eligible customers
- Review capacity utilization

The system assists retention staff rather than making autonomous customer decisions.

## Business Cost Evaluation

| Cost Component | Hypothetical Cost |
|---|---:|
| Missed Churner | 100 units |
| Unnecessary Contact | 5 units |
| Every Review Contact | 1 unit |

### Model-Based Review Cost

```text
Model-Based Cost =
    (Missed Churners × 100)
  + (Unnecessary Contacts × 5)
  + (Review Queue Size × 1)
```

### Do-Nothing Cost

```text
Do-Nothing Cost = Total Actual Churners × 100
```

### Hypothetical Cost Reduction

```text
Cost Reduction = Do-Nothing Cost - Model-Based Cost
```

These costs are hypothetical classroom assumptions and do not represent actual financial savings.

## Customer Plan Suitability

Predicted next-month internet data usage is compared with the customer's existing data allowance.

| Predicted Utilization | Plan Status | Recommendation |
|---|---|---|
| Below 50% | Underutilized | Review potential downgrade |
| 50%–100% | Suitable | Continue existing plan |
| Above 100% | Insufficient | Review potential upgrade |
| Unlimited Plan | Separate Category | Review usage separately |
| Missing or Zero Allowance | Unknown | Verify customer information |

These thresholds are illustrative analytical rules. Final recommendations require human verification.

## Error Analysis

False positives and false negatives are evaluated across:

- Plan Type
- Region
- Contract Type
- Customer Satisfaction Band

Group-wise error analysis helps identify customer groups requiring further investigation and potential model improvements.

Differences in error rates do not automatically establish model bias or unfairness.

## Model Saving and Deployment Preparation

The trained models and preprocessing pipelines are saved locally for future deployment.

```text
Saved_Models/
├── logistic_model.pkl
├── hist_classifier.pkl
├── mlp_model.keras
├── best_classification_model.pkl or .keras
├── classification_preprocessor.pkl
├── kmeans_model.pkl
├── segment_imputer.pkl
├── segment_scaler.pkl
├── segment_names.pkl
├── pca_model.pkl
├── regression_model.pkl
├── baseline_regressor.pkl
├── best_regression_model.pkl
├── regression_preprocessor.pkl
└── model_configuration.json
```

Saved models are reloaded and checked against sample validation predictions.

## Repository Structure

```text
Telecom_Plan_Fit_and_Retention/
│
├── README.md
├── .gitignore
├── Project_Notebook.ipynb
├── UC05_Telecom_Model_Card.md
├── UC05_Telecom_Business_Decision_Note.md
└── UC05_Telecom_Sponsor_Summary.md
```

Large datasets, customer-level CSV files and trained models are excluded from GitHub using `.gitignore`.

The notebook generates these files locally during execution.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/TrivikramKetha/Telecom_Plan_Fit_and_Retention.git
```

### 2. Navigate to the Project Folder

```bash
cd Telecom_Plan_Fit_and_Retention
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn tensorflow requests joblib jupyter
```

Use a Python version compatible with your TensorFlow installation.

### 4. Prepare the Dataset

Obtain an authorized copy of the following dataset and place it inside your local project folder:

```text
UC05_Telecom_Plan_Fit_Unclean_600k.jsonl
```

Update the notebook's dataset folder path according to your local system.

### 5. Start the Local HTTP Server

```bash
python -m http.server 8000 --bind 127.0.0.1
```

### 6. Run the Jupyter Notebook

Open the notebook using VS Code or Jupyter Notebook and execute all cells sequentially.

## Project Deliverables

- End-to-end Jupyter Notebook
- Cleaned CSV Dataset
- SQL Analysis
- Exploratory Data Analysis
- Business KPI Analysis
- Statistical Analysis
- Classification Models
- Customer Segmentation Model
- Deep Learning Model
- Regression Model
- Customer Retention Review Queue
- Group-Wise Error Analysis
- Model Card
- Business Decision Note
- Sponsor Summary
- Saved Models and Preprocessing Pipelines

## Project Limitations

- The dataset covers customer information from 2025.
- Future customer behaviour may change.
- Model predictions may contain errors.
- Churn risk scores may not be calibrated probabilities.
- Customer review capacity is limited to 8%.
- Business cost assumptions are hypothetical.
- Customer plan recommendations require human verification.
- Actual retention effectiveness requires controlled experimentation.

## Future Enhancements

- Interactive Streamlit customer retention dashboard.
- REST API integration using FastAPI.
- Integration with telecom CRM platforms.
- Automated data validation.
- Real-time churn risk prediction.
- Model performance monitoring.
- Data drift detection.
- Automated model retraining.
- Explainable AI integration.
- Controlled customer retention experiments.

## Conclusion

The Telecom Plan Fit and Retention project demonstrates how Data Engineering, SQL, Statistical Analysis, Machine Learning, Deep Learning and Business Analytics can be combined to solve a real-world telecom business problem.

The proposed solution provides a foundation for customer churn prediction, customer segmentation, subscription plan suitability analysis and risk-based retention prioritization.

The system supports human-supervised business decision-making without claiming guaranteed customer retention or actual financial savings.

## Author

**Ketha Trivikram**

B.Tech – Computer Science and Engineering (Artificial Intelligence and Machine Learning)

GitHub: [TrivikramKetha](https://github.com/TrivikramKetha)

---

**If you find this project useful, consider giving the repository a star!**
