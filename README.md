# Online Quiz Application

A Django-based web application that enables educators to create and manage online quizzes, with separate portals for Admins, Teachers, and Students.

---

## Features

- **Multi-role Authentication** — Separate dashboards and access controls for Admin, Teacher, and Student roles
- **Course Management** — Admins can create, view, and delete courses
- **Question Bank** — Add and manage quiz questions per course
- **Teacher Management** — Admin can approve or reject teacher registrations and view salary details
- **Student Management** — View student profiles, quiz attempts, and marks
- **Quiz Attempt & Scoring** — Students take quizzes and results are recorded automatically
- **Contact Us** — Email-based contact form powered by Gmail SMTP
- **Admin Dashboard** — Centralized overview of teachers, students, courses, and results

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.7, Django 3.0.5 |
| Database | SQLite3 |
| Frontend | HTML, CSS, Django Templates |
| Template Extras | `django-widget-tweaks` |
| Email | Gmail SMTP |

---

## Project Structure

```
Online-quiz--main/
├── onlinequiz/              # Django project configuration
│   ├── settings.py          # Project settings (DB, email, installed apps)
│   ├── urls.py              # Root URL configuration
│   ├── wsgi.py              # WSGI entry point
│   └── asgi.py              # ASGI entry point
├── quiz/                    # Core app (home, admin views, shared logic)
├── teacher/                 # Teacher portal app
├── student/                 # Student portal app
├── templates/               # HTML templates
├── static/                  # Static files (CSS, JS, images)
├── db.sqlite3               # SQLite database (auto-generated)
└── manage.py                # Django management utility
```

---

## Prerequisites

- Python 3.7+
- pip

---

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/Online-quiz.git
cd Online-quiz
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows
```

**3. Install dependencies**

```bash
pip install django==3.0.5 django-widget-tweaks
```

**4. Apply migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

**5. Create a superuser (Admin)**

```bash
python manage.py createsuperuser
```

**6. Run the development server**

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` in your browser.

---

## Configuration

### Email (Contact Us)

Update the following fields in `onlinequiz/settings.py` to enable the contact form:

```python
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-app-password'
EMAIL_RECEIVING_USER = ['recipient@gmail.com']
```

> **Note:** Use a [Gmail App Password](https://support.google.com/accounts/answer/185833) instead of your regular Gmail password. Standard passwords will be rejected by Google's security policies.

### Secret Key

Before deploying to production, replace the default `SECRET_KEY` in `settings.py` with a secure, randomly generated value and set `DEBUG = False`.

---

## User Roles

### Admin
- Access via `/adminlogin`
- Approve or reject teacher registrations
- Manage courses, questions, students, and teachers
- View student marks and quiz results

### Teacher
- Access via `/teacher/`
- Register and await admin approval
- Create and manage quiz questions

### Student
- Access via `/student/`
- Register and browse available courses
- Attempt quizzes and view results

---

## URL Overview

| URL | Description |
|-----|-------------|
| `/` | Home page |
| `/adminlogin` | Admin login |
| `/admin-dashboard` | Admin dashboard |
| `/teacher/` | Teacher portal |
| `/student/` | Student portal |
| `/aboutus` | About page |
| `/contactus` | Contact form |
| `/logout` | Logout |

---

## Security Notes

- CSRF middleware is currently **disabled** in `settings.py`. Re-enable it (`CsrfViewMiddleware`) before deploying to production.
- Set `DEBUG = False` and configure `ALLOWED_HOSTS` appropriately for production.
- Rotate the `SECRET_KEY` before any public deployment.

---

## License

This project is open source and available under the [MIT License](LICENSE).
