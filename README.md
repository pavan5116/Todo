# ✅ Django ToDo App

A clean, responsive **task management web application** built with **Django 6.0** and **Bootstrap 5**. Organize your day by adding, completing, editing, and deleting tasks — all from a simple and intuitive interface.

---

## 📸 Preview

> **My Day** view — see today's date, manage your active tasks, and track what's been completed.

| Active Tasks | Completed Tasks |
|---|---|
| Mark Done ✔ · Delete 🗑 · Edit ✏ | Separated in their own panel |

---

## 🚀 Features

- 📋 **Task List** — View all your to-do items for the day in a scrollable panel
- ☑️ **Mark as Done** — Move finished tasks to the Completed section with one click
- ✏️ **Edit Tasks** — Update task names on the fly
- 🗑️ **Delete Tasks** — Remove tasks you no longer need
- ➕ **Add New Tasks** — Quickly add tasks using the form at the bottom
- 📅 **My Day** — Displays today's date dynamically using Django template tags
- 📱 **Responsive UI** — Fully responsive layout powered by Bootstrap 5.3

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.12, Django 6.0 |
| **Database** | SQLite 3 (file-based, no setup required) |
| **Frontend** | HTML5, Bootstrap 5.3.0 |
| **Icons** | Font Awesome 4.7 |
| **Templating** | Django Template Language (DTL) |
| **Server** | Django development server (WSGI/ASGI ready) |

---

## 📁 Project Structure

```
Todo/
├── manage.py                  # Django CLI management tool
├── db.sqlite3                 # SQLite database
├── templates/
│   └── home.html              # Main page template (Bootstrap UI)
└── todo_main/                 # Core Django project module
    ├── __init__.py
    ├── asgi.py                # ASGI entry point (async server support)
    ├── wsgi.py                # WSGI entry point (traditional server support)
    ├── settings.py            # Project configuration
    ├── urls.py                # URL routing
    └── views.py               # View logic
```

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.12 or higher
- pip (Python package manager)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pavan5116/Todo.git
cd Todo
```

### 2. Create and Activate a Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install django
```

### 4. Apply Database Migrations

```bash
python manage.py migrate
```

### 5. (Optional) Create an Admin Superuser

```bash
python manage.py createsuperuser
```

### 6. Start the Development Server

```bash
python manage.py runserver
```

Open your browser and navigate to:

- 🌐 **App:** [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- 🔧 **Admin Panel:** [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

---

## 🗺️ URL Routes

| URL | View | Description |
|---|---|---|
| `/` | `views.home` | Main to-do list page |
| `/admin/` | Django Admin | Database & user management interface |

---

## 🗄️ Database

This project uses **SQLite** by default — no installation or configuration required. The database file `db.sqlite3` is created automatically when you run migrations.

To switch to **PostgreSQL** for production:

```python
# In todo_main/settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'your_db_name',
        'USER': 'your_db_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

---

## 🧪 Running Tests

```bash
python manage.py test
```

---

## 🌍 Deployment

### Using Gunicorn (Recommended for Production)

```bash
pip install gunicorn
gunicorn todo_main.wsgi:application
```

### Using Uvicorn (ASGI / Async)

```bash
pip install uvicorn
uvicorn todo_main.asgi:application --host 0.0.0.0 --port 8000
```

### Production Checklist

Before going to production, update `todo_main/settings.py`:

```python
DEBUG = False
ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
SECRET_KEY = os.environ.get('SECRET_KEY')  # Use environment variable
```

Also consider:
- ✅ Serve static files via Nginx or WhiteNoise
- ✅ Use PostgreSQL in production
- ✅ Enable HTTPS (SSL/TLS)
- ✅ Set `SECURE_SSL_REDIRECT = True`

---

## 🔐 Security Notes

> **⚠️ This project is configured for development only.**

For production deployment:

1. **Secret Key** — Never expose your `SECRET_KEY`. Use environment variables:
   ```bash
   export SECRET_KEY='your-secure-random-key'
   ```
2. **Debug Mode** — Set `DEBUG = False`
3. **Allowed Hosts** — Set `ALLOWED_HOSTS` to your domain
4. **HTTPS** — Always use HTTPS in production
5. **Database** — Use PostgreSQL or another production-grade database

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source and available for personal and educational use.

---

## 👨‍💻 Author

**Pavan** — [@pavan5116](https://github.com/pavan5116)

---

## 🙏 Acknowledgements

- [Django](https://www.djangoproject.com/) — The web framework for perfectionists with deadlines
- [Bootstrap](https://getbootstrap.com/) — The world's most popular CSS framework
- [Font Awesome](https://fontawesome.com/) — Icon toolkit
