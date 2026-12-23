# M-Book 🎬

A full-stack movie web app built with **React**, **Node.js / Express** and **MySQL**.
You can add movies with a poster image and a rating, browse them as cards, view
details, edit them and delete them.

M-Book is the first stage of a movie booking system. The full requirements
(booking, seats, users) are in the
[Software Requirements Specification](Software%20Requirements%20Specification.docx).

## Features

- **Movie list:** every movie appears as a card with its poster, name and rating
- **Add a movie:** enter a name and rating, then upload a poster image with a live preview
- **View details:** a page for each movie
- **Edit:** change the name, rating or poster
- **Delete:** remove a movie (you are asked to confirm first)
- **Automatic setup:** the server creates the `movie_app` database and the `movies` table on first run

## Tech stack

| Layer    | Technology                                   |
|----------|----------------------------------------------|
| Frontend | React 18, React Router 6, Axios, Bootstrap 5 |
| Backend  | Node.js, Express 4, CORS                     |
| Database | MySQL                                        |

## Architecture

```
┌──────────────────────┐   HTTP / JSON   ┌──────────────────────┐   SQL   ┌──────────┐
│  React client        │ ──────────────▶ │  Express server      │ ──────▶ │  MySQL   │
│  localhost:3000      │ ◀────────────── │  localhost:8081      │ ◀────── │ movie_app│
└──────────────────────┘                 └──────────────────────┘         └──────────┘
```

The React dev server forwards API calls to the Express server through the
`proxy` setting in `client/package.json`.

### REST API

| Method | Endpoint      | What it does        |
|--------|---------------|---------------------|
| GET    | `/movies`     | List all movies     |
| GET    | `/movies/:id` | Get one movie       |
| POST   | `/movies`     | Add a movie         |
| PUT    | `/movies/:id` | Update a movie      |
| DELETE | `/movies/:id` | Delete a movie      |

## Project structure

```
M-Book/
├── client/                 # React frontend
│   ├── public/index.html
│   └── src/
│       ├── App.js          # Routes
│       └── elements/       # Home, Create, Read, Edit pages
├── server/
│   └── server.js           # Express API + MySQL setup
└── Software Requirements Specification.docx
```

## Getting started

**You need:** [Node.js](https://nodejs.org/) 18+ and a running MySQL server
(XAMPP or MySQL Community Server).

1. **Clone the repo**
   ```bash
   git clone https://github.com/humagaisushant408-ship-it/M-Book.git
   cd M-Book
   ```

2. **Start the server.** It connects to MySQL as `root` with an empty password
   by default. Change `DB_CONFIG` in `server/server.js` if yours is different.
   ```bash
   cd server
   npm install
   npm start          # runs on http://localhost:8081
   ```

3. **Start the client** in a second terminal.
   ```bash
   cd client
   npm install
   npm start          # opens http://localhost:3000
   ```

## Roadmap

- [ ] Show times and seat selection
- [ ] User sign-up and login
- [ ] Booking history
- [ ] Load database settings from environment variables

## Author

[@humagaisushant408-ship-it](https://github.com/humagaisushant408-ship-it)
