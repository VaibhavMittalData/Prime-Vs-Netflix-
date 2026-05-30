# 🎬 Netflix vs. Amazon Prime: Interactive Power BI Analysis

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/excel)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

An interactive, data-driven Power BI dashboard comparing two of the world's leading streaming giants: **Netflix** and **Amazon Prime Video**. This project leverages multiple datasets containing content library details, country-wise user distribution, and historical financial performance (2011–2024) to provide clean business insights and visualizations.

---

## 📌 Table of Contents
- [📊 Executive Summary & Key KPIs](#-executive-summary--key-kpis)
- [📁 Project Datasets](#-project-datasets)
- [📈 Key Insights & Trends](#-key-insights--render-trends)
  - [1. Library Size vs. Quality](#1-library-size-vs-quality)
  - [2. Regional User Distribution](#2-regional-user-distribution)
  - [3. Historical Growth (2011 - 2024)](#3-historical-growth-2011---2024)
- [💻 Power BI Dashboard Walkthrough](#-power-bi-dashboard-walkthrough)
- [⚙️ Data Pipeline & Architecture](#️-data-pipeline--architecture)
- [🚀 How to Run the Dashboard](#-how-to-run-the-dashboard)

---

## 📊 Executive Summary & Key KPIs

Here is a summary of the current landscape of Netflix vs. Amazon Prime as of **2024**:

| Metric | 🍿 Netflix | 📦 Amazon Prime Video | Winner |
| :--- | :---: | :---: | :---: |
| **Catalog Size (Titles)** | 4,025 | **20,639** | Amazon Prime 📦 |
| **Global Active Users** | 245.5M | **312.2M** | Amazon Prime 📦 |
| **Annual Revenue** | $37.5B | **$40.5B** | Amazon Prime 📦 |
| **Average IMDb Rating** | **~6.1** | ~5.8 | Netflix 🍿 |
| **Dominant Markets** | USA, UK, Canada, France | India, Germany, Japan | Tied 🤝 |

> [!NOTE]
> *Note on Amazon Prime figures:* The Prime dataset includes users and revenue for Amazon Prime subscribers overall, which includes Prime Video access alongside shipping benefits. Netflix remains a pure-play streaming model.

---

## 📁 Project Datasets

The dashboard parses three primary Excel files to populate the tables and graphs:

1. **`Netflx vs Amazon prime.xlsx`** (Content Catalog):
   - **Details:** 24,664 titles (movies & TV shows) detailing Title, Release Year, Genre, Platform, IMDb, and Rotten Tomatoes ratings.
   - **Span:** Content from 1912 to 2021.
2. **`country wise.xlsx`** (User Demographics):
   - **Details:** Regional user metrics across 8 key international markets (USA, UK, India, Germany, France, Canada, Japan, Australia).
3. **`revenue wise.xlsx`** (Historical Financials):
   - **Details:** Year-by-year global user counts and annual revenues for both platforms from 2011 to 2024.

---

## 📈 Key Insights & Trends

### 1. Library Size vs. Quality
* **Prime Video** has a massive volume of content (**20,639 titles** vs. Netflix's **4,025**). Prime's library is over **5x larger**.
* **Netflix** focuses on curation and originals. Although its library is smaller, its content averages a slightly higher IMDb score (~6.1 vs. Prime's ~5.8) and shows higher user engagement per title.
* **Top Common Genres:** Drama (6,062 titles), Comedy (4,685 titles), and Action & Adventure (3,996 titles).

### 2. Regional User Distribution (Millions of Users)
While Netflix leads in total users in traditional Western markets, Prime Video has successfully secured dominant user footprints in key regions:

| Country | 🍿 Netflix Users (M) | 📦 Amazon Prime Users (M) | Dominant Platform |
| :--- | :---: | :---: | :---: |
| **United States** | **172.7** | 157.1 | Netflix 🍿 |
| **India** | 44.3 | **59.8** | Prime Video 📦 |
| **United Kingdom** | **32.4** | 22.1 | Netflix 🍿 |
| **Germany** | 28.1 | **30.8** | Prime Video 📦 |
| **France** | **26.7** | 13.1 | Netflix 🍿 |
| **Canada** | **18.9** | 13.9 | Netflix 🍿 |
| **Japan** | 9.7 | **15.6** | Prime Video 📦 |
| **Australia** | **10.3** | 4.4 | Netflix 🍿 |

### 3. Historical Growth (2011 - 2024)
* **Netflix** has grown its user base from **21.5M in 2011** to **245.5M in 2024** (a 1,041% increase), with revenue scaling from **$3.2B to $37.5B**.
* **Amazon Prime** saw explosive user growth starting from **4.0M users in 2011** to **312.2M in 2024**, with revenues climbing from **$1.96B to $40.5B**.

```
Netflix Revenue: $3.2B (2011) ──────────────────────────> $37.5B (2024) [1,071% Growth]
Prime Revenue:   $1.9B (2011) ─────────────────────────────> $40.5B (2024) [2,066% Growth]
```

---

## 💻 Power BI Dashboard Walkthrough

The `Prime vs Netflix.pbix` file contains a highly interactive, multi-view dashboard:

1. **Dashboard Home:** Provides a high-level overview of core KPIs (Total Users, Total Revenue, Library Size, Average Rating).
2. **Library Explorer:** Allows filtering content by Platform, Genre, and Release Year. Contains a rating comparison chart (IMDb vs. Rotten Tomatoes).
3. **Geographic Map View:** Visualizes regional user bases. Click on any country (e.g., India or USA) to filter the dashboard dynamically.
4. **Historical Trends:** A dual-axis line chart showcasing Revenue ($B) and Users (M) over time (2011–2024) to visually contrast the growth slopes.

---

## ⚙️ Data Pipeline & Architecture

The following diagram illustrates how the raw Excel files are processed and structured within the Power BI project:

```mermaid
graph TD
    A[Netflx vs Amazon prime.xlsx<br/>Content Catalog] -->|Import| D(Power Query Editor)
    B[country wise.xlsx<br/>Demographics] -->|Import| D
    C[revenue wise.xlsx<br/>Financials] -->|Import| D
    
    D -->|Data Cleaning & Type Casting| E[Star Schema Data Model]
    E -->|DAX Measures & Relationships| F[Power BI Visuals]
    
    F --> G[Interactive Dashboards]
    G --> H[Business Decisions & Insights]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style G fill:#bfb,stroke:#333,stroke-width:2px
```

---

## 🚀 How to Run the Dashboard

To view or edit the dashboard yourself:

### Prerequisites
* Windows OS (Required for Power BI Desktop)
* [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download)

### Setup Steps
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/VaibhavMittalData/Prime-Vs-Netflix-.git
   cd Prime-Vs-Netflix-
   ```
2. **Open the Dashboard:**
   Double-click `Prime vs Netflix.pbix` to open it in Power BI Desktop.
3. **Refresh Data (Optional):**
   If you modify any source Excel spreadsheets, click the **Refresh** button in the Power BI ribbon to reload the data.

---

*Dashboard designed by [Vaibhav Mittal](https://github.com/VaibhavMittalData).*
