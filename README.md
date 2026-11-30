# Job Portal (MERN + TypeScript)

A full-stack job portal where companies post jobs and candidates search, filter and apply.

## Features
- **Auth:** register/login with bcrypt-hashed passwords and JWT; role-based access for **recruiters** and **candidates**
- **Companies:** recruiters register and manage their companies
- **Jobs:** recruiters post jobs (title, requirements, salary, experience, location, type); candidates search by keyword; latest-jobs feed and category carousel
- **Applications:** candidates apply in one click; recruiters see applicants per job
- **File uploads:** resume upload with Multer, stored on the candidate profile
- **Frontend:** React + TypeScript, Redux Toolkit for auth state, shadcn/ui + Tailwind CSS, dark mode, toast notifications

## Tech stack
| Layer | Tech |
|---|---|
| Frontend | React, TypeScript, Vite, Redux Toolkit, React Router, Tailwind CSS, shadcn/ui, Axios |
| Backend | Node.js, Express.js, JWT, bcrypt, Multer, cookie-parser |
| Database | MongoDB (Mongoose) |

## Architecture
```
React (Vite, Redux) ──Axios──▶ Express REST API ──Mongoose──▶ MongoDB
                               ├─ /api/user         (auth, profile)
                               ├─ /api/company      (recruiter companies)
                               ├─ /api/job          (post / search jobs)
                               └─ /api/application  (apply, list applicants)
```

## Run locally
```bash
# backend
cd backend && npm install
# .env: MONGO_URI=..., SECRET_KEY=..., PORT=8000
npm run dev

# frontend
cd frontend && npm install && npm run dev
```
