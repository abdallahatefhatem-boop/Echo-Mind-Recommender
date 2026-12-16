# 🎵 Echo-Mind-Recommender — Content-Based Music Recommendation System

[![Live Demo](https://img.shields.io/badge/🤗%20Hugging%20Face-Live%20Demo-blue?style=for-the-badge)](https://huggingface.co/spaces/abdullah-ml/Echo-Mind-Recommender)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

A content-based music recommendation engine that computes real-time **cosine similarity** across scaled audio feature vectors to surface similar tracks, complete with live track/genre search autocomplete and a **FastAPI** web UI.

🔗 **Live Demo:** [huggingface.co/spaces/abdullah-ml/Echo-Mind-Recommender](https://huggingface.co/spaces/abdullah-ml/Echo-Mind-Recommender)

---

## ✨ Features

- **Real-Time Similarity Matching:** Uses `sklearn.metrics.pairwise.cosine_similarity` over pre-scaled feature vectors (`df_scaled.pkl`) to return the top 6 closest tracks.
- **Live Autocomplete API:** `GET /search_suggestions?q=...` searches track names and genres in `metadata.pkl`.
- **Web Interface:** Built with FastAPI and Jinja2 templates (`POST /recommend`).
- **Containerized:** Ready to deploy with Docker on port `7860`.

---

## 📂 Project Structure

```text
Echo-Mind-Recommender/
├── app.py                        # FastAPI server & recommendation endpoints
├── echo-mind-recommender.ipynb   # Feature scaling & model preparation notebook
├── df_scaled.pkl                 # Scaled audio feature matrix
├── metadata.pkl                  # Track metadata (name, genre, etc.)
├── templates/                    # Jinja2 HTML templates
├── Dockerfile                    # Container configuration (port 7860)
└── requirements.txt              # Python dependencies
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/abdallahatefhatem-boop/Echo-Mind-Recommender.git
cd Echo-Mind-Recommender
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 7860
```

### Docker

```bash
docker build -t echo-mind-recommender .
docker run -p 7860:7860 echo-mind-recommender
```
