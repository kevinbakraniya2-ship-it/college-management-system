# Portfolio & Project Manager

A full-stack personal portfolio web application built with Django, featuring a dark glassmorphism UI, user authentication, and owner-restricted project CRUD management.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0-092E20?style=flat-square&logo=django)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

---

## Demo

https://github.com/user-attachments/assets/772a0013-0eb3-4bba-95b4-a43a7d0f1624

---

## Key Features

- **User Authentication:** Sign up, login, and logout flows using Django's built-in authentication system.
- **Owner-Restricted CRUD:** Authenticated users can create, edit, and delete only their own portfolio projects.
- **Dark Glassmorphism UI:** Modular Django templates paired with custom responsive CSS.
- **Protected Routes:** Login-required guards on project management endpoints and views.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Django 6.0 |
| Frontend | Django Templates, HTML5, CSS3, JavaScript |
| Database | SQLite3 |
| Auth | Django Built-in Authentication |

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kevinbakraniya2-ship-it/portfolio-project-manager.git
   cd portfolio-project-manager
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the project root:
   ```env
   SECRET_KEY=your-secret-key-here
   DEBUG=True
   ```

5. **Run migrations & start the server:**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser  # optional
   python manage.py runserver
   ```
   Visit **http://127.0.0.1:8000/**

---

## Project Structure

```text
portfolio-project-manager/
├── home/                   # Main app (models, views, forms, templates, static CSS)
├── myproject/              # Django project configuration & settings
├── .gitignore
├── manage.py
└── requirements.txt
```

---

## Author

**Kevinkumar Bakraniya**
- GitHub: [@kevinbakraniya2-ship-it](https://github.com/kevinbakraniya2-ship-it)
- LinkedIn: [linkedin.com/in/kevin-bakraniya](https://www.linkedin.com/in/kevin-bakraniya/)

---

## License

This project is licensed under the **MIT License**.
