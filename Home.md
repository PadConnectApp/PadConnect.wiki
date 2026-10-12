# PadConnect Wiki
 
Welcome to the PadConnect wiki! PadConnect turns your Android phone into a **low-latency virtual gamepad** for your PC -- built with **Kotlin** and **Jetpack Compose** on the client side, and **Rust** on the receiver side.
 
> Games see your phone as a *real* Xbox 360 (DualShock4 coming soon) controller.
 
## Project Parts
 
PadConnect is split into two repositories:
 
| Repo | Role |
|---|---|
| **[PadConnect](https://github.com/PadConnectApp/PadConnect)** (this repo) | Android client -- renders the virtual controller UI, captures input, streams it over UDP |
| **[PadConnectReceiver](https://github.com/PadConnectApp/PadConnectReceiver)** | PC receiver -- executes incoming UDP input into PC via ViGEm on Windows and uinput on Linux |
 
You need **both** installed for PadConnect to work end-to-end.
 
## Wiki Contents
 
- **[Getting Started](https://github.com/PadConnectApp/PadConnect#getting-started)** -- install receiver, run the receiver, connect your phone
- **[How It Works](https://github.com/PadConnectApp/PadConnect#how-it-works)** -- architecture and data flow explained
- **[Features](https://github.com/PadConnectApp/PadConnect#features)** -- what's supported today
- **[Requirements](https://github.com/PadConnectApp/PadConnect#requirements)** -- Android and PC prerequisites
- **[Building From Source](Building-From-Source)** -- set up a dev environment and build the app
- **[Project Structure](https://github.com/PadConnectApp/PadConnect#project-structure)** -- repo layout for both PadConnect and PadConnectReceiver
- **[Version Compatibility](Version-Compatibility)** -- which PadConnect and PadConnectReceiver versions work together
- **[Troubleshooting](Troubleshooting)** -- common issues and fixes
- **[FAQ](FAQ)** -- frequently asked questions
- **[Roadmap](https://github.com/PadConnectApp/PadConnect#roadmap)** -- planned features
- **[Contributing](https://github.com/PadConnectApp/PadConnect/blob/master/CONTRIBUTING.md)** -- how to contribute code
- **[Security Policy](https://github.com/PadConnectApp/PadConnect/blob/master/SECURITY.md)** -- how to report vulnerabilities
## Quick Links
 
- [Discord server](https://discord.gg/BrMAZbEyXs)
- [PadConnect releases](https://github.com/PadConnectApp/PadConnect/releases)
- [PadConnectReceiver repo](https://github.com/PadConnectApp/PadConnectReceiver)
- [License (GPL-3.0)](https://github.com/PadConnectApp/PadConnect/blob/master/LICENSE)