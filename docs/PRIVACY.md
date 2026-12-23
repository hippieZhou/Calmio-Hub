# Privacy Policy for Calmio

<p align="center">
  <a href="./PRIVACY.zh-CN.md">简体中文</a> | <strong>English</strong>
</p>

**Effective Date:** December 23, 2026  
**Application:** Calmio (轻静)  
**Publisher:** hippieZhou

---

## 1. Overview

Your privacy matters. **Calmio** is a local-first Windows white-noise and ambient soundscape application designed to work offline without user accounts, advertisements, behavioral tracking, or third-party analytics.

This Privacy Policy explains what information Calmio accesses, how local data is handled on your device, and when limited network requests occur.

---

## 2. Personal Data We Collect

**Calmio does not collect, store on external servers, sell, rent, or share any personal information.**

Specifically, Calmio does **not** collect:
- Name, email address, phone number, or account credentials (no sign-in is required);
- Device identifiers, IP address logs, or precise/approximate location data;
- Usage telemetry, behavioral analytics, or advertising identifiers;
- Audio recordings (Calmio never accesses your microphone or camera).

---

## 3. Data Stored Locally on Your Device

To provide core functionality, Calmio stores the following non-personal application data **strictly on your local Windows device** within the application's standard local data folder:

- **Preferences & Settings**: Selected theme (Light/Dark/System), display language, power keep-awake preference, always-on-top state, tray icon preference, and visual effect style choices.
- **Custom Soundscapes & Playback History**: Your saved multi-track mixes and recent playback history stored in a local SQLite database.
- **Wallpaper Cache**: If you use the *Bing Daily* visual background, the downloaded wallpaper image is cached locally for faster loading.
- **Diagnostic Logs**: Local application error/diagnostic logs (via Serilog) stored on your device to help troubleshoot issues if you choose to share them voluntarily. Logs are never uploaded automatically.

---

## 4. Device Capabilities & User-Initiated Access

Calmio only accesses system capabilities when needed for the features you actively use:

- **Clipboard Access**: Only accessed when you explicitly copy a Soundscape Postcard image/link, click paste, or open the *Import Soundscape Postcard* dialog (to check if a `calmio://` recipe link is ready to import). Clipboard contents are processed strictly in memory on your device and are never transmitted externally.
- **Local File Access**: Only accessed when you explicitly select or drop an image file to import a Soundscape Postcard, or choose a destination via the Windows Save dialog to export a PNG postcard.
- **Custom Protocol (`calmio://`)**: Allows opening shared Soundscape Postcard recipe links directly in Calmio. Recipe links contain only soundscape configuration metadata (title, optional note/signature you entered, background ID, and track volumes).
- **Audio Output & Power Management**: Plays local audio through Windows WASAPI and, if enabled by you in Settings, temporarily prevents system sleep or screen timeout while audio is actively playing.
- **Run at Startup**: Optional Windows Startup Task that remains disabled unless explicitly enabled by you in Settings.

---

## 5. Network Requests & Third-Party Services

Calmio operates offline by default. Limited network connections occur only in the following user-initiated or optional cases:

- **Bing Daily Wallpaper**: Only when you select the *Bing Daily* visual background, Calmio makes a read-only HTTPS request to Microsoft Bing's public daily image service to fetch the daily wallpaper. Calmio does not attach any personal identifiers to this request. Microsoft's handling of standard HTTP requests is governed by the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
- **External Links**: If you click *Rate & review* or *File a bug / Feedback* in Settings, Windows opens the Microsoft Store or our public GitHub repository (`Calmio-Hub`) in your default browser or Store app.

---

## 6. Children's Privacy

Calmio is suitable for general audiences and does not knowingly collect any personal information from children or adults.

---

## 7. Your Control & Data Deletion

Because all data is stored locally on your device, you remain in full control at all times:
- You can rename or delete custom soundscapes directly inside the app;
- You can inspect or delete local log files at any time via **Settings → Logs → Open Logs**;
- Uninstalling Calmio through Windows removes the application and its packaged local application data.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy if future versions of Calmio introduce new features that change how data is handled. Any updates will be published on this page with an updated effective date.

---

## 9. Contact Us

If you have any questions or concerns about this Privacy Policy, please reach out through our official feedback repository:

- **GitHub Issues**: [https://github.com/hippieZhou/Calmio-Hub/issues](https://github.com/hippieZhou/Calmio-Hub/issues)
- **GitHub Discussions**: [https://github.com/hippieZhou/Calmio-Hub/discussions](https://github.com/hippieZhou/Calmio-Hub/discussions)
