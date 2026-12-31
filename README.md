# Notes App Back-End

A small REST API for notes, built with Node.js and the Hapi framework.
Notes are stored in memory, so data resets when the server restarts.

## Run

```sh
npm install
npm run start-dev
```

The server listens on port 5000 by default. Use `npm run start-prod`
for production mode.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| POST | `/notes` | Create a note (`title`, `tags`, `body`) |
| GET | `/notes` | List all notes |
| GET | `/notes/{id}` | Get one note |
| PUT | `/notes/{id}` | Update one note |
| DELETE | `/notes/{id}` | Delete one note |
