# Data Retention and Archival Policy Management System (Frontend)

React frontend for the Data Retention and Archival Policy Management System. It talks to the backend REST API and shows different pages for a USER and an ADMIN.

- Backend repository: https://github.com/M-Umayhani/Data-Retention-Backend
- Live backend: https://data-retention-backend-1.onrender.com

## Tech Stack

| Layer | Technology |
|---|---|
| UI | React (Vite) |
| Routing | React Router |
| API calls | `fetch` with a JWT Bearer token |
| Configuration | Vite environment variable `VITE_API_URL` |
| Deployment | Vercel |

## Features

| Page | Who | What it does |
|---|---|---|
| `/login`, `/register` | Everyone | Sign in or create an account (the register form has an optional admin secret) |
| `/dashboard` | USER | Create records, see **Active** and **Archived** records in separate lists, edit active records. Archived records are read-only. |
| `/admin` | ADMIN | Create and edit retention policies, and view reports: summary counts, active, archived and nearing-expiry records |

Role-based access: a logged-in user who opens a page of the other role is redirected to their own dashboard. Logging out clears the saved token.

## Folder Structure

```text
Data-Retention-Frontend/
├── public/
├── src/
│   ├── components/   Navbar, ProtectedRoute, RecordForm, RecordList,
│   │                 PolicyForm, PolicyList, AdminReports
│   ├── pages/        Login, Register, UserDashboard, AdminDashboard
│   ├── api.js        fetch helper that adds the JWT
│   ├── AuthContext.jsx
│   ├── App.jsx
│   └── main.jsx
├── .env.example
├── vercel.json
└── package.json
```

## Run Locally

**Requirements:** Node.js 18+ and Git.

```bash
git clone https://github.com/M-Umayhani/Data-Retention-Frontend.git
cd Data-Retention-Frontend
npm install
```

Create a `.env` file in the project root (copy `.env.example`):

```text
VITE_API_URL=https://data-retention-backend-1.onrender.com
```

To use a backend running on your own computer, set `VITE_API_URL=http://localhost:5000` instead.

Start the app:

```bash
npm run dev
```

Open the address shown in the terminal (usually http://localhost:5173).

## Live Links

| | URL |
|---|---|
| Frontend | https://data-retention-frontend.vercel.app |
| Backend | https://data-retention-backend-1.onrender.com |
