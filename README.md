# Downloadify Pro by BlogifyWeb

Downloadify Pro is a download manager for macOS. It brings web downloads, large files, and torrents into one queue. You can choose where files are saved, see which network is carrying a transfer, and use Wi-Fi and Ethernet together for compatible downloads.

[Download for macOS — Apple Silicon](https://github.com/himanshu1056/Downloadify-Pro-by-Blogifyweb/releases)

## Getting started

1. Open **Releases** and download `downloadify-pro-1.1.0-arm64.dmg` from **Assets**.
2. Open the disk image and drag **Downloadify Pro** into **Applications**.
3. Open the app, paste a direct download URL, and choose where to save the file. To queue several files, open **Batch Downloads** and paste one URL per line.

The v1.1.0 installer is a preview build for Apple Silicon Macs. It is unsigned and has not been notarized by Apple.

## How it works

- **Multi-network downloads.** When Wi-Fi and Ethernet are both connected and the server supports partial downloads, the app can request different parts of the same file over each connection and assemble them into one file. You can also use a single connection.
- **Network speed test.** Open **Speed Test** in the app to check one connection or compare both.
- **Batch downloads.** Add up to 30 direct URLs at once. The app skips duplicate URLs already in the queue or download history.
- **Smart Folders.** Set rules to save files such as installers, videos, and archives into different folders.
- **File verification.** Compare a completed file's SHA-256 checksum with the checksum provided by its publisher.
- **Chrome integration.** With the companion extension installed and download capture enabled, eligible Chrome downloads can be sent to the Mac app. You can also send an individual link using the right-click menu.

## Support and credits

Maintained by **Himanshu Verma** at **BlogifyWeb**. For support, email **Contact@blogifyweb.com** or follow [Himanshu Creates on Telegram](https://t.me/himanshucreates/).

Downloadify Pro is based on [Plexo by Anmol Kapil](https://github.com/anmolkapil/plexo), an MIT-licensed project.

# Install Downloadify Pro on macOS

## 1. Install the Chrome extension

1. Open the [Download with Downloadify Pro listing on the Chrome Web Store](https://chromewebstore.google.com/detail/download-with-downloadify/dgkheejppoblakagdpbkhlgpcbckbjgm?hl=en-US).
2. Click **Add to Chrome** and confirm.
3. Open the extension from Chrome’s **Extensions** menu and make sure **Capture downloads** is **ON**.

## 2. Install the desktop app

1. Download the macOS `.dmg` from the [official Downloadify Pro website](https://blogifyweb.com/downloadify-pro).
2. Double-click the `.dmg` in Finder.
3. Drag **Downloadify Pro** into **Applications**.
4. Open **Downloadify Pro** from **Applications** and leave it running in the background.

## 3. Start a download

Click a download link in Chrome. Supported downloads appear automatically in Downloadify Pro. Click **Download** in the app to start the transfer. If the app is closed or can’t handle the link, Chrome handles the download.

## Troubleshooting on macOS

### “Apple could not verify” or “the developer cannot be verified”

If you downloaded the app from the official website and trust the copy you installed:

1. Try opening **Downloadify Pro** once from **Applications**, then dismiss the warning.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** for Downloadify Pro, then confirm. macOS may ask you to authenticate.

[Apple’s Open Anyway instructions](https://support.apple.com/en-us/102445)

### “Downloadify Pro is damaged and can’t be opened”

First, download a fresh copy from the official website and reinstall it. If the **DMG itself** won’t open, download it again. The steps below apply to the app after it has been copied to **Applications**.

If the warning persists and you’ve verified the fresh DMG against the publisher’s SHA-256 checksum for that exact release, you can remove the quarantine flag from the installed app:

1. Quit **Downloadify Pro** if it’s running.
2. Open **Terminal** from **Applications → Utilities**.
3. Paste this command and press **Return**:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Downloadify Pro.app"
   ```

4. Reopen **Downloadify Pro** from **Applications**.

This command removes the quarantine flag for this app. It does not repair a corrupt file. If no checksum is available, the checksum doesn’t match, or macOS says the app **will damage your computer**, stop and contact the developer.
