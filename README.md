# 📓 Notes App with Docker Compose

The goal of this project is to see how to run several services together with Docker Compose, each one with its own database, behind a reverse proxy.

=> The app stores notes, and a note can be linked to a notebook

**Stack** : Node.js, Express, MongoDB, Nginx, Docker Compose

## How it works

```
                      ┌─> notebooks ──> notebooks-db
client ──> nginx ─────┤       ^
          (port 5000) │       │ checks that the notebook exists
                      └─> notes ──────> notes-db
```

- **reverse-proxy** : Nginx, the single entry point, sends each request to the right service
- **notebooks** : the API for the notebooks
- **notes** : the API for the notes, it calls `notebooks` to check that a notebook exists
- **notebooks-db** and **notes-db** : one MongoDB database per service, each with its own volume

## Compose files

- `notebook-backend/compose.yaml` and `notes-backend/compose.yaml` : one file per service, with its database
- `compose.yaml` : includes the two files above and adds the reverse proxy
- `compose.override.yaml` : connects the two services to the shared network `notes-app-net`

=> Each database stays in the private network of its service, so `notes` can't reach `notebooks-db` directly

## Setup

Create a `.env` file in each backend (they are not on GitHub because they contain the credentials):

`notebook-backend/.env`
```sh
MONGODB_INITDB_ROOT_USERNAME=your-root-user
MONGODB_INITDB_ROOT_PASSWORD=your-root-password
NOTEBOOKS_DB_USER=your-user
NOTEBOOKS_DB_PASSWORD=your-password
NOTEBOOKS_DB_NAME=notebooks_db
```

`notes-backend/.env`
```sh
MONGODB_INITDB_ROOT_USERNAME=your-root-user
MONGODB_INITDB_ROOT_PASSWORD=your-root-password
NOTES_DB_USER=your-user
NOTES_DB_PASSWORD=your-password
NOTES_DB_NAME=notes_db
```

## Run it

```sh
docker compose up --build --watch
```

=> The app is available on http://localhost:5000

With `--watch`, each change in a `src` folder is copied into the container and nodemon restarts the API, so there's no need to rebuild.

## API routes

| Method | Route | Body | What it does |
|---|---|---|---|
| POST | `/api/notebooks` | `{"name": "Docker", "description": "My course"}` | Create a notebook |
| GET | `/api/notebooks` | - | Get all the notebooks |
| GET | `/api/notebooks/:id` | - | Get one notebook |
| PUT | `/api/notebooks/:id` | `{"name": "Docker Compose"}` | Update a notebook |
| DELETE | `/api/notebooks/:id` | - | Delete a notebook |
| POST | `/api/notes` | `{"title": "Volumes", "content": "They keep the data", "notebookId": "..."}` | Create a note |
| GET | `/api/notes` | - | Get all the notes |
| GET | `/api/notes/:id` | - | Get one note |
| PUT | `/api/notes/:id` | `{"title": "Networks", "content": "..."}` | Update a note |
| DELETE | `/api/notes/:id` | - | Delete a note |

=> `description` and `notebookId` are optional

## Stop it

```sh
docker compose down
```

=> The data is still in the volumes. To delete it too, run `docker compose down -v`

## Problem I had

**Problem** : Creating a note in a notebook always failed with `Notebook not found`, even if the notebook existed

**The cause** : The `notes` service didn't know the address of the `notebooks` service

**The solution** : Add `NOTEBOOKS_API_URL` to the `notes` service in `compose.override.yaml`, using the service name as the host
