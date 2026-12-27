<h1 align="center">
  <a href="https://getundock.com"><img src="./.github/assets/icon-outlined.png" width="88" height="88" align="absmiddle" alt="Undock"></a><br>
  Undock
</h1>

<p align="center">
  Play games on your phone straight&nbsp;from&nbsp;your&nbsp;desktop.<br>
  Undock automates setup and tuning to&nbsp;get&nbsp;the&nbsp;most&nbsp;out of your&nbsp;hardware.
</p>

<p align="center">
  <a href="https://getundock.com"><img src="./.github/assets/website.svg" width="79" align="absmiddle" alt="Website"></a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/JYhzqJ4SKr"><img src="./.github/assets/discord.svg" width="76" align="absmiddle" alt="Discord"></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/getundock/undock/releases"><img src="./.github/assets/releases.svg" width="81" align="absmiddle" alt="Releases"></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/getundock/undock/issues"><img src="./.github/assets/issues.svg" width="64" align="absmiddle" alt="Issues"></a>
  &nbsp;·&nbsp;
  <a href="https://getundock.com/privacy/"><img src="./.github/assets/privacy.svg" width="70" align="absmiddle" alt="Privacy"></a>
</p>

<p align="center">
  <a href="https://getundock.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/hero-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="./.github/assets/hero-light.png">
      <img src="./.github/assets/hero-light.png" width="840" align="absmiddle" alt="Undock on Windows streaming Pragmata to an Android phone in a controller. The overlay shows 120 FPS and about 5.1 ms of latency.">
    </picture>
  </a>
</p>

## Downloads

Get the Windows installer and Android APK from [getundock.com](https://getundock.com/#download) or [GitHub Releases](https://github.com/getundock/undock/releases).

| Platform | Requirements |
| :--- | :--- |
| Windows | Windows 10 22H2 or later and an NVIDIA or AMD GPU |
| Android | Android 14 or later |

## Features

- **Tuned to your screen**<br>Play at your device’s native resolution, aspect ratio, and refresh rate right away. Undock handles HDR and bitrate for your hardware, so there’s nothing to tweak.

- **Built-in virtual display**<br>Your stream gets its own screen, even with your monitor turned off or unplugged. You can also stream a connected monitor or use your phone or tablet as an extended second screen.

- **Game and desktop controls**<br>Use controllers with rumble, the on-screen gamepad, or keyboard and mouse. Launch games and navigate your full Windows desktop with touch or trackpad.

- **Private, no account needed**<br>Your stream stays encrypted between your devices and never passes through our servers. You don’t need to sign in, and there are no ads or tracking.

## Pair your devices

1. **Install both apps**<br>Install **Undock** on your Windows desktop and on your Android phone or tablet.

2. **Select your desktop**<br>On the same network, open **My PCs** on Android and tap your desktop to open pairing on Windows automatically.

3. **Scan and play**<br>Scan the QR code or enter the pairing code, then tap **Connect** in **My PCs** whenever you want to play.

## Frequently asked questions

<details>
<summary>Is Undock free?</summary>

Undock is free for personal, non-commercial use with no account, ads, or subscriptions. See the [Undock license](LICENSE.txt) on GitHub for full terms.

</details>

<details>
<summary>What games can I play?</summary>

Undock streams your full Windows desktop, so games from any launcher and your desktop apps work out of the box.

</details>

<details>
<summary>What hardware do I need?</summary>

Your desktop needs Windows 10 22H2 or later with NVIDIA driver 570+ or AMD Adrenalin 25.1.1+. On Android, you need a phone or tablet running Android 14 or later.

</details>

<details>
<summary>Can I play away from home?</summary>

Undock connects directly between your devices without a relay server, so playing away from home requires a VPN such as Tailscale or WireGuard on both devices, or forwarding UDP ports `47990` and `47991` on your router if your ISP provides a public IP address. Pair on your home network first, then open **Connection Details** from your desktop’s menu in **My PCs** and add the VPN or public address under **Add IP or Hostname** if it isn’t already listed.

</details>

<details>
<summary>Can I customize stream quality?</summary>

**Auto** handles resolution, refresh rate, and adaptive bitrate by default. Switch to **Custom** in **Stream Quality** to set them yourself.

</details>

<details>
<summary>How does HDR work?</summary>

Undock enables HDR automatically when your GPU and Android screen support it, and you can toggle it under **Custom** in **Stream Quality**. Virtual displays support HDR on Windows 11 23H2 or later, even if your desktop monitor is SDR or unplugged. You can also stream a connected HDR monitor in **Physical** mode.

</details>

<details>
<summary>What does Undock install on Windows?</summary>

Setup asks for administrator approval and installs a background service, a Windows Firewall rule, virtual display and gamepad drivers, and the Microsoft Visual C++ runtime if needed. When uninstalling, you can choose to remove saved settings, paired devices, and the bundled drivers.

</details>

## Support

Join [Discord](https://discord.gg/JYhzqJ4SKr) for questions and feedback, or open an [issue](https://github.com/getundock/undock/issues/new/choose) for bugs and feature requests. For bug reports, attach logs from **Troubleshooting**.

## License

Undock is free for personal, non-commercial use with no account, ads, or subscriptions. See [LICENSE.txt](LICENSE.txt).
