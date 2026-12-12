# REJA — Plans & Goals To-Do App

A small full-stack to-do app ("reja" means "plan" in Uzbek) and my first project with a real database. You can add, edit, delete and clear plans, and every change is saved to MongoDB without reloading the page.

**Stack:** Node.js · Express 5 · EJS (server-side rendering) · MongoDB (native driver) · Axios · Bootstrap 5

## Features
- Server-rendered list page (`/`) built with EJS from data in MongoDB
- Add, edit and delete a plan, or delete all plans, through small JSON endpoints called with Axios
- The page updates in place (DOM changes) after each request, so there is no full reload
- A second EJS page (`author.ejs`) with a personal profile, rendered from a JSON file

## API
| Method | Route | What it does |
|---|---|---|
| GET | `/` | Renders the plan list |
| POST | `/create-item` | Adds a plan `{ reja }` |
| POST | `/edit-item` | Updates a plan `{ id, new_input }` |
| POST | `/delete-item` | Deletes one plan `{ id }` |
| POST | `/delete-all` | Deletes every plan `{ delete_all: true }` |

## Project structure
```
server.js         # connects to MongoDB, then starts the HTTP server on :3000
app.js            # Express app: static files, EJS views, routes
views/            # reja.ejs (to-do page), author.ejs (profile page)
public/           # browser.js (Axios calls, DOM updates), main.css
database/         # user.json (data for the profile page)
practice.js, train.js   # JavaScript practice exercises
```

## Run locally
```bash
npm install
cp .env.example .env    # put your MongoDB connection string in MONGO_URL
npm run dev             # http://localhost:3000
```
Requires Node.js 20.6+ (for `--env-file`).

## Screenshots
<!-- TODO: add a screenshot of the plan list page -->

## What I learned
How a request travels from the browser to Express to MongoDB and back, the difference between server-side rendering and updating the page with JavaScript, and basic CRUD with MongoDB.
