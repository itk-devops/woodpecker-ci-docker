# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Upgrade Woodpecker to 3.18.0 and pin image tag instead of using `latest`
- Rename `WOODPECKER_GRPC_VERIFY=true` to `WOODPECKER_GRPC_SKIP_VERIFY=false` for agents, enabling TLS verification
- Add `WOODPECKER_GRPC_SECRET` for the server to keep the gRPC JWT secret across restarts
- Remove agent only `WOODPECKER_GRPC_SECURE` and `WOODPECKER_GRPC_VERIFY` from the server compose file
- Rename deprecated `WOODPECKER_CONFIG_SERVICE_ENDPOINT` to `WOODPECKER_CONFIG_EXTENSION_ENDPOINT`
- Fix traefik labels for server, web and gRPC routers overwrote each other and gRPC missed the `h2c` scheme
- Fix gRPC redirect router pointing at the web service
- Set `WOODPECKER_FORCE_IGNORE_SERVICE_FAILURE=false` to adopt the v4.0.0 behaviour, failing services now fail the pipeline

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