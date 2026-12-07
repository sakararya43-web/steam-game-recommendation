<div align="center">

# 🎮 Steam Game Recommender

**An AI-powered, full-stack web application that analyzes your Steam library and recommends your next favorite game using TF-IDF & Cosine Similarity.**

<!-- Language & License Badges -->
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

<!-- Framework & Tooling Badges -->
[![Flask](https://img.shields.io/badge/Flask-3.1.3-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-3.0.5-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Vercel](https://img.shields.io/badge/Vercel-Ready-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

<!-- Repo Activity Badges -->
[![GitHub stars](https://img.shields.io/github/stars/sakararya43-web/steam-game-recommendation?style=flat-square&color=blue)](https://github.com/sakararya43-web/steam-game-recommendation/stargazers)
[![GitHub last commit](https://img.shields.io/github/last-commit/sakararya43-web/steam-game-recommendation?style=flat-square&color=green)](https://github.com/sakararya43-web/steam-game-recommendation/commits/main)
[![GitHub issues](https://img.shields.io/github/issues/sakararya43-web/steam-game-recommendation?style=flat-square&color=orange)](https://github.com/sakararya43-web/steam-game-recommendation/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/sakararya43-web/steam-game-recommendation/pulls)

<br />

<img src="https://github.com/user-attachments/assets/8e8945d0-cb53-4bab-b1f4-08e083dd4f97" alt="Steam Game Recommender Banner" width="100%" />

<br />

[✨ Features](#-features) • [🧭 Architecture](#-architecture) • [🚀 CLI & Quick Start](#-cli--quick-start) • [🔌 API Playground](#-api-playground) • [📁 Project Structure](#-project-structure) • [📄 License](#-license)

</div>

---

## 📖 Overview

**Steam Game Recommender** integrates directly with the **Steam Storefront API** and **SteamSpy API** to deliver personalized game recommendations. By combining NLP feature vectorization (`TfidfVectorizer` + `cosine_similarity`) with real-time library syncing, it filters out games you already own and surfaces titles tailored to your preferred genres, tags, developers, and descriptions.

---

## ✨ Features

| Capability | Description |
| :--- | :--- |
| 🧠 **ML Recommendation Engine** | Uses TF-IDF & Cosine Similarity trained on the top 2,000 Steam games to compute content similarity scores. |
| 🔗 **Universal Steam Search** | Search for any game—even if it isn't in the local dataset. The backend fetches live Steam metadata and vectorizes it on the fly. |
| 👤 **Real-Time Library Sync** | Enter your **17-digit Steam ID** or **custom vanity URL** to load your owned games sorted by playtime and exclude them from results. |
| ⚡ **Concurrent API Aggregation** | Uses `ThreadPoolExecutor` to fetch Steam store details, pricing, trailers, system requirements, and SteamSpy review ratios in parallel. |
| 🎨 **Modern SPA Interface** | Responsive glassmorphism UI built with HTML5, CSS3, and Vanilla JavaScript. |

---

## 🧭 Architecture

<details open>
<summary><b>Click to toggle Interactive System Architecture Diagram</b></summary>

```mermaid
flowchart LR
    UI["🌐 Frontend SPA (index.html)"] -->|POST /api/recommend| API["🐍 Flask + Waitress (app.py)"]
    UI -->|GET /api/library| API
    UI -->|GET /api/popular| API
    UI -->|GET /api/game_details| API

    API --> REC["🧠 GameRecommender (src/recommender.py)"]
    API --> STEAM["🎮 SteamAPI (src/steam_api.py)"]

    REC --> MODEL[("📦 Pre-trained Model (model/model.pkl)")]
    STEAM -->|Owned Games & Vanity URL| STEAMWEB["☁️ Steam Web API"]
    API -->|Storefront Metadata & Trailers| STORE["🛒 Steam Store API"]
    API -->|Positive / Negative Reviews| SPY["📊 SteamSpy API"]
```

</details>

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Backend** | `Flask 3.1.3` · `Waitress 3.0.2` · `Gunicorn` · `Flask-CORS` |
| **Machine Learning** | `scikit-learn 1.9.0` (`TfidfVectorizer`, `cosine_similarity`) · `pandas` · `numpy` · `scipy` · `joblib` |
| **External APIs** | [Steam Storefront API](https://partner.steamgames.com/doc/webapi_overview) · [SteamSpy API](https://steamspy.com/api.php) |
| **Deployment** | `Vercel` (`vercel.json`) · `Waitress WSGI` |

---

## 🚀 CLI & Quick Start

Run the commands below in your terminal to set up and launch the application locally.

<details open>
<summary><b>1. Clone & Set Up Virtual Environment (Windows / macOS / Linux)</b></summary>

```bash
# Clone the repository
git clone https://github.com/sakararya43-web/steam-game-recommendation.git
cd "steam game recommend"

# Create a virtual environment
python -m venv venv
```

**Activate the environment:**

```powershell
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source venv/bin/activate
```

**Install dependencies:**

```bash
pip install -r requirements.txt
```

</details>

<details>
<summary><b>2. (Optional) Retrain the ML Model from Scratch via CLI</b></summary>

A pre-trained model is already included at `model/model.pkl`. To pull fresh data for the top 2,000 Steam games and rebuild the model:

```bash
cd src
python fetch_data.py
python train_model.py
cd ..
```

</details>

<details open>
<summary><b>3. Start the Server</b></summary>

```bash
python app.py
```

Once running, open your browser at:
👉 **`http://127.0.0.1:5000`**

</details>

---

## 🔌 API Playground

Test the backend endpoints directly from your CLI using `curl`:

<details>
<summary><b>Expand CLI API Reference (`curl` examples)</b></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/ping` | Health check endpoint returning `{"status": "awake"}` |
| `GET` | `/api/popular` | Returns 20 randomly sampled games from the top 150 dataset entries |
| `GET` | `/api/library?steamId=<id>` | Fetches owned games for a 17-digit Steam ID or vanity username |
| `GET` | `/api/game_details?appId=<id>` | Fetches live Steam store details, pricing, trailer URL, and SteamSpy ratings |
| `POST` | `/api/recommend` | Returns up to 20 game recommendations excluding owned games |

**Health Check:**
```bash
curl http://127.0.0.1:5000/ping
```

**Get Recommendations:**
```bash
curl -X POST http://127.0.0.1:5000/api/recommend \
  -H "Content-Type: application/json" \
  -d '{"gameQuery": "Elden Ring", "steamId": ""}'
```

**Fetch Game Details:**
```bash
curl "http://127.0.0.1:5000/api/game_details?appId=1245620"
```

**Sync Steam Library:**
```bash
curl "http://127.0.0.1:5000/api/library?steamId=YOUR_STEAM_ID_OR_VANITY"
```

</details>

---

## 📁 Project Structure

<details>
<summary><b>Click to view Repository Layout</b></summary>

```text
steam-game-recommendation/
├── app.py                     # Flask + Waitress API & static server
├── index.html                 # Frontend Single Page Application
├── requirements.txt           # Python dependencies
├── vercel.json                # Vercel static deployment config
├── steam_recommender.ipynb    # Exploratory & model experimentation notebook
├── assets/
│   └── bg.png                 # Banner & UI background asset
├── data/
│   └── games.csv              # Cached Steam games dataset
├── model/
│   └── model.pkl              # Pre-trained TF-IDF & similarity model
└── src/
    ├── fetch_data.py          # Fetches top Steam games dataset
    ├── preprocessing.py       # Text cleaning & feature preparation
    ├── train_model.py         # Builds & serializes model.pkl
    ├── recommender.py         # GameRecommender inference engine
    └── steam_api.py           # Steam Web API & vanity URL resolver
```

</details>

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
- 🐛 [Report a Bug](https://github.com/sakararya43-web/steam-game-recommendation/issues)
- 💡 [Request a Feature](https://github.com/sakararya43-web/steam-game-recommendation/issues)
- 🔀 Submit a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the badge at the top for details.

<div align="center">
  <sub>Built with ❤️ for PC Gamers & ML Enthusiasts</sub>
</div>
