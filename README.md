# devlink

Devlink is a small agent for developer devices and computers, including test devices, servers, and workstations. It exposes an HTTP API on the local network so development tools can keep devices and computers observable—for example, by keeping wireless ADB enabled, keeping the screen on while charging, or watching system and container state. The `devlink-android` implementation targets Android and is written in Kotlin; `devlink-agent` is written in Go and targets Linux and Windows.

This repository is the API-first specification only; it does not contain the agent implementation. The core API describes capabilities shared by all platforms, while platform-specific behavior belongs in extensions.

## Repository layout

- `spec/core.yaml` — the platform-neutral OpenAPI core contract.
- `spec/components/` — reusable schemas and responses shared by the core and extensions.
- `spec/extensions/` — OpenAPI documents for independently versioned extensions.
- `docs/` — [device discovery](docs/discovery.md), [security](docs/security.md), [versioning](docs/versioning.md), and [extension authoring](docs/extensions.md) guidance.

## Extensions

- [`android.adb`](spec/extensions/android.adb.yaml) — Android wireless debugging.
- [`power.keep-awake`](spec/extensions/power.keep-awake.yaml) — Keep the screen on while charging.
- [`network.wifi`](spec/extensions/network.wifi.yaml) — Wi-Fi connection and signal monitoring.
- [`device.battery`](spec/extensions/device.battery.yaml) — Battery level, charging, and health state.
- [`display.screenshot`](spec/extensions/display.screenshot.yaml) — Capture the current screen.
- [`system.host`](spec/extensions/system.host.yaml) — Hostname, operating system, kernel, boot time, and agent version.
- [`system.storage`](spec/extensions/system.storage.yaml) — Mounted storage volumes and capacity.
- [`system.memory`](spec/extensions/system.memory.yaml) — Physical memory and swap state.
- [`system.cpu`](spec/extensions/system.cpu.yaml) — CPU utilization and load averages.
- [`container.docker`](spec/extensions/container.docker.yaml) — Docker container inventory and health; disabled by default.
- [`workspace.fs`](spec/extensions/workspace.fs.yaml) — Read, write, inspect, list, and search configured workspaces.
- [`workspace.exec`](spec/extensions/workspace.exec.yaml) — Run allowlisted commands in configured workspaces.
- [`browser.cdp`](spec/extensions/browser.cdp.yaml) — Start and stop configured Chromium browsers and proxy browser-level CDP over authenticated WebSockets; disabled by default.

## Linting

Run the OpenAPI linter from the repository root:

```sh
npx @redocly/cli lint
```

## Standards

- OpenAPI 3.1
- RFC 9457 problem details (`application/problem+json`)
- RFC 6750 Bearer authentication
- RFC 2119 requirement keywords (`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY`)
- RFC 6335 service-name limits and RFC 6763 DNS-SD
