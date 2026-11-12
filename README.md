<div align="center">

# 🔐 Secure Job Portal

**A client–server job application portal built with security in mind: JWT authentication, role-based access, hashed passwords, rate limiting and safe resume uploads.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

</div>

---

## 📖 Overview

Job seekers log in, fill out an application and upload a PDF resume. Admins search submitted applications by applicant name. The backend is a layered Express API on MongoDB Atlas, with security controls designed around the **OWASP Top 10** and **STRIDE** threat modelling.

> Built for the **Application Security** course.

## ✨ Features

| 👤 Job seekers | 🛡️ Admins |
|---|---|
| Register and log in (JWT) | Log in with the `admin` role |
| Submit an application (name + position) | Search applications by applicant name (case-insensitive) |
| Upload a resume (PDF only, max 2 MB) | |

## 🔒 Security Controls

| Control | Implementation |
|---|---|
| **Password storage** | `bcryptjs` hashing with 10 salt rounds; plain passwords are never stored |
| **Authentication** | JWT signed with `JWT_SECRET`, expires after **1 hour** |
| **Authorization** | `auth(role)` middleware returns `401` with no or invalid token and `403` with the wrong role |
| **Brute-force protection** | `express-rate-limit`: 100 requests per 15 minutes per IP |
| **Upload validation** | `multer` accepts only `application/pdf` up to **2 MB**, with timestamped file names |
| **Generic login errors** | Same `Invalid credentials` message whether the email or the password is wrong |
| **Secrets management** | Connection string and JWT secret are loaded from `.env`, which is git-ignored |
| **Logging** | `winston` logger writing to the console and `logs/app.log` |

## 🧱 Architecture

```mermaid
flowchart LR
    UI["🖥️ Frontend<br/>HTML · CSS · JS"] -- "fetch + Bearer token" --> MW
    subgraph API["⚙️ Express API"]
        MW["Middleware<br/>CORS · rate limit · JWT auth · upload"] --> R["Routes<br/>/auth · /applications · /admin"]
    end
    R --> DB[("🍃 MongoDB Atlas<br/>Users · Applications · Resumes")]
    R --> FS["📁 uploads/"]
```

### API endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Create an account (`email`, `password`) |
| `POST` | `/auth/login` | Public | Returns a JWT |
| `POST` | `/applications` | `user` | Submit an application with a `resume` file (multipart) |
| `GET` | `/admin/search?q=` | `admin` | Search applications by full name |

### Data models

| Collection | Fields |
|---|---|
| **Users** | `email` (unique), `passwordHash`, `role` (`user` / `admin`), `createdAt` |
| **Applications** | `userId`, `fullName`, `position`, `status` (default `submitted`), `createdAt` |
| **Resumes** | `userId`, `filePath`, `fileType`, `fileSize`, `uploadedAt` |

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- A [MongoDB Atlas](https://www.mongodb.com/atlas) cluster (or a local MongoDB)

### 1. Clone and install

```bash
git clone https://github.com/Happytyagi1/secure-job-portal.git
cd secure-job-portal/backend
npm install
```

### 2. Configure environment variables

Create `backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_secret
PORT=4000
```

### 3. Start the API

```bash
mkdir uploads
npm start
```

### 4. Open the frontend

Open `frontend/index.html` in your browser, or serve the folder with any static server (for example the VS Code **Live Server** extension). The frontend calls the API at `http://localhost:4000`.

> 💡 New accounts get the `user` role. To create an admin, change that user's `role` to `admin` directly in MongoDB.

## 📁 Project Structure

```
.
├── backend/
│   ├── server.js            # Express app: CORS, rate limit, routes
│   ├── config/db.js         # MongoDB connection
│   ├── middleware/
│   │   ├── auth.js          # JWT verification + role check
│   │   ├── rateLimit.js     # express-rate-limit
│   │   └── upload.js        # multer PDF upload rules
│   ├── models/              # User, Application, Resume
│   ├── routes/              # auth, applications, admin
│   └── utils/logger.js      # winston logger
└── frontend/
    ├── index.html           # Landing page
    ├── login.html           # Login form
    ├── apply.html           # Application + resume upload
    ├── admin.html           # Admin search
    └── assets/              # CSS + JS
```

## 🛣️ Known Issues & Next Steps

- [ ] Frontend posts to `/applications/submit` but the API route is `/applications`
- [ ] Admin search sends `?query=` but the API reads `?q=`
- [ ] No registration page in the frontend yet (the API endpoint exists)
- [ ] Add input validation and sanitisation (for example `express-validator`) and escape the regex in admin search
- [ ] Restrict CORS to the frontend origin instead of `*`
- [ ] Let admins approve or reject applications, and let users see their application status

<div align="center">

Made with ❤️ by **Happy Tyagi**

</div>
