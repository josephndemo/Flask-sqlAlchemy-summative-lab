# Workout Tracker API

A RESTful backend API built with Flask, SQLAlchemy, and Marshmallow for managing workouts and exercises in a workout tracking application for personal trainers.

This project demonstrates:

- Flask API development
- Relational database design
- Many-to-many relationships
- Database migrations
- Model, schema, and database validations
- RESTful API conventions
- Serialization with Marshmallow

---

# Features

✅ Create workouts  
✅ View workouts and exercises  
✅ Delete workouts and exercises  
✅ Add exercises to workouts  
✅ Store reps, sets, and duration  
✅ Reusable exercises across multiple workouts  
✅ SQLAlchemy relationships  
✅ Marshmallow serialization/deserialization  
✅ Database constraints and validations  

---

# Tech Stack

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Flask | Backend framework |
| Flask SQLAlchemy | ORM |
| Flask Migrate | Database migrations |
| Marshmallow | Serialization & validation |
| SQLite | Database |

---

# Project Structure

```bash
workout-tracker-api/
│
├── server/
│   ├── app.py
│   ├── models.py
│   ├── schemas.py
│   ├── seed.py
│   └── instance/
│
├── migrations/
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Installation & Setup

## 1. Clone the Repository

```bash
git clone <your-github-repo-url>
cd workout-tracker-api
```

---

## 2. Create Virtual Environment

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Database Setup

## Initialize Migrations

```bash
flask db init
```

---

## Create Migration

```bash
flask db migrate -m "Initial migration"
```

---

## Apply Migration

```bash
flask db upgrade
```

---

# Seed the Database

Run the seed file to populate sample data:

```bash
python seed.py
```

---

# Run the Server

```bash
python app.py
```

Server runs on:

```bash
http://127.0.0.1:5555
```

---

# Database Models

## Exercise

| Field | Type |
|---|---|
| id | Integer |
| name | String |
| category | String |
| equipment_needed | Boolean |

---

## Workout

| Field | Type |
|---|---|
| id | Integer |
| date | Date |
| duration_minutes | Integer |
| notes | Text |

---

## WorkoutExercise (Join Table)

| Field | Type |
|---|---|
| id | Integer |
| workout_id | Foreign Key |
| exercise_id | Foreign Key |
| reps | Integer |
| sets | Integer |
| duration_seconds | Integer |

---

# Relationships

- A Workout has many WorkoutExercises
- An Exercise has many WorkoutExercises
- A Workout has many Exercises through WorkoutExercises
- An Exercise has many Workouts through WorkoutExercises
- A WorkoutExercise belongs to a Workout
- A WorkoutExercise belongs to an Exercise

---

# API Endpoints

## Workouts

| Method | Endpoint | Description |
|---|---|---|
| GET | `/workouts` | Get all workouts |
| GET | `/workouts/<id>` | Get single workout |
| POST | `/workouts` | Create workout |
| DELETE | `/workouts/<id>` | Delete workout |

---

## Exercises

| Method | Endpoint | Description |
|---|---|---|
| GET | `/exercises` | Get all exercises |
| GET | `/exercises/<id>` | Get single exercise |
| POST | `/exercises` | Create exercise |
| DELETE | `/exercises/<id>` | Delete exercise |

---

## Workout Exercises

| Method | Endpoint | Description |
|---|---|---|
| POST | `/workouts/<workout_id>/exercises/<exercise_id>/workout_exercises` | Add exercise to workout |

---

# Example Requests

## Create Workout

### POST `/workouts`

```json
{
  "date": "2026-05-18",
  "duration_minutes": 60,
  "notes": "Upper body workout"
}
```

---

## Create Exercise

### POST `/exercises`

```json
{
  "name": "Push Ups",
  "category": "strength",
  "equipment_needed": false
}
```

---

## Add Exercise to Workout

### POST `/workouts/1/exercises/1/workout_exercises`

```json
{
  "reps": 15,
  "sets": 4,
  "duration_seconds": 60
}
```

---

# Validations

## Database Constraints

- Unique exercise names
- Positive workout duration
- Positive reps/sets/duration

---

## Model Validations

- Workout date cannot be in the future
- Exercise category validation
- Exercise name minimum length

---

## Schema Validations

- Required fields
- Correct data types
- Numeric range validation

---

# Testing Endpoints

You can test the API using:

- Postman
- Insomnia
- Thunder Client (VS Code)
- cURL

---

# Example cURL Request

```bash
curl -X POST http://127.0.0.1:5555/exercises \
-H "Content-Type: application/json" \
-d '{
  "name":"Squats",
  "category":"strength",
  "equipment_needed":true
}'
```

---

# Future Improvements

- User authentication
- Update endpoints (PUT/PATCH)
- Pagination
- Search/filter functionality
- JWT authentication
- Deployment to Render or Heroku

---

# Author
Joseph M Ndemo