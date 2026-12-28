# Student Attendance Management System

Java 17, Spring Boot, React (Vite) and MySQL.

## Features
- Faculty login (BCrypt-hashed password)
- Student registration and deletion
- Daily attendance, editable by date
- Attendance percentage report by date range, with CSV download

## Requirements
JDK 17+, Maven, Node.js 18+, MySQL 8

## Run
Backend (port 8080). The database and tables are created automatically.

    cd backend
    export DB_USER=root DB_PASSWORD=your_mysql_password
    mvn spring-boot:run

On Windows PowerShell, use `$env:DB_PASSWORD="your_mysql_password"` instead of `export`.

Frontend (in a second terminal):

    cd frontend
    npm install
    npm run dev

Open http://localhost:5173 and log in with `admin` / `admin123`.
To use a different password, set `ADMIN_PASSWORD` before the first run.

## API
| Method | Path | Purpose |
|---|---|---|
| POST | /api/login | Faculty login |
| GET, POST | /api/students | List, register |
| DELETE | /api/students/{id} | Delete |
| GET, POST | /api/attendance?date= | View, save a day |
| GET | /api/reports?from=&to= | Percentage report |

## Limitations
Login tokens are held in memory, so restarting the backend logs everyone out.
Attendance is one record per student per day (not per subject).
