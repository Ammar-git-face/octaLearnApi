# OctaLearn API

OctaLearn API is the Node.js backend for the OctaLearn learning platform. It provides the server-side foundation for student authentication, course access, learning resources and AI-assisted learning features.

## Current capabilities

The server currently wires API modules for:

- Student signup and login
- Course retrieval
- Notes and handouts
- Messaging and user connections
- AI question submission
- User settings and dashboard data
- Administrative operations

The application also serves uploaded documents and files, and uses Socket.IO for real-time client connections and user-specific rooms.

## Tech stack

- Node.js
- Express 5
- MongoDB with Mongoose
- JSON Web Tokens (JWT)
- bcrypt
- Socket.IO
- Multer
- dotenv and CORS

## Run locally

Requirements: Node.js and npm, plus access to a MongoDB database.

```bash
git clone https://github.com/Ammar-git-face/octaLearnApi.git
cd octaLearnApi
npm install
```

Create a local `.env` file and configure the MongoDB connection:

```env
MONGO_URL=your_mongodb_connection_string
```

Then start the API:

```bash
npm start
```

The current server listens on port `4000`.

## API route examples

The server mounts its route modules under `/api`. Examples visible in the current route definitions include:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/signup` | Register an account |
| POST | `/api/auth/login` | Log in |
| GET | `/api/course` | Retrieve courses |
| POST | `/api/ask-ai` | Submit a question to the AI feature (student authentication required) |

Other route modules cover notes, messages, connections, handouts, settings, dashboards, users and administration. Check the corresponding files in `src/routes` for their current endpoints and request formats.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the API |
| `npm run createAdmin` | Run the admin creation script |

## Important security work before production

The current student-authentication middleware contains a hard-coded JWT signing secret. Replace this with a strong secret loaded from environment configuration, rotate any tokens signed with the old value, and review authentication and authorization across all routes before production use.

A root-level `.env` file is also tracked in this repository. Remove it from version control, add it to `.gitignore`, and rotate any credentials it contained. A new deletion commit does not remove secrets from Git history.

## Repository

[OctaLearn API source code](https://github.com/Ammar-git-face/octaLearnApi)
