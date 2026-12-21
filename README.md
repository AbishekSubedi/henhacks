# Business AI Platform (henhacks)

A platform for small businesses to leverage AI for insights and growth, built during HenHacks.

## Features

- User authentication with Firebase
- Business management (create, read, update, delete)
- AI-powered business insights using Gemini Pro
- Material-UI interface
- Real-time data with Firebase Realtime Database

## Project structure

```text
frontend/   React frontend
backend/    Node backend (Gemini API integration)
```

## Prerequisites

- Node.js v18 or higher, npm or yarn
- A Firebase project (Authentication + Realtime Database enabled)
- A Google Cloud / Gemini Pro API key

## Setup

```bash
git clone https://github.com/AbishekSubedi/henhacks.git
cd henhacks
npm run install-deps
```

Then configure environment variables:

- Frontend: copy `frontend/.env.example` to `frontend/.env` and fill in your Firebase configuration.
- Backend: copy `backend/.env.example` to `backend/.env` and set `PORT` and `GEMINI_API_KEY`.
- Save your Firebase service-account key as `backend/config/firebase-service-account.json`. Keep it out of version control.

## Development

```bash
npm run dev
```

Starts both frontend and backend in development mode.
