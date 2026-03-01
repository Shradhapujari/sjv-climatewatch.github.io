# 🌿 SJV Climate Watch

> A community climate intelligence dashboard for San Joaquin Valley, California — combining live environmental data, air quality monitoring, and community survey tools into one interactive platform.

**Live Demo:** [shradha-pujari.github.io/sjv-climate-watch](https://shradha-pujari.github.io/sjv-climate-watch)  
**Built by:** Shradha Pujari · MS Computer Science · University of the Pacific

---

## 📊 What It Does

SJV Climate Watch pulls live environmental data from public APIs and visualizes it through interactive Highcharts dashboards — helping communities in San Joaquin County understand air quality, climate trends, and local risk factors.

---

## ✨ Features

- **Live Air Quality** — Real-time PM2.5, Ozone, and NO₂ data via OpenAQ API
- **Weather Dashboard** — 7-day temperature forecast via Open-Meteo API
- **Climate Trends** — Historical heat events, precipitation, and temperature anomalies
- **Community Survey** — Power Pages-connected form for community climate input
- **Data Pipeline** — Python scripts for automated data fetching and Excel reporting
- **District Summary** — Risk scores across Stockton, Lodi, Tracy, Manteca, Modesto, Turlock

---

## 🛠️ Tech Stack

| | |
|---|---|
| **Charts** | Highcharts 11 (areaspline, column, bar, radar, solid gauge, donut) |
| **Air Quality API** | OpenAQ v3 — live PM2.5, Ozone, NO₂ |
| **Weather API** | Open-Meteo — real-time + 7-day forecast |
| **Community Portal** | Microsoft Power Pages + Dataverse |
| **Data Scripts** | Python 3.11 — ETL, API fetch, Excel export |
| **Hosting** | GitHub Pages |

---

## 🗂️ Project Structure

```
sjv-climate-watch/
└── index.html      # Full dashboard — single file, no dependencies to install
```

---

## 🚀 Run Locally

No setup needed — just open `index.html` in your browser. All dependencies load from CDN.

---

## 👩‍💻 Author

**Shradha Devendra Pujari**  
MS Computer Science · University of the Pacific · Stockton, CA  
s_pujari@u.pacific.edu · [LinkedIn](https://linkedin.com/in/shradha-pujari-98900)

---

*Built as part of a community climate resilience initiative for San Joaquin County.*
