# Calgary HTTP Log Analysis

## 📌 Overview

This project focuses on analyzing web server logs from the Calgary HTTP dataset. The goal is to transform raw Apache log data into structured format and extract meaningful insights using Python.

---

## 🎯 Objectives

* Parse raw log data in Apache Common Log Format
* Clean and preprocess unstructured data
* Perform analytical queries to understand traffic patterns and errors
* Generate insights related to server performance and usage

---

## 🛠️ Tech Stack

* **Python**
* **Pandas**
* **Regular Expressions (Regex)**
* **Datetime**

---

## 📂 Dataset

* Source: Calgary HTTP Web Server Logs
* Format: `.gz` compressed log file
* Contains: HTTP request logs including host, timestamp, request, status code, and bytes transferred

---

## 🔧 Data Processing Steps

1. Downloaded and decompressed the dataset
2. Parsed log entries using regex
3. Converted timestamps into datetime format
4. Extracted filenames and file extensions
5. Handled missing and malformed data
6. Structured data into a pandas DataFrame

---

## 📊 Analysis Performed

* Total number of log records
* Unique hosts count
* Date-wise unique filename counts
* Number of 404 errors
* Top filenames causing 404 errors
* Top file extensions causing 404 errors
* Daily bandwidth usage (July 1995)
* Hourly request distribution
* Most requested filenames
* HTTP status code distribution

---

## 💡 Key Insights

* Identified peak traffic hours using hourly distribution
* Detected frequently missing resources through 404 error analysis
* Analyzed bandwidth usage trends over time
* Understood user access patterns via unique host analysis

---

## 🚀 Key Learnings

* Handling real-world unstructured log data
* Data cleaning and preprocessing techniques
* Efficient data aggregation using pandas
* Working with large datasets
* Extracting insights from server logs

---

## 📬 Conclusion

This project demonstrates the ability to process large-scale log data, perform data cleaning, and derive actionable insights using Python. It reflects practical skills relevant to data engineering and analytics workflows.
