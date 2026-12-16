# Security Policy

## Supported versions

Security fixes are provided only for the latest release of Undock on Windows and Android.

## Reporting a vulnerability

Please do **not** open a public GitHub issue for a suspected security vulnerability.

Report vulnerabilities privately via [GitHub Private Vulnerability Reporting](https://github.com/getundock/undock/security/advisories/new). Include:

- Affected component (Windows host, installer, Android client) and version
- OS and device details
- Steps to reproduce or a minimal proof of concept
- Expected impact

Please allow reasonable time to investigate and release a fix before public disclosure.

## Privileged components and trust boundaries

- **`UndockService` (Windows):** Runs as `LocalSystem` to manage the virtual display, virtual input, optional Steam virtual audio activation, Windows Firewall rule (`Undock Host (UDP)` on local UDP `47990–47992`), and the host worker process.
- **Local control pipe:** `\\.\pipe\UndockControlPipe` is restricted to the local machine for interactive operator status and controls. Installation, updates, service management, and repair require administrator elevation.
- **Vulkan HDR layer (`undock_vkhdr.dll`):** An x64 implicit Vulkan layer registered only while an `MttVDD` virtual display is active in HDR and withdrawn on SDR switch, restore, shutdown, or teardown.
- **Bundled drivers:** `MttVDD` and `ViGEmBus` (plus `nefconw.exe` and the Microsoft Visual C++ x64 runtime) are unmodified, vendor-signed third-party packages verified by pinned SHA-256 digests and Authenticode signatures during packaging.
- **Transport security:** Control sessions use mutual TLS over QUIC with pinned device identities. Pairing invitations (QR code and six-character code) are single-use and expire after five minutes or eight failed proofs.

## Out of scope

- Attacks that already require local Administrator privileges or physical access to an unlocked host
- Denial of service originating from an already-paired device
- Vulnerabilities inside upstream third-party drivers or OS components unrelated to how Undock configures or invokes them (report those upstream)
