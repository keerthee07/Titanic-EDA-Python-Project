# Titanic Survival Analysis – Exploratory Data Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The main goal is to explore passenger information and identify patterns associated with survival.

## Objectives
- Understand and explore the dataset.
- Identify and handle missing values.
- Perform data analysis using Pandas.
- Analyze survival rates based on gender, passenger class, and age.
- Create visualizations to communicate insights.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The Titanic dataset contains information about 891 passengers, including:
- Age
- Gender
- Passenger class
- Fare
- Embarkation details
- Survival status

## Data Cleaning
- Identified missing values.
- Filled missing age values using median values grouped by passenger class and gender.
- Filled missing embarkation values using the mode.
- Handled missing embarkation town values.
- Removed the highly incomplete `deck` column.
- Checked duplicate records without automatically deleting them.

## Exploratory Data Analysis
The project includes:
1. Dataset exploration using `head()`, `info()`, and `describe()`.
2. Missing-value and duplicate analysis.
3. GroupBy and aggregation operations.
4. Survival analysis by gender.
5. Survival analysis by passenger class.
6. Age-group survival analysis.

## Visualizations
- Survival Rate by Gender
- Survival Rate by Passenger Class
- Age Distribution of Passengers
- Correlation Heatmap

## Key Findings
- Female passengers had a survival rate of 74.20%, compared with 18.89% for male passengers.
- First-class passengers had the highest survival rate at 62.96%.
- Third-class passengers had the lowest survival rate at 24.24%.
- Children had the highest survival rate among the age groups at 57.97%.

*Note: Missing age values were filled using group medians. Therefore, age-based findings should be interpreted with this limitation in mind.*

## Learning Outcomes
Through this project, I gained practical experience in:
- Python data analysis.
- Pandas DataFrame operations.
- Data cleaning and preprocessing.
- GroupBy and aggregation.
- Data visualization.
- Extracting meaningful insights from datasets.

## How to Run
1. Download the `.ipynb` notebook from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the notebook.
4. Run all cells.

## Project Author
**Keerthi Dharani G**

GitHub: [@keerthee07](https://github.com/keerthee07)

---

This project was completed as part of my learning journey in Python and Exploratory Data Analysis.
