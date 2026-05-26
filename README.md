# 🎓 Student Exam Score Analysis

## 📌 Project Overview
Analysis of student academic performance data to discover patterns in study habits, sleep quality, attendance, and exam scores across different courses.

## 🛠️ Tools & Technologies
- **Python** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn

## 📊 Key Analysis Performed
- Data loading, cleaning (null values & duplicates)
- Average study hours across all students
- Count of students with poor sleep quality
- Average sleeping hours per course
- Correlation between class attendance, sleep hours, and exam scores
- Course with highest and lowest self-study hours
- Score range categorization per course:
  - Less than 35
  - 35 to 50
  - 50 to 75
  - 75 to 90
  - Greater than 90
- Gender vs Course distribution analysis

## 📁 Dataset
- `student_exam_score_prediction.csv` — Contains student details including study hours, sleep hours, attendance, course, gender, and exam scores

## 📈 Visualizations
- Heatmap — Correlation between attendance, sleep, and exam score
- Bar Charts — Score range distribution per course
- Grouped Bar Chart — Gender vs Course breakdown

## 🔍 Insights
- Strong positive correlation found between class attendance and exam scores
- Identified courses where students study the most and least independently
- Sleep quality significantly impacts student performance

## ▶️ How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook student.ipynb
```

## 👤 Author
**Darshan J P**  
MCA Graduate | Data Analyst  
📧 jpdarshan2002@gmail.com  
🔗 [GitHub](https://github.com/Darshanjp)
