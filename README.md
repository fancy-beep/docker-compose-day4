# Docker Compose Day 4: Apache + MySQL

A small project from the KuzaDev Docker challenge. It uses Docker Compose to run two containers together from a single file.

![Website running with Docker Compose](day4-website.png)


## What's inside

- `index.html`: a simple welcome page
- `docker-compose.yml`: defines the two services

## Services

| Service | Image | Purpose |
|---------|-------|---------|
| `website` | `httpd:2.4` | Apache web server, serves `index.html` on port 8080 |
| `database` | `mysql:8.0` | MySQL database, creates `mydb` on startup |

The project folder is mounted into Apache's web root, so edits to `index.html` show up immediately.

## How to run

```bash
docker compose up -d
```

Then open http://localhost:8080 in your browser.

Useful commands:

```bash
docker compose ps        # check running containers
docker compose logs      # view logs from all services
docker compose down      # stop and remove everything
```

## What I learned

- Compose describes a whole application in one file and starts it with one command.
- It creates a private network automatically, so services reach each other by name (for example, the website can reach the database at the hostname `database`).
- Logs and `docker compose ps` help me see what's happening in each service.

## Note

The database password in `docker-compose.yml` is for practice only. Real projects should keep secrets out of the code.
