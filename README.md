# Eaglio

Stream PC audio to WiiM, VLC, or any player that accepts a radio URL.

Eaglio listens to what is playing on your Windows PC, turns it into MP3, and serves it on your home Wi-Fi:

`http://YOUR-PC-IP:8080/stream.mp3`

Copy that link and paste it into WiiM Home or VLC. The phone or speaker must be on the same Wi-Fi as the PC.

This build is portable: one file, `Eaglio.exe`. Download it and double-click it. There is nothing to install, and nothing is added to Windows "Installed apps". You do not install .NET. The file is large (about 70 MB) because the .NET runtime is inside it. To remove Eaglio, close it and delete the file.

<img width="521" height="567" alt="eaglio1" src="https://github.com/user-attachments/assets/dde97e05-6929-480e-b077-85157ca810a5" />

## Requirements

- Windows 10 version 2004 (May 2020) or later, or Windows 11
- 64-bit Windows
- A PC and a player on the same home Wi-Fi

Windows 7 and early Windows 10 will not run this program. There is no Mac or Linux version.

## How to start

1. Download `Eaglio.exe`.
2. Run it. Windows SmartScreen may say the publisher is unknown. That is normal for a small unsigned app. Choose **More info**, then **Run anyway**, if you trust the download.
3. Click **Step 1: Allow** and choose **Yes** when Windows asks about the firewall.
4. Click **PLAY**.
5. Click **COPY LINK** (or click the URL).
6. Paste the link in WiiM Home, VLC, or another player as a radio or stream URL.

If you move `Eaglio.exe` to another folder, run **Step 1** again. Windows ties the firewall rule to the file path.

You can mute the PC speakers. The stream on the player keeps playing. Set the volume on the WiiM or in VLC.

## Good for

Music, podcasts, internet radio, and background audio from the PC.

## Not for games or video

Expect about **2–4 seconds** of delay. Most of that delay is the player's buffer, not something this app can remove.

Game audio will not stay in sync with the picture. A film or YouTube video will not stay in sync if you watch the picture on the PC and listen on WiiM. Use the TV, a soundbar, HDMI, or headphones for that.

## Volume

The stream can sound quieter than a normal internet radio station. Stations are often processed to be loud. Eaglio sends the level coming from the PC. Turn it up on the WiiM, in the player, or on the PC.

## Network

The stream has no password and is not encrypted. Anyone on your home network who has the link can listen while **PLAY** is on.

Do not forward port 8080 on your router. Do not use this on a public hotspot. A neighbor on a different internet connection cannot open your local address.

## Support

https://paypal.me/rozwoj
