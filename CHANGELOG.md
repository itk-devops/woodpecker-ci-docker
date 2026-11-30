# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Add `docker-compose.agent.dmz.yml`: DMZ agents get the mandatory label `!zone=DMZ`, so they take only workflows
  with `zone: DMZ`, and they leave the `frontend` network

## [1.1.4] - 2025-03-25

- Fix `depends_on` reset not respected by `extends`, sp must be duplicated

## [1.1.3] - 2025-03-25

- Add missing `restart` for server and agents
- Add missing `depends_on` for agents with override for standalone agent hosting

## [1.1.2] - 2025-03-10

- Fix traefik labels for exposing agent endpoint 

## [1.1.1] - 2025-03-04

- Remove redundant env section from agent compose file
- Set default empty value for ext config endpoint

## [1.1.0] - 2025-02-25

- Split agent config in separate compose file to enable running agents only
- Expose gRPC over HTTPS to enable running agents on a different provider (zone)
- Add zone label to enable scoping to the provider they run on
- Enable setting docker image tag in env

## [1.0.0] - 2024-11-07

- Initial release