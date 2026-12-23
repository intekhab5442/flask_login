# Flask Login and Registration Project (MySQL)

## Features
- User registration with duplicate-email protection
- Secure password hashing using Werkzeug (passwords are never stored as plain text)
- Login and logout using Flask sessions
- Protected dashboard
- CSRF protection on forms
- Parameterized SQL queries
- Bootstrap responsive UI

## 1. Requirements
- Python 3.10+
- MySQL Server 8+
- pip

## 2. Create the database
Open MySQL Workbench or the MySQL client and run:

```sql
SOURCE /full/path/to/schema.sql;
```

Alternatively, paste the contents of `schema.sql` into MySQL Workbench and execute it.

## 3. Configure environment
Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows PowerShell**
```powershell
.\venv\Scripts\Activate.ps1
```

**Linux/macOS**
```bash
source venv/bin/activate
```

Install packages:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set your MySQL password and a strong secret key.

Linux/macOS:
```bash
cp .env.example .env
```

Windows:
```powershell
copy .env.example .env
```

## 4. Run
```bash
python app.py
```

Open http://127.0.0.1:5000

## 5. Project structure

```text
flask_login_registration/
├── app.py
├── schema.sql
├── requirements.txt
├── .env.example
├── README.md
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── 404.html
└── static/
    └── style.css
```

## Production notes
- Set a long, random `SECRET_KEY`; never commit `.env`.
- Set `FLASK_DEBUG=0` in production.
- Serve through a production WSGI server (for example, Gunicorn) behind HTTPS.
- Add rate limiting, email verification, password reset and monitoring before public deployment.
- Do not expose MySQL publicly; restrict database network access.
