# Task Management Application

A full-stack task management application built with React, Node.js, Express, MongoDB, and JWT authentication. Users can register, log in, and manage their personal tasks with full CRUD operations, search, and filtering.

## Tech Stack

### Frontend
- React 18 with Vite
- React Router DOM
- Axios
- Tailwind CSS

### Backend
- Node.js & Express.js
- MongoDB with Mongoose
- JWT Authentication
- bcryptjs

## Project Structure

```
task-management-app/
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── context/        # Auth context provider
│   │   ├── pages/          # Login, Register, Dashboard
│   │   └── services/       # API service layer
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
├── server/                 # Express backend
│   ├── src/
│   │   ├── config/         # Database configuration
│   │   ├── controllers/    # Route controllers (MVC)
│   │   ├── middleware/     # Auth & error handling
│   │   ├── models/         # Mongoose schemas
│   │   └── routes/         # API routes
│   └── package.json
└── README.md
```

## Features

### Frontend
- User login and registration pages
- Protected dashboard with task management
- Create, edit, delete tasks
- Mark tasks as completed/pending
- Search tasks by title
- Filter tasks by status (Pending/Completed)
- Responsive navigation bar
- Mobile-friendly design with Tailwind CSS

### Backend
- User registration and login APIs
- JWT authentication middleware
- Full CRUD APIs for tasks
- User-scoped task access (each user sees only their tasks)
- Error handling middleware
- MVC architecture

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [MongoDB Atlas](https://www.mongodb.com/atlas) account (or local MongoDB instance)
- [Git](https://git-scm.com/)

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/task-management-app.git
cd task-management-app
```

### 2. Install backend dependencies

```bash
cd server
npm install
```

### 3. Install frontend dependencies

```bash
cd ../client
npm install
```

## Environment Configuration

### Backend (.env)

Create a `.env` file in the `server/` directory by copying the example:

```bash
cd server
cp .env.example .env
```

Edit `server/.env` with your values:

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/task-management?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRES_IN=7d
```

### Frontend (.env)

Create a `.env` file in the `client/` directory:

```bash
cd client
cp .env.example .env
```

Edit `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

## Running the Application

### Start the backend server

```bash
cd server
npm run dev
```

The API will be available at `http://localhost:5000`.

### Start the frontend development server

Open a new terminal:

```bash
cd client
npm run dev
```

The app will be available at `http://localhost:5173`.

## Connecting MongoDB Atlas

1. **Create a MongoDB Atlas account** at [mongodb.com/atlas](https://www.mongodb.com/atlas).

2. **Create a new cluster** (the free M0 tier works for development).

3. **Create a database user:**
   - Go to **Database Access** → **Add New Database User**
   - Set a username and password
   - Grant **Read and write to any database** privileges

4. **Whitelist your IP address:**
   - Go to **Network Access** → **Add IP Address**
   - Click **Allow Access from Anywhere** (`0.0.0.0/0`) for development, or add your specific IP for production

5. **Get your connection string:**
   - Go to **Database** → **Connect** → **Drivers**
   - Copy the connection string
   - Replace `<password>` with your database user password
   - Replace `<dbname>` with `task-management` (or your preferred database name)

6. **Update your `.env` file** in the `server/` directory with the connection string.

## API Endpoints

### Authentication

| Method | Endpoint           | Description       | Auth Required |
|--------|--------------------|-------------------|---------------|
| POST   | `/api/auth/register` | Register new user | No            |
| POST   | `/api/auth/login`    | Login user        | No            |
| GET    | `/api/auth/me`       | Get current user  | Yes           |

### Tasks

| Method | Endpoint                | Description          | Auth Required |
|--------|-------------------------|----------------------|---------------|
| GET    | `/api/tasks`            | Get all user tasks   | Yes           |
| GET    | `/api/tasks/:id`        | Get task by ID       | Yes           |
| POST   | `/api/tasks`            | Create a new task    | Yes           |
| PUT    | `/api/tasks/:id`        | Update a task        | Yes           |
| DELETE | `/api/tasks/:id`        | Delete a task        | Yes           |
| PATCH  | `/api/tasks/:id/toggle` | Toggle task status   | Yes           |

### Query Parameters for GET /api/tasks

- `search` — Filter tasks by title (case-insensitive)
- `status` — Filter by status (`Pending` or `Completed`)

## Pushing to GitHub

1. **Initialize Git** (if not already done):

```bash
git init
```

2. **Create a new repository** on [GitHub](https://github.com/new).

3. **Add and commit your files:**

```bash
git add .
git commit -m "Initial commit: Task Management Application"
```

4. **Add the remote and push:**

```bash
git remote add origin https://github.com/your-username/task-management-app.git
git branch -M main
git push -u origin main
```

> **Important:** Never commit `.env` files. They are already listed in `.gitignore`.

## Production Build

### Frontend

```bash
cd client
npm run build
```

The production build will be in `client/dist/`.

### Backend

```bash
cd server
npm start
```

Set `NODE_ENV=production` in your production environment.

## License

MIT
