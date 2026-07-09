# 🏥 Medical Insurance Cost Prediction

A machine learning project that predicts medical insurance charges based on personal health and demographic factors.

## 📋 Project Overview

This project uses **Linear Regression** to predict insurance costs for individuals. The dataset contains 1,338 insurance records with features like age, BMI, smoking status, and region.

## 📊 Dataset Features

| Feature | Type | Description |
|---------|------|-------------|
| **Age** | Numeric | Person's age in years (18-64) |
| **Sex** | Categorical | Male or Female |
| **BMI** | Numeric | Body Mass Index (15.96-53.13) |
| **Children** | Numeric | Number of children (0-5) |
| **Smoker** | Categorical | Yes or No |
| **Region** | Categorical | Northeast, Northwest, Southeast, Southwest |
| **Charges** | Target | Insurance cost in USD |

## 🔍 Key Insights

### 1. **Age & Charges Relationship**
- Insurance charges **increase with age** for both smokers and non-smokers
- Smokers have significantly **higher charges** at all ages

### 2. **Smoking Impact**
- Smokers pay substantially more for insurance
- Clear separation between smoker and non-smoker charges

### 3. **BMI & Charges Correlation**
- Higher BMI correlates with higher insurance charges
- Smoking status further amplifies this effect

### 4. **Regional Distribution**
- Southeast region: 364 records
- Southwest region: 325 records
- Northwest region: 325 records
- Northeast region: 324 records

### 5. **Charge Distribution**
- Most people have charges between $1,000-$15,000
- Wide range of outliers at higher charge values
- Bimodal distribution influenced by smoking status

## 🛠️ Data Processing

### Steps Applied:
1. ✅ **Data Cleaning**: No missing values, 1 duplicate removed
2. 🔄 **One-Hot Encoding**: Converted categorical features (sex, smoker, region)
3. 📏 **Feature Scaling**: Standardized numerical features for model optimization

### Encoded Features:
- `sex_female`, `sex_male`
- `smoker_no`, `smoker_yes`
- `region_northeast`, `region_northwest`, `region_southeast`, `region_southwest`

## 🤖 Model

**Algorithm**: Linear Regression

**Features Used**: 11 (after encoding)
- 3 numerical features (age, BMI, children)
- 8 encoded categorical features

## 📈 Visualizations Included

- **Line Plot**: Age vs Charges by smoking status
- **Histogram**: Distribution of insurance charges
- **Scatter Plot**: BMI vs Charges correlation
- **Violin Plot**: Charges density by region and sex
- **Pair Plot**: Multi-dimensional feature relationships

## 🚀 How to Use

1. Load the insurance dataset from Kaggle
2. Run preprocessing (One-Hot Encoding & Scaling)
3. Split data into train/test sets
4. Train Linear Regression model
5. Evaluate with MAE, MSE, and R² score

## 📦 Libraries Used

```python
pandas, numpy              # Data manipulation
scikit-learn              # ML & preprocessing
matplotlib, seaborn       # Visualization
kagglehub                 # Dataset loading
```

## 📁 Files

- `Medical_Insurance_Cost_Prediction.ipynb` - Complete analysis notebook

## 💡 Key Findings

> **Smokers are charged 3-4x more** than non-smokers regardless of other factors

> **Age is the second strongest predictor** of insurance costs

> **BMI has a moderate positive correlation** with insurance charges

---

**Dataset Source**: [Kaggle - Insurance Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)

