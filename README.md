# ElevateAI

[![GitHub repo](https://img.shields.io/badge/GitHub-ElevateAI-181717?logo=github)](https://github.com/Suhas-H-N/ElevateAI)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-Not%20specified-lightgrey)](#license)

ElevateAI is a Flask-based interview preparation platform for students and early-career candidates. It combines timed practice sessions, category and difficulty-specific questions, structured answer feedback, progress analytics, streak tracking, and a live leaderboard in a responsive, dark-mode-ready interface.

## Highlights

- **Four interview tracks:** HR, Technical, Communication, and Aptitude
- **Three difficulty levels:** Easy, Medium, and Hard
- **Structured feedback:** Keyword analysis, answer-length checks, and STAR-method guidance
- **Browser speech-to-text:** Record answers without a third-party speech API
- **Progress dashboard:** Score history, category averages, and radar-chart analytics
- **Daily streaks:** Automatic streak calculations based on completed attempts
- **Leaderboard:** Top 10 users ranked by average score
- **Answer review:** Revisit questions, submitted answers, and feedback after a session
- **Company practice packs:** Google, Microsoft, Amazon, Meta, Infosys, and Wipro themes
- **Account experience:** Profile setup, password reset, password-strength feedback, and persistent themes
- **Responsive UI:** Works across desktop and mobile browsers

> The current feedback engine is local and rule-based. It uses keywords, word counts, and STAR-method signals; it does not require an external AI API key.

## Tech Stack

| Area | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLAlchemy with SQLite by default |
| Forms and sessions | Flask, Werkzeug |
| Frontend | HTML, CSS, JavaScript |
| Charts | Chart.js |
| Speech input | Browser Web Speech API |
| Optional integrations | Flask-Mail, Flask-Limiter, Google Generative AI, and ML/data libraries listed in `requirements.txt` |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- `pip`
- A modern browser for the full UI and speech-recognition features

### Installation

```bash
# Clone the repository
git clone https://github.com/Suhas-H-N/ElevateAI.git
cd ElevateAI

# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# On Windows:
# .venv\Scripts\activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# Start the application
python app.py
```

Open <http://127.0.0.1:5000> in your browser.

The database and tables are initialized automatically when `app.py` is run directly. By default, data is stored in `instance/elevate_ai.db` through SQLite.

## Configuration

Configuration is optional for local development. Set environment variables before starting the app to override defaults:

| Variable | Default | Purpose |
|---|---|---|
| `SECRET_KEY` | Development-only key | Signs Flask sessions; always replace in production |
| `DATABASE_URL` | `sqlite:///elevate_ai.db` | SQLAlchemy-compatible database URL |
| `FLASK_ENV` | `development` | Set to `production` to disable debug mode |

Example:

```bash
export SECRET_KEY="replace-with-a-long-random-value"
export DATABASE_URL="sqlite:///elevate_ai.db"
export FLASK_ENV="production"
python app.py
```

On Windows PowerShell:

```powershell
$env:SECRET_KEY="replace-with-a-long-random-value"
$env:DATABASE_URL="sqlite:///elevate_ai.db"
$env:FLASK_ENV="production"
python app.py
```

## How It Works

1. Create an account and complete the profile setup.
2. Choose one of the four interview categories.
3. Select Easy, Medium, or Hard difficulty.
4. Answer the five-question practice session using text or browser speech-to-text.
5. View the score, rating breakdown, and individual feedback.
6. Reopen the attempt from the dashboard to review all answers.
7. Track averages, category performance, streaks, and leaderboard position.

## Project Structure

```text
ElevateAI/
├── app.py                  # Flask app, models, routes, question bank, feedback engine
├── requirements.txt        # Python dependencies
├── static/
│   └── style.css           # Application styles and design tokens
├── templates/              # Jinja templates for authentication and practice flows
├── docs/                   # Static documentation or GitHub Pages assets
├── startup.log
└── .gitignore
```

## Routes

| Route | Purpose |
|---|---|
| `/` | Sign in |
| `/signup` | Create an account |
| `/reset-password` | Reset an account password |
| `/profile_setup` | Complete or edit profile details |
| `/dashboard` | View progress, history, streak, and leaderboard |
| `/mode` | Select category and difficulty |
| `/interview` | Take a practice interview |
| `/review/<result_id>` | Review a completed attempt |
| `/api/stats` | Return current dashboard statistics |
| `/api/export-results` | Download interview history as CSV |

## Development Notes

- Keep `SECRET_KEY` private and unique in deployed environments.
- The default SQLite database is suitable for local development and small deployments; use a managed SQL database for multi-instance production hosting.
- Browser speech recognition availability and supported languages vary by browser.
- The included feedback engine is heuristic and is intended for practice guidance, not as an authoritative hiring assessment.

## Contributing

Contributions are welcome. For a focused change:

1. Fork the repository.
2. Create a branch for the change.
3. Keep changes small and consistent with the existing Flask/Jinja structure.
4. Test the authentication, interview, dashboard, and review flows locally.
5. Open a pull request with a clear summary and testing notes.

## License

No license file is currently included in the repository. A license should be added before the project is reused or redistributed.
