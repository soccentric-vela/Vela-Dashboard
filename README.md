# Vela-Dashboard

## Overview

Vela-Dashboard is the operator web console, a Next.js application in `webui/`. It shows dashboards, test runs, modules, logs and reports, and runs under Node or in Docker.

## How it fits

![How Vela-Dashboard fits in](docs/diagrams/system.drawio.svg)

It talks to Vela-Server over its REST API and event stream (default `http://localhost:8080`, set with `NEXT_PUBLIC_PLATFORM_SERVER`).

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
