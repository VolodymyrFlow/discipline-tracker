# Discipline Tracker

A browser-based task tracker built with React. Organize tasks by category, track completion, and keep tasks and filter preferences between visits.

## Tech Stack

React 19, JavaScript, Vite 8, CSS, localStorage.

## Features

- Add, edit, delete, and complete tasks.
- Categories for Coding, Dance, Workout, and Life.
- Combined status and category filters with case-insensitive text search.
- Completion counts, a progress bar, and task counts by category.
- Clear all tasks or only completed tasks.
- Persistent tasks and filter preferences in localStorage.

## Run Locally

Use Node.js 22.12+ and npm. Run from the repository root:

```bash
npm install
npm run dev
```

Open the address printed by Vite. No API key or backend is required.

## Checks

```bash
npm run lint
npm run build
npm run preview
```

## Notes

Data is stored only in the current browser. There are no accounts, cloud backups, or cross-device synchronization.
