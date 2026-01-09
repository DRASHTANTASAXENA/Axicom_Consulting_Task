📚 Smart Library Management System

A modern Library Management System built with FastAPI, SQLite, and React.
Supports Admin and User roles with full CRUD operations for books, book issuing, membership management, fines, and reports.

Features
Admin

Add new books with title, author, and number of copies.

Update existing books.

View all library members.

Issue books to users (optional: track user issuing).

View reports of all issued books.

Dashboard showing:

Total books

Issued books

Total users

Pending fines

Manage user memberships.

User

Issue books (with return date).

View issued books (optional in future extension).

Simple user dashboard with basic statistics.

Tech Stack

Backend: FastAPI, SQLAlchemy, SQLite

Frontend: React (Vite), TailwindCSS

Database: SQLite (library.db)

Folder Structure
project/
│
├─ backend/
│   ├─ app/
│   │   ├─ main.py         # FastAPI routes
│   │   ├─ models.py       # SQLAlchemy models
│   │   ├─ schemas.py      # Pydantic schemas
│   │   └─ database.py     # DB connection
│   └─ library.db          # SQLite database (auto-generated)
│
├─ frontend/
│   ├─ src/
│   │   ├─ components/     # React components
│   │   │   ├─ AddBook.jsx
│   │   │   ├─ AdminDashboard.jsx
│   │   │   ├─ Membership.jsx
│   │   │   ├─ Reports.jsx
│   │   │   ├─ Sidebar.jsx
│   │   │   ├─ StatCard.jsx
│   │   │   ├─ UpdateBook.jsx
│   │   │   ├─ BookIssue.jsx
│   │   │   ├─ UserDashboard.jsx
│   │   │   ├─ Home.jsx
│   │   │   ├─ Login.jsx
│   │   │   ├─ Navbar.jsx
│   │   │   └─ Dashboard.jsx
│   │   └─ App.jsx          # Main React app
│   └─ package.json
│
└─ README.md
