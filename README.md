# Hi, I'm Mohamed Goma (Elsadany) 👋

### Data Analyst · SQL · Python · Power BI

Computer Science graduate (Big Data) from **Nile University** and **DEPI** AI & Data Science trainee (Microsoft track).
I turn raw business and operational data into clean models, clear dashboards and decisions people can act on.

🏆 1st Place, 19th Undergraduate Research Forum · 🥇 2× ECPC Finalist · 🎓 Dean's & President's Honor

---

## 🧰 Toolkit

**Analysis & BI**
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=flat-square&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logoColor=white)

**Data Engineering & Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Star Schema](https://img.shields.io/badge/Star_Schema_%26_ETL-555555?style=flat-square)
![Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)

**Machine Learning & Tools**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face_Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 📊 Featured Projects

### Cilantro Café Customer Reviews · Python / NLP / Power BI
3-page Power BI dashboard built on **38,000+ Google Maps reviews** from **66 Cilantro café branches** across Egypt.
- Scraped reviews by Google Place ID after the name search silently pulled the wrong branch. Verified 60+ Google listings by hand against Cilantro's official list of 34.
- Sentiment in Arabic, English and Franco-Arabic with a separate open-source model per language and a star-rating fallback, **96% accurate** against 130 hand-labelled reviews. Complaints tagged into 12 topics.
- Found that **billing mentions are 69% negative**, waiting complaints rose from 0.96 to 1.56 per 100 comments, and **6 branches** dropped 0.25★ or more in the last 12 months.

<p align="center">
  <img src="images/cilantro-dashboard.png" alt="Cilantro Customer Reviews dashboard overview page in Power BI" width="700" />
</p>

[Live dashboard](https://app.powerbi.com/view?r=eyJrIjoiNWQ5NjA0NTktZjUyNC00MjQwLTgyYzktOTExOGViMWZiN2RkIiwidCI6IjJiNzczZDk5LWYyMjktNDcwNC1iNTYyLTVhMzE5ODgzMTc3OSIsImMiOjh9) · [Repo](https://github.com/MohamedElsadany56/Cilantro_cafe_review_analysis)

### Egyptian Fintech App Reviews · Power BI / Python
5-page Power BI dashboard built on **71,749 Google Play reviews** of five Egyptian fintech apps: InstaPay, Vodafone Cash, Telda, valU and Fawry.
- Scraped, cleaned and labelled Arabic, English and Franco-Arabic reviews, then found six complaint surges and their causes. InstaPay 1.12.0 alone brought about 1,200 one-star reviews in two weeks.
- Showed that **6.6% of 4–5★ written reviews describe a real problem**, which star ratings hide. Sentiment models (CAMeLBERT, Twitter-RoBERTa) ran on Google Colab with a GPU.
- Star-schema model with DAX measures, and 14 recommendations, each tied to a number from the reviews.

<p align="center">
  <img src="https://raw.githubusercontent.com/MohamedElsadany56/egypt-fintech-reviews/main/images/dashboard_overview.png" alt="Pulse of Egyptian Fintech dashboard overview page in Power BI" width="700" />
</p>

[Live dashboard](https://app.powerbi.com/view?r=eyJrIjoiMWJlYzBkNTctOWRmMS00ZDllLTk2MzAtNDJjN2Q1MjEyZGFjIiwidCI6IjJiNzczZDk5LWYyMjktNDcwNC1iNTYyLTVhMzE5ODgzMTc3OSIsImMiOjh9) · [Repo](https://github.com/MohamedElsadany56/egypt-fintech-reviews)

### Pharmacy Sales Analytics Dashboard · Power BI
6-page executive dashboard for a European pharmacy retailer: **€8.63M revenue, €2.42M margin, 445K+ units across 8 countries**.
- Star-schema model built in Power Query; DAX time intelligence (YoY, MoM, YTD, MTD) with dynamic KPI cards.
- Answers which products drive revenue and margin, whether promotions add profit, and which regions deserve investment.
- Drillthrough pages, custom tooltips, Azure Maps and a custom JSON theme.

<p align="center">
  <img src="images/pharmacy-dashboard.png" alt="Pharmacy Sales Executive Overview dashboard in Power BI" width="700" />
</p>

### MaintenX · Predictive Maintenance Analytics (DEPI capstone)
[Live dashboard](https://maintenx-app-egy.azurewebsites.net/ui) · [Repo](https://github.com/MohamedElsadany56/MaintenX)
- Merged **5 data sources (876K+ hourly sensor readings, 100 machines)** into one clean time-series dataset.
- EDA and Z-score anomaly detection showed anomalies cluster in the **48 hours before failure**.
- Benchmarked 5 models; CatBoost reached **92.5% recall, 86% precision**, chosen over a stacking model whose 8% precision would cause alert fatigue.

<p align="center">
  <img src="images/maintenx-dashboard.png" alt="MaintenX dashboard showing a 99.9% predicted failure of component 4" width="650" />
</p>

### Retail Data Warehouse & Market Basket Analysis · SQL / Power BI
5-page Retail Intelligence Dashboard: **$3.89M sales, 156K baskets, 2K active households**.
- Star-schema warehouse (transactions, products, customers, stores, payments, dates) with staging and analytical layers.
- Pages on executive KPIs, sales & product performance, customer segmentation, campaigns & coupons, and holiday impact.
- Market basket analysis to find product associations for cross-selling and inventory planning.

<p align="center">
  <img src="images/retail-dashboard.png" alt="Retail Intelligence Dashboard executive overview in Power BI" width="700" />
</p>

### Traffic Forecasting, New York City · Python / LightGBM
[Repo](https://github.com/MohamedElsadany56/Traffic_Predictor)
- Combined NYC DOT traffic, weather and collision data with **60+ engineered features**.
- Cut RMSE from **5.89 (baseline) to 1.08**, an approach transferable to demand forecasting.

<p align="center">
  <img src="images/traffic-speed-by-hour.png" alt="Average traffic speed by hour of day" width="550" />
</p>

### NU Community Dashboard · EDA
- Analyzed participants by university, year and team to show sponsors the programming community's reach.

<p align="center">
  <img src="images/nu-community-dashboard.png" alt="NU Community Dashboard" width="600" />
</p>

<details>
<summary><b>More projects</b></summary>

#### [SpeakX](https://github.com/MohamedElsadany56/SpeakX) · Graduation Project
AI English-fluency platform; PostgreSQL data model and FastAPI services for assessments and progress tracking.

<p align="center"><img src="images/speakx.png" alt="SpeakX sign-in screen" width="220" /></p>

#### [JobFinder](https://github.com/MohamedElsadany56/JobFinder) · 1st Place, Undergraduate Research Forum
Accessible job platform connecting people with disabilities to micro-jobs.

<p align="center"><img src="images/jobfinder.png" alt="JobFinder home page" width="600" /></p>

#### [BelMiad](https://github.com/MohamedElsadany56/BelMiad)
Offline-first health-management app for patients, caregivers and nurses: doses, stock, reports and vitals.

<p align="center"><img src="images/belmiad.png" alt="BelMiad app screens: today, medicines, reports, vitals" width="700" /></p>

#### Flood Impact Analysis, Myanmar 2019
Nighttime-light and internet-speed data to model infrastructure recovery (R² 0.63).

</details>

---

## 📫 Let's connect

Open to **Data Analyst** and **BI Analyst** roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohamed--goma-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/mohamed-goma/)
[![Email](https://img.shields.io/badge/Email-elsadany5665@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:elsadany5665@gmail.com)
[![CV](https://img.shields.io/badge/CV-View-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1rfs5HLJTqCsMH_Z5MEA2TbEX_9J1SfvP/view?usp=sharing)
