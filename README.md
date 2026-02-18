## Project Overview

This project analyzes automobile data to predict vehicle prices using machine learning techniques. The analysis includes data preprocessing, exploratory data analysis (EDA), statistical testing, and regression modeling.

## Dataset

**Source**: Automobile_data.csv

**Size**: 205 vehicles with 26 original features

**Key Features**:
- Continuous variables: engine-size, horsepower, wheel-base, length, width, height, bore, stroke, city-mpg, highway-mpg, curb-weight
- Categorical variables: make, fuel-type, aspiration, num-of-doors, body-style, drive-wheels, engine-location, engine-type, fuel-system
- Target variable: **price**

## Project Structure

```
automobile project/
├── auto-reg.ipynb              # Main notebook with complete analysis
├── Automobile_data.csv         # Original dataset
├── df1.csv                     # Processed dataset with selected features
├── data2.csv                   # Extended dataset for advanced modeling
└── README.md                   # This file
```

## Key Steps

### 1. Data Cleaning & Preprocessing
- Replaced missing values ('?') with NaN
- Handled missing data by:
  - Replacing with mean: normalized-losses, bore, stroke, horsepower, peak-rpm
  - Replacing with mode: num-of-doors
  - Dropping rows: price (target variable)
- Data type conversion for numerical columns
- Data standardization:
  - Converted MPG to L/100km
  - Normalized length, width, and height using min-max scaling

### 2. Feature Engineering
- **Binning**: Categorized horsepower into 3 bins (low, medium, high)
- **Dummy Variables**: 
  - fuel-type (gas, diesel)
  - aspiration (std, turbo)
- Created derived features: city-L/100km, highway-L/100km

### 3. Exploratory Data Analysis (EDA)
- Descriptive statistics and distribution analysis
- Correlation analysis using Pearson correlation coefficient
- Visualization using:
  - Scatter plots with regression lines
  - Box plots for categorical relationships
  - Heatmaps for multi-variable relationships
  - Histograms for distributions

### 4. Statistical Testing
- **Pearson Correlation Test**: Identified significant continuous variables
- **ANOVA (Analysis of Variance)**: Tested differences between categorical groups

**Significant Predictors** (p-value < 0.05):
- Wheel-base: r = 0.5846
- Horsepower: r = 0.8227
- Length: r = 0.6797
- Width: r = 0.7549
- Curb-weight: r = 0.7475
- Engine-size: r = 0.8723
- City-mpg: r = -0.6857
- Highway-mpg: r = -0.7047

### 5. Model Development

#### Simple Linear Regression
- **Model 1**: Price ~ Highway-MPG
  - Equation: `price = 38423.31 - 821.73 × highway-mpg`

- **Model 2**: Price ~ Engine-Size
  - Equation: `price = -7963.34 + 166.86 × engine-size`

#### Multiple Linear Regression

**Model 3**: Price ~ Horsepower, Curb-Weight, Engine-Size, Highway-MPG

```
Train/Test Split: 80/20
MSE: [value from notebook]
R²: [value from notebook]
Adjusted R²: [value from notebook]
MAE: [value from notebook]
```

**Model 4**: Extended Model with Additional Features

Features used:
- horsepower, curb-weight, engine-size, highway-mpg
- length, width, city-mpg, bore, wheel-base

```
Train/Test Split: 80/20
R²: [improved from Model 3]
Adjusted R²: [improved from Model 3]
```

## Key Findings

### Correlations with Price
- **Strongest positive**: Engine-size (0.87), Horsepower (0.82)
- **Strongest negative**: Highway-mpg (-0.70), City-mpg (-0.69)
- **Moderate positive**: Wheel-base (0.58), Width (0.75), Curb-weight (0.75)

### Categorical Insights
- **Drive-wheels**: 4WD vehicles have significantly higher average prices than FWD and RWD
- **Engine-location**: Front engine vehicles have higher prices than rear engine vehicles
- **Body-style**: Minimal effect on price across different styles
- **Make**: Significant variation in average price across manufacturers

### Data Distribution
- Price: Right-skewed distribution
- Horsepower: Bimodal distribution
- Most vehicles: FWD (118), RWD (75), 4WD (8)

## Technologies Used

- **Python 3.x**
- **Libraries**:
  - pandas: Data manipulation
  - numpy: Numerical computations
  - matplotlib: Visualization
  - seaborn: Statistical visualization
  - scikit-learn: Machine learning

## How to Use

1. **Open the notebook**:
   ```bash
   jupyter notebook auto-reg.ipynb
   ```

2. **Run cells sequentially** to perform:
   - Data loading and cleaning
   - EDA and visualization
   - Statistical tests
   - Model training and evaluation

3. **Output files** generated:
   - df1.csv: 4-feature dataset for basic model
   - data2.csv: 9-feature dataset for advanced model

## Model Performance

| Model | Features | R² Score | Adjusted R² |
|-------|----------|----------|-------------|
| Simple (Highway-MPG) | 1 | Lower | Lower |
| Simple (Engine-Size) | 1 | Moderate | Moderate |
| Multiple (4 features) | 4 | High | High |
| Multiple (9 features) | 9 | Highest | Highest |

## Recommendations

1. **Best Predictive Features**: Engine-size, horsepower, and curb-weight
2. **Model Selection**: Use the extended multiple linear regression model (9 features) for best accuracy
3. **Future Improvements**:
   - Polynomial regression for non-linear relationships
   - Ridge/Lasso regression for regularization
   - Tree-based models (Random Forest, Gradient Boosting)
   - Cross-validation for robust evaluation

## Author Notes

- Dataset contains 205 automobile records with moderate missing data
- Data preprocessing was crucial for model success
- Multiple linear regression performs well for price prediction
- Feature standardization improved model interpretability



