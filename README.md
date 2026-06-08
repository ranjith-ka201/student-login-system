# 🎓 Student Login & Result Management System

A Django-based student portal with secure authentication and result management.

## Features
- Secure Student Login (Session-based Authentication)
- Dashboard with marks summary & statistics
- Semester-wise result display with grades
- Student profile page
- Admin panel to manage students, subjects & marks
- Auto grade calculation (O, A+, A, B+, B, RA)

## Tech Stack
- **Backend:** Python, Django
- **Database:** SQLite (can be switched to MySQL)
- **Frontend:** HTML5, CSS3
- **Tools:** Git, GitHub, VS Code

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/ranjith-ka201/student-login-system.git
cd student-login-system
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 4. Create Superuser
```bash
python manage.py createsuperuser
```

### 5. Run Server
```bash
python manage.py runserver
```

Visit: http://127.0.0.1:8000

## Admin Panel
Go to http://127.0.0.1:8000/admin/ to:
1. Create Users (students)
2. Add Student profiles with roll number & department
3. Add Subjects
4. Add Marks for each student

## Grade System
| Grade | Marks |
|-------|-------|
| O | 91-100 |
| A+ | 81-90 |
| A | 71-80 |
| B+ | 61-70 |
| B | 51-60 |
| RA | Below 50 |

## Developer
**Ranjith K** | Python Developer | Chennai
- GitHub: https://github.com/ranjith-ka201
- LinkedIn: https://www.linkedin.com/in/ranjith-k-9515042b4
