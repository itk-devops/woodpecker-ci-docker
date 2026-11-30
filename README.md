# Woodpecker CI Docker Compose Setup

ITK docker setup for Woodpecker CI

## Setup

This setup provides a collection of docker compose files to enable running Woodpecker server and agents either pooled
in same install or individually across different machines.

## Environment variables

At a minimum you should set the following or validate thhat the default works for you

```dotenv
COMPOSE_DOMAIN=woodpecker.local.itkdev.dk
COMPOSE_TAG=latest

WOODPECKER_DATABASE_DATASOURCE='db:db@tcp(mariadb:3306)/db?parseTime=true'

WOODPECKER_SERVER=woodpecker:9000
WOODPECKER_GITHUB_CLIENT=CHANGEME
WOODPECKER_GITHUB_SECRET=CHANGEME
WOODPECKER_AGENT_SECRET=CHANGEME
WOODPECKER_AGENT_LABELS=zone=CHANGEME

WOODPECKER_ADMIN=
WOODPECKER_ORGS=itk-dev

WOODPECKER_DEFAULT_CANCEL_PREVIOUS_PIPELINE_EVENTS=''
WOODPECKER_PROMETHEUS_AUTH_TOKEN=CHANGEME
WOODPECKER_METRICS_SERVER_ADDR=:8100
```

## Agents in the DMZ

The agents in the DMZ run without the server. Set this in `.env.docker.local` on the DMZ host:

```dotenv
COMPOSE_FILE=docker-compose.agent.yml:docker-compose.agent.standalone.yml:docker-compose.agent.dmz.yml
```

`docker-compose.agent.dmz.yml` gives the agents the label `!zone=DMZ`. The `!` makes the label mandatory: these agents
take only workflows that set this label:

```yaml
labels:
  zone: DMZ
```

A workflow without labels matches every agent. Without the `!`, the DMZ agents also take CI workflows, and pull
request code runs in the DMZ. The file also removes the agents from the `frontend` network. The agents need only an
outbound connection to the gRPC endpoint of the server.
