# Experiment 11: Create Dataset and Load Dataset

## Aim
To create a dataset using Python and store it in a CSV file, and to load an existing dataset using the Pandas library. Also, to perform basic data exploration and analysis operations such as checking dataset shape, size, structure, statistical summary, missing values, duplicates, and unique values.

## Theory
A **dataset** is a collection of related data that is organized in a structured format such as tables. Each table contains rows and columns where rows represent records and columns represent attributes or variables. Datasets are widely used in **data analysis, machine learning, and data science** to extract useful information and patterns.

In Python, the **Pandas library** is one of the most powerful tools used for handling and analyzing datasets. Pandas provides a data structure called **DataFrame**, which is a two-dimensional table-like structure that stores data in rows and columns similar to a spreadsheet or database table.

A dataset can be created manually by defining data in the form of a **dictionary**, where keys represent column names and values represent the data stored in those columns. This dictionary can then be converted into a Pandas DataFrame using `pd.DataFrame()`. After creating the dataset, it can be stored in a **CSV (Comma Separated Values) file** using the `to_csv()` function. CSV files are commonly used for storing tabular data because they are simple, lightweight, and supported by many applications.

Existing datasets can also be loaded into Python using the `read_csv()` function. Once the dataset is loaded into a DataFrame, various Pandas functions can be used to explore and understand the data.

Some commonly used functions include:

- **shape** – returns the number of rows and columns in the dataset.  
- **size** – returns the total number of elements in the dataset.  
- **info()** – provides information about the dataset including column names, data types, and non-null values.  
- **describe()** – generates statistical summary such as mean, standard deviation, minimum and maximum values.  
- **head()** – displays the first few rows of the dataset.  
- **tail()** – displays the last few rows of the dataset.  
- **sample()** – returns random rows from the dataset.  
- **columns** – lists all column names present in the dataset.  
- **isnull().sum()** – checks for missing values in each column.  
- **duplicated().sum()** – checks for duplicate records in the dataset.  
- **nunique()** – shows the number of unique values present in each column.

These functions help in **data exploration and preprocessing**, which are important steps before performing any advanced data analysis or machine learning tasks.

## Conclusion
In this experiment, a dataset containing student information such as roll number, gender, department, and CGPA was successfully created using the Pandas DataFrame. The dataset was then stored in a CSV file format for future use. After that, an existing dataset was uploaded and loaded into Python using the `read_csv()` function.

Various Pandas functions were used to explore the dataset, including checking the size and shape of the dataset, viewing the first and last rows, analyzing statistical summaries, and identifying missing or duplicate values. This experiment helped in understanding how to create, store, load, and analyze datasets efficiently using the Pandas library in Python, which is an essential skill in data analysis and data science.
