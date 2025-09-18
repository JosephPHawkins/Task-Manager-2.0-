# Task Manager 2.0 📝

A simple and clean **Task Manager web app** built with Flask. I created this project to practice full-stack development, including database management, CRUD functionality, and modern styling with SCSS.

---

## Features

- Add, edit, and delete tasks easily
- Tasks are stored in a SQLite database using SQLAlchemy ORM
- Each task has a creation timestamp
- Clean and responsive UI with Jinja2 templates
- SCSS styling with variables, nesting, and hover effects
- Simple, modular Flask routes with error handling

---

## Tech Stack

**Backend:** Python, Flask, SQLAlchemy, SQLite  
**Frontend:** HTML5, SCSS, Jinja2  
**Other:** Flask-SCSS, datetime, RESTful routing

---

## Project Structure

/ny_flask_app
│── app.py # Main Flask app
│── /templates # HTML templates
│ ├── base.html
│ ├── index.html
│ └── edit.html
│── /static/css # Compiled CSS
│ ├── styles.css
│ └── styles.css.map
│── /static/scss # SCSS source
│ └── styles.scss
│── instance/ # Local SQLite database (ignored by Git)
│ └── project.db
│── requirements.txt
│── .gitignore
└── README.md


---

## How to Run

1. Clone the repo:

```bash
git clone https://github.com/JosephPHawkins/Task-Manager-2.0-.git
cd ny_flask_app

    Set up a virtual environment:

python -m venv env
.\env\Scripts\activate  # Windows
source env/bin/activate  # Mac/Linux

    Install dependencies:

pip install -r requirements.txt

    Run the app:

python app.py

    Open your browser at http://127.0.0.1:5000/
