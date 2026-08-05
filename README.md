# ZeroWatch SentinelAgent

SentinelAgent is a self-protecting, persistent Windows endpoint sensor designed for the ZeroWatch platform. It fingerprints the host, inventories installed software and hardware, and synchronizes that information to a ZeroWatch backend over a REST API.
A compact, secure endpoint sensor and agent for the ZeroWatch platform. The codebase implements inventory, enrollment, secure local state, resilient background operation, and a hardened runtime designed to reduce false positives and make tampering harder.

## Key Capabilities (consolidated)

- **Cross-platform foundations**: While the agent historically targets Windows, the codebase includes platform-specific folders and abstractions for macOS and Linux. Per-platform secure stores and collectors are implemented under `windows/`, `macos/`, and `linux/`.
- **Inventory & SBOM**: Collects hardware and software inventory, supports delta sync (only changes sent), and exposes SBOM submission helpers (the client includes a `send_sbom()` flow).
- **Real-time and fallback notifications**: Uses a Socket.IO client for push notifications and a polling fallback for environments where websockets are unavailable.
- **Certificate pinning**: Implements SPKI (SubjectPublicKeyInfo) pinning with `PinnedSession` and a configurable pin loader. Hardcoded pins are present for official hosts and can be overridden with `agent_config.json` or environment/dev flags. Loopback and dev-mode bypasses are handled explicitly.
- **Offline queue & retry**: Failed API calls are stored in an encrypted offline queue and retried with backoff. The queue persists across restarts and is encrypted using platform-appropriate secure stores (DPAPI on Windows, platform `secure_store` implementations elsewhere).
- **Encrypted persistent logging**: Log files are written via an `EncryptedFileHandler` that attempts to encrypt log content with platform secure storage before writing, falling back gracefully if encryption is unavailable.
- **Self-protection and watchdog**: Process hardening and a separate watchdog thread/process are used to restart the agent on termination; kill attempts can require an offline password. Mutex names and heartbeat/watchdog intervals are configurable constants in the code.
- **Enrollment / Team linking**: Device enrollment (team-code and individual code flows), secure join-state persisted with HMAC checks, and proactive unlink handling are implemented.
- **Build-friendly GUI support**: Optional `tkinter` GUI entry points are available; GUI imports are guarded to avoid import-time crashes (tcl/tk paths are prepared for frozen builds and Nuitka). The agent can be built either as a console application or a GUI-subsystem executable.
- **Syft integration for deep scans**: The agent contains helpers to run `syft` (when available) for deep SBOM-type scans on Windows builds.

## Security & Hardening Highlights

- **Platform secure storage**: On Windows DPAPI is used for encryption; other platforms use the `secure_store` abstraction under `platforms/` to keep tokens, join-state, and offline queues confidential.
- **SPKI pin enforcement**: HTTPS connections to secure hosts require pins; missing pins for HTTPS hosts are treated as a fatal error unless custom pins are explicitly provided or dev-mode is active.
- **Tamper detection**: Join-state files include a checksum (HMAC) tied to the device ID; mismatches mark files as tampered and force re-enrollment.
- **File protections**: Where applicable, files written by the agent are protected (attributes/ACLs applied on Windows and appropriate protections on other platforms).

## Networking & Reliability

- **JWT-based auth**: The client persists a JWT and attaches it to requests via an `_auth_headers()` helper.
- **Retry/backoff**: HTTP adapters use a retry strategy for transient server errors (5xx) and common temporary failures.
- **Offline-first behavior**: When the backend is unreachable, requests can be queued and flush attempts occur at configurable intervals.

## Configuration & Overrides

- `agent_config.json` (next to the executable) can define `api_base_url`, `custom_pins`, and other runtime overrides. Environment variables such as `ZEROWATCH_API_URL`, `AGENT_SERVER_URL`, and `ZEROWATCH_DEV_MODE` are respected.
- A build-time constant (`FORCED_BASE_API_URL`) can pin a compiled executable to a single backend URL.

## Build & Packaging

- The repository includes helper scripts and build pipelines intended for producing a standalone executable (Nuitka build scripts are present). Packaging considerations include bundling Tcl/Tk for GUI builds and provisioning `syft.exe` when deep-scan functionality is desired in releases.

## Usage (summary)

- Run as an interactive command center (GUI or console) for enrollment, manual syncs, and diagnostic actions.
- Run as daemon/background process for continuous monitoring and automatic synchronization using `--daemon` and related flags (the agent supports a hardened mode via `--hardened` or `SENTINEL_HARDENED_MODE`).

## Developer Notes

- Many runtime behaviors are guarded to avoid import-time failures (for example `tkinter` imports are optional and the code will run with GUI disabled).
- The codebase favours safe failure modes: encryption/logging fallbacks, transient network error handling, and explicit checks for platform-specific features.
- See `AGENT_DOCUMENTATION.md` for deeper architecture diagrams, API contract details, and module responsibilities.

## Where to look in the repo

- Main agent: [sentinel_agent.py](sentinel_agent.py)
- Platform adapters & secure stores: `platforms/`, `windows/`, `macos/`, `linux/`
- Build scripts: `build_agent.bat`, `build_agent_pyinstaller_enc.bat`, `run_agent.sh`
- Tests: `test_cert_pinning.py` and the `tests/` folder under `macos/`

If you'd like, I can also:

- generate a short CHANGELOG section summarizing the last N commits, or
- open a PR with this updated README and run the project's tests.

