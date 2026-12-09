![Apps-reForged](Apps-reForged.png)

# transcriptForged

A simple, reliable Python script to download English transcripts from YouTube playlists or single videos and save them as clean, paragraph-grouped Markdown files.

## Overview

YouTube aggressively blocks repeated caption requests, even from residential IPs. transcriptForged bypasses these IP blocks using Webshare rotating residential proxies—the method recommended to reliably pull transcripts at scale.

The application groups standard caption lines into readable paragraphs instead of outputting massive blocks of unformatted text or hard-to-read one-liners. It automatically flags transcripts with overly long, unbroken sections (often found in Q&A or monologue videos) so you can review them. Be aware that the final transcript will only be as good as the original automated YouTube transcript.

## Features

- **Playlist or Single-Video Fetching:** Operate in batch on a full playlist, or pinpoint one video with the `--single` flag.
- **Readable Markdown Output:** Each transcript is saved as a Markdown file with the video title, a watch link, and caption text grouped into paragraphs based on punctuation, common spoken fillers, or a 400-character soft wrap.
- **Run-on Detection & Report:** Automatically flags generated Markdown files that contain very long, unbroken paragraphs (defaults to 1,200 characters) and prints a report at the end of the run.
- **Transient Error Resilience:** Automatically retries on proxy issues or IP blocks (up to two retries, with a 120-second initial pause that increases on later attempts) so a temporary block is less likely to stop the whole job.
- **Smart Pacing & Skipping:** Introduces a configurable delay between pulls (15, 30, 60, 90, or 120 seconds; default 30) and skips existing files so already-downloaded transcripts are not overwritten.
- **Missing Caption Placeholders:** If captions are unavailable, disabled, or a fetch fails after retries, the script still writes a placeholder Markdown file noting the problem so the gap is visible in your output folder.
- **Safe Credential Handling:** Prompts for Webshare credentials once and saves them locally in `transcriptForged.conf` so you are not hardcoding secrets. That config file is gitignored.
- **Continuous Workflow:** After each playlist or video, the script asks if you want to process another URL in the same mode without restarting.
- **Project Virtualenv Awareness:** If a `.venv` folder exists next to the script, transcriptForged re-launches itself with that interpreter so the installed dependencies are used automatically.

## Requirements

- Python 3.9+
- **[youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api)** (1.2.4 or later): Required for accessing YouTube's closed captioning API, including Webshare proxy support.
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** (2026.8.19 or later): Required to extract video IDs and titles from playlists or single-video URLs.
- **Webshare Proxy Account:** A free-tier or paid [Webshare](https://www.webshare.io/) account with **Rotating Residential** proxies. Datacenter or static proxies will be blocked by YouTube. The script requests US exit IPs.

## Installation

1. **Download** the script to your local machine. You can clone the repository or download the latest release:

   ```
   git clone https://github.com/oldmanumby/transcriptForged.git
   cd transcriptForged
   ```

2. **Make it executable** (macOS/Linux only):

   ```
   chmod +x transcriptForged.py
   ```

3. **Create a virtual environment and install dependencies**:

   **macOS / Linux:**

   ```
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

   **Windows:**

   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

## Configuration

When you first run transcriptForged, you'll be prompted to configure your proxy settings. You must set up a Webshare Rotating Residential proxy before proceeding:

1. Go to [https://www.webshare.io/](https://www.webshare.io/) and sign up (the free trial provides enough data for testing).
2. Select **Rotating Residential** proxies (datacenter/static proxies will be blocked by YouTube).
3. From your Webshare dashboard, locate your **Proxy Username** and **Proxy Password**.

When prompted by the script, enter these credentials. They are saved to `transcriptForged.conf` in the same directory as the script for future use. Do not commit that file; it contains secrets and is listed in `.gitignore`.

## Usage

The script processes each video, fetches the English transcript through Webshare, and saves a Markdown file in the `transcripts/` folder (created automatically). Playlist exports are numbered (`01 - Video Title.md`). In `--single` mode, files are named from the video title alone (`Video Title.md`). Titles are sanitized for the filesystem and truncated to 200 characters.

### Running the Script

**macOS / Linux:**

```
./transcriptForged.py
# or
python3 transcriptForged.py
```

**Windows:**

```
python transcriptForged.py
```

**Playlist Mode (default):** Fetch an entire playlist at once:

```
python3 transcriptForged.py
```

**Single Video Mode:** Fetch one video at a time using the `--single` flag:

```
python3 transcriptForged.py --single
```

### Example Workflow

1. Run the script and enter your Webshare credentials if this is the first run.
2. Select your delay pacing (for example, 30 seconds).
3. Paste the URL of your playlist or video.
4. Let the application run. It will pause between videos to reduce rate-limiting, and it will skip any output files that already exist.
5. Check the `transcripts/` folder to verify the results.
6. Review the Run-on Report at the end of the script and manually break up any long paragraphs if needed.
7. Choose whether to process another URL before quitting.

### Sample Prompts

```
YouTube Transcript Downloader with Run-on Report

Webshare credentials required. You can get these at https://www.webshare.io/
Webshare username:
> my_username

Webshare password:
> my_password

Credentials saved to transcriptForged.conf for future use.

Choose delay between videos (seconds):
  1) 15
  2) 30 (default)
  3) 60
  4) 90
  5) 120
Enter number (1–5) or press Enter for 30:
> 2
Using 30-second delay between videos.

Enter playlist URL (or Enter to quit):
> https://www.youtube.com/playlist?list=YOUR_PLAYLIST_ID

Fetching playlist...
Found 12 video(s).

[1/12] Processing: Example Episode Title
   ✅ Saved: 01 - Example Episode Title.md
   Pausing 30 seconds before next video...

Process another? (y/n):
> n

✅ No run-on transcripts detected.
============================================================
```

## Advanced Features

- **`--single` mode:** Prompts for a video URL instead of a playlist URL and writes unnumbered filenames. `yt-dlp` is still used to resolve the title and ID, so standard `youtube.com/watch?v=` links work.
- **US exit IPs:** Webshare requests are filtered to US locations (`filter_ip_locations=["us"]`).
- **Paragraph grouping:** Caption lines are joined until a sentence-ending mark (`. ! ? " ” : ; — …`), a trailing filler word (`um`, `uh`, `so`, `well`, `but`, `and`, `then`, `okay`, `alright`), or a 400-character count is reached.
- **Run-on threshold:** Change `RUN_ON_THRESHOLD = 1200` near the top of `transcriptForged.py` to make detection more or less sensitive.
- **Existing files are kept:** If the destination Markdown file already exists, that video is skipped. Delete or rename the file if you need to fetch it again.
- **Automatic `.venv` handoff:** When `.venv/bin/python` exists beside the script, a bare `python3 transcriptForged.py` relaunches inside that environment.

## Troubleshooting

- **Error: Max retries exceeded:** Your current proxy IP was likely blocked by YouTube. Confirm you are using Rotating Residential proxies in Webshare, not static or datacenter ones, and try a longer delay.
- **No captions available:** The video might not have an English track, or captions may be disabled. The script writes a placeholder file noting this.
- **File has very long paragraphs:** Auto-captions may contain typos, filler words, or lack punctuation. Adjust `RUN_ON_THRESHOLD` or break the paragraphs by hand.
- **Missing dependencies / import errors:** Create and activate the project `.venv`, then run `pip install -r requirements.txt`. If a `.venv` already exists, the script will try to use it automatically.
- **Credentials required to proceed:** Both a Webshare username and password must be entered on first run (or already present in `transcriptForged.conf`).
- **Invalid delay choice:** Non-numeric input falls back to a 30-second delay.

## Sibling Tools

**[transcriptForged](https://github.com/oldmanumby/transcriptForged)** grabs YouTube's existing captions. It does not download audio and does not use a model.

- **Fast:** A long playlist finishes in seconds.
- **Light:** No audio download, no model, and a small install.
- **Any machine:** Runs on any computer with Python.

**[captureForged](https://github.com/oldmanumby/captureForged)** downloads the audio and transcribes it locally with Whisper through `mlx-audio`.

- **More accurate:** Transcripts come out with cleaner punctuation.
- **No captions needed:** Works on videos that have no captions.
- **Fully local:** Transcription runs on your own Apple Silicon Mac.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

You are free to use, modify, and distribute this software, provided that you:

- Disclose the source code of any modifications you make.
- License your modified versions under the same GPL-3.0 license.
- Preserve the original copyright notices and disclaimers.

See the [LICENSE](LICENSE.md) file for the complete text of the GPL-3.0 license.
