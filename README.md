# GitBucket container image

This repository builds the GitBucket image used by the Jetforge cluster. It
downloads GitBucket 4.45.0, runs it on Eclipse Temurin 17, and bundles the JAR
plugins in `plugins/`. Git is installed in the image for plugins that need it
to display commit graphs.

## Build

Build from this repository's root so Docker can access the `plugins/` directory:

```bash
docker build -t jetf_gitbucket:latest .
```

The cluster Compose configuration uses the image
`${url_docker_private_registry}/jetf_gitbucket:latest`. Tag and push the image to
that registry before deploying the stack.

## Example Docker Compose setup

The following is a standalone example, not the cluster's Compose configuration.
Arrange the files as follows:

```text
gitbucket-stack/
|-- .env
|-- docker-compose.yml
`-- src-gitbucket2/       # this repository
    |-- Dockerfile
    |-- entrypoint.sh
    `-- plugins/
```

In `gitbucket-stack/.env`, set a strong password and keep the file out of version
control:

```dotenv
GITBUCKET_DB_PASSWORD=replace-with-a-strong-password
```

Create `gitbucket-stack/docker-compose.yml`:

```yaml
services:
  pgdb:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: gitbucket
      POSTGRES_USER: gitbucket_user
      POSTGRES_PASSWORD: ${GITBUCKET_DB_PASSWORD:?Set GITBUCKET_DB_PASSWORD in .env}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U gitbucket_user -d gitbucket"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - pgdb-data:/var/lib/postgresql/data

  gitbucket:
    build:
      context: ./src-gitbucket2
    restart: unless-stopped
    environment:
      GITBUCKET_DB_URL: jdbc:postgresql://pgdb:5432/gitbucket
      GITBUCKET_DB_DRIVER: org.postgresql.Driver
      GITBUCKET_DB_USER: gitbucket_user
      GITBUCKET_DB_PASSWORD: ${GITBUCKET_DB_PASSWORD:?Set GITBUCKET_DB_PASSWORD in .env}
    depends_on:
      pgdb:
        condition: service_healthy
    ports:
      - "8080:8080"
    volumes:
      - gitbucket-data:/gitbucket

volumes:
  pgdb-data:
  gitbucket-data:
```

From `gitbucket-stack/`, run `docker compose up -d --build`, then open
`http://localhost:8080`. This example uses the PostgreSQL initialization
superuser for GitBucket; for production, provision a separate, least-privileged
database user and configure a reverse proxy and TLS. PostgreSQL initializes its
credentials only when the database volume is empty; changing `.env` later does
not change the existing database password.

## Run and persist data

GitBucket listens on port 8080 by default and stores its application data under
`/gitbucket`. Mount a persistent volume at that path:

```bash
docker run -d \
  --name gitbucket \
  -p 8080:8080 \
  -v gitbucket-data:/gitbucket \
  jetf_gitbucket:latest
```

The container entrypoint creates `/gitbucket/plugins`, copies the bundled
plugins there when they are missing or older, then starts GitBucket. Keep the
volume mounted to retain GitBucket data and installed plugins across
replacements of the container.

## Database configuration

For the cluster deployment, GitBucket connects to PostgreSQL. Configure the
application with these environment variables:

| Variable | Purpose |
| --- | --- |
| `GITBUCKET_DB_URL` | JDBC URL of the PostgreSQL database |
| `GITBUCKET_DB_DRIVER` | JDBC driver class, normally `org.postgresql.Driver` |
| `GITBUCKET_DB_USER` | PostgreSQL username |
| `GITBUCKET_DB_PASSWORD` | PostgreSQL password |
| `GITBUCKET_PORT` | HTTP port |
| `GITBUCKET_PREFIX` | URL prefix used by the reverse proxy |

The cluster Compose service sets the database URL, driver, port, and prefix; it
loads the database credentials from `.env.docker`. Use
[`.env.example`](.env.example) as a template for that ignored runtime file.
Do not use the example credentials in a deployed environment.

For PostgreSQL setup details, see the [GitBucket external database
guide](https://github.com/gitbucket/gitbucket/wiki/External-database-configuration).
