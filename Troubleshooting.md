# Troubleshooting
 
## Controller doesn't appear in PC
 
- Confirm **PadConnectReceiver** is running before you try to connect from your phone.
- Open **"Set up USB game controllers"** in Windows to check whether a virtual Xbox 360 controller is listed.
## Phone can't connect to the receiver
 
- Make sure both the phone and PC are on the **same local Wi-Fi network** (not different networks, guest networks, or a network with client isolation enabled -- client isolation blocks device-to-device traffic and will prevent connection).
- Check your **Windows Firewall** -- it may need to allow inbound UDP traffic on the port PadConnectReceiver listens on.
- Confirm you're running **compatible versions** of PadConnect and PadConnectReceiver -- see [Version Compatibility](Version-Compatibility). Newer receiver releases can require a minimum PadConnect version.
## Input feels laggy or unresponsive
 
- Since input is streamed over **UDP** on local Wi-Fi, congestion or a weak Wi-Fi signal on either device can cause noticeable input lag. Try moving closer to your router/access point, or using a 5GHz network if available.
- Close other bandwidth-heavy apps/downloads on the same network while playing.
## Game doesn't recognize the controller
 
- Some games require the controller to be connected *before* the game is launched. Start PadConnectReceiver and connect your phone first, then launch the game.
- Confirm the game supports Xbox 360-style controllers -- DualShock4 emulation is not yet fully supported (see [Roadmap](https://github.com/PadConnectApp/PadConnect#roadmap)).
## Receiver crashes or behaves unexpectedly on unusual input
 
- This can happen with malformed or unexpected UDP packets reaching the receiver. If you can reproduce it reliably, please report it -- see [Security Policy](https://github.com/PadConnectApp/PadConnect/blob/master/SECURITY.md) for how to report anything that looks like a parsing/crash vulnerability, or open a regular GitHub issue for a plain reliability bug.
## Still stuck?
 
- Check the [PadConnect issues](https://github.com/PadConnectApp/PadConnect/issues) and [PadConnectReceiver issues](https://github.com/PadConnectApp/PadConnectReceiver/issues) pages for similar reports.
- Ask on the [Discord server](https://discord.gg/BrMAZbEyXs).
- Open a new issue with your Android version, phone model, PadConnect version, and PadConnectReceiver version.
## Related Pages
 
- [Getting Started](https://github.com/PadConnectApp/PadConnect#getting-started)
- [Version Compatibility](Version-Compatibility)
- [FAQ](FAQ)
 