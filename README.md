# Titanic Survival Analysis 🚢

## Project Overview
This project performs an Exploratory Data Analysis (EDA) on the Titanic dataset to understand the factors that influenced passenger survival during the Titanic disaster.  
The analysis uses Python libraries such as Pandas, Matplotlib, and Seaborn to clean data, visualize patterns, and extract meaningful insights.

---

## Project Structure
<img width="399" height="669" alt="image" src="https://github.com/user-attachments/assets/a06feb39-4b9e-4129-9556-0631d3b84558" />


---

## Dataset Information
- Total Records: **1309 passengers**
- Dataset Source: Titanic passenger data
- Target Variable: **Survived**
- Features include:
  - Passenger Class
  - Gender
  - Age
  - Fare
  - Family Members (SibSp, Parch)
  - Embarkation Port

---

## Data Cleaning Steps
- Missing values in **Age** were filled using the median.
- Missing values in **Embarked** were filled using the mode.
- Only relevant numerical columns were selected for correlation analysis.
- Cleaned dataset was saved separately for further use.

---

## Visualizations Performed
The following visualizations were created to analyze survival patterns:

- Overall Survival Count (Bar Chart)
- Survival by Gender (Count Plot)
- Survival by Passenger Class (Count Plot)
- Age Distribution (Histogram + KDE)
- Age vs Fare (Scatter Plot)
- Age vs Survival (Box Plot)
- Fare vs Survival (Violin Plot)
- Gender Distribution (Pie Chart)
- Correlation Heatmap

All generated plots are saved in the **Graph Images** folder.

---

## Key Insights
- Out of 1309 passengers, **494 survived**, indicating a low overall survival rate.
- **Female passengers** had a significantly higher survival rate than males.
- **First-class passengers** had better survival chances compared to second and third class.
- Passengers who paid **higher fares** were more likely to survive.
- **Age** showed a weaker correlation with survival compared to class and fare.
- Correlation analysis confirmed that **fare and passenger class** were strongly related to survival.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/Harshj22/Titanic-Survival-Analysis.git

## Conclusion

This project demonstrates how data cleaning, visualization, and exploratory data analysis can help uncover important patterns in real-world datasets.
The Titanic dataset clearly shows that gender, passenger class, and fare played a major role in determining survival outcomes.

## Author

Harsh Jesvani.

Data Analytics & Python Enthusiast


