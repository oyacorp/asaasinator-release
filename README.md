<p align="center">
  <img src="assets/logo.png" alt="aSaaSinator ninja mark" width="140">
</p>

<h1 align="center">aSaaSinator</h1>

<p align="center"><b>Type a sentence. Kill a subscription.</b><br>
Your apps. Born on demand. One SaaS at a time.</p>

<p align="center">
  <a href="https://asaasinator.pages.dev/">Website and waitlist</a> ·
  <a href="https://gitlab.com/th3.sniff/asaasinator-os">aSaaSinator AI/OS (Debian image)</a>
</p>

<p align="center">
  <img src="assets/screenshot-hitlist.jpg" alt="The Hit List home screen" width="48%">
  <img src="assets/screenshot-app.jpg" alt="A generated app running full screen" width="48%">
</p>

aSaaSinator is a desktop shell that builds small apps for you. Describe the app you need, it asks an AI model for it, and mounts the result on your machine, using open data. No cloud rent, no monthly bleed.

This repository is the **software download**: the ready-to-run desktop app for Windows and Linux. It is not an operating system image. For the bootable Debian image, see [asaasinator-os](https://gitlab.com/th3.sniff/asaasinator-os).

**Status: free beta.** Expect rough edges.

## What is in this repo

| File | What it is |
| --- | --- |
| `asaasinator` | Linux x86-64 binary |
| `asaasinator.exe` | Windows x86-64 binary |
| `install.sh`, `uninstall.sh` | Install or remove on Linux |
| `install.bat`, `uninstall.bat` | Install or remove on Windows |
| `run.sh`, `run.bat` | Run without installing |
| `ship.json` | Default launch settings (opens on the Hit List) |

## Requirements

| Platform | You need |
| --- | --- |
| Linux x86-64 | glibc 2.38 or newer (Debian 13, Ubuntu 24.04, Fedora 39 or newer), WebKit2GTK 4.1 and GTK 3 |
| Windows 10 / 11 x64 | Microsoft Edge WebView2 runtime ([download](https://developer.microsoft.com/microsoft-edge/webview2/)). Already present on most up-to-date systems |
| macOS | No build yet |

The binary is a single file, but it is **not fully self-contained**: it uses the WebKit or WebView2 that your system provides.

You also need an API key for the AI model you choose (Settings, Model). Keys are stored in your OS credential vault, never in this folder.

## Linux

```bash
git clone https://gitlab.com/th3.sniff/asaasinator-dist.git
cd asaasinator-dist
bash ./install.sh      # checks glibc and WebKit2GTK, offers to install missing packages with apt
asaasinator            # or find "aSaaSinator" in your app menu
```

To try it without installing: `bash ./run.sh`. Missing libraries are reported with the exact install command. On Debian or Ubuntu:

```bash
sudo apt-get install -y libwebkit2gtk-4.1-0 libgtk-3-0
```

Remove it with `bash ./uninstall.sh`.

## Windows

Download this repository as a ZIP, unzip it, then double-click `asaasinator.exe`, or run `install.bat` to copy it into your user profile. `uninstall.bat` removes it.

## The two modes

- **Hit List** (default): a phone-style home screen with your saved apps. Press `Ctrl K` to describe a new app or open an existing one.
- **Developer mode**: the full workbench with tabs, sidebar, catalog and browser. Switch with `Ctrl Shift D`.

## Troubleshooting

- **"libwebkit2gtk-4.1.so.0: cannot open shared object file"**: install WebKit2GTK 4.1 (command above).
- **"needs glibc 2.38+"**: your distro is too old. Use Debian 13, Ubuntu 24.04 or newer, or the [Debian image](https://gitlab.com/th3.sniff/asaasinator-os).
- **Blank window on Windows**: install the WebView2 runtime from the link above.

## Links

Website and waitlist: <https://asaasinator.pages.dev/>
Debian image: <https://gitlab.com/th3.sniff/asaasinator-os>

<sub>aSaaSinator is beta software. Made with care by oyacorp.</sub>
