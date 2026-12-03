# Security

## Network boundary

The agent is for private networks only. It MUST reject requests whose source address is not private or local. Accepted source addresses are limited to IPv4 private ranges defined by RFC 1918, IPv6 unique-local addresses defined by RFC 4193, IPv4 or IPv6 link-local addresses, and IPv4 or IPv6 loopback addresses.

## Bearer authentication and scopes

Every API request MUST use a Bearer token in the `Authorization` header as specified by RFC 6750. Tokens carry scopes:

- `core` is required for `/v1/*` core endpoints.
- `ext:<id>` is required for the corresponding extension, where `<id>` is its extension identifier.

The agent MUST return `401 Unauthorized` when a token is missing or invalid, and MUST return `403 Forbidden` when a valid token lacks the required scope. Unauthorized responses include a `WWW-Authenticate` header.

## Extension safety

Sensitive extensions MUST be disabled by default and MUST be explicitly enabled on the device. Default extensions MUST NOT expose endpoints for installing applications or reading user data. The `display.screenshot` extension exposes screen contents and is sensitive; it MUST be disabled by default and explicitly enabled on the device.

The `system.host`, `system.storage`, `system.memory`, and `system.cpu` extensions are read-only and MAY be enabled by default.

The `container.docker` extension exposes container names and metadata and is sensitive; it MUST be disabled by default and explicitly enabled on the device.

## Workspace extensions

Both `workspace.fs` and `workspace.exec` MUST be disabled by default. Enabling them requires explicit configuration of the workspace directories; `workspace.exec` additionally requires an explicit allowlist of command names. These extensions MUST be exposed only on a private network or through a VPN. The agent SHOULD audit-log every file write, file deletion, and command execution, including the token ID, path or command, and result. File-size, process-time, and process-output limits MUST be configurable. A workspace on a disabled or sleeping machine is not a gateway error; the client recognizes it from the connection error.

## Browser CDP

The sensitive `browser.cdp` extension MUST be disabled by default and requires its own `ext:browser.cdp` scope. A workspace token alone does not grant browser access. The configured browser listens for CDP only on `127.0.0.1`; network clients can reach CDP only through the agent's proxy with Bearer authentication. Browser executables and profile directories are configured on the agent, and the API MUST NOT accept or return host filesystem paths.

The requirement keywords `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` are used with the meanings defined by RFC 2119.
