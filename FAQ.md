# Frequently Asked Questions
 
### Does PadConnect need an internet connection?
 
No. PadConnect works entirely over your **local Wi-Fi network** -- no internet access is required for core functionality.
 
### Does PadConnect work on iOS?
 
No, PadConnect is an Android app (requires **Android 10+**). There's no mention of an iOS client.
 
### Does the receiver work on macOS or Linux?
 
Yes, but only Linux and windows supported for now.
 
### Do I need both apps?
 
Yes. **PadConnect** (Android) is the client, and **[PadConnectReceiver](https://github.com/PadConnectApp/PadConnectReceiver)** (PC) is the server that actually creates the virtual controller. Neither is useful without the other.
 
### Why UDP instead of Bluetooth?
 
The current implementation streams input over UDP on local Wi-Fi for low latency. **BLE HID** (which would remove the need for a separate receiver app entirely) is on the [Roadmap](https://github.com/PadConnectApp/PadConnect#roadmap) but not yet implemented.
 
### Can I use multiple phones as multiple controllers?
 
Not yet -- **multiple controller support** is on the [Roadmap](https://github.com/PadConnectApp/PadConnect#roadmap).
 
### Does it support DualShock4?
 
DualShock4 emulation is marked as **"soon"** -- Xbox 360 controller emulation is the currently working mode.
 
### Is my input data encrypted?
 
No -- the UDP stream has no built-in encryption or authentication. See the [Security Policy](https://github.com/PadConnectApp/PadConnect/blob/master/SECURITY.md) for details and guidance on safe usage.
 
### Where do I report bugs or request features?
 
Open an issue on the relevant repo ([PadConnect issues](https://github.com/PadConnectApp/PadConnect/issues) or [PadConnectReceiver issues](https://github.com/PadConnect/PadConnectReceiver/issues)), or ask on [Discord](https://discord.gg/BrMAZbEyXs).
 
### What license is this under?
 
Both PadConnect and PadConnectReceiver are licensed under **GPL-3.0-only**.
 
## Related Pages
 
- [Troubleshooting](Troubleshooting)
- [Roadmap](https://github.com/PadConnectApp/PadConnect#roadmap)
- [Features](https://github.com/PadConnectApp/PadConnect#features)