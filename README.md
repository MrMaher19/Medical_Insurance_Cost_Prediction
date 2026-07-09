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

### 1. **Age & Charges Relationship** 📈
- Insurance charges **increase with age** for both smokers and non-smokers
- Smokers have significantly **higher charges** at all ages

```
Charges ($)
    │     
63k │     ╱╱╱╱╱╱  (Smokers - steep rise)
    │    ╱
35k │   ╱
    │  ╱
13k │ ╱╱╱╱╱╱ (Non-smokers - gradual rise)
    │╱
  1k └──────────────────────────
    18  30  45  60  (Age)
```

### 2. **Smoking Impact** ⚠️
- **Smokers pay 3-4x more** than non-smokers
- Strongest predictor of insurance charges
- Clear separation in charge distributions

```
Cost Comparison:
┌─────────────────────────────┐
│ Non-Smoker:  $8,800 avg     │  
│ Smoker:    $32,000 avg      │  (3.6x higher!)
└─────────────────────────────┘
```

### 3. **BMI & Charges Correlation** 💪
- Higher BMI = Higher charges
- Effect is stronger for smokers
- Moderate positive correlation

```
Charges vs BMI:
63k │                    ● ● ●  (Smokers)
    │                 ●●●●●●●●
    │
35k │              ●●
    │           ●●
    │        ●●
13k │    ●●●●●●●●●●
    │  ●●●●●●
 1k │ ●●
    └────────────────────────
      16   30   45   53 (BMI)
```

### 4. **Regional Distribution** 🌍
```
Region Breakdown (fairly balanced):

Southeast: ████████████████ 364 (27%)
Southwest: ███████████████  325 (24%)
Northwest: ███████████████  325 (24%)
Northeast: ███████████████  324 (24%)
```

### 5. **Charge Distribution** 📊
```
Distribution Chart:
Frequency
   │    ╱╲
   │   ╱  ╲    ╱╲
   │  ╱    ╲  ╱  ╲
   │ ╱      ╲╱    ╲
   ├─────────────────────────
   $1k    $13k   $63k (Charges)
   
Stats:
   Mean:    $13,270
   Median:  $9,382
   Range:   $1,122 - $63,770
   
   ↓ Bimodal Pattern ↓
   Left peak:  Non-smokers
   Right peak: Smokers
```

## 🛠️ Data Processing

### Steps Applied:
1. ✅ **Data Cleaning**: 
   - No missing values found
   - 1 duplicate row removed
   - Final dataset: 1,338 records

2. 🔄 **One-Hot Encoding**: 
   - Converted categorical features to binary columns
   - sex: male/female
   - smoker: yes/no
   - region: 4 regions

3. 📏 **Feature Scaling**: 
   - Standardized numerical features
   - Better model performance

### Encoded Features:
```
sex_female, sex_male
smoker_no, smoker_yes
region_northeast, region_northwest, region_southeast, region_southwest
```

## 🤖 Model

**Algorithm**: Linear Regression

**Input Features**: 11 (after encoding)
```
Numerical:  age, BMI, children
Categorical: sex, smoker, region (encoded to 8 binary features)
```

**Target**: charges (insurance cost in USD)

**Performance Metrics**:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)  
- R² Score

## 📊 Dataset Statistics

| Metric | Value |
|--------|-------|
| Total Records | 1,338 |
| Missing Values | 0 |
| Duplicates Found | 1 |
| Average Age | 39.2 years |
| Average BMI | 30.7 |
| Average Charges | **$13,270** |
| Min Charges | $1,122 |
| Max Charges | $63,770 |

## 📈 Visualizations in Notebook

1. **Line Plot**: Age vs Charges by smoking status
   - Shows trend for both smokers and non-smokers
   
2. **Histogram**: Distribution of insurance charges
   - Reveals bimodal pattern
   
3. **Scatter Plot**: BMI vs Charges correlation
   - Shows relationship with smoking status overlay
   
4. **Violin Plot**: Charges density by region and sex
   - Distribution patterns across regions
   
5. **Pair Plot**: Multi-dimensional feature relationships
   - All features interaction visualization

## 🚀 Quick Start

```python
# 1. Load data
import kagglehub
df = kagglehub.dataset_load(...)

# 2. Preprocess
encoder = OneHotEncoder()
scaler = StandardScaler()

# 3. Train model
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)

# 4. Evaluate
predictions = model.predict(X_test)
```

## 📦 Libraries Used

```python
pandas, numpy              # Data manipulation
scikit-learn              # ML models & preprocessing
matplotlib, seaborn       # Data visualization
kagglehub                 # Dataset access
```

## 📁 Project Files

- `Medical_Insurance_Cost_Prediction.ipynb` - Complete analysis & model code

## 💡 Key Takeaways

| Finding | Impact |
|---------|--------|
| 🚨 Smoking status | **STRONGEST factor** (3-4x cost increase) |
| 📈 Age | **STRONG predictor** (costs rise steadily) |
| 💪 BMI | **MODERATE factor** (positive correlation) |
| 🌍 Region | **WEAK factor** (minimal variation) |
| 👥 Family size | **WEAK factor** (minimal impact) |

---

**Dataset Source**: [Kaggle Insurance Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)

**Project Type**: Linear Regression | Predictive Modeling | Healthcare Analytics
