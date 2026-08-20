# ALGOVEDA — Interactive Learning Platform

A full‑stack learning platform with gamification, built with Node.js, Express, PostgreSQL, and React.

## Quick start

1. **Run the one‑click setup**  
   Double‑click `START_HERE.bat` in the project root.
   - Installs dependencies
   - Creates and seeds the PostgreSQL database
   - Starts backend and frontend
   - Opens the app in your browser

2. **Log in**
   - Mentor: `john@algoveda.com` / `mentor123`
   - Student: `student1@algoveda.com` / `student123`

That's it — you should be logged in and ready to explore.

---

## What you get out of the box

- Student experience:
  - Course catalog and enrollment
  - Lesson progress tracking
  - Code editor with basic validation
  - Quizzes and assessments
  - Gamification: XP, levels, badges, streaks, leaderboards
  - Discussion threads under lessons
  - Certificates on course completion
  - Daily coding challenges and notifications

- Mentor experience:
  - Create and manage courses & lessons
  - View student analytics and performance
  - Award badges and manage XP rules
  - Create daily challenges
  - Track engagement and completion metrics

---

## Tech stack

**Backend**
- Node.js + Express
- PostgreSQL (17 tables with relations)
- JWT auth, bcrypt password hashing
- In‑memory caching, rate limiting, security headers

**Frontend**
- React 18 + React Router
- Vite
- CSS (Grid/Flex)
- Axios for API calls

---

## Project structure

```text
Algoveda/
├── algoveda-backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── scripts/
│   ├── services/
│   └── server.js
│
├── algoveda-frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   └── App.jsx
│   └── index.html
│
├── START_HERE.bat
├── INSTALL_POSTGRESQL.md
├── SETUP_INSTRUCTIONS.md
├── QUICK_TEST_GUIDE.md
├── TESTING_GUIDE.md
└── README.md
```

---

## Database

Core tables:
- `users`, `courses`, `lessons`, `course_enrollments`

Learning:
- `user_progress`, `quizzes`, `quiz_responses`, `code_submissions`

Gamification:
- `user_gamification`, `badges`, `user_badges`, `daily_challenges`, `user_daily_progress`

Social & credentials:
- `lesson_comments`, `comment_likes`, `notifications`, `certificates`

Sample data after setup:
- 1 mentor, 5 students
- 3 courses (Python, JavaScript, DSA)
- 12 lessons, 4 badges, seeded XP/levels

---

## Manual setup (if you don't use START_HERE.bat)

1. Install PostgreSQL and create a database.
2. Edit `algoveda-backend/.env` and set your DB credentials.
3. Install dependencies:
   ```bash
   cd algoveda-backend
   npm install

   cd ../algoveda-frontend
   npm install
   ```
4. Initialize and seed the database:
   ```bash
   cd algoveda-backend
   npm run setup
   ```
5. Start servers:
   - Terminal 1:
     ```bash
     cd algoveda-backend
     npm start
     ```
   - Terminal 2:
     ```bash
     cd ../algoveda-frontend
     npm run dev
     ```
6. Open http://localhost:3000 in your browser.

---

## URLs

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- Health check: http://localhost:5000/api/health

---

## Key API areas

- `/api/auth` — register, login, logout
- `/api/courses`, `/api/lessons` — course & lesson management
- `/api/progress`, `/api/submissions` — progress & code submissions
- `/api/gamification`, `/api/challenges` — XP, badges, leaderboards, daily challenges
- `/api/enrollments` — course enrollment
- `/api/quizzes` — quizzes and responses
- `/api/mentor` — mentor portal & analytics
- `/api/comments` — lesson discussions
- `/api/certificates` — certificate generation
- `/api/search` — search & discovery
- `/api/notifications` — notifications
- `/api/analytics` — mentor analytics

(60+ endpoints across 15 route modules.)

---

## Security & performance highlights

- JWT auth, bcrypt (10 rounds)
- Rate limiting, input sanitization
- Security headers (XSS, clickjacking, CSP), CORS, payload limits
- In‑memory caching for heavy reads (courses, leaderboards, analytics)
- Indexed foreign keys, connection pooling, query optimization
- Lazy loading on the frontend

---

## Testing

Use the provided guides:

- `QUICK_TEST_GUIDE.md` — ~10 minutes, core flows
- `TESTING_GUIDE.md` — ~30 minutes, detailed scenarios, edge cases

Typical flows to test:
- Student registration/login
- Enroll in a course, complete lessons
- Submit quizzes and code
- Check XP, badges, leaderboard
- Mentor: create course, view analytics

---

## Troubleshooting (common issues)

**Database connection error**  
Make sure PostgreSQL is running and credentials in `.env` are correct.

**Port already in use (5000 / 3000)**  
Close other processes using those ports or change ports in config.

**Tables not found**  
Run:
```bash
cd algoveda-backend
npm run setup
```

See `SETUP_INSTRUCTIONS.md` for more detailed troubleshooting.

---

## Moving toward production

When you're ready to deploy:

- Set `NODE_ENV=production` and use strong secrets in `.env`.
- Build the frontend:
  ```bash
  cd algoveda-frontend
  npm run build
  ```
- Deploy:
  - Backend: any Node‑friendly host (e.g., Railway, Render, AWS, DigitalOcean)
  - DB: managed Postgres (e.g., Neon, Supabase, RDS)
  - Frontend: Vercel, Netlify, or static hosting
- Enable HTTPS, backups, monitoring, and structured logging.

---

## License

MIT License.

---

## Getting help

If you run into issues:

1. Check `SETUP_INSTRUCTIONS.md` and the testing guides.
2. Inspect backend/frontend logs in the terminal.
3. Verify PostgreSQL is running and `.env` is correct.

---

Start by running `START_HERE.bat` and exploring the platform as both a student and a mentor.
