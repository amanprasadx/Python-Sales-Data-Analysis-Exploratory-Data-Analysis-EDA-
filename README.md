# 📊 Python Sales Data Analysis | Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of sales data using Python. The objective is to understand customer purchasing behavior, sales performance, product categories, and customer demographics through data cleaning, analysis, and visualization.

## 🛠️ Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📂 Project Files

| File | Description |
|---|---|
| [Sales Dataset](Dataset/Sales_Data.csv) | Original sales dataset |
| [Python Notebook](Notebook/Analysis_on_Sales_Data.ipynb) | Complete Python analysis |
| [EDA Project Guide](Documentation/1-Step-by-Step_Project_EDA_using_Python.pdf) | Step-by-step project instructions |
| [Python Code Results](Documentation/Python_Code_Results.pdf) | Analysis code and results |

## 📊 Project Workflow

1. Import Python libraries.
2. Load the sales dataset.
3. Understand the dataset structure.
4. Perform data cleaning.
5. Handle missing values.
6. Perform Exploratory Data Analysis.
7. Analyze customer demographics.
8. Analyze state-wise sales performance.
9. Analyze product categories and professions.
10. Create visualizations and interpret results.

## 🧹 Data Cleaning

The following data-cleaning operations were performed:

- Removed unnecessary blank columns.
- Checked missing values.
- Removed completely blank records.
- Standardized gender values.
- Checked dataset information and data types.

**Dataset Summary:**

| Description | Value |
|---|---:|
| Original Rows | 11,257 |
| Original Columns | 13 |
| Cleaned Rows | 11,245 |
| Cleaned Columns | 12 |

## ❓ Business Questions

1. What is the total number of transactions by gender?
2. What is the gender-wise customer distribution?
3. Which gender contributes the highest sales amount?
4. Which age group has the highest transaction count?
5. Which age group generates the highest sales?
6. Which are the top 5 states by total orders?
7. Which are the top 5 states by sales amount?
8. What is the transaction count by product category?
9. Which product categories generate the highest sales?
10. How does product category performance vary by gender?
11. Which professions have the highest transaction count?
12. Which professions generate the highest sales?
13. Which are the top 10 products by total orders?

## 📊 Project Visualizations

### 1. Exploratory Data Analysis
![EDA](EDA.jpeg)

### 2. Data Cleaning
![Data Cleaning](Data_Cleaning.jpeg)

### 3. Age Group Analysis
![Age Group](Age_Group.jpeg)

### 4. State-Wise Analysis
![State Analysis](State_Wise_Analysis.jpeg)

### 5. Product Category Analysis
![Product Category](Product_Category.jpeg)

### 6. Profession Analysis
### 6. Profession Analysis
![Profession Analysis](./Images/Profession.jpeg)

## 🔍 Key Insights

- Female customers account for 7,837 records, while male customers account for 3,408 records.
- Female customers contribute higher total sales in the analyzed dataset.
- The 26–35 age group has the highest transaction count.
- Uttar Pradesh has the highest number of orders among the analyzed states.
- Product categories and customer professions provide useful insights into purchasing patterns.

## 📁 Repository Structure

```text
python-sales-data-analysis-eda/
│
├── README.md
├── Dataset/
│   └── Sales_Data.csv
├── Notebook/
│   └── Analysis_on_Sales_Data.ipynb
├── Documentation/
│   ├── 1-Step-by-Step_Project_EDA_using_Python.pdf
│   └── Python_Code_Results.pdf
└── Images/
    ├── Profession.jpeg
    ├── Product_Category.jpeg
    ├── State_Wise_Analysis.jpeg
    ├── Age_Group.jpeg
    ├── EDA.jpeg
    └── Data_Cleaning.jpeg
```

## ▶️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR-USERNAME/python-sales-data-analysis-eda.git
```

**Step 2:** Navigate to the project directory.

```bash
cd python-sales-data-analysis-eda
```

**Step 3:** Install the required libraries.

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open the notebook inside the `Notebook` folder and run the cells.

**Note:** Update the dataset path in the notebook to match the repository folder structure.

## 🎯 Conclusion

This project demonstrates the use of Python for data cleaning, exploratory data analysis, and data visualization. It helps understand customer behavior, identify sales trends, and generate meaningful business insights from raw sales data.

## 👨‍💻 Author

**Aman Prasad**

Aspiring Data Analyst

Gmail: amanprasad3984@gmail.com

LinkedIn: https://www.linkedin.com/in/aman-prasad-07293b212/

---

⭐ If you find this project useful, feel free to star the repository!
