# AI Recipe Recommendation System

A full-stack web application that recommends personalised recipes to users based on ingredients and preferences using a content-based filtering machine learning pipeline.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python (Flask) |
| Database | MySQL |
| API Style | REST APIs |
| ML Approach | Content-Based Filtering |

---

## Features

- **Personalised Recommendations** — Suggests recipes based on user input ingredients and preferences
- **Content-Based Filtering ML Pipeline** — Matches ingredient vectors using cosine similarity
- **Full CRUD for Recipes** — Add, view, update, and delete recipes
- **Normalised Database Schema** — Efficient storage of recipes, ingredients, and user preferences
- **REST API Integration** — React.js frontend communicates with Python backend via REST
- **QA Validation** — Structured test cases to validate recommendation accuracy

---

## System Architecture

```
[React.js Frontend]
        |
    REST API (HTTP/JSON)
        |
[Python Flask Backend]
        |
  [ML Recommendation Engine]  ←→  [MySQL Database]
```

---

## How the Recommendation Engine Works

1. User inputs available ingredients or selects preferences
2. Backend converts input into a **feature vector**
3. Feature vector is compared against all recipes using **cosine similarity**
4. Top N most similar recipes are returned and displayed

---

## Project Structure

```
ai-recipe-recommendation/
├── backend/
│   ├── app.py                 # Flask application entry point
│   ├── routes/
│   │   ├── recipes.py         # Recipe CRUD endpoints
│   │   └── recommendations.py # ML recommendation endpoint
│   ├── ml/
│   │   ├── pipeline.py        # Content-based filtering logic
│   │   └── vectorizer.py      # Ingredient feature vectorization
│   └── models/
│       └── db.py              # MySQL connection and queries
├── frontend/
│   ├── src/
│   │   ├── components/        # SearchBar, RecipeCard, etc.
│   │   ├── pages/             # Home, Recommendations, RecipeDetail
│   │   └── services/          # API call functions
└── database/
    └── schema.sql             # Normalised MySQL schema
```

---

## Database Schema (Key Tables)

- **recipes** — id, name, cuisine, prep_time, difficulty, instructions
- **ingredients** — id, name, category, unit
- **recipe_ingredients** — recipe_id, ingredient_id, quantity
- **users** — id, name, email, dietary_preferences
- **user_history** — user_id, recipe_id, interaction_type, timestamp

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/recipes | Get all recipes |
| GET | /api/recipes/{id} | Get single recipe |
| POST | /api/recommendations | Get personalised recommendations |
| POST | /api/recipes | Add new recipe |
| PUT | /api/recipes/{id} | Update recipe |
| DELETE | /api/recipes/{id} | Delete recipe |

---

## How to Run

### Prerequisites
- Python 3.9+
- Node.js 18+
- MySQL 8+

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/tanishasahay/ai-recipe-recommendation.git
cd ai-recipe-recommendation

# 2. Set up Python backend
cd backend
pip install -r requirements.txt
python app.py

# 3. Set up React frontend (new terminal)
cd frontend
npm install
npm start

# 4. Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000
```

---

## Project Management Approach

This project followed Agile methodology:

- **Sprint-based development** — Features broken into 2-week sprints
- **Data pipeline first** — ML pipeline designed and tested before frontend integration
- **QA validation logs** — Maintained structured test cases to measure recommendation accuracy
- **Git version control** — Feature branches merged via pull requests
- **Documentation** — Data profiling docs maintained throughout development

---

## Author

**Tanisha Sahay**  
B.Tech CSE, GITAM University (2025)  
[LinkedIn](https://linkedin.com/in/tanishasahay) | tanishasahay2809@gmail.com
