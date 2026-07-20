<div align="center">
  <h1>🍿 KBinge Recommendation Engine 🎬</h1>
  <p>A FastAPI-based content recommendation system designed to serve personalized movie and drama recommendations using machine learning.</p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python Version">
    <img src="https://img.shields.io/badge/FastAPI-0.68.0+-009688.svg?logo=fastapi" alt="FastAPI">
    <img src="https://img.shields.io/badge/Deployed%20on-Render-46E3B7.svg?logo=render" alt="Render">
    <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-F7931E.svg" alt="Machine Learning">
  </p>
</div>

## 🚀 Live Demo & API Point

The backend is fully deployed and hosted on Render. You can test the API endpoints using the base URL below:

**🔗 Testing Backend API Point:** [https://kbinge-recommendation.onrender.com/](https://kbinge-recommendation.onrender.com/)
**📚 Interactive API Docs (Swagger UI):** [https://kbinge-recommendation.onrender.com/docs](https://kbinge-recommendation.onrender.com/docs)

---

## 📖 API Endpoints

### 1. Root Endpoint
Check if the API is up and running.
- **URL:** `/kbinge/root`
- **Method:** `GET`
- **Response:**
  ```json
  {
      "message": "KBinge Recommendation System API Root",
      "status": 200,
      "ok": true
  }
  ```

### 2. Get Recommendations
Get the top 5 movie/drama recommendations based on a given title. Uses fuzzy string matching, so slight typos in the movie name are handled automatically!
- **URL:** `/kbinge/recommend/{movie_name}`
- **Method:** `GET`
- **Example:** `/kbinge/recommend/Inception`
- **Response (Success):**
  ```json
  {
      "message": "Recommendations generated successfully",
      "status": 200,
      "ok": true,
      "data": {
          "Interstellar": 85.5,
          "The Matrix": 78.2,
          "Shutter Island": 74.1,
          "Memento": 71.0,
          "Tenet": 68.9
      }
  }
  ```

---

## 📂 Folder Structure

```text
📦 KBinge-Recommendation
 ┣ 📂 data_training           # Contains machine learning training scripts
 ┃ ┗ 📜 model_creation.py     # Script used to generate models & matrices
 ┣ 📂 files                   # Serialized models and data files
 ┃ ┣ 📜 movies.json           # JSON mapping of movies and indices
 ┃ ┣ 📜 scaler.pkl            # Pickled data scaler
 ┃ ┣ 📜 similarity_matrix.pkl # Pickled similarity matrix for recommendations
 ┃ ┗ 📜 vectorizer.pkl        # Pickled text vectorizer
 ┣ 📜 server.py               # Main FastAPI application entry point
 ┗ 📜 README.md               # Project documentation (You are here)
```

---

## 🛠️ Local Development Setup

If you want to run this project locally, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd KBinge-Recommendation
   ```

2. **Install Dependencies:**
   Ensure you have Python installed, then install the required packages (FastAPI, Uvicorn, Joblib).
   ```bash
   pip install fastapi uvicorn joblib
   ```
   *(Note: Ensure you have `scikit-learn` installed if you intend to re-train the model using `model_creation.py`)*

3. **Run the FastAPI Server:**
   ```bash
   uvicorn server:app --reload
   ```

4. **Access the Local API:**
   Open your browser and navigate to `http://127.0.0.1:8000/kbinge/root`. You can also view the interactive API docs at `http://127.0.0.1:8000/docs`.

---

## 🧠 How it Works
1. **Data Training:** The `model_creation.py` script processes the dataset, scales numerical features, vectorizes textual data, and computes a cosine similarity matrix.
2. **Serving:** The FastAPI application (`server.py`) loads these pre-computed pickle files (`similarity_matrix.pkl`, `movies.json`, etc.).
3. **Recommendation:** When a user requests a movie, the system finds the closest matching title using `difflib`, looks up its index, and retrieves the highest scored items from the similarity matrix.
