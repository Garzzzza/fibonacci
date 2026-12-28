# Fibonacci

A web app that calculates Fibonacci numbers and keeps a history of the results.

## Features

- Calculate the Fibonacci number for 1 to 50
- View past calculations, sorted by number or date
- some number has a surprise

## Tech stack

- **Client:** HTML, CSS, JavaScript, Axios
- **Server:** Node.js, Express, Mongoose
- **Database:** MongoDB Atlas
- **Hosting:** Vercel

## Project structure

```
fibonacci/
├── client/    # frontend
└── server/    # API
```

## Run locally

### Server

```bash
cd server
npm install
```

Create `server/.env`:

```
MONGODB_URI=your_mongodb_connection_string
```

Start it:

```bash
node app.js
```

The API runs on `http://localhost:5050`.

### Client

Set `API_ENDPOINT` in the client config file to `http://localhost:5050/`, then open the client with Live Server.

Change it back to the deployed server URL before pushing.

## API

| Method | Route                   | Description                   |
| ------ | ----------------------- | ----------------------------- |
| GET    | `/fibonacci/:number`    | Calculates and saves a result |
| GET    | `/getFibonacciOutcomes` | Returns the history           |

## Deployment

Two Vercel projects use this repository:

| Project | Root Directory | Environment variables |
| ------- | -------------- | --------------------- |
| Client  | `client`       | None                  |
| Server  | `server`       | `MONGODB_URI`         |
