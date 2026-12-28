# Healthcare Appointment Manager

A full-stack web app for managing appointments and medical records, with automated tests and a GitHub Actions pipeline that deployed it to an AWS EC2 server.

## Deployment and automation

- **Continuous integration:** every push and pull request to `main` runs the backend tests and builds the frontend ([ci.yml](.github/workflows/ci.yml)).
- **Deployment:** a self-hosted GitHub Actions runner on the EC2 server installed dependencies, ran the tests, built the frontend and restarted the app with pm2 ([deploy.yml](.github/workflows/deploy.yml)).
- **Secrets:** the database connection string and JWT secret are read from environment variables and GitHub Actions secrets.

The original server is no longer running, so the deploy workflow now only starts by hand.

## Features

- Register, log in and update your profile
- Create, view, edit and delete appointments
- Create, view, edit and delete medical records
- Search medical records by patient name or reason for visit
- Each user can only see and change their own data

## Built with

| Part | Tools |
|---|---|
| Frontend | React, React Router, Axios, Tailwind CSS |
| Backend | Node.js, Express, JWT, bcrypt |
| Database | MongoDB with Mongoose |
| Testing | Mocha, Chai, Sinon |
| Deployment | GitHub Actions, AWS EC2, pm2 |

## Run it locally

You need Node.js 22 and a MongoDB database, either local or on MongoDB Atlas.

```bash
npm run install-all
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Set `MONGO_URI` and `JWT_SECRET` in `backend/.env`, then start both parts:

```bash
npm run dev
```

The frontend runs at http://localhost:3000 and the API at http://localhost:5001.

## Run the tests

```bash
cd backend
npm test
```

The tests cover the appointment and medical record controllers, including checks that one user cannot change another user's records. They use stubs, so no database is needed.

## Credits

This was a university project. It started from a starter app by Md Mahfujur Rahman, which provided login, registration, profiles, a sample task manager and the basic page layout. The appointments, medical records, tests and deployment pipeline were built on top of it.
