# Undock

**Low-latency game streaming**

Play games straight from your desktop on your phone or tablet. Undock handles setup and tuning automatically to get the most out of your hardware.

Website: [getundock.com](https://getundock.com) · Community: [Discord](https://discord.gg/JYhzqJ4SKr)

Undock is closed source. This repository hosts official binary releases and the public issue tracker; pull requests are not accepted here.

## Download

Get the latest beta build from [Releases](https://github.com/getundock/undock/releases). Install both Host and Client to stream.

| Role | App | File | Notes |
| --- | --- | --- | --- |
| Host | `Undock Host` (Windows) | `Undock-<version>-x64.exe` | Offline x64 installer (host service, firewall rule, `MttVDD`, `ViGEmBus`, Vulkan HDR layer, VC++ runtime) |
| Client | `Undock` (Android) | `Undock-Android-arm64-v<version>.apk` | Signed ARM64 APK |
| Checksums | Both | `SHA256SUMS.txt` | SHA-256 digests for the release files |

## Quick start

1. Run the **Undock Host** installer on Windows and approve the administrator prompt. Undock manages its own `MttVDD` virtual display profile, so back up any custom profile first.
2. When the dashboard shows **Ready to Stream**, select **Pair Device**.
3. Install **Undock** on Android. In **My PCs**, tap **Add PC** and scan the QR code or enter the six-character code.
4. Tap **Connect**.

For audio, Undock Host captures system audio where available and can activate **Steam Streaming Speakers** when the signed driver is available. If you need a virtual audio device, open **Actions Needed** in the Windows dashboard for **Steam** or **VB-Cable**.

## System requirements

- **Windows PC:** Windows 10 22H2 or Windows 11, x64. Administrator approval required for setup.
- **GPU:** NVIDIA (NVENC with an SDK 13.0-compatible driver) or AMD Radeon (Adrenalin 25.1.1 or later with AMF 1.4.36+).
- **Android:** Android 14 or later on ARM64 with hardware decoding for AV1 or HEVC. Virtual display HDR requires Windows 11 23H2 or later on the PC and an HDR10-capable display and decoder.
- **Network:** Local network, a public address, or your own VPN. Default local UDP ports on the PC: `47990` (control), `47991` (media), `47992` (LAN discovery).

## Privacy

Undock has no accounts, analytics, telemetry collection, or ads. Video, audio, input, and control traffic stay between your paired devices, with no relay server. Optional camera access is used strictly on-device to scan the pairing QR code. Diagnostic logs stay local unless you explicitly export them.

## Reporting issues

Open an issue using the [issue chooser](https://github.com/getundock/undock/issues/new/choose).

For bug reports, attach logs when possible:

- **Windows:** *Troubleshooting → Copy Diagnostics*
- **Android:** *Troubleshooting → Share Log* (or *Copy Log*)

Review exported diagnostics before posting them publicly.

## Security

Do not open public issues for security vulnerabilities. See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## License

Official binaries are licensed under [LICENSE.txt](LICENSE.txt) (free for personal, non-commercial use; all other rights reserved). Third-party open-source license notices are included in `licenses/` in the Windows installation folder and in `assets/` (`RUST-THIRD-PARTY-NOTICES.txt` and `ROBOTO-OFL.txt`) inside the Android APK.
