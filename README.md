<div align="center">

<img src="https://raw.githubusercontent.com/Eahiya/Eahiya/main/assets/banner.svg" alt="Eahiya A - AI & ML Engineer" width="100%" />

<img src="https://raw.githubusercontent.com/Eahiya/Eahiya/main/assets/lights-out.svg" alt="Lights out and away we go" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2800&pause=700&color=00D4FF&center=true&vCenter=true&width=780&lines=I+build+ML+systems+you+can+actually+click;F1+pit-strategy+AI%2C+live+and+deployed;5+live+projects+%7C+5+certifications+%7C+1+goal%3A+ship;Open+to+SWE+%2F+ML+internships" alt="Typing SVG" />
</a>

<br/><br/>

<a href="https://eahiya-portfolio.netlify.app/"><img src="https://img.shields.io/badge/PORTFOLIO-Visit-00D4FF?style=for-the-badge&logo=netlify&logoColor=white" /></a>
<a href="https://linkedin.com/in/eahiya-azad-1428b6324"><img src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:eahiyaazad@gmail.com"><img src="https://img.shields.io/badge/EMAIL-Hire%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/Eahiya/Eahiya/raw/main/Eahiya_A_Resume.pdf"><img src="https://img.shields.io/badge/RESUME-Download-22C55E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" /></a>

</div>

<br/>

> **I'm a B.E. CSE (AI & ML) student at Sri Krishna College of Technology, Coimbatore (2024–2028).**
> I don't stop at notebooks. I turn models into products people can open in a browser: a race-strategy engine, an ATS career coach, a ride-analytics dashboard. Every project below is live.

<div align="center">

![Live Projects](https://img.shields.io/badge/Live%20Projects-5-00D4FF?style=for-the-badge)
![Certifications](https://img.shields.io/badge/Certifications-5-7C5CFF?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Predictive%20Analytics%20%7C%20NLP%20%7C%20Network%20Simulation-FF3D81?style=for-the-badge)

</div>

---

## 🏆 Headline Project: F1 Optimal Pit Strategy Predictor

<div align="center">

[![Open the live platform](https://img.shields.io/badge/▶%20OPEN%20THE%20LIVE%20PLATFORM-FF3D81?style=for-the-badge&logo=vercel&logoColor=white)](https://f1-strategy-platform.vercel.app/)
[![Source code](https://img.shields.io/badge/SOURCE%20CODE-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Eahiya/f1-strategy-intelligence)
[![Read the write-up](https://img.shields.io/badge/HOW%20IT%20WORKS-7C5CFF?style=for-the-badge&logo=readme&logoColor=white)](https://github.com/Eahiya/Eahiya/blob/main/F1-STRATEGY.md)

</div>

Pick a circuit and a starting tyre. The platform predicts every lap of the race with ML models, searches 1-, 2- and 3-stop strategies, and tells you **which laps to pit on and why**.

| | |
|:--|:--|
| 🧠 **Models** | Random Forest lap-time predictor (**R² 0.88, MAE 2.57 s**) and tyre-degradation model (**R² 0.94**), plus an experimental PyTorch LSTM |
| 📊 **Data** | 67k laps from 100 simulated races on **28 circuits**, enriched with real FastF1 / OpenF1 data when available |
| ⚡ **Speed** | Full 1/2/3-stop strategy search in a **median ~8 ms** |
| 🔬 **Honest caveat** | It still over-recommends stops at low-wear tracks like Monza. [Why, and how I'm fixing it →](https://github.com/Eahiya/Eahiya/blob/main/F1-STRATEGY.md#7-what-i-learned-and-whats-still-wrong) |

```mermaid
flowchart LR
    A[🏁 Race setup] --> B[⚛️ React Dashboard]
    B -->|REST + WebSocket| C[⚡ FastAPI]
    C --> D[🧠 Lap-time + tyre models]
    C -.-> F[📡 FastF1 real data]
    D --> E[🔍 1/2/3-stop search]
    F -.-> E
    E --> G[📊 Pit laps + explanation]
    G --> B
```

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

---

## 🚀 More Live Work

<table>
<tr>
<td width="50%" valign="top">

### 🧠 AI Career Intelligence
**ATS score checker built on ML + NLP**

Scores ATS compatibility, recruiter alignment and career positioning, then generates optimisation recommendations.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-8A2BE2?style=flat-square)

[![Live Demo](https://img.shields.io/badge/▶%20Live%20Demo-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://neurahire-career-intelligence.vercel.app/)

</td>
<td width="50%" valign="top">

### 🚕 Uberlytics
**Ride analytics of Greater Delhi**

Data cleaning, exploratory analysis and visual storytelling of ride patterns in an interactive dashboard.

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![EDA](https://img.shields.io/badge/EDA-34A853?style=flat-square)

[![Live Demo](https://img.shields.io/badge/▶%20Live%20Demo-000000?style=for-the-badge&logo=netlify&logoColor=white)](https://uberlytics.netlify.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚗 Caralyst
**Automotive operating system**

Vehicle discovery, comparison, dynamic search and personalised features in one web platform.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

[![Live Demo](https://img.shields.io/badge/▶%20Live%20Demo-000000?style=for-the-badge&logo=netlify&logoColor=white)](https://caralyst.netlify.app/)

</td>
<td width="50%" valign="top">

### ✅ Stelvio
**Productivity partner**

Task tracking, a Pomodoro timer and usage analytics in one browser-based dashboard.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

[![Live Demo](https://img.shields.io/badge/▶%20Live%20Demo-000000?style=for-the-badge&logo=netlify&logoColor=white)](https://stelvio-todolist.netlify.app/)

</td>
</tr>
</table>

---

## 🧭 Right Now

| | |
|:--|:--|
| 🔭 **Building** | [NeuraHire](https://neurahire-career-intelligence.vercel.app/), my AI career intelligence platform |
| 🌱 **Learning** | Applied machine learning, LLMs and Generative AI |
| 🎯 **Looking for** | SWE / ML internships |
| 🏎️ **Off the clock** | Formula 1, strategy, telemetry |

---

## 🛠️ Tech Arsenal

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Colab](https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

---

## 🎓 Certifications

<div align="center">

| Certificate | Issuer | Focus |
|:--|:--|:--|
| [IBM Data Science Professional](https://www.coursera.org/account/accomplishments/professional-cert/44AOQMHDW5NX) | IBM | Data analysis, ML, Python |
| [SpaceX Landing Prediction (Capstone)](https://www.coursera.org/account/accomplishments/verify/4ANA2L98S8XN) | IBM | Predictive modelling, classification |
| [Databases & SQL for Data Science](https://www.coursera.org/account/accomplishments/verify/A1HTQDTLDEIM) | IBM | SQL queries, data analysis |
| [Practical Machine Learning](https://www.coursera.org/account/accomplishments/verify/PFMJVJWMR8PA) | Johns Hopkins | Model evaluation, supervised learning |
| [Generative AI with LLMs](https://www.coursera.org/account/accomplishments/verify/O5SHOXC1U8M8) | DeepLearning.AI & AWS | Prompt engineering, LLMs |

</div>

---

## 🏎️ Pit Wall Philosophy

```text
 ┌────────────────────────────────────────────────────────┐
 │  In F1, a 2-second decision decides the race.          │
 │  In ML, a good feature decides the model.              │
 │  Same game: read the data, trust the process, commit.  │
 └────────────────────────────────────────────────────────┘
```

---

<div align="center">

### 🤝 Let's build something

<a href="https://linkedin.com/in/eahiya-azad-1428b6324"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://eahiya-portfolio.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-00D4FF?style=for-the-badge&logo=netlify&logoColor=white" /></a>
<a href="https://kaggle.com/eahiya"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" /></a>
<a href="https://www.leetcode.com/eahiyaazad"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
<a href="https://twitter.com/eahiyaazad"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
<a href="https://instagram.com/eahiyaazad"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
<a href="mailto:eahiyaazad@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>
