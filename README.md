# 📱 Screen Time & Stress Levels Analysis

A data analysis project exploring the relationship between daily screen time and self-reported stress levels among students.

> **Authors:** Ziad Attia · Mostafa Mohamed · Wael Amin · Seif Eldeen  
> **Date:** April 2025

---

## 📌 Overview

This project investigates whether increased daily screen time is associated with higher stress levels in students. Data was collected via a Google Forms survey and analyzed using Python (pandas, matplotlib) in Google Colab.

**Research Question:** Is there a relationship between students' daily screen time and their stress levels?

**Hypothesis:** Students who spend more time on screens tend to experience higher levels of stress.

---

## 📁 Repository Structure

```
├── data/
│   └── Screen_time_and_stress_levels_Form_responses.csv   # Raw survey responses
├── notebooks/
│   └── Welcome_To_Colab_data_project.ipynb                # Analysis notebook
├── report/
│   └── report_stress_level_vs_screen.pdf                  # Full written report
└── README.md
```

---

## 📊 Dataset

- **Source:** Google Forms survey
- **Responses:** 61 participants
- **Collection Period:** April 5–7, 2026

### Variables

| Column | Description |
|--------|-------------|
| `Age` | Respondent's age |
| `Gender` | Respondent's gender |
| `Most Used Device` | Primary screen device (phone / laptop / TV) |
| `Screen Time (hrs/day)` | Average daily screen hours |
| `Stress Level (1–5)` | Self-rated stress (1 = Not stressed, 5 = Extremely stressed) |

---

## 🔍 Key Findings

- **87.1%** of respondents primarily use their **phone** as their main screen device
- Most students fall in the **5–10 hours/day** screen time range
- The most common stress rating was **3 out of 5**, followed by **4 out of 5**
- A **positive correlation** was observed between screen time and stress levels — higher screen time tends to align with higher stress ratings
- The relationship is not absolute; some high-screen-time users reported lower stress levels

---

## ⚠️ Limitations

- **Self-reporting bias** — participants may over/underestimate screen time or stress
- **Small sample size** (61 respondents) limits generalizability
- **Confounding variables** not controlled (exam periods, sleep quality, financial stress)
- **No activity distinction** — academic vs. social media screen time were not separated
- **Stress subjectivity** — the 1–5 scale is interpreted differently by each respondent

---

## 🛠️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/screen-time-stress-analysis.git
   cd screen-time-stress-analysis
   ```

2. Open the notebook in Google Colab or Jupyter:
   ```bash
   jupyter notebook notebooks/Welcome_To_Colab_data_project.ipynb
   ```

3. Make sure the following Python libraries are installed:
   ```bash
   pip install pandas matplotlib
   ```

---

## 📝 Survey

The data was collected through this public Google Form:  
[🔗 View Survey](https://docs.google.com/forms/d/e/1FAIpQLSf1V7ho6aQjYJtPm_zyyrJrdh4E4boZyY2YCY3WDd0NIcBig/viewform)

---

## 📄 License

This project was submitted as an academic assignment. Feel free to reference it with proper attribution.
