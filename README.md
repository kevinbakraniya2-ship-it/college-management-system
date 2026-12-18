# College Management System

A role-based Django web application for managing college academic records, courses, attendance, assessments, assignments, and notices.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0.4-092E20?style=flat-square&logo=django)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

---

## Demo

https://github.com/user-attachments/assets/6c460b63-4001-4139-98d7-fd89a949085d

---

## Key Features

- **Role-Specific Dashboards:** Dedicated **Teacher** and **Student** views gated by linked user profiles.
- **Course & Roster Management:** Searchable and paginated student rosters for teachers' assigned courses.
- **Attendance & Results:** Teachers can record attendance and enter assessment results with server-side validation.
- **Assignments & Notices:** Teachers post course assignments and notices; **assignment downloads are enrollment-verified** so only enrolled students can access files.
- **Relational Integrity:** Built with Django ORM, forms validation, and database constraints across academic entities.

---

## System Workflow

```mermaid
flowchart TD
    A[Staff adds academic records in Django Admin] --> DB[(College database)]
    T[Teacher] --> L[Sign in]
    S[Student] --> L
    L --> V{Does the user have a linked role profile?}
    V -->|Teacher| TD[Teacher dashboard]
    V -->|Student| SD[Student dashboard]
    V -->|No profile| X[Show access denied]

    TD --> C[Teacher's assigned courses]
    C --> R[Search or page through student roster]
    C --> AT[Mark attendance]
    C --> RS[Enter assessment results]
    C --> AS[Post assignments]
    C --> N[Post notices]

    SD --> E[Student's own enrollments]
    E --> O[View own courses, attendance, and results]
    E --> CN[Read course assignments and notices]
    CN --> D{Enrolled in this course?}
    D -->|Yes| F[Download assignment]
    D -->|No| X

    R --> ORM[Django validation and ORM]
    AT --> ORM
    RS --> ORM
    AS --> ORM
    N --> ORM
    ORM --> DB
    DB --> TD
    DB --> SD
```

---

## Data Model Relationships

```text
Department ──< Course
Department ──< Student >── User
Department ──< Teacher >── User
Teacher >──< Course
Student ──< Enrollment >── Course
Enrollment ──< Attendance
Course ──< Assessment
Enrollment ──< Result >── Assessment
Course ──< Assignment >── Teacher
Course ──< Notice >── Teacher
```

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.13, Django 6.0.4 |
| Frontend | Django Templates, HTML5, CSS3 |
| Database | SQLite (local development) |
| Config | `python-dotenv` |

---

## Run Locally on Windows

Open PowerShell in the cloned project directory:

1. **Clone & install dependencies:**
   ```powershell
   git clone https://github.com/kevinbakraniya2-ship-it/college-management-system.git
   cd college-management-system
   py -3.13 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

2. **Configure local environment:**
   ```powershell
   Copy-Item .env.example .env
   .\.venv\Scripts\python.exe -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```
   Paste the generated key into `DJANGO_SECRET_KEY` inside `.env` (keep `.env` private).

3. **Initialize database & admin account:**
   ```powershell
   .\.venv\Scripts\python.exe manage.py migrate
   .\.venv\Scripts\python.exe manage.py createsuperuser
   ```

4. **Start the server:**
   ```powershell
   .\.venv\Scripts\python.exe manage.py runserver
   ```
   - **App:** http://127.0.0.1:8000/
   - **Django Admin:** http://127.0.0.1:8000/admin/ *(add departments, courses, and student/teacher profiles here first)*

---

## Run Automated Checks

```powershell
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py test
```

---

## Project Structure

```text
academics/      Models, forms, validation, and migrations for college records
config/         Django settings and URL configuration
core/           Pages, dashboards, templates, and CSS
manage.py       Django CLI entry point
requirements.txt
.env.example    Safe template for local settings
```

---

## Future Improvements

- Production deployment with PostgreSQL and HTTPS
- Dedicated analytics/reporting page and timetable management
- Email notifications for new assignments and notices

---

## Author

**Kevinkumar Bakraniya**
- GitHub: [@kevinbakraniya2-ship-it](https://github.com/kevinbakraniya2-ship-it)
- LinkedIn: [linkedin.com/in/kevin-bakraniya](https://www.linkedin.com/in/kevin-bakraniya/)

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.
