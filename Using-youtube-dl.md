## Introduction

This article covers how to use **yt-dlp** to download online videos.

`yt-dlp` is a feature-rich command-line video downloader and the currently maintained successor to the now-deprecated `youtube-dl`. It offers significantly faster download speeds, better format selection, and frequent updates to maintain compatibility with shifting website architectures.

* [[yt-dlp on GitHub|[https://github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)]]
* [[FFmpeg (Required for Merging)|[https://ffmpeg.org/](https://ffmpeg.org/)]]

> [!IMPORTANT]
> **FFmpeg Requirement:** For `yt-dlp` to merge high-quality video and audio into a single file (like an MP4), **FFmpeg** must be installed on the system.

---

## Installation

### Windows
The easiest way to install and maintain `yt-dlp` is via **Winget** (Windows Package Manager) or **Chocolatey**.

* **Winget:** `winget install yt-dlp`
* **Chocolatey:** `choco install yt-dlp`

### macOS
Use **Homebrew** to install `yt-dlp` and the necessary `ffmpeg` dependency:

```bash
brew install yt-dlp ffmpeg
```

---

## Basic Procedure

### Windows (PowerShell)
1. Launch **Windows PowerShell**.
2. Navigate to your target directory or use the absolute path in the command.
3. Copy and paste the following command, replacing `[URL]` with the video link:

```powershell
yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best" -o "D:\Users\Tech\Documents\yt-dlp\%(title)s.%(ext)s" "[URL]"
```

### macOS (Terminal/zsh)
1. Launch **Terminal**.
2. Use the following command. Note that macOS uses `~/` as a shortcut for the current user's home directory.
3. **Note:** Always wrap the URL in double quotes to prevent the shell from misinterpreting special characters like `?` or `&`.

```bash
yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best" -o "~/Documents/yt-dlp/%(title)s.%(ext)s" "[URL]"
```

To download only part of a video, add the `--download-sections` argument. For example, to download only the first 20 seconds, run

```bash
yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best" -o "~/Documents/yt-dlp/%(title)s.%(ext)s" "[URL]" --download-sections '*0-20'
```

---

## Command Breakdown

* `-f "..."`: This "format" flag instructs the program to find the best quality MP4 video and best M4A audio and merge them. If those aren't available, it falls back to the best available single-file MP4.
* `-o`: Defines the "output" path and filename.
    * `%(title)s`: Automatically names the file based on the video title.
    * `%(ext)s`: Automatically applies the correct file extension.
* `"[URL]"`: The direct link to the video (YouTube, Vimeo, etc.).

## Common Troubleshooting

| Issue | Solution |
| :--- | :--- |
| "FFmpeg not found" | Ensure FFmpeg is installed and added to your system PATH. On macOS, `brew install ffmpeg` handles this automatically. |
| Command not found | Restart your Terminal or PowerShell session after installation to refresh the environment variables. |
| Slow download speeds | Ensure you are using `yt-dlp` and not the older `youtube-dl`. `yt-dlp` includes fixes for the bandwidth throttling implemented by some video hosting sites. |
| "Unable to extract" errors | Run `yt-dlp -U` to update the program to the latest version, as site architectures change frequently. |