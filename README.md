# MKC+

Use one mouse and keyboard across your Windows PCs, Macs, Linux machines and Android devices on your local network, and copy & paste between them. Free beta, unlimited devices.

- Control any device from any device
- Arrange devices to match your desk
- Unlimited devices
- Copy & paste text, media, files, complex data
- One-click pairing
- Automatic reconnection, any kind of local network

## Download

Get MKC+ from [mkcplus.com](https://mkcplus.com) for Windows, Windows ARM, macOS (Apple silicon and Intel), Linux (.deb, .rpm or AppImage), Android (Android 10 or later, on Google Play or as an APK) and Android TV.

This repository holds the installers, the Android app (`MKC+.apk`), the update files, which the app verifies by signature before installing, the apt and dnf repositories that update MKC+ on Linux, and the Claude Code plugins. Each [release](https://github.com/arxidaki/mkcplus-releases/releases) says what it changed. MKC+ is not open source: its source lives in a private repository.

## Agents

Add MKC+ to Claude Code, Codex, Copilot and other AI agents, so they can see and use the devices of your MKC+ group: their screens, pointer, keyboard, clipboard and files. The engine of the installed app is the MCP server (`mkcplusd mcp`, over stdio), so there is nothing else to install. The [Agents page](https://mkcplus.com/agents.html) gives the line for each agent.

Agents are off on every device until you turn them on there: open the Agents panel with the Agents button in MKC+'s window, and turn on "Let agents use this device".

Add MKC+ to your AI agent on the device the agent runs on, with MKC+ installed there. The first time the agent uses MKC+, the MKC+ window on that device asks you to allow it. Each device then asks before the agent first uses it, and, where the device can tell which app is in front, before it first uses each app there.

MKC+ sends nothing about agents anywhere: there is no account, relay or telemetry, and each device keeps its own record of what agents did there. What an agent sees, it sends to its own service, as with anything else you show it.

On Android, agents can see and use a phone or tablet that has MKC+ from mkcplus.com. The Google Play version has no support for agents.

### Claude Code

This repository is also a Claude Code plugin marketplace. On a Mac, run in a terminal:

    claude plugin marketplace add arxidaki/mkcplus-releases
    claude plugin install mkcplus-macos@mkcplus

On Windows the plugin is `mkcplus-windows` (run the lines in Command Prompt), and on Linux `mkcplus-linux`, for the .deb and .rpm.

## Questions

**What is MKC+?**
MKC+ is a free beta app for using one mouse and keyboard across your Windows PCs, Macs, Linux machines and Android phones, tablets and TVs on the same local network. Move the pointer past the edge of one screen and it appears on the next device, and the keyboard follows it. No device is the server: the mouse and keyboard of any PC or Mac can control any other device. An Android phone or tablet can control the others too: double-tap a device in its MKC+ window to open the Remote, a trackpad with a keyboard, and a mouse and keyboard connected to a tablet cross to the next screen as a computer's do. An Android TV is controlled only.

**Is it free?**
Yes. MKC+ is a free beta: there is no paid version and no charge per device. It is not open source, and as a beta it comes as-is, without warranty.

**Which systems does it work on?**
Windows PCs (Intel or AMD, and ARM), Macs (Apple silicon and Intel) with macOS 13 or later, Linux PCs on Wayland (Ubuntu 22.04, Debian 12, Fedora 36 or newer), and Android phones, tablets and TVs (Android TV and Google TV) with Android 10 or later. Typing on an Android device from your keyboard needs Android 13 or later. It does not run on a Linux desktop using X11.

**Do I need an account or an internet connection?**
No. MKC+ has no account, and nothing you type, copy or move goes through a server: your devices talk directly to each other on your local network. The internet is used only to download updates, which install automatically (on Android, Google Play installs them, or Android asks you to confirm), and to send feedback when you choose to.

**Is the connection encrypted?**
Yes. You pair two devices by comparing a six-digit code on both screens. After that, the keystrokes, pointer movement, clipboard and files they send each other are encrypted and authenticated. MKC+ is a beta and has not had an independent security audit.

**How do I set it up?**
Install MKC+ on each device and open it. On a Mac, grant Input Monitoring and Accessibility (Device Control and Data Access on macOS 27 and later) when the window asks. On Android, turn on Accessibility for MKC+: its Permissions window shows the steps. On Linux, allow the two requests your desktop shows the first time: one to share the pointer and keyboard, one to let this machine be controlled. With both devices on the same network, the new device appears in the MKC+ window of the other one: press Pair there, then on the new device check that both screens show the same six-digit code and press Accept. Then drag the devices in the window so they match how they sit on your desk.

**Does it work over Wi-Fi?**
MKC+ works over Wi-Fi, Ethernet, a phone's USB tethering, or several at once. It tests every connection all the time, uses the best one, and switches by itself if one drops. Your devices need to be on the same local network. MKC+ never uses mobile data.

**Which ports does MKC+ use?**
UDP ports 47653 and 47654 and TCP port 47654, on your local network only. If a firewall blocks them, the MKC+ window says which device to fix.

**Can I copy and paste between Windows, Mac and Android?**
Yes. Copy on one device, move the pointer to another device, and paste. Between PCs and Macs, text, formatted text, images and PDFs cross, and so do files and folders, which you can also drag across. With an Android phone, tablet or TV, text and images cross both ways. To send files from it, share them to MKC+ and paste on a PC or Mac. A file copied on a PC or Mac shows on it in a notification with Save to Downloads. File copy is the newest part and still has limits in the beta.

**What if the pointer gets stuck on another device?**
Press Ctrl+Alt+Shift+Esc on the keyboard you are using (Command+Option+Shift+Esc on a Mac), and the pointer and keyboard come straight back to that device.

**Why do Windows, macOS and Android show a warning when I install it?**
The MKC+ installers are not signed with a commercial certificate, so Windows SmartScreen warns once (More info, then Run anyway), and on a Mac you approve the installer once under System Settings, Privacy & Security, Open Anyway. On Android, MKC+ from Google Play installs like any other app. The APK file from mkcplus.com, for a device without Google Play, makes Android ask you to allow installing from your browser or file app, and Google Play Protect may warn about an app it does not know. MKC+ needs Android's Accessibility permission to move the pointer and type, and its Permissions window shows the steps; if you installed the APK on Android 13 or later, you first allow restricted settings for MKC+. On Linux there is no warning: the .deb and the .rpm install as any package does, and an AppImage only has to be marked executable before it runs. This is expected during the beta. Download MKC+ only from mkcplus.com or Google Play. After that it stays up to date: Google Play updates the copy from Play, and every other copy updates itself and checks each update against its own signing key.

**What if my antivirus says MKC+ is a threat?**
If you downloaded MKC+ from mkcplus.com, it is most likely a false alarm. MKC+ reads your keyboard and mouse and controls other devices, and its Windows programs are not signed with a commercial certificate, so an antivirus such as Microsoft Defender can mistake a new version for a threat. Update your antivirus, then download MKC+ again and install it. If the warning comes back, keep your antivirus on and write to support@mkcplus.com with the name of the file it removed.

**Does it collect any data?**
MKC+ does not track you. No accounts, no IDs, no telemetry, no history. That's why your feedback is so precious and we'd love to hear from you.
