# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v0.6.0] - 2026-12-03
### Added
- Add the `browser.cdp` 0.1.0 extension for listing configured Chromium browsers, starting and stopping agent-owned instances, and authenticated browser-level CDP WebSocket proxying.
- Register `browser.cdp` with Redocly and document its separate scope, loopback-only CDP access, and host-path privacy.

## [v0.5.1] - 2026-12-02
### Changed
- Bump the `workspace.fs` extension version to 0.2.1 and `workspace.exec` to 0.1.1.
### Fixed
- Document the `invalid-pattern` Problem code (400) for `workspace.fs` list and search, and the `too-many-processes` Problem code (429) for `workspace.exec`; both were already returned by devlink-agent v0.2.0.

## [v0.5.0] - 2026-12-02
### Added
- Add `mkdir`, `rmdir`, and `move` operations to the `workspace.fs` extension, including hash-guarded moves and operation counters.
### Changed
- Bump the `workspace.fs` extension version to 0.2.0.

## [v0.4.0] - 2026-12-02
### Added
- Add the `workspace.fs` extension for reading, writing, deleting, inspecting, listing, and searching files in configured workspaces, with hash-guarded atomic writes that preserve line endings and BOM.
- Add the `workspace.exec` extension for running allowlisted commands in configured workspaces without a shell.
### Changed
- Type the new extension status sections in the core status schema, register their OpenAPI documents with Redocly, update the platform overview, and document the workspace extensions' security policy.

## [v0.3.0] - 2026-12-01
### Added
- Add the `system.host` extension for cross-platform host and agent information.
- Add the `system.storage` extension for mounted-volume capacity and read-only state.
- Add the `system.memory` extension for physical memory and swap state.
- Add the `system.cpu` extension for utilization, logical cores, and load averages.
- Add the `container.docker` extension for read-only Docker container inventory and status.
### Changed
- Type the new extension status sections in the core status schema, register their OpenAPI documents with Redocly, update the platform overview, and document system-extension defaults and Docker's opt-in security policy.

## [v0.2.0] - 2026-11-25
### Added
- `display.screenshot` extension contract for capturing the current screen.

## [v0.1.0] - 2026-11-24
### Added
- Core API contract for device information, extension discovery, and status, with documentation for discovery, security, versioning, and extensions.
- Initial API contracts for the `android.adb`, `power.keep-awake`, `network.wifi`, and `device.battery` extensions.
