# CityWatch 🇿🇲

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

**CityWatch** is a real-time civic reporting platform that helps citizens in Zambia report public issues, share photo evidence, track progress, and focus attention on the problems that matter most in their city.

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Available scripts](#available-scripts)
- [API overview](#api-overview)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

## Features

- Report incidents with a title, category, location, description, and photo
- Automatically detect incident GPS coordinates in the browser
- Filter and browse incidents by city and category
- Upvote reports to show community support
- Receive live incident and status updates with Socket.IO
- Register and log in with email/password or Google
- Request and complete password resets by email
- Use a responsive interface with light and dark themes

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite, React Router, Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Real-time | Socket.IO |
| Authentication | JWT, Passport, Google OAuth 2.0 |
| Images | Cloudinary |
| Analytics | PostHog |

## Architecture

```text
Browser / React (Vite)
        │  REST + WebSockets
        ▼
Express API + Socket.IO
        │
        ├── MongoDB (incidents and users)
        ├── Cloudinary (report photos)
        └── Gmail SMTP (password recovery)
```

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB instance (local or MongoDB Atlas)
- A Cloudinary account for photo uploads
- Optional: Google OAuth and Gmail credentials

### 1. Clone and install

```bash
git clone https://github.com/Maliseni1/CityWatch.git
cd CityWatch
npm install
cd client
npm install
cd ..
```

### 2. Configure the environment

Create a `.env` file in the repository root:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/citywatch
JWT_SECRET=replace-with-a-long-random-secret
FRONTEND_URL=http://localhost:5173

# Optional Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Optional password recovery
EMAIL_USER=you@gmail.com
EMAIL_PASS=your-email-app-password
```

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000
VITE_POSTHOG_KEY=
VITE_POSTHOG_HOST=https://us.i.posthog.com
```

See [`.env.example`](.env.example) and [`client/.env.example`](client/.env.example) for the complete template.

### 3. Run locally

In terminal 1, start the API:

```bash
npm run dev
```

In terminal 2, start the React app:

```bash
cd client
npm run dev
```

Open `http://localhost:5173`. The API runs at `http://localhost:5000` by default.

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | API port. Defaults to `5000`. |
| `MONGO_URI` | Yes | MongoDB connection string. |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWT tokens. |
| `FRONTEND_URL` | No | Allowed frontend origin and Google OAuth redirect target. Defaults to `http://localhost:5173`. |
| `GOOGLE_CLIENT_ID` | For Google login | Google OAuth client ID. |
| `GOOGLE_CLIENT_SECRET` | For Google login | Google OAuth client secret. |
| `EMAIL_USER` | For recovery email | Gmail account used by Nodemailer. |
| `EMAIL_PASS` | For recovery email | Gmail app password. |
| `VITE_API_URL` | No | Backend URL. Defaults to `http://localhost:5000`. |
| `VITE_POSTHOG_KEY` | No | PostHog project API key. |
| `VITE_POSTHOG_HOST` | No | PostHog ingestion host. |

> Never commit `.env` files or real credentials. The repository ignores root `.env` files.

## Available scripts

### API

```bash
npm run dev    # Start the API with Nodemon
npm start      # Start the API with Node.js
```

### Client

```bash
cd client
npm run dev     # Start the Vite development server
npm run build   # Create a production build
npm run lint    # Run ESLint
npm run preview # Preview the production build
```

## API overview

Base URL: `http://localhost:5000`

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Log in and receive a JWT |
| `GET` | `/api/auth/google` | Start Google OAuth |
| `POST` | `/api/auth/forgot-password` | Request a password reset email |
| `POST` | `/api/auth/reset-password` | Reset a password with a token |
| `GET` | `/api/incidents` | List incidents |
| `POST` | `/api/incidents` | Create an incident (JWT required) |
| `GET` | `/api/incidents/:id` | Get one incident |
| `PUT` | `/api/incidents/:id` | Update an incident |
| `DELETE` | `/api/incidents/:id` | Delete an incident |
| `PUT` | `/api/incidents/:id/upvote` | Toggle an upvote (JWT required) |

Protected requests use:

```http
Authorization: Bearer <jwt-token>
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. By participating, you also agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Please do not report security vulnerabilities in public issues. Read [SECURITY.md](SECURITY.md) for reporting instructions.

## License

This project is licensed under the **ISC License**. See [LICENSE](LICENSE) for details.