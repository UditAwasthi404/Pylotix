# Pylotix

Pylotix is a desktop skill tracker built with Electron, React, and Vite. The home screen calls it "The Skill Tracker." You sign in, open a command-center dashboard, and work through courses, a roadmap, quizzes, docs, a YouTube view, community, productivity tools, and a profile.

This repository is the Electron desktop client. Sign-in, token refresh, and course data talk to a companion API at `http://localhost:5500` (that API is not included here).

## Features

Screens in the app (see `src/App.jsx` and `src/pages/`):

- Home, with a dark/light theme toggle
- Sign in, sign up, and profile update
- Dashboard: lists courses (cached locally, then synced from the API) and can start a new topic
- Course, roadmap, quiz, activity, docs, YouTube, community, and productivity views
- Success screen after key flows

Auth uses access and refresh tokens stored in `localStorage` (`src/pages/auth.js`). The dashboard redirects to sign-in when no access token is present.

## Tech stack

- Electron 36, packaged with Electron Forge
- React 19 and React Router
- Vite (main, preload, and renderer configs)
- Lucide icons

## Run locally

Requires Node.js (the original template asked for 16.4 or newer).

```bash
npm install
npm start
```

That starts the Electron app in development mode via Electron Forge.

To package a build:

```bash
npm run package
npm run make
```

The client expects the API at `http://localhost:5500`. Start that service separately before using sign-in or course sync.

## Layout

```text
src/
├── main.js            # Electron main process
├── preload.js
├── renderer.jsx
├── App.jsx            # Routes
├── pages/             # Screens and auth helper
└── components/
```
