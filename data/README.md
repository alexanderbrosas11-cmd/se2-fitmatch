# FitMatch Dataset Documentation (W1-B)

## Source & Provenance
- **Dataset:** Free Exercise DB (`yuhonas/free-exercise-db`)
- **Source URL:** https://github.com/yuhonas/free-exercise-db
- **Interactive Browser:** https://yuhonas.github.io/free-exercise-db/
- **Access Date:** 2026-12-23
- **License:** The Unlicense (Public Domain — permitted for academic and software use)
- **Local Raw Path:** `data/raw/` (store downloaded `exercises.json` / `exercises.csv` here)

## Planned Schema (Draft Data Dictionary)
| Field | Type | Role | Description |
| :--- | :--- | :--- | :--- |
| `id` | str | Identifier | Unique exercise ID |
| `name` | str | Display / Text | Exercise title |
| `primaryMuscles` | list[str] | Categorical | Main target muscle group(s) |
| `secondaryMuscles` | list[str] | Categorical | Supporting muscle group(s) |
| `equipment` | str | Constraint | Required equipment (or bodyweight) |
| `level` | str | Constraint | Difficulty tier (beginner, intermediate, expert) |
| `category` | str | Categorical | Exercise type (strength, stretching, cardio, etc.) |
| `instructions` | list[str] | Text (TF-IDF) | Step-by-step execution text for content-based similarity |

## Privacy, Bias & Feasibility
- **Privacy:** Contains public exercise metadata only; zero PII or private health records.
- **Bias:** May over-represent standard gym equipment versus bodyweight movements; difficulty labels are subjective.
- **Feasibility:** Lightweight text/metadata dataset; easily processed locally or in Google Colab on CPU.
