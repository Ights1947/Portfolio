PowerShell Media Extractor (Windows 11)
A Windows Forms GUI written in PowerShell. Paste one or more URLs (one per line), choose an output folder, and extract:
Video: best available format, merged to MP4 where supported
Audio: MP3 (high quality)
Requirements
Windows 11
Windows PowerShell 5.1 or PowerShell 7
Internet connection
yt-dlp and FFmpeg
Run
Extract the ZIP to a normal folder, for example `C:\\Tools\\PowerShell\_Media\_Extractor`.
Right-click `MediaExtractor.ps1` and choose Run with PowerShell, or open PowerShell in the folder and run:
```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\\MediaExtractor.ps1
   ```
If using PowerShell 7:
```powershell
   pwsh.exe -NoProfile -File .\\MediaExtractor.ps1
   ```
Click Install / Update Tools. The app downloads the official yt-dlp Windows executable and attempts to install FFmpeg using Windows Package Manager (`winget`).
If FFmpeg is not detected after installation, close and reopen the application. Alternatively install FFmpeg from https://ffmpeg.org/download.html and add its `bin` folder to PATH.
Paste URLs, one per line, choose a save folder, and click START EXTRACTION.
Output
Files are saved using the media title and source ID, for example:
`Example Video \[abc123].mp4`
`Example Video \[abc123].mp3`
Notes
This app uses yt-dlp and FFmpeg; it does not host or proxy media.
Some websites may not be supported. Availability depends on the source, your account/access rights, and the site's current behavior.
Use only content you own or have permission to download, and follow the website's terms and applicable law.
The app does not bypass DRM, paywalls, private-content restrictions, or other access controls.
The current build processes URLs individually (`--no-playlist`) to avoid unintentionally downloading entire playlists.
If a site requires sign-in, do not paste passwords into this app. Use only lawful, authorized access methods.
Troubleshooting
yt-dlp missing: Click Install / Update Tools, or download `yt-dlp.exe` from https://github.com/yt-dlp/yt-dlp/releases and place it in the `tools` folder.
FFmpeg missing: Install FFmpeg and ensure `ffmpeg.exe` is available on PATH. Restart the app after changing PATH.
Unsupported URL / extraction error: Update yt-dlp and try again. The website may have changed or may not be supported.
No MP4 output: Some sources provide formats that need remuxing or do not offer MP4-compatible streams; inspect the activity log.
Files
`MediaExtractor.ps1` — application source
`README.md` — setup and usage
`tools/` — place local command-line tools here if preferred
