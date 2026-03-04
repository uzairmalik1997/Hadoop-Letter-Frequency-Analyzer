# Hadoop Letter Frequency Analyzer

## 📌 Overview
This project implements a distributed letter frequency analysis system using the Hadoop MapReduce framework. Developed as part of a Cloud Computing course (University of Pisa, 2023/2024), the system processes large-scale text datasets and computes the frequency of each letter (a–z) using a two-job MapReduce architecture.

---

## 🏗️ Architecture

The solution is divided into two MapReduce jobs:

### 🔹 Job 1 – Total Letter Count
- Counts occurrences of each letter  
- Implements In-Mapper Combining  
- Uses a Combiner to reduce network I/O  
- Stores total letter count using Hadoop counters  

### 🔹 Job 2 – Frequency Calculation
- Reads output from Job 1  
- Computes percentage frequency of each letter  
- Outputs final frequency distribution  

This two-stage design improves modularity, scalability, fault tolerance, and performance optimization.

---

## 📊 Experiments & Performance Analysis

- Dataset size: ~1.4 GB  
- Tested with reducer configurations: 1, 2, 4, 8, 16  
- Compared Hadoop MapReduce with a Python implementation  

### Key Findings
- Python performs better for small datasets.  
- Hadoop scales efficiently for large datasets.  
- Proper reducer tuning significantly affects execution time.  

---

## 🌍 Language Analysis

The project analyzes letter frequency in *The Lord of the Rings* across:
- English  
- Italian  
- Spanish  

Results highlight linguistic differences in vowel and consonant distribution across languages.

---

## 🛠️ Technologies Used
- Hadoop MapReduce  
- Java  
- HDFS  
- Python (for performance comparison)  
- Distributed Hadoop Cluster  





