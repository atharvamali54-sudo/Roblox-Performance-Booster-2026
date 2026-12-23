# Security Policy

## Supported Versions

Security patches, anti-cheat compatibility checks, and client updates are actively maintained exclusively for the latest release of **RbxTool**:

| Version | Status | Support Level |
| :--- | :--- | :--- |
| **1.1.x** | :white_check_mark: Active | Full security & Roblox client compatibility updates |
| **1.0.x** | :x: End of Life | No longer supported — please upgrade to v1.1 |

---

## Anti-Cheat & Account Safety (Byfron / Hyperion)

**RbxTool** is engineered with account integrity as its primary design rule:

* **Zero Memory Injection:** The application never injects DLLs, hooks APIs, or reads/writes memory of `RobloxPlayerBeta.exe`.
* **No Game File Tampering:** Protected binaries and core Roblox directories remain completely untouched.
* **Official Configuration Layer Only:** All graphical and frame-pacing optimizations are applied strictly via standard client flags (`ClientAppSettings.json`) and native Windows OS process priority controls.

---

## Privacy & Local Execution

* **No Hidden Telemetry:** RbxTool runs 100% locally on your Windows machine and does not collect, store, or transmit personal credentials, Roblox cookies (`.ROBLOSECURITY`), or hardware identifiers.
* **Reversible Changes:** Every configuration change is backed up locally and can be undone instantly via the **Restore Defaults** option.

---

## Verifying Official Releases

To protect yourself from modified or unofficial copies:
1. Download **RbxTool** exclusively from the official **[GitHub Releases](https://github.com)** page of this repository.
2. Never run builds shared via third-party forums, Discord file links, or unverified mirrors.

---

## Reporting a Vulnerability or False Positive

If you encounter a security issue, unexpected behavior, or a false-positive alert from Windows Defender / third-party antivirus software:

1. Navigate to the **[Issues](https://github.com)** tab in this repository.
2. Open a new report including your **Windows version** (e.g., Windows 11 24H2), **RbxTool version**, and a brief description or screenshot of the alert.
