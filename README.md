# FitMatch: A Personalized Workout Recommendation System Using Content-Based Filtering

**Course:** Software Engineering 2 (BSCS)  
**Repository:** https://github.com/alexanderbrosas11-cmd/se2-fitmatch  
**Dataset:** [Free Exercise DB (`yuhonas/free-exercise-db`)](https://github.com/yuhonas/free-exercise-db) — Public Domain (The Unlicense)

## Project Overview
FitMatch is a personalized workout recommendation system built on content-based filtering and information retrieval. It matches user inputs (target muscle groups, available equipment, difficulty level, and fitness goals) against structured exercise metadata and compares:
- **Baseline:** Rule-based exact/categorical filtering
- **Alternative:** TF-IDF + One-Hot encoded content-based filtering using cosine similarity

## Team Members & Roles
| Member | Role | Responsibilities |
| :--- | :--- | :--- |
| **Alexander Brosas** | Data Science Lead | Dataset preprocessing, feature engineering (TF-IDF / One-Hot), similarity modeling, and evaluation metrics |
| **Andre Oliveros** | Software Engineering Lead | Repository management, system architecture, Streamlit web interface, integration, and testing |

## Project Structure
```text
se2-fitmatch/
├── data/
│   ├── README.md        # Dataset provenance, schema, and feasibility notes (W1-B)
│   └── raw/
│       ├── .gitkeep
│       └── exercises.json
├── .gitignore
├── LICENSE              # MIT License
├── README.md            # Project overview, roles, backlog, and risks
└── requirements.txt     # Python dependencies
