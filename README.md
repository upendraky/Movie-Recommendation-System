# 🎬 Movie Recommendation System

A Content-Based Movie Recommendation System built using Python, Machine Learning, and Streamlit. The application recommends the top 10 movies similar to a selected movie based on genres, keywords, cast, and directors.

## 🚀 Features

- Content-Based Movie Filtering
- Recommends Top 10 Similar Movies
- TF-IDF Vectorization
- Cosine Similarity for Recommendation
- Interactive Streamlit Web Interface
- Movie Posters fetched using TMDB API
- Movie selection through an interactive dropdown
- Simple and user-friendly interface

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Frontend:** Streamlit
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Recommendation Algorithm:** TF-IDF and Cosine Similarity
- **API:** The Movie Database (TMDB) API
- **Model Storage:** Pickle

## 🧠 How It Works

The recommendation system uses Content-Based Filtering.

1. **Data Collection:** Uses the TMDB 5000 Movies and Credits datasets.
2. **Data Preprocessing:** Extracts genres, keywords, top three cast members, and directors.
3. **Feature Engineering:** Combines extracted information into a single text-based tags column.
4. **Text Vectorization:** Converts movie tags into numerical vectors using TF-IDF.
5. **Similarity Calculation:** Calculates similarity between movies using Cosine Similarity.
6. **Recommendation:** Returns the top 10 most similar movies based on the selected movie.

## 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── Movie_Recommendation_System.ipynb
├── movie_data.pkl
├── tmdb_5000_movies.csv
├── tmdb_5000_credits.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Movie-Recommendation-System.git
cd Movie-Recommendation-System
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure TMDB API Key

Create a `.streamlit/secrets.toml` file:

```toml
TMDB_API_KEY = "your_tmdb_api_key"
```

Update the application to read the key from Streamlit secrets rather than hardcoding it.

### 6. Run the application

```bash
streamlit run app.py
```

## 📊 Dataset

This project uses the TMDB 5000 Movie Dataset:

- tmdb_5000_movies.csv
- tmdb_5000_credits.csv

The datasets contain movie information such as titles, genres, keywords, cast, crew, and overviews.

## 🔮 Future Improvements

- Add movie search functionality.
- Improve recommendation accuracy.
- Add movie descriptions and ratings.
- Implement collaborative filtering.
- Deploy the application online.
- Improve UI and user experience.

## 👨‍💻 Author

**Upendra Kumar Yadav**

Computer Science Engineering Student | Machine Learning | Data Science | Python

---

⭐ If you find this project interesting, consider giving it a star!

**Disclaimer:** Movie metadata and poster information are retrieved using TMDB resources. This project is for educational purposes.