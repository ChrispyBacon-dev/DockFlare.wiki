# DockFlare: Cloudflare Tunnel Ingress Controller

[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/ChrispyBacon-dev/baconflip)
[![OS](https://img.shields.io/badge/os-linux%20%7C%20windows%20%7C%20macos-brightgreen)]()
[![CPU Architectures](https://img.shields.io/badge/CPU-x86_64%20%7C%20arm64-brightgreen)](https://en.wikipedia.org/wiki/Central_processing_unit)
[![Generic badge](https://img.shields.io/badge/Status-Alpha-yellow.svg)](https://shields.io/)
[![Docker Pulls](https://img.shields.io/docker/pulls/alplat/dockflare)](https://hub.docker.com/r/alplat/dockflare)
[![made-with-python](https://img.shields.io/badge/Made%20with-Python-1f425f.svg)](https://www.python.org/)
[![GitHub issues](https://img.shields.io/github/issues/ChrispyBacon-dev/dockflare)](https://github.com/ChrispyBacon-dev/dockflare/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/ChrispyBacon-dev/dockflare)](https://github.com/ChrispyBacon-dev/dockflare/commits/stable)
[![GitHub commit activity](https://img.shields.io/github/commit-activity/m/ChrispyBacon-dev/dockflare)](https://github.com/ChrispyBacon-dev/dockflare/commits/stable)

DockFlare automates Cloudflare Tunnel ingress rule management based on Docker container labels, simplifying public exposure of your Dockerized applications. It eliminates manual Cloudflare configuration, acting as a self-hosted ingress controller.

![Web ui example](https://raw.githubusercontent.com/ChrispyBacon-dev/dockflare/stable/images/status_web.png)
*(Note: Ensure the image path is correct or upload the image directly to the wiki)*

## Key Features

-   **Automated Cloudflare Tunnel Management**: Creates/uses a specified tunnel, retrieves Tunnel ID & Token.
-   **`cloudflared` Agent Lifecycle**: Deploys & manages the `cloudflared` container (using Tunnel Token).
-   **Dynamic Ingress via Docker Labels**:
    -   Monitors Docker events for containers with labels (prefix: `cloudflare.tunnel.`): `enable="true"`, `hostname="subdomain.example.com"`, `service="http://target:port"`.
    -   Automatically updates Cloudflare Tunnel configuration to match running, labeled containers.
-   **Multi-Domain Support**: Configure multiple domains for a single container using indexed labels, each with its own service target and zone configuration.
-   **Graceful Deletion**: Configurable grace period before removing ingress rules when a container stops.
-   **State Persistence**: Saves `managed_rules` to `state.json` for restarts.
-   **Optimized Reconciliation**:
    -   On startup, ensures consistency between Docker containers, saved state, and Cloudflare configuration
    -   Processes DNS operations in small batches to prevent API rate limiting
    -   Shows real-time reconciliation progress in the UI
-   **Web UI**: Status dashboard with:
    -   Tunnel & agent status.
    -   Start/Stop agent controls.
    -   Managed ingress rule list with status, container ID, deletion time, and "Force Delete" option.
-   **Real-time Log Streaming**: View logs in real-time using Server-Sent Events (SSE).
-   **Content Security Policy (CSP)**: Ensures secure loading of resources and compatibility with reverse proxies.

This Wiki provides detailed information on getting started, configuration options, usage patterns, and troubleshooting.

*   **New users:** Start with [Getting Started](wiki/Getting-Started).
*   **Understand the basics:** See [Core Concepts](wiki/Core-Concepts).
*   **Configure DockFlare:** Check out [Configuration](wiki/Configuration).
*   **Learn how to use labels:** Visit the [Usage Guide](wiki/Usage-Guide).
