# 🧱 LEGO Data Analysis: Products, Themes & Growth

## 📌 Project Overview

This project explores LEGO product data to understand how the LEGO product portfolio has evolved over time.

Using Python, Pandas, and Matplotlib, the analysis investigates LEGO sets, themes, colors, and the number of parts included in sets across different years.

The project focuses on identifying trends in LEGO's product expansion and understanding how the size and complexity of LEGO sets have changed over time.

---

## 🎯 Objectives

The analysis aims to answer several questions:

- How many unique LEGO colors are represented in the dataset?
- How many colors are transparent versus opaque?
- When were the first LEGO sets released?
- How many sets were available when LEGO first launched?
- Which LEGO sets contain the most parts?
- How has the number of LEGO sets released changed over time?
- How has the number of LEGO themes changed over time?
- Has LEGO expanded its product offering over the years?
- Have LEGO sets become larger and more complex over time?
- Which LEGO themes contain the largest number of sets?

---

## 📊 Dataset

The datasets used in this project are provided by [Rebrickable](https://rebrickable.com/downloads/).

The project uses three CSV files:

### `colors.csv`

Contains information about LEGO colors, including whether a color is transparent.

### `sets.csv`

Contains LEGO set information, including:

- Set number
- Set name
- Release year
- Theme ID
- Number of parts

### `themes.csv`

Contains LEGO theme information and is used to map theme IDs to their corresponding theme names.

---

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 🔍 Analysis Performed

### Color Analysis

The project examines:

- Unique LEGO colors
- Transparent colors
- Opaque colors

### LEGO Set Analysis

The project investigates:

- Earliest LEGO sets
- Number of sets released in different years
- Largest LEGO sets by number of parts
- Average number of parts per set

### LEGO Growth Over Time

The analysis compares:

- Number of sets released each year
- Number of LEGO themes released each year

This helps illustrate the expansion of LEGO's product portfolio.

### Set Complexity

The average number of parts per set is analyzed over time to investigate whether LEGO sets have become larger and more complex.

### Theme Analysis

The `sets.csv` and `themes.csv` datasets are merged using the theme ID to identify which LEGO themes contain the largest number of sets.

---

## 📈 Visualizations

The project includes visualizations such as:

- LEGO sets released per year
- LEGO themes released per year
- Sets and themes over time
- Average number of parts per set over time
- Number of sets by LEGO theme

---

## 📁 Project Structure

```text
Analysis-of-LEGO-data-and-products/
│
├── assets/
│   ├── bricks.jpg
│   ├── lego_sets.png
│   ├── lego_themes.png
│   └── rebrickable_schema.png
│
├── data/
│   ├── colors.csv
│   ├── sets.csv
│   └── themes.csv
│
├── notebooks/
│   └── lego-data-analysis.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
🚀 How to Run
1. Clone the repository
git clone https://github.com/YousefDmour/Analysis-of-LEGO-data-and-products.git
2. Navigate to the project
cd Analysis-of-LEGO-data-and-products
3. Install dependencies
pip install -r requirements.txt
4. Open the notebook
jupyter notebook

Then open:

notebooks/lego-data-analysis.ipynb
💡 Key Skills Demonstrated

This project demonstrates practical experience with:

Data exploration
Data cleaning
Pandas DataFrames
Filtering and querying data
Grouping and aggregation
Counting unique values
Sorting
DataFrame merging
Time-based analysis
Matplotlib visualization
Exploratory Data Analysis (EDA)
📚 Data Source

Data provided by Rebrickable.

The datasets are used for educational and analytical purposes.

👤 Author

Yousef Dmour

AI & Data Science Student

GitHub: YousefDmour
