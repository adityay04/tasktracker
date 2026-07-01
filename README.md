# Ledger — MERN Task Tracker

A full-stack task tracker built with MongoDB, Express, React (Vite), and Node.js.

## Features

- Create, view, update, and delete tasks (full CRUD)
- Client-side and server-side form validation
- REST API with filtering (status, priority), search, and sorting
- Optimistic UI updates — no page refresh, with toast notifications
- Responsive, accessible UI (keyboard focus states, reduced-motion support)
- Reusable React components (`TaskForm`, `TaskList`, `TaskItem`, `FilterBar`)
- Environment-variable based configuration on both ends

## Project structure

```
task-tracker/
├── backend/            Express + Mongoose REST API
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── .env.example
└── frontend/            React (Vite) client
    ├── src/
    │   ├── api/
    │   ├── components/
    │   ├── styles/
    │   └── App.jsx
    └── .env.example
```

## Running locally

### 1. Backend

```bash
cd backend
cp .env.example .env
# edit .env and paste in your MongoDB connection string
npm install
npm run dev        # starts on http://localhost:5000
```

You need a MongoDB database. The quickest free option is [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register):
create a free cluster, add a database user, allow network access from anywhere
(0.0.0.0/0) for simplicity, and copy the connection string into `MONGODB_URI`
in `backend/.env`.

### 2. Frontend

```bash
cd frontend
cp .env.example .env
# VITE_API_URL should point at your backend, e.g. http://localhost:5000/api
npm install
npm run dev         # starts on http://localhost:5173
```

Open `http://localhost:5173` in your browser.

## API reference

Base URL: `/api/tasks`

| Method | Route         | Description                                             |
|--------|---------------|----------------------------------------------------------|
| GET    | `/`           | List tasks. Query params: `status`, `priority`, `search`, `sort` (`newest`, `oldest`, `dueDate`, `priority`) |
| GET    | `/:id`        | Get a single task                                        |
| POST   | `/`           | Create a task (`title` required, `description`, `status`, `priority`, `dueDate`) |
| PUT    | `/:id`        | Update a task (partial updates supported)                |
| DELETE | `/:id`        | Delete a task                                             |

Task fields: `title` (3–120 chars, required), `description` (≤1000 chars),
`status` (`todo` | `in-progress` | `done`), `priority` (`low` | `medium` | `high`),
`dueDate` (ISO date, optional).

## Deploying to a public URL

The app is split into two deployable pieces — deploy them separately.

### Backend → Render (free tier)

1. Push this repo to GitHub.
2. On [render.com](https://render.com), create a **New Web Service** pointing at the `backend` folder.
3. Build command: `npm install` — Start command: `npm start`.
4. Add environment variables: `MONGODB_URI`, `PORT` (Render sets this automatically, but keep it as a fallback), and `CLIENT_ORIGIN` set to your deployed frontend URL once you have it.
5. Deploy. Note the public URL Render gives you, e.g. `https://ledger-api.onrender.com`.

### Frontend → Vercel or Netlify

1. Import the same repo, set the project root to `frontend`.
2. Build command: `npm run build` — Output directory: `dist`.
3. Add environment variable `VITE_API_URL` = `https://ledger-api.onrender.com/api` (your Render URL + `/api`).
4. Deploy. You'll get a public URL, e.g. `https://ledger-tracker.vercel.app`.

5. Go back to Render and update `CLIENT_ORIGIN` on the backend to your Vercel/Netlify URL so CORS allows it, then redeploy the backend.

### Alternative: Railway / Fly.io / Cyclic

Any Node-friendly host works the same way for the backend — set `MONGODB_URI`,
`PORT`, and `CLIENT_ORIGIN`, and point the start command at `npm start`.

## Notes for reviewers

- Validation runs both in the browser (`TaskForm.jsx`) and on the server (Mongoose schema + controller checks), so the API is safe even if called directly.
- Deletes and status toggles update the UI optimistically and roll back if the request fails.
- Filtering, search, and sorting are all handled server-side via query params, so the list stays fast even as it grows.
