# 🚀 End-to-End EdTech Data Analytics Project

### 📊 Real-World Data Intern Assignment | Education Analytics Case Study

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Cleaning-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Excel-Business%20Insights-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 🎯 Project Summary

This repository showcases an **end-to-end education data analytics workflow** built on a real-world EdTech dataset (~100K+ rows).
The project demonstrates how raw operational data can be transformed into **analysis-ready insights** through structured cleaning, transformation, and business-focused analytics.

It simulates the responsibilities of a **Data Analyst / Data Intern** working with large, messy datasets to deliver executive-level insights.

---

## 💼 Business Problem

Educational platforms generate massive amounts of student-class data, but inconsistencies in attendance, timing, and performance records make analysis difficult.

This project focuses on:

* Cleaning unstructured learning data
* Fixing logical inconsistencies
* Designing engagement metrics
* Delivering actionable business insights

---

## 🧰 Tech Stack

* 🐍 Python
* 📊 Pandas & NumPy
* 📑 OpenPyXL
* 📈 Excel (Analysis & Reporting)

---

## 📂 Dataset Overview

Each row represents:
👉 **One student attending one class session**

Data includes:

* Student & batch details
* Teacher information
* Class schedules & actual timings
* Attendance duration
* Assignment & classwork scores
* Student feedback ratings

---

## 🧹 Data Cleaning Pipeline

Key preprocessing steps:

✔ Standardized messy datetime formats
✔ Calculated actual class duration & delay metrics
✔ Fixed attendance inconsistencies
✔ Removed negative durations
✔ Validated scores against max limits
✔ Handled missing or invalid submission records

New engineered columns:

* `CLASS_DURATION_ACTUAL_MINS`
* `CLASS_DELAY_MINS`
* `ATTENDANCE_PERCENT`
* `ENGAGEMENT_SCORE`
* `TEACHER_PUNCTUALITY`
* `WEEK_OF_MONTH`
* `CLASS_HOUR_BUCKET`

---

## 🔄 Feature Engineering & Transformation

Custom business metrics were created:

### 📌 Student Engagement Score

A weighted metric combining:

* Attendance %
* Assignment submission
* Classwork activity

### ⏱ Teacher Punctuality

Classes categorized as:

* On Time
* Late
* Very Late

### 🌤 Time-Based Buckets

* Morning
* Afternoon
* Evening

---

## 📊 Analytical Insights

### 👨‍🎓 Student Behaviour

* Attendance vs performance correlation
* Assignment submission patterns
* Characteristics of top-performing students

### 👩‍🏫 Teacher Performance

* Ranking teachers by engagement and ratings
* Impact of punctuality on student satisfaction

### 📚 Exam Analysis

Comparison across:

* JEE
* NEET
* CBSE
* Foundation

### ⏰ Time-Based Insights

* Best performing time slots
* Engagement drop patterns

---

## 🧠 Key Business Insights

* 📈 High attendance strongly correlates with higher scores.
* 🌅 Morning sessions show the strongest engagement.
* ⏳ Late classes reduce student ratings.
* 📝 Assignment participation drives engagement metrics.

---

## ⚠️ Operational Challenges Identified

* Inconsistent attendance tracking
* Delayed class start times
* Low homework submission in certain segments

---

## 💡 Strategic Recommendations

### 🎓 Student Success

* Automated reminders for homework
* Targeted engagement for evening sessions
* Encourage consistent attendance patterns

### 👩‍🏫 Teacher Performance

* Monitor punctuality dashboards
* Reward high-engagement teaching patterns
* Provide feedback loops based on ratings

---



## ▶️ How to Run

```bash
pip install pandas numpy openpyxl
python complete_data_intern_assignment.py
```

Output generated:

```
FINAL_ASSIGNMENT_OUTPUT.xlsx
```

Sheets Included:

* Understanding
* CLEANED_DATA
* Student Behaviour
* Teacher Performance
* Exam Insights
* Time Insights
* EXECUTIVE_SUMMARY

---

## 🌟 Why This Project Stands Out

This project demonstrates:

✅ Real-world messy data handling
✅ End-to-end analytics workflow
✅ Business-focused data storytelling
✅ Automation using Python
✅ Executive-level insight generation

---

## 👨‍💻 Author

**Abhishek Mishra**
Data Analytics | Full Stack Development | Problem Solver


