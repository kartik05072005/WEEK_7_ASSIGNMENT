# Week 7 - Python Basics and Data Exploration using Pandas

## Objective

The objective of this assignment is to learn Python basics and perform basic data exploration and data cleaning using the Pandas library.


## Dataset

- Dataset Name: Superstore Dataset
- Source: Kaggle
- File Used: Sample - Superstore.csv



## Platform Used

- Google Colab
- Python 3
- Pandas Library



## Tasks Performed

### 1. Load the Dataset
- Imported the Pandas library.
- Loaded the CSV dataset into a Pandas DataFrame.

### 2. Data Exploration
- Displayed the first five rows using `head()`.
- Checked the dataset shape.
- Displayed column names.
- Checked data types of all columns.

### 3. Handle Missing Values
- Identified missing values using `isnull().sum()`.
- Filled missing text values with **"Unknown"**.
- Filled missing numeric values with **0**.

### 4. Basic Data Operations
- Filtered rows where Category = Technology.
- Selected specific columns:
  - Customer Name
  - Sales

### 5. Remove Duplicate Records
- Checked dataset shape before removing duplicates.
- Removed duplicate rows using `drop_duplicates()`.
- Verified the dataset shape after removal.

### 6. Create Derived Column
- Created a new column named **total_amount**.

Formula:

```
total_amount = Sales × Quantity

### 7. Save Cleaned Dataset
- Exported the cleaned dataset as:


Superstore_Cleaned.csv


## Python Functions Used

- `read_csv()`
- `head()`
- `shape`
- `columns`
- `dtypes`
- `isnull()`
- `fillna()`
- `select_dtypes()`
- `drop_duplicates()`
- `to_numeric()`
- `to_csv()`



## Output Files

- Week7_Assignment.ipynb
- Superstore_Cleaned.csv
- README.md


## Folder Structure

Week7_Assignment/
│
├── Week7_Assignment.ipynb
├── Superstore_Cleaned.csv
├── Sample - Superstore.csv
└── README.md



## Learning Outcomes

After completing this assignment, I learned:

- Loading CSV files using Pandas.
- Exploring datasets.
- Handling missing values.
- Selecting and filtering data.
- Removing duplicate records.
- Creating derived columns.
- Exporting cleaned datasets.
- Working with Google Colab and Pandas.

