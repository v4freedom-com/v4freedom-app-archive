# v4freedom

A free, cross-platform app for secure, private internet access. Use free servers, go Premium, or bring your own servers: Xray and sing-box, 25+ protocols, on Android, iOS, macOS, Windows and Linux.

🌐 **Website**: [v4freedom.com](https://v4freedom.com/) · 🇮🇷 [فارسی](README.fa.md)

<!-- whats-new:start -->
## What's new in v4.4.3

- **Firefox VPN**: each account's detail page shows its data usage, and the remaining quota is shown the way Firefox shows it.
- **Firefox VPN**: when a network answers the proxy with a forged certificate, or blocks the direct route, the app moves to WARP by itself.
- **Android**: the VPN follows network changes (Wi-Fi ↔ mobile data) faster.
- **Psiphon** gets more time to connect on slow networks.
- Sign-in buttons stay available even when the sign-in options cannot be loaded.
- On desktop, users whose free trial ran out are pointed to the mobile app to earn more.

All versions and their notes: [Releases](https://github.com/v4freedom-com/v4freedom-app-archive/releases)
<!-- whats-new:end -->

## Download

### Official stores (recommended)

- **Google Play**: [Android](https://play.google.com/store/apps/details?id=com.cilix.v4freedom)
- **App Store**: [iPhone, iPad and Mac](https://apps.apple.com/app/v4freedom/id6748381720)
- **Microsoft Store**: [Windows](https://apps.microsoft.com/detail/9n39w0chlgb9)
- **Snap Store**: [Linux](https://snapcraft.io/v4freedom)

### Direct downloads (latest version)

These links always point to the newest release:

| Platform | File |
|----------|------|
| Android | [v4freedom.apk](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.apk) |
| macOS | [v4freedom.dmg](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.dmg) · [v4freedom.pkg](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.pkg) |
| Windows | [v4freedom.exe](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.exe) (portable) · [v4freedom.msix](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.msix) (installer) |
| Linux | [.deb](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom_amd64.deb) · [.rpm](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom_x86_64.rpm) · [AppImage](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom_x86_64.AppImage) |

Older versions are on the [Releases](https://github.com/v4freedom-com/v4freedom-app-archive/releases) page. A version's files are at `releases/download/vX.Y.Z/<file>`.

### Verify your download

Every release has a `checksums.txt` (also committed in this repository for each version). Compare it with your file:

```bash
shasum -a 256 v4freedom.apk          # macOS / Linux
certutil -hashfile v4freedom.exe SHA256   # Windows
```

## Installation

**Android**: open `v4freedom.apk` and allow installing apps from this source when asked.

**macOS**: open `v4freedom.dmg` and drag v4freedom to Applications, or run `v4freedom.pkg`.

**Windows**: run `v4freedom.exe` directly (no installation), or double-click `v4freedom.msix` to install.

**Linux**:

```bash
sudo apt install ./v4freedom_amd64.deb          # Debian / Ubuntu
sudo dnf install ./v4freedom_x86_64.rpm         # Fedora / RHEL
chmod +x v4freedom_x86_64.AppImage && ./v4freedom_x86_64.AppImage   # any distribution
```

## System requirements

- **Android** 6.0 or later
- **iOS / iPadOS** 15.5 or later
- **macOS** 15.0 or later
- **Windows** 10 or later
- **Linux** 64-bit with glibc 2.17 or later

## AI agents (MCP)

Give Claude, Cursor and other AI agents an IP from your own v4freedom plan with the MCP connector: `npx -y @v4freedom/mcp login`. Setup and examples: [v4freedom.com/agents](https://v4freedom.com/agents). Its binaries are on the `mcp-v*` releases.

## Translations

The `arb/` folder holds the app's text, one file per language (`arb/app_en.arb`, `arb/app_fa.arb`, …), updated with every version. To fix a translation or add a language, edit or add the matching `app_*.arb` file and open a pull request or send it to us.

## Support and community

- Support: [Telegram bot @v4freedombot](https://t.me/v4freedombot) · [support@v4f.info](mailto:support@v4f.info) · [contact page](https://v4freedom.com/contact)
- Telegram: [t.me/v4freedomvpn](https://t.me/v4freedomvpn)
- Instagram: [instagram.com/v4freedom](https://www.instagram.com/v4freedom)
- YouTube: [@v4freedomvpn](https://www.youtube.com/@v4freedomvpn)
- X: [@v4freedomvpn](https://x.com/v4freedomvpn)

## Security note

Download v4freedom only from the official stores, this repository's releases or [v4freedom.com](https://v4freedom.com/). Check the file's checksum, and keep the app up to date.
