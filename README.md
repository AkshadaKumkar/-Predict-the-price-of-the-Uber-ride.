#Uber Fare Price Prediction using Machine Learning

#Project Overview

This project predicts the fare price of an Uber ride based on pickup and drop-off locations using Machine Learning regression algorithms. The project includes data preprocessing, outlier detection, correlation analysis, and implementation of multiple regression models for performance comparison.

# Objectives

- Preprocess the Uber Fare dataset.
- Detect and remove outliers.
- Analyze feature correlations.
- Build and train multiple regression models.
- Compare model performance using evaluation metrics.

#📂 Dataset

*Dataset Name:** Uber Fares Dataset

**Source:Kaggle

🔗 https://www.kaggle.com/datasets/yasserh/uber-fares-dataset

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

# Project Workflow

#Data Preprocessing

- Load the dataset
- Handle missing values
- Remove duplicate records
- Convert datetime into useful features
- Select relevant features
- Prepare dataset for training
# 2. Outlier Detection
Outliers are identified using:

- Box Plot
- Interquartile Range (IQR)

Extreme fare values and abnormal coordinates are removed to improve model performance.
#3. Correlation Analysis
Correlation between numerical features is analyzed using:

- Correlation Matrix
- Heatmap

This helps identify the most influential features for fare prediction.
#4. Machine Learning Models

The following regression algorithms are implemented:

- Linear Regression
- Ridge Regression
- Lasso Regression

### 5. Model Evaluation

Models are evaluated using:

- R² Score
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

## 📊 Workflow Diagram

```
Dataset
   │
   ▼
Data Preprocessing
   │
   ▼
Outlier Detection
   │
   ▼
Correlation Analysis
   │
   ▼
Feature Selection
   │
   ▼
Train-Test Split
   │
   ▼
Linear Regression
Ridge Regression
Lasso Regression
   │
   ▼
Model Evaluation
   │
   ▼
Performance Comparison
## 📚 Python Libraries

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
## 📌 Expected Outcome

- Clean and preprocessed dataset
- Outlier-free training data
- Correlation visualization
- Trained Linear, Ridge, and Lasso Regression models
- Performance comparison using multiple evaluation metrics
- Prediction of Uber ride fares with good accuracy

#👩‍💻 Author

**Akshada Kumkar**
- Computer Engineering Student
- AI & Machine Learning Enthusiast
- Python Developer
- Data Analytics Learner

---

#⭐ If you found this project useful, don't forget to Star ⭐ the repository.
