# Employee Management System

A full-stack MERN employee management system for the SyntechHub internship Project 3.

## Features
- Add, edit, delete and list employees
- Fields: name, email, role, department, salary
- Form validation
- Search employees
- Responsive React UI
- Node.js + Express REST API
- MongoDB with Mongoose

## Run locally
### Backend
```bash
cd backend
npm install
cp .env.example .env
# Put your MongoDB Atlas connection string in .env
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

The frontend runs on Vite and uses `VITE_API_URL` for the backend URL.

## Deployment

This repository includes a Render Blueprint for the API and frontend:

1. In Render, create a new Blueprint and select this repository.
2. Set `MONGODB_URI` to your MongoDB Atlas connection string when prompted.
3. Deploy the Blueprint. Render will build both services and pass the API and frontend URLs between them.

The API health endpoint is `/api/health`. The frontend reads `VITE_API_URL` as the backend origin and adds `/api` automatically. Example local environment files are in `backend/.env.example` and `frontend/.env.example`.

Employee records are stored in MongoDB, so the API needs a reachable MongoDB Atlas database before the app can load or save records.
