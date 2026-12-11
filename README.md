# TaskFlow — Full-Stack Task Manager (MERN)

A complete task manager built with **MongoDB, Express, React and Node.js**, covering:

| Requirement | Where it lives |
|---|---|
| User authentication (register / login, hashed passwords, JWT) | `server/src/routes/auth.js`, `server/src/models/User.js` |
| Authorization (only owners can touch their tasks; role-based admin route) | `server/src/middleware/auth.js`, `loadOwnedTask` in `server/src/routes/tasks.js` |
| CRUD for tasks | `server/src/routes/tasks.js` + `client/src/pages/Dashboard.jsx` |
| Real-time updates with WebSockets (Socket.io) | `server/src/index.js` + `client/src/useSocket.js` |
| Responsive design (desktop, tablet, phone) | `client/src/index.css` (media queries at the bottom) |

---

## 1. Requirements

- **Node.js 18+** — https://nodejs.org
- **A MongoDB database**: pick one
  - **Easiest:** do nothing. `MONGO_URI=memory` downloads a temporary MongoDB automatically on first run (data is lost on restart).
  - **Local:** install MongoDB Community Server, then `MONGO_URI=mongodb://127.0.0.1:27017/taskmanager`
  - **Cloud (free):** create a cluster on MongoDB Atlas and paste its connection string.

## 2. Run it

Open **two terminals**.

**Terminal 1 — backend**
```bash
cd server
npm install
cp .env.example .env        # Windows: copy .env.example .env
# edit .env: set JWT_SECRET to any long random text, and MONGO_URI if you have a real DB
npm run dev                 # API on http://localhost:5000
```

**Terminal 2 — frontend**
```bash
cd client
npm install
npm run dev                 # app on http://localhost:5173
```

Open http://localhost:5173, sign up, and start adding tasks.

**See real-time updates:** open the app in two browser windows (or on your phone on the same Wi-Fi using `npm run dev -- --host`), log in as the same user, and create/edit a task in one: it appears in the other instantly. The green **Live** dot in the header shows the WebSocket is connected.

> The **first account you register becomes `admin`**, so you can test role-based authorization (`GET /api/tasks/admin/all`). Later accounts are normal users.

---

## 3. Project structure

```
task-manager/
├── server/                     ← Node + Express API
│   ├── .env.example
│   └── src/
│       ├── index.js            ← starts HTTP server + Socket.io, connects DB
│       ├── app.js              ← Express app: middleware, routes, error handler
│       ├── config/db.js        ← Mongoose connection
│       ├── models/User.js      ← user schema, password hashing
│       ├── models/Task.js      ← task schema
│       ├── middleware/auth.js  ← protect (authentication) + authorize (roles)
│       └── routes/
│           ├── auth.js         ← /api/auth/register, /login, /me
│           └── tasks.js        ← /api/tasks CRUD + real-time broadcasts
└── client/                     ← React (Vite) frontend
    ├── vite.config.js          ← proxies /api and /socket.io to the server
    └── src/
        ├── main.jsx            ← app entry
        ├── App.jsx             ← routes + protected routes
        ├── api.js              ← axios instance, adds JWT to every request
        ├── useSocket.js        ← WebSocket hook
        ├── context/AuthContext.jsx ← login state shared across the app
        ├── pages/AuthPage.jsx  ← login & register
        ├── pages/Dashboard.jsx ← task list, filters, stats
        ├── components/TaskCard.jsx
        ├── components/TaskForm.jsx ← create/edit modal
        └── index.css           ← styles + responsive breakpoints
```

## 4. API reference

All `/api/tasks` routes need the header `Authorization: Bearer <token>`.

| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/api/auth/register` | `{ name, email, password }` | Create account → `{ token, user }` |
| POST | `/api/auth/login` | `{ email, password }` | Log in → `{ token, user }` |
| GET | `/api/auth/me` | – | Current user |
| GET | `/api/tasks?status=&priority=&search=` | – | List my tasks |
| GET | `/api/tasks/:id` | – | One task |
| POST | `/api/tasks` | `{ title, description?, status?, priority?, dueDate? }` | Create |
| PUT | `/api/tasks/:id` | any task fields | Update |
| DELETE | `/api/tasks/:id` | – | Delete |
| GET | `/api/tasks/admin/all` | – | **Admin only**: every user's tasks |

`status`: `todo` · `in-progress` · `done`  `priority`: `low` · `medium` · `high`

Socket events sent to the user's room: `task:created`, `task:updated`, `task:deleted`.

---

## 5. How it all fits together (the learning part)

**Request flow (e.g. creating a task)**
1. You submit the form in `TaskForm.jsx` → `taskApi.create()` in `api.js`.
2. Axios adds your JWT and sends `POST /api/tasks`. Vite's proxy forwards it to Express on port 5000.
3. `protect` middleware verifies the JWT and loads `req.user` → **authentication**.
4. `express-validator` checks the body; the route saves the task with `owner = req.user._id`.
5. The server responds with the new task **and** emits `task:created` to the room `user:<id>`.
6. The React state updates from the HTTP response; every other open tab updates from the socket event.

**Authentication vs authorization**
- *Authentication* = proving who you are. Passwords are hashed with bcrypt; on login the server signs a JWT, which the client stores and sends with every request.
- *Authorization* = what you may do. `loadOwnedTask` returns **403** if you try to read/edit/delete someone else's task; `authorize('admin')` locks routes to a role.

**Real-time**
- The socket handshake also sends the JWT, so only logged-in users can connect.
- Each user joins a private room, so updates only reach *their* devices.

**Dynamic data handling**
- One `upsert` helper merges a task into state whether it came from an HTTP response or a socket event, so duplicates are harmless.
- Changing status uses an **optimistic update** (UI changes instantly, rolls back if the server fails).
- Search and filters run on the client with `useMemo`; the API also supports them via query params.

**Responsive design**
- CSS Grid with `auto-fill, minmax(280px, 1fr)` reflows cards automatically.
- Breakpoints at 800px (tablet) and 560px (phone): 2-column stats, stacked filters, a floating **+** button, and a bottom-sheet form.
- Dark mode follows the system setting.

## 6. Ideas to extend it
- Drag-and-drop Kanban columns (e.g. `@dnd-kit/core`)
- Share tasks with other users / teams
- Refresh tokens or httpOnly cookies instead of localStorage
- Pagination for large task lists
- Tests with Jest + Supertest
- Deploy: API on Render/Railway, frontend on Vercel/Netlify, DB on Atlas (set `VITE_API_URL`, `VITE_SOCKET_URL`, `CLIENT_URL`)
