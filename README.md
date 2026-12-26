<p align="center">
  <a href="https://getundock.com">
    <img src="./.github/assets/icon-rounded.png" width="88" height="88" alt="Undock">
  </a>
</p>

<h1 align="center">Undock</h1>

<p align="center">
  Play games straight from your desktop on your phone. Undock handles setup and tuning automatically to get the most out of your hardware.
</p>

<p align="center">
  <a href="https://getundock.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/JYhzqJ4SKr">Discord</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/getundock/undock/releases">Releases</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/getundock/undock/issues">Issues</a>
  &nbsp;·&nbsp;
  <a href="https://getundock.com/privacy/">Privacy</a>
</p>

<p align="center">
  <a href="https://getundock.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/hero-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="./.github/assets/hero-light.png">
      <img src="./.github/assets/hero-light.png" width="800" alt="Undock streaming a game to a phone in a mobile controller">
    </picture>
  </a>
</p>

## Downloads

Installers, APKs, and `SHA256SUMS.txt` checksums are published on [Releases](https://github.com/getundock/undock/releases) and [getundock.com](https://getundock.com).

| App | Platform | Requirements |
| --- | --- | --- |
| Undock | Windows (x64) | Windows 10 22H2 or later, NVIDIA (driver 570+) or AMD (Adrenalin 25.1.1+) |
| Undock | Android (ARM64) | Android 14 or later |

HDR on a virtual display requires Windows 11 23H2 or later.

## Features

- **Adaptive quality:** Picks a supported resolution and refresh rate for your devices, supports HDR, and adjusts bitrate as your connection changes. Switch to Custom in Stream Quality anytime for manual control.
- **Display modes:** Stream a dedicated Virtual display sized for your device even with monitors turned off, stream a Physical monitor and restore your settings on disconnect, or extend your desktop as a Second screen.
- **Flexible input:** Use the on-screen gamepad, connect up to four USB or Bluetooth controllers, or switch to touch, trackpad, keyboard, and mouse controls.
- **Direct connection:** Devices authenticate each other and encrypt the stream directly with no account, ads, or relay server. Works with games from any launcher and desktop apps, Wake-on-LAN, and picture-in-picture.

## Setup

1. Install Undock on your Windows desktop and your Android phone or tablet.
2. Connect both devices to the same network, open My PCs on Android, and tap your desktop to start pairing on Windows.
3. Scan the QR code or enter the pairing code, then tap Connect in My PCs.

<details>
<summary>What Undock installs on Windows</summary>

Setup asks for administrator approval and installs a background service, a Windows Firewall rule, virtual display and gamepad drivers, and the Microsoft Visual C++ runtime if needed. When uninstalling, you can choose to remove saved settings, paired devices, and the bundled drivers.

</details>

<details>
<summary>Playing away from home</summary>

Undock connects directly between your devices with no relay server, so you can stream over a VPN such as Tailscale or WireGuard, or over a public IP address. Without a VPN, pair your devices on your home network first, forward UDP ports `47990` and `47991` to your desktop, then open **Connection Details** from your desktop’s menu in **My PCs** and add its public address under **Add IP or hostname**.

</details>

## Support

Join [Discord](https://discord.gg/JYhzqJ4SKr) for questions and feedback, or open an [issue](https://github.com/getundock/undock/issues/new/choose) for bugs and feature requests. For bug reports, include diagnostics from Troubleshooting.

## License

Published releases are free for personal, non-commercial use under [LICENSE.txt](LICENSE.txt).
