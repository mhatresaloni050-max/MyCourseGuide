# 🎓 MyCourseGuide: Student Course Recommendation System

A full-stack web app that suggests courses and colleges based on a
student's stream, career goal, personality, hobby and budget.

**Live demo:** https://mycourseguide-saloni.netlify.app
*(The first load may take about a minute.)*

## ✨ Features
- Student registration and login with hashed passwords
- Student profile and personality details
- Top 3 course recommendations with colleges and average fees
- Student dashboard with saved recommendations
- Admin view with student statistics

## 🛠️ Tech Stack
| Layer    | Technology             |
|----------|------------------------|
| Frontend | React.js, HTML, CSS    |
| Backend  | Python, Flask          |
| Database | PostgreSQL (Neon)      |
| Hosting  | Netlify, Render        |

## ⚙️ How Recommendations Work
Courses are filtered by career goal, stream, course type and budget,
then ranked by a rule-based score:

| Match       | Points |
|-------------|--------|
| Career goal | 40     |
| Personality | 25     |
| Stream      | 20     |
| Hobby       | 15     |

## 💻 Run the Backend Locally
1. Install packages: `pip install -r requirements.txt`
2. Create a `.env` file with `DATABASE_URL`, `ADMIN_EMAIL` and
   `ADMIN_PASSWORD`
3. Start the server: `python app.py`

## 🔮 Future Improvements
- Token-based login (JWT) and protected routes
- Better recommendation accuracy
- More course data
