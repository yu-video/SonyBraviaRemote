# Sony Bravia TV Remote for Windows (Android TV)

A lightweight Windows desktop remote control application for Sony Bravia (Android TV) over Home Wi-Fi, built with .NET Framework 4.8.

![Sony Bravia TV Remote Screenshot](sony_bravia_tv_remote_screenshots.jpg)

## Download
Download the latest version (`SonyBraviaTVRemote.exe`) from the Releases page:
**[Download v1.0](https://github.com/yu-video/SonyBraviaRemote/releases/tag/v1.0)**

No installation required—just download and run the executable directly.

## Key Features
- **Auto TV Discovery:** Automatically finds Sony Bravia TVs on your local Wi-Fi network via SSDP.
- **Dual Authentication Modes:**
  - **Normal Mode (TV Default):** Pair effortlessly using the 4-digit PIN displayed on your TV screen (first-time setup only).
  - **Pre-Shared Key (PSK) Mode:** Connect directly using your configured PSK.
- **Persistent Settings:** Automatically saves your TV IP address, PSK, and pairing cookie so you don't have to re-enter them every time you launch the app.

## System Requirements
- Windows 10 / 11 (or any Windows with **.NET Framework 4.8** installed)
- PC and Sony Bravia TV must be connected to the same Wi-Fi / LAN network.

## TV Setup (First Time Only)
1. On your Sony Bravia TV, go to **Settings** > **Network & Internet** > **Home network** > **IP control**.
2. Choose your preferred **Authentication** mode:
   - **Normal:** No password required on the TV. Open the app, select **Normal** mode, click **Pair PIN**, and enter the 4-digit PIN shown on your TV screen.
   - **Normal and Pre-Shared Key:** Set a **Pre-Shared Key** (e.g., `0000` or `1234`), then enter the same key in the app.

## How to Use
1. Launch `SonyBraviaTVRemote.exe`.
2. Click **Auto Find** to discover your TV's IP address (or enter the IP manually).
3. Select the authentication mode matching your TV (**Normal** or **PSK**).
4. Start controlling your TV.

## Troubleshooting & Notes
- **Windows Firewall:** If prompted during Auto Discovery, click **Allow access** (for Private networks).
- **VPN / Virtual Adapters:** If the TV cannot be found automatically, try temporarily disabling any active VPN or virtual network adapters.
- **License:** Distributed as a standalone executable for general use (Closed-source / Freeware).

## Support
If you find this utility useful, you can support future freeware development here:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P0Z52BQEBZ)
