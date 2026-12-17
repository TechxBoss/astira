<div align="center">

# Astira

### A voice-first AI assistant for your desktop

Talk naturally, ask questions, and work with an assistant designed to live on
your computer.

[**Download the latest release**](https://github.com/techxboss/astira/releases/latest)
&nbsp; · &nbsp;
[View all downloads](https://github.com/techxboss/astira/releases)

**Windows · macOS · Linux**

</div>

## See Astira

Choose the HUD centre that suits you: the animated Arc Core, a 3D reactor, or
the animated face. The screenshots below show the application in listening
mode; live readings and activity vary by computer and session.

<p align="center">
  <a href="astira-arc-core.png">
    <img src="astira-arc-core.png" alt="Astira desktop HUD with the animated Arc Core centre" width="32%">
  </a>
  <a href="astira-reactor.png">
    <img src="astira-reactor.png" alt="Astira desktop HUD with the 3D reactor centre" width="32%">
  </a>
  <a href="astira-face.png">
    <img src="astira-face.png" alt="Astira desktop HUD with its animated face centre" width="32%">
  </a>
</p>

<p align="center">
  <sub>ARC CORE</sub>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <sub>REACTOR</sub>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <sub>ANIMATED FACE</sub>
</p>

## What Astira can do

- **Talk by voice** and get spoken responses.
- **Work with your desktop** using supported computer-control tools.
- **Research and create** with background tasks and saved routines.
- **Personalize the HUD** with different centre styles and appearance settings.
- **Extend capabilities** with compatible plugins.

Astira uses the AI provider you configure. Online AI features need an internet
connection and may require your own provider account and API key. Plugins may
have separate requirements and are not all included with the release.

## Download and install

Get the matching installer from the latest release:

| Platform | Installer | Notes |
|---|---|---|
| Windows x64 | [Download the Windows installer](https://github.com/techxboss/astira/releases/latest/download/Install-Astira-Windows.bat) | Double-click the `.bat` file. No administrator access is normally needed. |
| macOS Intel | [Download the macOS installer](https://github.com/techxboss/astira/releases/latest/download/Install-Astira-macOS.command) | In Terminal, run `bash Install-Astira-macOS.command`. |
| macOS Apple silicon | [Download the macOS installer](https://github.com/techxboss/astira/releases/latest/download/Install-Astira-macOS.command) | The installer selects the package for your Mac. |
| Linux x64 | [Download the Linux installer](https://github.com/techxboss/astira/releases/latest/download/Install-Astira-Linux.sh) | In a terminal, run `bash Install-Astira-Linux.sh`. |

Installers download the matching application package and verify its SHA-256
checksum. The application bundle includes Python and its packaged dependencies;
you do not need to install Python separately.

### Before installing

- Release packages are large (roughly **0.8–1.3 GB** each); allow additional
  free space while downloading and unpacking.
- Astira may ask for microphone, camera, or accessibility permissions when you
  use features that need them.
- The macOS build is not signed or notarized. macOS Gatekeeper may require you
  to approve it in **Privacy & Security**.
- The Linux package is built on Ubuntu 22.04. Other distributions may require
  additional system libraries.
- The Windows installer is not code-signed, so Windows may show a reputation
  warning.

## Privacy and permissions

Astira connects to the AI provider selected in its settings for online AI
features. Review that provider's privacy terms and configure only the access
you want to use. Keep API keys private; do not post them in issues or screenshots.

## Releases and source

This repository is the public downloads page: application packages and
installers are published under [Releases](https://github.com/techxboss/astira/releases).
The application source code is not published here. The downloadable desktop
application is a packaged binary; packaging is not encryption or a guarantee
that binaries cannot be inspected or modified.

License and third-party notices are included with the release. Please review
them before redistributing or using the application.

## Help

For installation problems, open a
[GitHub issue](https://github.com/techxboss/astira/issues) and include your
operating system and the installer step that failed. Never include API keys,
tokens, or other private information.
