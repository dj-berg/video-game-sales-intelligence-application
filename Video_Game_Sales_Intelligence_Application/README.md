# Video Game Sales Intelligence Application

Ask a question about video game sales in plain English, like "What were the best-selling games in 2004?", and an AI agent looks up the answer in a PostgreSQL database of real sales data.

Built by a three-person team for CSE 412 (Database Management) at Arizona State University.

[Demo video](https://youtu.be/Sd4wZ0_psuM)

![App screenshot](frontend/public/readme_app.png)

**Tech:** Python, Flask, React, Vite, PostgreSQL, Google Gemini API

## Background

The assignment only had two requirements: build an LLM agent that answers questions from a database, and give users some way to use it. The rest was up to us.

We went with video game sales data (about 11,500 games and 66,000 sales records) and put it into a 7-table PostgreSQL schema split by game, platform, genre, publisher, region, release, and sales. Instead of a command-line tool, we built a web app with a React frontend and a Flask backend, and added example questions users can click to get started.

## How it works

The frontend sends the question to a Flask endpoint (`/api/ask`), which passes it to a Gemini agent. The agent has four tools it can call: one to read the database schema, one to find relevant tables, one to run SQL, and one to check the results. It keeps calling tools until it has what it needs, then writes the answer.

```
React -> Flask API -> Gemini agent <-> PostgreSQL
```

A few things we did to keep the answers trustworthy:

- Queries run on read-only database connections, so the agent can't change or delete data even if it writes a bad query.
- The agent is told to pull every number from the database and never guess.
- Questions the data can't answer (ratings, prices, or something random like "When is Christmas?") get an out-of-scope message.

Some questions you can try:

- What are the top 10 best-selling video games worldwide?
- Which platform sold the most games in 2004?
- Compare video game sales in Japan and Europe.
- Who published Tetris?

## Team

| Member | Role |
|---|---|
| Daniel Berg (me) | UI styling, frontend-backend integration, validation, repo cleanup and documentation |
| Teammate 1 | Backend (LLM agent and database tools) |
| Teammate 2 | Frontend (React interface and logic) |

## Running it locally

You'll need PostgreSQL, Python 3, Node.js, and a free Gemini API key from https://aistudio.google.com.

Clone the repo:

```
git clone https://github.com/dj-berg/video-game-sales-intelligence-application.git
cd video-game-sales-intelligence-application
```

Load the database (if you already have a `vgsales` database, drop it first with `dropdb -U postgres vgsales`):

```
createdb -U postgres vgsales
psql -U postgres -d vgsales -f dump.sql
```

You should see lines like `COPY 11493` and `COPY 66372` when it finishes.

Create a `.env` file in the project folder:

```
GEMINI_API_KEY=your-gemini-key
DB_PASSWORD=your-postgres-password
```

Start the backend:

```
pip install flask flask-cors psycopg2-binary google-genai python-dotenv
python main.py
```

In a second terminal, start the frontend:

```
cd frontend
npm install
npm run dev
```

Then open http://localhost:5173.

## Project structure

```
main.py          Flask API, Gemini agent, and database tools
dump.sql         Database schema and data
frontend/src/    React app and styles
frontend/public/ Images
```

## What I took away from it

Most of my work was getting the frontend and backend talking to each other and making sure the app behaved correctly with normal, broken, and off-topic questions. It was also my first time seeing up close how an LLM agent uses function calling to work with a real database, and how much the guardrails matter when a model is writing the SQL.

## Limitations

The dataset only covers sales, so there's nothing on ratings, reviews, or prices. It runs locally and isn't hosted anywhere. If I come back to it, I'd like to deploy a live demo and show charts alongside the answers.