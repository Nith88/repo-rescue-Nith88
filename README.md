# Campus Notice Board

A small HTTP API for reading campus club notices.

## Requirements

- Node.js 18 or later
- npm

## Setup

```sh
git clone https://github.com/Nith88/repo-rescue-Nith88.git
cd repo-rescue-Nith88
npm install
```

## Run

```sh
npm start
```

The server listens on port 3000 by default. Set the `PORT` environment
variable to use a different port.

## Test

```sh
npm test
```

## Endpoints

- `GET /notices` returns the current notices as JSON.
- `GET /health` returns `{"status":"ok"}` when the server is running.
