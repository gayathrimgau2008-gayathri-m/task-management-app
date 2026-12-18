# Task Management Application

Flask + SQLite web app: register, log in, and create / update / delete your own tasks.
Responsive for desktop and mobile.

## Features
- User authentication (hashed passwords, session login) and authorization (each user sees only their own tasks)
- CRUD for tasks: add, edit title, mark Done/Pending, delete
- Responsive layout

## Run locally
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000

## Tech
Python, Flask, SQLite, HTML, CSS
