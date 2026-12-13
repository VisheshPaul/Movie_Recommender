# 🎬 MovieDekho – Movie Recommendation System

**Discover movies you'll love! 🍿**

MovieDekho is a Python-based movie recommendation system that helps users discover movies through item-based collaborative filtering. It provides similar movie suggestions and personalized recommendations based on existing user rating patterns.

🚀 **[Live Demo – Try MovieDekho](https://movierecommender-5pccuitjxwdp7x9r9ejpsy.streamlit.app/)**

## ✨ Features

- 🎥 **Similar Movies:** Discover the top 5 movies similar to your selected movie.
- 👤 **Personalized Recommendations:** Get the top 10 recommendations based on a MovieLens user ID.
- ⭐ **Rating Prediction:** Predicts ratings using similarity-weighted movie ratings.
- ⚡ **Fast Performance:** Uses precomputed similarity matrices for efficient recommendations.
- 🖥️ **Interactive UI:** Simple and user-friendly interface built with Streamlit.

## 🛠️ Tech Stack

- Python
- Streamlit
- Pandas & NumPy
- Joblib
- Item-Based Collaborative Filtering

## 📂 Project Structure

```text
Movie_Recommender/
│
├── app.py
├── movie_info.csv
├── item_similarity.pkl
├── train_matrix.pkl
├── global_mean.pkl
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/VisheshPaul/Movie_Recommender.git
cd Movie_Recommender
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the application**

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## 🧠 Recommendation Approach

MovieDekho uses **Item-Based Collaborative Filtering**:

- Finds relationships between movies using user rating patterns.
- Calculates similarity scores between movies.
- Predicts ratings using similarity-weighted averages.
- Recommends movies based on user preferences and previously rated movies.

## 🚀 Future Improvements

- Movie posters and detailed information.
- User login and personalized profiles.
- Genre-based filtering and search.
- Hybrid recommendation algorithms.

## 👨‍💻 Author

**Vishesh Paul**

- GitHub: [@VisheshPaul](https://github.com/VisheshPaul)

---

⭐ If you like this project, don't forget to give it a star!

*Made with ❤️ using Python and Streamlit.*
