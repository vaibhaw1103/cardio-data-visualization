# Cardiovascular Disease Data Visualization Analysis

## Dataset Description

This project analyzes the **Cardiovascular Disease Dataset** from Kaggle, which contains information about cardiovascular disease presence in patients. The dataset includes 70,000 records with 12 features that can help predict the likelihood of cardiovascular disease.

### Dataset Features:
- **id**: Patient identifier
- **age**: Age in days
- **gender**: Gender (1: female, 2: male)
- **height**: Height in cm
- **weight**: Weight in kg
- **ap_hi**: Systolic blood pressure
- **ap_lo**: Diastolic blood pressure
- **cholesterol**: Cholesterol levels (1: normal, 2: above normal, 3: well above normal)
- **gluc**: Glucose levels (1: normal, 2: above normal, 3: well above normal)
- **smoke**: Smoking status (0: no, 1: yes)
- **alco**: Alcohol intake (0: no, 1: yes)
- **active**: Physical activity (0: no, 1: yes)
- **cardio**: Target variable - presence of cardiovascular disease (0: no, 1: yes)

## Visualizations Created

The analysis includes various types of visualizations using Seaborn and Matplotlib:

### 1. Distribution of Cardiovascular Disease
![Cardiovascular Disease Distribution](images/cardio_distribution.png)

The dataset shows a balanced distribution with approximately 50% of patients having cardiovascular disease.

### 2. Categorical Features Analysis
![Categorical Features Analysis](images/categorical_features.png)

Analysis of gender, cholesterol, glucose, smoking, alcohol consumption, and physical activity levels against cardiovascular disease status.

### 3. Numerical Features Distribution (Histograms)
![Numerical Features Histograms](images/numerical_histograms.png)

Distribution analysis of age, height, weight, and blood pressure measurements with KDE overlays.

### 4. Kernel Density Estimation (KDE) Plots
![KDE Plots](images/kde_plots.png)

Smooth distribution curves showing the probability density of numerical features by cardiovascular disease status.

### 5. Violin Plots - Distribution Shapes
![Violin Plots](images/violin_plots.png)

Combined box plots and KDE plots showing distribution shapes and quartiles for each numerical feature.

### 6. BMI Analysis
![BMI Analysis](images/bmi_analysis.png)

Calculated BMI (Body Mass Index) distribution comparison between patients with and without cardiovascular disease.

### 7. Blood Pressure Analysis
![Blood Pressure Analysis](images/blood_pressure_analysis.png)

Box plots comparing systolic and diastolic blood pressure between patients with and without cardiovascular disease.

### 8. Cholesterol Levels Analysis
![Cholesterol Analysis](images/cholesterol_analysis.png)

Count plot showing the relationship between cholesterol levels and cardiovascular disease occurrence.

### 9. Feature Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

Correlation matrix showing relationships between all numerical features in the dataset.

## Key Insights and Observations

### 1. Dataset Balance
- The dataset is well-balanced with approximately 50% patients having cardiovascular disease
- This balance makes it suitable for machine learning classification tasks

### 2. Age Factor
- **Strong correlation**: Age shows a clear positive correlation with cardiovascular disease
- Older patients (higher age in days) have significantly higher rates of cardiovascular disease
- The distribution shows a clear shift towards higher ages for patients with cardiovascular disease

### 3. Blood Pressure Analysis
- **Systolic Blood Pressure (ap_hi)**: Patients with cardiovascular disease show notably higher systolic blood pressure
- **Diastolic Blood Pressure (ap_lo)**: Similar pattern observed with diastolic pressure
- Box plots reveal that cardiovascular disease patients have higher median blood pressure values with wider distributions

### 4. BMI (Body Mass Index)
- Calculated BMI shows interesting patterns:
  - Patients with cardiovascular disease tend to have slightly higher BMI distributions
  - The KDE plot reveals overlapping but shifted distributions between healthy and diseased patients

### 5. Cholesterol and Glucose Levels
- **Cholesterol**: Higher cholesterol levels (categories 2 and 3) show increased association with cardiovascular disease
- **Glucose**: Elevated glucose levels also correlate with higher cardiovascular disease rates
- Both factors show clear progressive increases in disease prevalence with higher levels

### 6. Lifestyle Factors
- **Smoking**: Surprisingly, the data shows minimal difference in cardiovascular disease rates between smokers and non-smokers
- **Alcohol**: Similar to smoking, alcohol consumption doesn't show a strong clear pattern in this dataset
- **Physical Activity**: Active individuals show slightly lower rates of cardiovascular disease, but the difference is not as pronounced as expected

### 7. Gender Differences
- Both genders are represented in the dataset
- Gender shows some association with cardiovascular disease, but requires further statistical testing to confirm significance

### 8. Feature Correlations
- The correlation heatmap reveals:
  - Strong positive correlations between age and cardiovascular disease
  - Blood pressure measurements show positive correlations with the target variable
  - Weight and height show expected correlations with BMI-related factors

## Technical Implementation

### Libraries Used:
- **pandas**: Data manipulation and analysis
- **seaborn**: Statistical data visualization
- **matplotlib**: Additional plotting capabilities
- **numpy**: Numerical computations (implicit)

### Visualization Types Implemented:
- Count plots for categorical analysis
- Histograms with KDE overlays for distribution analysis
- Violin plots for distribution shape and quartile analysis
- Box plots for outlier detection and median comparisons
- KDE plots for smooth distribution comparisons
- Correlation heatmap for feature relationship analysis

## Conclusions

1. **Age is the strongest predictor** of cardiovascular disease in this dataset
2. **Blood pressure measurements** (both systolic and diastolic) are excellent indicators
3. **Cholesterol and glucose levels** show clear progressive relationships with disease presence
4. **BMI calculation** adds valuable insights beyond individual height/weight measurements
5. **Lifestyle factors** (smoking, alcohol, activity) show weaker associations than expected, possibly due to data collection methods or other confounding factors

## How to Generate the Visualizations

To reproduce all the visualizations shown above:

1. **Run the Jupyter notebook**: Execute all cells in `Visualization.ipynb`
2. **Generate image files**: The notebook includes code to automatically save all plots as PNG files in the `images/` directory
3. **View results**: All visualizations will be displayed in the notebook and saved as high-resolution images

## Repository Contents

- 📂 **Visualization.ipynb**: Complete Jupyter notebook with all code and visualizations
- 📂 **dataset/cardio_train.csv**: The cardiovascular disease dataset
- 📂 **images/**: Directory containing all visualization PNG files
- 📄 **README.md**: This comprehensive analysis and documentation

## Future Work Recommendations

1. Statistical significance testing for observed patterns
2. Feature engineering (age in years, BMI categories)
3. Machine learning model development for prediction
4. Cross-validation of findings with medical literature
5. Investigation of potential data quality issues in lifestyle variables

---

*This analysis demonstrates the power of exploratory data analysis and visualization in understanding healthcare data patterns and relationships.*
