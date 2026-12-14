# CineMind AI

CineMind AI is a responsive movie discovery and personal watchlist web application built with React and Vite. It demonstrates a modern JavaScript front end, reusable interface patterns, responsive CSS, and CRUD operations for a personal movie collection.

## Features

- Browse a curated collection of films with year, genre, rating, runtime, poster and description.
- Search the collection by movie title, genre or release year.
- Filter movies by genre.
- Add new movie records.
- Edit existing movie records.
- Delete movie records.
- Add movies to or remove movies from a personal watchlist.
- Persist the collection and watchlist in the browser with localStorage.
- Responsive layout for desktop, tablet and mobile screens.

## Technology

- React 18
- Vite 6
- JavaScript (ES modules)
- CSS
- Lucide React icons
- Browser localStorage

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

The production output is generated in the dist/ directory.

## Deploy to Netlify

The repository includes a netlify.toml file with the build configuration:

- Build command: npm run build
- Publish directory: dist

In Netlify, import this GitHub repository as a new site and deploy it with the settings above.

## Data and AI disclosure

This is a front-end demonstration. Movie records and the watchlist are stored in the current browser using localStorage. No external movie database, user account service, recommendation model or AI inference API is connected. The “AI” name is a product concept and does not imply that a live AI model is running.

## Project structure

```text
CineMind-AI/
├── public/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── .gitignore
├── index.html
├── netlify.toml
├── package.json
└── README.md
```
