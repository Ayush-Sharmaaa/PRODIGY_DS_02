# PRODIGY_DS_02

## Titanic Dataset - Exploratory Data Analysis (EDA)

### 📌 Overview

This project was completed as part of the **Prodigy InfoTech Data Science Internship (Task 02)**.

The objective of this project is to perform **Data Cleaning** and **Exploratory Data Analysis (EDA)** on the famous Titanic dataset to identify patterns, trends, and factors that influenced passenger survival.

The project includes handling missing values, statistical analysis, and data visualization using Python libraries.

---

## 📂 Dataset

Dataset Used: **Titanic Dataset**

The dataset contains information about Titanic passengers, including:

- Passenger ID
- Survival Status
- Passenger Class
- Name
- Gender
- Age
- Number of Siblings/Spouses
- Number of Parents/Children
- Ticket Information
- Fare
- Cabin
- Embarkation Port

---

## 🎯 Project Objectives

- Clean and preprocess the dataset
- Handle missing values
- Analyze dataset statistics
- Identify survival patterns
- Visualize relationships between features
- Gain insights from passenger demographics

---

## 🛠 Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📋 Data Cleaning Process

### Missing Values Analysis

```python
data.isnull().sum()
```

Detected missing values in:

- Age
- Cabin
- Embarked

### Data Cleaning Steps

#### Embarked

Removed rows with missing Embarked values.

```python
data.dropna(subset=["Embarked"], inplace=True)
```

#### Cabin

Replaced missing cabin values with:

```python
"Unknown"
```

```python
data["Cabin"].fillna("Unknown", inplace=True)
```

#### Age

Filled missing ages using the mean age.

```python
data["Age"].fillna(data["Age"].mean(), inplace=True)
```

---

## 📊 Exploratory Data Analysis

### 1. Statistical Summary

```python
data.describe()
```

Provides:

- Mean
- Median
- Standard Deviation
- Minimum Value
- Maximum Value
- Quartiles

---

### 2. Dataset Information

```python
data.info()
```

Used to understand:

- Data types
- Non-null counts
- Memory usage

---

### 3. Duplicate Check

```python
data.duplicated().sum()
```

Confirmed no duplicate records.

---

## 📈 Visualizations

### Age Distribution

Histogram with KDE curve.

```python
sns.histplot(data["Age"], kde=True)
```

**Purpose:**

- Understand passenger age distribution
- Identify concentration of age groups

---

### Survival by Gender

Count plot by gender and survival status.

```python
sns.countplot(
    data=data,
    x="Sex",
    hue="Survived"
)
```

**Insight:**

- Compare survival rates between male and female passengers

---

### Age vs Fare Scatter Plot

```python
sns.scatterplot(
    data=data,
    x="Age",
    y="Fare",
    hue="Survived"
)
```

**Purpose:**

- Study relationship between ticket fare and age
- Observe survival patterns

---

## 📌 Key Insights

- Female passengers had a higher survival rate than male passengers.
- Most passengers belonged to the young and middle-age groups.
- Ticket fares varied significantly across passengers.
- Missing values can greatly impact analysis and must be handled carefully.

---

## 📁 Project Structure

```text
PRODIGY_DS_02/
│
├── titanic.csv
├── prodigy_DS_02.ipynb
├── README.md
└── LICENSE
```

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/Ayush-Sharmaaa/PRODIGY_DS_02.git
```

### Install Dependencies

```bash
pip install pandas matplotlib seaborn
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
prodigy_DS_02.ipynb
```

and run all cells.

---

## 📚 Learning Outcomes

Through this project, I learned:

- Data Cleaning Techniques
- Missing Value Handling
- Statistical Data Analysis
- Exploratory Data Analysis (EDA)
- Data Visualization using Seaborn
- Extracting Insights from Real-world Datasets

---

## 👨‍💻 Author

**Ayush Sharma**

M.Tech in Artificial Intelligence and Machine Learning  

GitHub: https://github.com/Ayush-Sharmaaa

---

## Internship

**Prodigy InfoTech – Data Science Internship**

Task 02: Perform Data Cleaning and Exploratory Data Analysis on a Dataset.
