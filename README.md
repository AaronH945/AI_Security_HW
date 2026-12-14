# AI Security Coursework & Homework (AI_Security_HW)

This repository contains homework assignments, lab exercises, and projects for the **AI Security** course.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Main%20Portal-00d4ff?style=for-the-badge&logo=github)](https://aaronh945.github.io/AI_Security_HW/)

---

## 🌐 Live Demo & Interactive Hubs

| Section | Description | Live Demo URL |
| :--- | :--- | :--- |
| **Main Portal** | STARK HUD Navigation Hub & Student Portfolio | [Visit Main Hub](https://aaronh945.github.io/AI_Security_HW/) |
| **Lab 02 (L02)** | Lab 02 Interactive Interface & Telemetry | [Visit Lab 02](https://aaronh945.github.io/AI_Security_HW/L02/) |
| **Lab 03 (L03)** | CWA 台灣氣象站地圖 & PostgreSQL 系統 (JavaScript) | [Visit Lab 03](https://aaronh945.github.io/AI_Security_HW/L03/) |
| **Lab 03_1 (L03_1)** | CWA 台灣氣象站地圖 (Python + Vercel Edition) | [Vercel Live](https://ai-security-hw.vercel.app/) / [GitHub Pages](https://aaronh945.github.io/AI_Security_HW/L03_1/) |
| **Lab 04_1 (L04_1)** | Top 5 特徵選擇演算法互動式評估套件 (50 Startups & Boston Housing) | [Visit Lab 04_1](https://aaronh945.github.io/AI_Security_HW/L04_1/) |
| **Lab 04_2 (L04_2)** | Top 5 特徵選擇演算法分析套件 (8 大機器學習迴歸資料集 + 智慧 Kaggle 資料集載入與分類/迴歸檢測) | [Visit Lab 04_2](https://aaronh945.github.io/AI_Security_HW/L04_2/) |
| **Lab 05 (L05)** | 智慧跌倒監控與緊急應變系統 — AI Agent Spotlight Summary & A4 橫向視覺化資訊圖表 | [Spotlight Summary](L05/spotlight_summary.md) / [Infographic](L05/fall_monitoring_proposal_spotlight_A4_landscape.svg) |
| **Lab 06 (L06)** | ICEIB IEEE 研討會論文稿件 (*Intelligent Fall Monitoring and Emergency Response Using Skeleton-Based Detection and an AI Agent*) | [PDF Manuscript](L06/iceib_fall_monitoring.pdf) / [LaTeX Source](L06/iceib_fall_monitoring.tex) |
| **Lab 07 (L07)** | CWA 台灣氣象站觀測地圖與 PostgreSQL 系統 (複製自 L03_1 Python + Vercel 版) | [Visit Lab 07](https://aaronh945.github.io/AI_Security_HW/L07/) |
| **Final Project** | Capstone Final Project Hub | *Standby / Pending* |

![STARK HUD Main Hub Preview](screenshot.png)

---

## 📂 Repository Structure

```text
AI_Security_HW/
├── index.html        # STARK HUD Main Portal & Directory
├── style.css         # Sci-Fi UI Styling & Themes
├── app.js            # Real-time Clock, Telemetry & Theme Switcher
├── screenshot.png    # Portal Preview Screenshot
├── package.json      # Dependencies (pg for PostgreSQL)
├── vercel.json       # Vercel Deployment & Cron Configuration
├── README.md         # Main Project Overview & Documentation
│
├── api/              # Vercel Serverless Functions (Node.js)
│   ├── weather.js    # Weather query endpoint (PostgreSQL / CWA Fallback)
│   └── sync.js       # CWA to PostgreSQL sync & Cron handler
│
├── lib/              # Backend Modules (Node.js)
│   ├── db.js         # PostgreSQL connection & Auto-schema
│   └── cwa.js        # CWA Open Data fetcher & parser
│
├── L02/              # Lab / Homework 02
│   ├── index.html    # Lab 02 Dedicated Interface
│   ├── style.css     # Lab 02 Styling
│   ├── app.js        # Lab 02 Script
│   ├── screenshot.png# Lab 02 Preview Screenshot
│   └── README.md     # Lab 02 Overview
│
├── L03/              # Lab / Homework 03 (JavaScript + Vercel Edition)
│   ├── index.html    # Leaflet 台灣氣象站地圖
│   ├── style.css     # HUD 樣式與溫度色階
│   ├── app.js        # 地圖 Marker 渲染與遙測邏輯
│   ├── taiwan-counties.json # 台灣行政區 GeoJSON
│   ├── screenshot.png# L03 預覽截圖
│   ├── sql/schema.sql# PostgreSQL DDL
│   └── README.md     # L03 文件與部署步驟
│
├── L03_1/            # Lab / Homework 03_1 (Python + Vercel Edition)
│   ├── index.html    # Leaflet 台灣氣象站地圖主頁面
│   ├── style.css     # 科幻 HUD 樣式
│   ├── app.js        # 地圖互動與 Python API 串接
│   ├── server.py     # 本地 Python 開發伺服器 (包含 API 與靜態資源)
│   ├── requirements.txt # Python 依賴 (psycopg2-binary, requests)
│   ├── vercel.json   # Vercel Python Runtime 與 Cron 配置
│   ├── api/          # Vercel Python Serverless Functions
│   │   ├── weather.py# /api/weather 氣象觀測資料端點
│   │   └── sync.py   # /api/sync 定時同步至 PostgreSQL 端點
│   ├── lib/          # Python 後端核心模組
│   │   ├── cwa.py    # CWA API 介接與清洗
│   │   └── db.py     # PostgreSQL 連線池與自動 Schema
│   ├── sql/schema.sql# PostgreSQL DDL
│   └── README.md     # L03_1 Python 詳細架構與部署文件
│
├── L04_1/            # Lab / Homework 04_1 (Top 5 特徵選擇演算法互動式評估套件 - Python)
│   ├── app.py        # 100% Pure Python Streamlit 互動應用程式
│   ├── requirements.txt # Python 依賴套件 (streamlit, pandas, scikit-learn, matplotlib)
│   ├── index.html    # Stlite WebAssembly 瀏覽器運行入口 (GitHub Pages)
│   ├── 50_Startups.csv # 50 Startups 原始資料集
│   ├── BostonHousing.csv # Boston Housing 原始資料集
│   ├── .nojekyll     # GitHub Pages 靜態構建支援
│   └── README.md     # Lab 04_1 技術文件與本機 / 雲端運行說明
│
├── L04_2/            # Lab / Homework 04_2 (Top 5 特徵選擇 - 8 大機器學習迴歸資料集)
│   ├── app.py        # 100% Pure Python Streamlit 互動應用程式
│   ├── requirements.txt # Python 依賴套件 (streamlit, pandas, scikit-learn, matplotlib)
│   ├── index.html    # Stlite WebAssembly 瀏覽器運行入口 (GitHub Pages)
│   ├── all_datasets_precomputed.json # 8 大資料集預計算特徵步階指標加速檔
│   ├── data/         # 8 套精準清洗之 CSV 資料集
│   │   ├── accident_risk.csv       # Kaggle S5E10 道路事故風險 (5,000 筆)
│   │   ├── kc_house_sales.csv      # 美國金郡房價 (5,000 筆)
│   │   ├── spotify_tracks.csv      # Spotify 音樂流行度 (8,000 筆)
│   │   ├── laptop_price.csv        # 筆記型電腦價格 (3,000 筆)
│   │   ├── bike_sharing.csv        # 自行車共享租借需求 (3,000 筆)
│   │   ├── used_car_price.csv      # CarDekho 二手車價格 (301 筆)
│   │   ├── house_rent.csv          # 房屋租金行情 (3,000 筆)
│   │   └── flight_ticket_price.csv # 機票價格預測 (3,000 筆)
│   ├── .nojekyll     # GitHub Pages 靜態構建支援
│   └── README.md     # Lab 04_2 技術文件與 8 套資料集規格說明
│
├── L05/              # Lab / Homework 05 (智慧跌倒監控與緊急應變 AI Agent 提案摘要)
│   ├── spotlight_summary.md # AI Agent 八大模組架構與核心亮點總結
│   └── fall_monitoring_proposal_spotlight_A4_landscape.svg # A4 橫向高密度資訊圖表
│
├── L06/              # Lab / Homework 06 (ICEIB IEEE 研討會論文稿件)
│   ├── iceib_fall_monitoring.tex # IEEEtran LaTeX 論文原始碼
│   └── iceib_fall_monitoring.pdf # 編譯完成之論文 PDF
│
├── L07/              # Lab / Homework 07 (CWA 台灣氣象站地圖，基於 L03_1 Python + Vercel 版)
│   ├── index.html    # Leaflet 台灣氣象站地圖主頁面
│   ├── style.css     # 科幻 HUD 樣式
│   ├── app.js        # 地圖互動與 Python API 串接
│   ├── server.py     # 本地 Python 開發伺服器 (包含 API 與靜態資源)
│   ├── requirements.txt # Python 依賴 (psycopg2-binary, requests)
│   ├── vercel.json   # Vercel Python Runtime 配置
│   ├── taiwan-counties.json # 台灣行政區 GeoJSON
│   ├── screenshot.png# L07 預覽截圖
│   ├── .env.example  # 環境變數設定範例
│   ├── api/          # Vercel Python Serverless Functions
│   │   ├── weather.py# /api/weather 氣象觀測資料端點
│   │   └── sync.py   # /api/sync 同步至 PostgreSQL 端點
│   ├── lib/          # Python 後端核心模組
│   │   ├── cwa.py    # CWA API 介接與清洗
│   │   └── db.py     # PostgreSQL 連線池與自動 Schema
│   ├── sql/schema.sql# PostgreSQL DDL
│   └── README.md     # L07 文件與部署步驟
│
└── Final/            # Final Capstone Project
```

## 📝 License

This project is for educational and coursework purposes.
