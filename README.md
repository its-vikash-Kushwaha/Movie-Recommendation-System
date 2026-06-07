# 🎬 CineMatch — Movie Recommendation System with Sentiment Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Framework-Flask-red?logo=flask)
![ML](https://img.shields.io/badge/ML-Scikit--learn-orange?logo=scikit-learn)
![NLP](https://img.shields.io/badge/NLP-NLTK-green)
![API](https://img.shields.io/badge/API-TMDB-fcba03?logo=themoviedatabase)
![Frontend](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-yellow)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> **CineMatch** is a full-stack, content-based movie recommendation web app that not only suggests movies you'll love, but also analyses the sentiment of real user reviews scraped from IMDB — all in real time using AJAX.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Setup (TMDB)](#api-setup-tmdb)
- [Dataset Sources](#dataset-sources)
- [Author](#author)

---

## 🧠 About the Project

CineMatch is built around the idea that a great movie experience doesn't stop at "what to watch next." It also helps you understand **what real audiences think** about a film. By combining content-based collaborative filtering with NLP-powered sentiment classification, CineMatch delivers a rich, interactive movie discovery experience.

The recommendation engine uses **Cosine Similarity** over a **Count Vectorizer matrix** built from movie metadata (genres, cast, director, keywords, etc.), while a pre-trained **Naive Bayes classifier** evaluates IMDB reviews as either *Good 😄* or *Bad 😮*.

---

## ✨ Features

- 🔍 **Smart Autocomplete** — Type-ahead search across thousands of movie titles
- 🎯 **Content-Based Recommendations** — Get 10 similar movies based on the one you like
- 🌐 **Live TMDB API Integration** — Real-time movie posters, cast, ratings, genres, runtime, and overview
- 🎭 **Cast Details** — Click on any cast member to view biography, birthday, and birthplace
- 💬 **Sentiment Analysis on Reviews** — IMDB user reviews are scraped and classified as Good/Bad using an NLP model
- ⚡ **AJAX-Powered** — Smooth, page-reload-free experience throughout
- 📱 **Responsive Design** — Works on all screen sizes

---

## 🛠 Tech Stack

| Layer         | Technology                                    |
|---------------|-----------------------------------------------|
| Backend       | Python 3.8+, Flask                            |
| ML / NLP      | Scikit-learn, NLTK, Pickle                    |
| Frontend      | HTML5, CSS3, JavaScript (jQuery, AJAX)        |
| Data          | Pandas, NumPy                                 |
| Web Scraping  | BeautifulSoup4, Requests                      |
| External API  | TMDB API v3                                   |
| UI Components | Bootstrap 4, Font Awesome, AutoComplete.js    |

---

## ⚙️ How It Works

```
User Input (Movie Name)
        │
        ▼
TMDB API → Fetches movie ID & details (poster, rating, cast, etc.)
        │
        ▼
Flask /similarity endpoint
  └── Cosine Similarity on Count Vectorizer matrix (main_data.csv)
  └── Returns top 10 recommended movies
        │
        ▼
IMDB Scraping (BeautifulSoup)
  └── Extracts user reviews from IMDB page
  └── NLP Model (Naive Bayes) classifies each review as Good/Bad
        │
        ▼
Flask /recommend endpoint → Renders full result page via AJAX
```

### Cosine Similarity Explained

The recommendation engine represents each movie as a vector of its combined textual features (keywords, cast, genres, director). The similarity between two movies is then measured as the **cosine of the angle** between their vectors — the smaller the angle, the more similar the movies.

```
similarity(A, B) = (A · B) / (|A| × |B|)
```

Values range from **0** (no similarity) to **1** (identical), making it an ideal metric for text-based comparisons regardless of document length.

---

## 📁 Project Structure

```
CineMatch/
│
├── main.py                  # Flask app — routes, ML inference, web scraping
├── main_data.csv            # Processed movie dataset used for recommendations
├── nlp_model.pkl            # Trained Naive Bayes sentiment classifier
├── tranform.pkl             # TF-IDF vectorizer for NLP preprocessing
├── requirements.txt         # Python dependencies
├── Procfile                 # For deployment (e.g., Heroku)
│
├── templates/
│   ├── home.html            # Landing page with search input
│   └── recommend.html       # Results page: movie details, cast, reviews, recommendations
│
├── static/
│   ├── style.css            # Custom styling
│   ├── recommend.js         # Core AJAX logic — TMDB calls, Flask posts, DOM updates
│   ├── autocomplete.js      # Autocomplete setup for movie search
│   ├── image.jpg            # Background image
│   └── loader.gif           # Loading animation
│
└── datasets/
    ├── data.csv
    ├── final_data.csv
    ├── movie_metadata.csv
    └── reviews.txt
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip
- A TMDB API key (free — see below)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/its-vikash-Kushwaha/Movie-Recommendation-System.git
   cd Movie-Recommendation-System
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   # source venv/bin/activate   # macOS/Linux
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Add your TMDB API key** (see [Configuration](#configuration))

5. **Run the app**
   ```bash
   python main.py
   ```

6. **Open your browser** and go to:
   ```
   http://127.0.0.1:5000/
   ```

---

## 🔧 Configuration

Open `static/recommend.js` and replace `YOUR_API_KEY` with your actual TMDB API key in **two places**:

```js
// Line 15
var my_api_key = 'YOUR_API_KEY';

// Line 29
var my_api_key = 'YOUR_API_KEY';
```

---

## 🔑 API Setup (TMDB)

1. Create a free account at [https://www.themoviedb.org/](https://www.themoviedb.org/)
2. Navigate to **Account Settings → API** from the sidebar
3. Click **"Create"** and fill in the required details (for website URL, enter `NA` if you don't have one)
4. Your API key will appear in the API settings page once approved (usually instant)

---

## 📊 Dataset Sources

| Dataset | Source |
|---|---|
| IMDB 5000 Movie Dataset | [Kaggle](https://www.kaggle.com/carolzhangdc/imdb-5000-movie-dataset) |
| The Movies Dataset | [Kaggle](https://www.kaggle.com/rounakbanik/the-movies-dataset) |
| List of movies in 2018 | [Wikipedia](https://en.wikipedia.org/wiki/List_of_American_films_of_2018) |
| List of movies in 2019 | [Wikipedia](https://en.wikipedia.org/wiki/List_of_American_films_of_2019) |
| List of movies in 2020 | [Wikipedia](https://en.wikipedia.org/wiki/List_of_American_films_of_2020) |

---

## 👨‍💻 Author

**Vikash Kushwaha**

- 🔗 GitHub: [@its-vikash-Kushwaha](https://github.com/its-vikash-Kushwaha)

---

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). You are free to use, modify, and distribute this project with attribution.

---

> ⭐ If you found this project useful, consider giving it a star on GitHub!
