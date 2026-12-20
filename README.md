# US Accidents (2016–2023) – Large-Scale Data Processing Using PySpark

## 1. Project Title

**Real-World Large-Scale Data Processing and Analysis Using PySpark**

### Problem Statement

The objective of this project is to process and analyze a large-scale US Accidents dataset (2016–2023) using PySpark in Databricks.

The project focuses on loading large CSV files, identifying data quality issues, validating schemas, handling missing values, performing data transformations, removing duplicates and storing the final processed data in Parquet format.

## 2. Dataset Description

- **Dataset Name:** US Accidents (2016–2023)
- **File Name:** US_Accidents_March23.csv
- **Format:** CSV
- **Number of Columns:** 47
- **Original Number of Records:** Approximately 7.73 million
- **Original File Size:** Approximately 3 GB

### Dataset Source

- **Dataset Page:** https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023
- **Direct CSV Download:** https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true

The dataset contains information about road accidents in the United States, including accident severity, start and end times, geographical coordinates, location details, weather conditions and other related attributes.

## 3. Technologies Used

- Python
- PySpark
- Apache Spark
- Databricks
- Parquet
- GitHub

## 4. Steps Performed

### 4.1 Dataset Understanding
Explored the dataset by examining its size, number of records, columns, schema and sample records.

### 4.2 Reading CSV Files
Loaded the dataset using three different modes:
- PERMISSIVE
- DROPMALFORMED
- FAILFAST

PERMISSIVE mode was selected for processing because it allows reading to continue while malformed records can be inspected.

### 4.3 Corrupted Record Detection
Configured a `_corrupt_record` column to identify malformed CSV records. No corrupted records were detected.

### 4.4 Schema Validation
Examined the automatically inferred schema and created a custom schema with appropriate data types for important columns.

### 4.5 Data Quality Checks
Performed checks for:
- Missing values
- Duplicate records
- Invalid severity values
- Invalid geographical coordinates
- Negative distance values
- Invalid humidity values

### 4.6 Data Transformations
Applied multiple transformations to improve data consistency and create useful additional features.

### 4.7 Null Handling
Replaced missing values in selected categorical columns with "Unknown". Numerical and timestamp null values were retained.

### 4.8 Duplicate Removal
Used the `dropDuplicates()` function to identify and remove duplicate records.

### 4.9 Parquet Storage
Saved the final transformed DataFrame in Parquet format using overwrite mode.

### 4.10 Final Validation
Read the saved Parquet data back into a new DataFrame and validated its schema and record count.

## 5. Data Transformations Applied

| Transformation | Purpose |
|---|---|
| Renamed `Distance(mi)` to `Distance_Miles` | Improved column naming |
| Trimmed City values | Removed unwanted spaces |
| Converted State to uppercase | Maintained consistent formatting |
| Created `Accident_Year` | Extracted the accident year |
| Created `Accident_Month` | Extracted the accident month |
| Created `Accident_Duration_Minutes` | Calculated accident duration |
| Created `Severity_Level` | Categorized severity values as Low, Moderate, High and Severe |
| Added Country column | Identified the country as USA |
| Created `Location_Status` | Identified whether ending coordinates were available |
| Filtered high-severity accidents | Selected accidents with severity 3 and 4 for separate analysis |

## 6. Data Quality Checks and Cleaning

### Null Value Handling
Checked null values across the dataset columns.

Missing values in selected categorical columns, including City, Street, Timezone, Weather_Condition and Sunrise_Sunset, were replaced with "Unknown".

Numerical, geographical and timestamp null values were retained to avoid introducing misleading values.

### Duplicate Removal
Used `dropDuplicates()` to remove duplicate records and compared the record counts before and after removal.

### Validation Results
- Corrupted records detected: 0
- Duplicate records found: 0
- Invalid severity records: 0
- Invalid coordinate records: 0
- Invalid distance records: 0
- Invalid humidity records: 0

## 7. Challenges Faced and Solutions

### Challenge 1: Handling malformed CSV records
**Solution:** Used PERMISSIVE mode and configured a `_corrupt_record` column to identify malformed records.

### Challenge 2: Corrupt record column issue
**Solution:** Added `_corrupt_record` to the DataFrame schema and cached the DataFrame before performing the corrupted record check.

### Challenge 3: Handling missing values
**Solution:** Replaced missing categorical values with "Unknown" while retaining numerical and timestamp null values.

### Challenge 4: Processing a large dataset
**Solution:** Used PySpark and Databricks to process millions of records efficiently.

## 8. Final Output and Observations

- **Final Number of Records:** 6,056,610
- **Output Format:** Parquet
- **Write Mode:** Overwrite
- **Corrupted Records Detected:** 0
- **Duplicate Records Found:** 0

The final transformed DataFrame was successfully saved in Parquet format.

The saved Parquet data was read back into a new DataFrame. The schema was validated, and the record count matched the final DataFrame.

**Record Count Validation:**

- Final DataFrame: 6,056,610 records
- Parquet DataFrame: 6,056,610 records
- Validation Result: Successful

## 9.Screenshot are in the folder screenshot


## 10. Conclusion

This project provided practical experience in large-scale data processing and analysis using PySpark and Databricks.

It covered CSV reading, schema validation, data quality checks, null handling, duplicate removal, feature creation and Parquet storage.

Parquet was selected because it supports columnar storage, compression, schema preservation and efficient analytical queries.

Overall, the project demonstrated how PySpark can be used to process and prepare large datasets for further analysis.