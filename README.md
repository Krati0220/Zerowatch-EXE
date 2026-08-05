# ZeroWatch SentinelAgent

SentinelAgent is a self-protecting, persistent Windows endpoint sensor designed for the ZeroWatch platform. It fingerprints the host, inventories installed software and hardware, and synchronizes that information to a ZeroWatch backend over a REST API.

## Features

- **Inventory Management**: Automatically scans and inventories hardware profiles and installed software using Windows APIs and registry.
- **Dual Modes**:
  - **Interactive Command Center**: Used for initial enrollment, linking to an account, manual syncs, and launching the daemon.
  - **Daemon Mode**: Runs as a background service performing full inventory, periodic delta monitoring, heartbeats, and self-defense.
- **Self-Protection & Watchdog**: Employs DACL hardening (preventing unauthorized process termination) and a detached watchdog process to restart the agent if killed. Attempts to kill the agent require a password via a spawned CLI prompt.
- **Persistence**: Ensures startup persistence by registering via the Windows Registry (`Run` keys) and Task Scheduler.
- **Delta Syncing**: Monitors system changes continuously and synchronizes only added or removed items to reduce overhead.
- **API Integration**: Communicates with the ZeroWatch backend (default `http://localhost:3001`) via JSON over HTTP using JWT authentication.

## Project Structure

- `sentinel_agent.py`: The main agent implementation containing all orchestrator logic, hardware/software inventory modules, network communication, and self-protection logic.
- `agent.py`: A legacy prototype script kept for reference purposes.
- `build_agent.bat`: Nuitka build pipeline script to compile the agent into a standalone executable.
- `AGENT_DOCUMENTATION.md`: Comprehensive internal documentation detailing the architecture, API client, and module breakdown.

## Prerequisites

- **OS**: Windows (requires low-level Windows APIs and registry access)
- **Python**: 3.x
- **Dependencies**: Included in `requirements.txt`. Notable external modules include `requests` and `pywin32` (specifically for DPAPI encryption and ACL hardening).
- **Build Tools**: Nuitka and Zig (if compiling to a standalone executable).

## Installation & Build

To compile the SentinelAgent into a standalone Windows executable (`.exe`), you can use the provided build script:

```cmd
build_agent.bat
```
This uses Nuitka to freeze the Python script into an executable that can be deployed onto endpoints.

## Usage

**Interactive Mode:**
Simply run the compiled executable to open the command center. You can enroll, link an account, or perform manual synchronizations.
```cmd
SentinelAgent.exe
```

**Daemon Mode:**
To run the agent continuously in the background, use the `--daemon` flag.
```cmd
SentinelAgent.exe --daemon
```

For more detailed information regarding the implementation and architecture, refer to `AGENT_DOCUMENTATION.md`.

## Recent Changes (summary)

The following notable updates have been made in the latest code changes (agent version `1.1.1`):

- **Version bump**: Agent version updated to `1.1.1`.
- **Encrypted logging**: Log files are now written using an `EncryptedFileHandler` that stores logs encrypted at rest (DPAPI on Windows, platform secure store otherwise).
- **DPAPI / Secure-store support**: Windows DPAPI helpers were added and non-Windows platforms use a `PlatformFactory` secure store abstraction for encrypt/decrypt operations.
- **Offline queue encryption**: Offline API request queue and join-state files are stored encrypted to protect sensitive payloads.
- **Certificate pinning improvements**: SPKI pin loading now supports hardcoded pins, `agent_config.json` overrides, development-mode override, and strict blocking of unpinned HTTPS endpoints.
- **Pinned HTTP session**: The client uses a `PinnedSession` (SPKI pinning adapter) and distinct retry adapters for `http`/`https` to improve transport security and reliability.
- **Base API URL resolution**: New resolution order for backend URL: environment override -> local `agent_config.json` -> build-time constant -> localhost fallback. Also supports a forced bake-in `FORCED_BASE_API_URL` from builds.
- **WebSocket support**: Real-time notifications via `socketio.Client` were added with background connect/disconnect handlers and fallback polling.
- **SBOM endpoint**: Added `send_sbom()` helper to POST SBOM data to the backend with JWT auth.
- **Crash diagnostics**: Global crash handler writes a crash log to the user's Desktop and (on Windows) attempts to show a MessageBox for visibility.
- **Tcl/Tk & tkinter robustness**: Improved handling for missing `tkinter` at import-time, configurable TCL/TK path setup (disabled for Nuitka builds), and safe fallbacks so GUI import-time failures don't crash the agent.
- **Hardened mode opt-in**: Hardening is now opt-in via `--hardened` flag or `SENTINEL_HARDENED_MODE` environment variable to reduce AV false-positives by default.
- **Polling & monitoring tuning**: `HEARTBEAT_INTERVAL` and `MONITOR_INTERVAL` were reduced to lower CPU usage; offline flush intervals are configurable.
- **Identity sanitisation & limits**: Username, asset name, hostname, and organization fields are sanitized and capped to configurable maxima.
- **State directory handling**: Platform-aware secure state directory selection (Windows ProgramData, macOS Library, Linux /var/lib when root) with legacy fallback.
- **Join/request flow hardening**: Secure join-state save/load with checksums, tamper detection, background cancel requests, and safer re-enrollment behavior.
- **Various robustness improvements**: Better error handling around subprocess invocation, file protections, Windows-specific hidden startup info, and safer concurrent writes (temp file + replace).

If you want these changes expanded into upgrade notes, a detailed migration guide, or a formal changelog file, I can generate those next.
