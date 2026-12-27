# Getting started

## Prerequisites

- Node.js and npm (the Docker test targets use Node 22)
- Docker and GNU Make for container builds
- A running Vela-Server for live data

## Build

```sh
make install
make build   # Docker image
```

## Run

```sh
make dev          # development server
make docker-run   # container
```

## Test

```sh
make test
make lint
make docker-test   # no host Node needed
```

Contract tests against a running server: `make -C contract-tests test`.

## Troubleshooting

No known issues recorded.
