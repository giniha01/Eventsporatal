# EventSphere — Campus Event Management Portal

Full-stack Event Management System built with **React + Tailwind CSS** (frontend), **Python + Flask** (backend), and **MySQL** (database).

## Setup & Run

### 1. Configure MySQL
1. Copy `backend/.env.example` to `backend/.env`:
   ```env
   FLASK_SECRET_KEY=your-secret-key
   MYSQL_HOST=127.0.0.1
   MYSQL_PORT=3306
   MYSQL_USER=root
   MYSQL_PASSWORD=YOUR_MYSQL_ROOT_PASSWORD
   MYSQL_DB=event_portal
   ```
2. On startup, the Flask backend automatically runs `backend/schema.sql` to create the `event_portal` database and all tables (`users`, `password_resets`, `events`, `registrations`, `payments`, `certificates`, `notifications`).

### 2. Start Flask Backend
```powershell
cd backend
pip install -r requirements.txt
python app.py
```
Backend runs at `http://127.0.0.1:5000`.

### 3. Start React + Tailwind Frontend
```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```
Frontend runs at `http://localhost:5173` (proxying `/api` and `/uploads` to Flask on port `5000`).
