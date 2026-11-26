# Egegbara Prosper Ugochukwu — Developer Portfolio

A responsive personal portfolio website built with **Python and Flask**. It showcases software projects, technical skills, education, and contact links. The portfolio is designed to run locally on **Windows** or **Android (Pydroid 3)**.

## Features

- Responsive portfolio layout for desktop and mobile screens
- Profile, education, skills, projects, and contact sections
- Project cards for MediCore HMS, BeatForge AI, and an Arduino Water Controller
- GitHub and LinkedIn links
- Embedded profile-photo fallback, with support for replacing it using a local image
- Lightweight Flask app using a single Python file and inline HTML template

## Tech stack

- Python 3
- Flask
- HTML, CSS, and JavaScript (embedded in the Flask template)

## Project files

```text
portfolio-repo/
├── portfolio.py
├── README.md
├── DEPLOYMENT.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Run locally

### Windows

1. Install Python 3.10+ from [python.org](https://www.python.org/downloads/). During installation, enable **Add Python to PATH**.
2. Open Command Prompt or PowerShell in this folder.
3. Create and activate a virtual environment (recommended):
   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   ```
4. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
5. Start the portfolio:
   ```powershell
   python portfolio.py
   ```
6. Visit **http://127.0.0.1:5000** in your browser.

### Android (Pydroid 3)

1. Install Pydroid 3.
2. Open its terminal and install Flask:
   ```bash
   pip install flask
   ```
3. Put `portfolio.py` in a folder you can access in Pydroid 3.
4. Run `portfolio.py` from the editor or terminal.
5. Open **http://127.0.0.1:5000** in your Android browser.

## Optional profile photo

The portfolio includes an embedded image fallback. If you want to replace it with a file, create a folder named `static` beside `portfolio.py` and place one of these filenames inside it:

- `profile.jpg`
- `profile.jpeg`
- `profile.png`
- `profile.webp`

The app will use the local photo if it finds one; otherwise it uses the embedded fallback.

## Portfolio content

- **MediCore HMS:** Role-based hospital management system using Python, Flask, and SQLite. The source link is included in the website.
- **BeatForge AI:** Creative audio/music-production application prototype exploring audio import, vocal processing, pitch correction, effects, and export workflows. No public demo link is currently included.
- **Arduino Water Controller:** Embedded project using a water-level sensor and relay control to demonstrate closed-loop ON/OFF operation.


## Configuration / editing content

Open `portfolio.py` and edit the `PROFILE`, `SKILL_GROUPS`, and `PROJECTS` data near the top of the file. Update project descriptions, links, and status labels as your work progresses. Add the live website URL to `PROFILE["site_url"]` when deployed.


## Deployment notes

The current script is configured to listen on `127.0.0.1` by default, which is suitable for local use. For deployment, use a production WSGI server (for example, Gunicorn) and a hosting provider that supports Python apps. See [DEPLOYMENT.md](DEPLOYMENT.md). Do not use Flask's built-in development server as the production server.


## Contact

- **Email:** mdottronics@gmail.com
- **GitHub:** https://github.com/prosperebuka002-create
- **LinkedIn:** https://www.linkedin.com/in/prosper-egegbara-3b071a434/

---

*Learn. Think. Build. Repeat.*
