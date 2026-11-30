# Quick Note Application

A simple one-page notes app built with HTML, CSS, JavaScript, Python Flask, and SQLite.

## Features
- Create and view notes on the same page
- Edit and delete notes
- Notes stored in SQLite database
- REST API request/response flow

## Run locally (Windows)
1. Install Python 3 from https://www.python.org/downloads/
2. Open this folder in VS Code.
3. Open Terminal and run:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
   ```
4. Open http://127.0.0.1:5000

## GitHub
Create a new repository named `quick-note-application`, then upload all files in this folder.

## Deploy on Render
- New + -> Web Service -> connect your GitHub repository
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app`
- Choose a free instance and deploy

Note: Render's free web services may restart and their local filesystem is not durable. For permanent production storage, configure a persistent disk or use a managed database. This demo uses SQLite.
