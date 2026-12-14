# Woodpecker CI Docker Compose Setup

ITK docker setup for Woodpecker CI

## Setup

This setup provides a collection of docker compose files to enable running Woodpecker server and agents either pooled
in same install or individually across different machines.

## Compose files

| File | Purpose |
| --- | --- |
| `docker-compose.server.yml` | Woodpecker server for production. It uses an external database and Traefik labels. |
| `docker-compose.agent.yml` | Four Woodpecker agents (`woodpecker-agent-1` to `woodpecker-agent-4`). Each agent mounts the Docker socket. |
| `docker-compose.agent.standalone.yml` | Override for agents on a host without the server. It removes `depends_on`. |
| `docker-compose.yml` | Local development. It includes the agents and adds a `mariadb` service. |
| `docker-compose.dev.yml`, `docker-compose.redirect.yml` | Files from the ITK site template (Mailpit and www redirect). The server and agents do not need them. |

The compose files need an external Docker network named `frontend`. Traefik uses this network.

### Server

The server uses the image `woodpeckerci/woodpecker-server:${COMPOSE_SERVER_TAG}`.

- Web UI: port 8000, host `COMPOSE_SERVER_DOMAIN`. Traefik redirects HTTP to HTTPS.
- gRPC for agents: port 9000, host `grpc-COMPOSE_SERVER_DOMAIN`, scheme `h2c`. Traefik ends TLS.
- Data: `.docker/data/server` is mounted at `/var/lib/woodpecker/`.
- Database: MySQL or MariaDB through `WOODPECKER_DATABASE_DATASOURCE`.
- Login: GitHub OAuth. Only members of the `WOODPECKER_ORGS` organizations can log in.

This diagram shows how Traefik sends requests from users and agents to the server.

```mermaid
flowchart LR
    user[Browser] -->|"HTTPS COMPOSE_SERVER_DOMAIN"| traefik[Traefik on frontend network]
    agent[Agent] -->|"gRPC over HTTPS grpc-COMPOSE_SERVER_DOMAIN:443"| traefik
    traefik -->|"HTTP port 8000"| web["woodpecker: web UI"]
    traefik -->|"h2c port 9000"| grpc["woodpecker: gRPC"]
    web --- server[woodpecker-server]
    grpc --- server
    server --> db[(External MySQL or MariaDB)]
    server --> data[".docker/data/server"]
    server -->|OAuth| github[GitHub]
```

### Agents

The agents use the image `woodpeckerci/woodpecker-agent:${COMPOSE_AGENT_TAG}`.

- Each agent connects to the server over gRPC with TLS (`WOODPECKER_GRPC_SECURE`, `WOODPECKER_GRPC_VERIFY`).
- `WOODPECKER_AGENT_LABELS` scopes an agent to a zone, for example `zone=CHANGEME`.
- Agent data: `.docker/data/agent/<number>` is mounted at `/etc/woodpecker`.

## Environment variables

At a minimum you should set the following or validate that the default works for you.
Set `WOODPECKER_SERVER` to the gRPC host and port that the agents use.
For an agent on another host, use `grpc-COMPOSE_SERVER_DOMAIN:443`.

```dotenv
COMPOSE_PROJECT_NAME=woodpecker
COMPOSE_DOMAIN=woodpecker.local.itkdev.dk
COMPOSE_SERVER_DOMAIN=woodpecker.local.itkdev.dk
COMPOSE_SERVER_TAG=latest
COMPOSE_AGENT_TAG=latest

WOODPECKER_HOST=https://woodpecker.local.itkdev.dk
WOODPECKER_DATABASE_DATASOURCE='db:db@tcp(mariadb:3306)/db?parseTime=true'

WOODPECKER_SERVER=woodpecker:9000
WOODPECKER_GITHUB_CLIENT=CHANGEME
WOODPECKER_GITHUB_SECRET=CHANGEME
WOODPECKER_AGENT_SECRET=CHANGEME
WOODPECKER_AGENT_LABELS=zone=CHANGEME

WOODPECKER_ADMIN=
WOODPECKER_ORGS=itk-dev

WOODPECKER_CONFIG_SERVICE_ENDPOINT=
WOODPECKER_DEFAULT_CANCEL_PREVIOUS_PIPELINE_EVENTS=''
WOODPECKER_PROMETHEUS_AUTH_TOKEN=CHANGEME
WOODPECKER_METRICS_SERVER_ADDR=:8100
```

- `COMPOSE_DOMAIN` is used by `docker-compose.yml` (development). `COMPOSE_SERVER_DOMAIN` is used by `docker-compose.server.yml`.
- `COMPOSE_TAG` is not used. Use `COMPOSE_SERVER_TAG` and `COMPOSE_AGENT_TAG`.
- Never commit real values for the secrets (`WOODPECKER_GITHUB_SECRET`, `WOODPECKER_AGENT_SECRET`,
  `WOODPECKER_PROMETHEUS_AUTH_TOKEN`). Put them in `.env.local` or in the server environment.
  `.env.local` is read by `docker-compose.yml` only.
- Create the GitHub OAuth app and use its client ID and secret for `WOODPECKER_GITHUB_CLIENT` and `WOODPECKER_GITHUB_SECRET`.

## Run

Make sure Traefik runs on the `frontend` network.

Server and agents on one host:

```shell
docker compose -f docker-compose.server.yml -f docker-compose.agent.yml pull
docker compose -f docker-compose.server.yml -f docker-compose.agent.yml up --detach
```

Agents only, on a separate host:

```shell
docker compose -f docker-compose.agent.yml -f docker-compose.agent.standalone.yml up --detach
```

## Update

1. Set the new version in `COMPOSE_SERVER_TAG` and `COMPOSE_AGENT_TAG`.
2. Pull the new images.
3. Run `up --detach` again with the same compose files.

This diagram shows the update steps.

```mermaid
flowchart LR
    tags["Set COMPOSE_SERVER_TAG and COMPOSE_AGENT_TAG"] --> pull["docker compose pull"] --> up["docker compose up --detach"]
```

## Monitoring

The server serves Prometheus metrics on `WOODPECKER_METRICS_SERVER_ADDR` and uses `WOODPECKER_PROMETHEUS_AUTH_TOKEN`
for authentication. `dashboard/woodpecker.json` is a Grafana dashboard for these metrics.
