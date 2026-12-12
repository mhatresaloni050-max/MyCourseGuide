# 🎓 MyCourseGuide: Student Course Recommendation System

A full-stack web app that helps students discover suitable courses
based on their interests, academic stream, career goals and
personality.

**Live demo:** mycourseguide-saloni.netlify.app
*(The first load may take about a minute.)*

## ✨ Features
- Student registration and login
- Student profile with stream, interests and career goal
- Personality-based inputs
- Course recommendations from a careers dataset

## 🛠️ Tech Stack
| Layer    | Technology           |
|----------|----------------------|
| Frontend | React.js, HTML, CSS  |
| Backend  | Python, Flask        |
| Database | PostgreSQL (Neon)    |
| Hosting  | Netlify (Frontend),  |
|          | Render (Backend)     |      |

## ⚙️ How It Works
1. The student registers and fills in their profile.
2. React sends the details to the Flask API.
3. Student data is stored in PostgreSQL.
4. The backend matches the profile against `Careers_Dataset.csv`.
5. Recommended courses are shown to the student.

## 📝 What the Student Profile Includes
- Age, grade and academic stream
- Interests and career goal
- Personality type and scores
- Budget and course type (default: full-time)

## 🗄️ Database
The `students` table stores account and profile details, with a
unique email for each student. Course data comes from
`Careers_Dataset.csv`.

## 🚧 Challenges
The free database on Render expired, which broke deployment. I moved
it to Neon and fixed a connection string error found in the logs.

## 🔮 Future Improvements
- Improve recommendation accuracy
- Strengthen authentication and security
- Add more course data
