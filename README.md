# RSS Digest — Daily Industry Email Digest

Monitors RSS/Atom feeds, filters articles by keyword, groups them by category, and sends a styled HTML digest via Gmail every day.

---

## Features

- Fetches any number of RSS/Atom feeds configured in `config.json`
- Filters articles by keyword (whole-word, case-insensitive)
- Groups results by category with a per-category article cap
- Sends a responsive HTML email via the Gmail API (OAuth 2.0)
- `--dry-run` mode saves the digest as a local HTML file without sending
- Scheduleable with **cron** (Linux/macOS) or **Task Scheduler** (Windows)

---

## Project Structure

```
rss-digest-1/
├── rss_digest.py        # Entry point
├── feed_fetcher.py      # Feed fetching, keyword filtering, grouping
├── html_builder.py      # HTML email renderer
├── gmail_sender.py      # Gmail API authentication and sending
├── config.json          # All user-configurable settings
├── requirements.txt     # Python dependencies
├── credentials.json     # (you provide) Google OAuth client secret
└── token.json           # (auto-created) saved OAuth token
```

---

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

Requires **Python 3.10+**.

### 2. Configure `config.json`

| Field | Description |
|---|---|
| `feeds` | List of `{ "url": "...", "category": "..." }` objects |
| `keywords` | Articles must match at least one keyword to be included |
| `recipients` | List of destination email addresses |
| `sender_email` | Your Gmail address (must match the OAuth account) |
| `digest_subject` | Email subject; `{date}` is replaced with today's date |
| `max_articles_per_category` | Cap per category (default: 5) |
| `lookback_hours` | Only include articles published within this window (default: 24) |
| `gmail_credentials_file` | Path to your Google OAuth client secret JSON |
| `gmail_token_file` | Path where the saved token will be stored |

### 3. Set up Gmail API credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a project → **APIs & Services** → **Enable APIs** → enable **Gmail API**.
3. Go to **Credentials** → **Create Credentials** → **OAuth client ID**.
   - Application type: **Desktop app**
4. Download the JSON file and save it as `credentials.json` in this folder.
5. Add your Gmail address as a **Test user** under **OAuth consent screen** (while the app is in testing mode).

### 4. First run — authorize Gmail

```bash
python rss_digest.py --dry-run
```

A browser window will open asking you to log in and grant permission. This only happens once; the token is saved to `token.json` for all future runs.

---

## Usage

```bash
# Send the digest
python rss_digest.py

# Preview locally without sending
python rss_digest.py --dry-run --output preview.html

# Use a custom config file
python rss_digest.py --config /path/to/my_config.json

# Verbose logging
python rss_digest.py --log-level DEBUG
```

---

## Scheduling

### Linux / macOS — cron

Run every day at 7:00 AM:

```cron
0 7 * * * cd /path/to/rss-digest-1 && /usr/bin/python3 rss_digest.py >> logs/digest.log 2>&1
```

Edit with `crontab -e`.

### Windows — Task Scheduler

1. Open **Task Scheduler** → **Create Basic Task**.
2. Set trigger: **Daily** at your preferred time.
3. Action: **Start a program**
   - Program: `C:\Python311\python.exe` (adjust to your Python path)
   - Arguments: `rss_digest.py`
   - Start in: `C:\path\to\rss-digest-1`
4. Save. The task runs silently in the background.

Alternatively, use the included helper (run once to register):

```powershell
$action  = New-ScheduledTaskAction -Execute "python" -Argument "rss_digest.py" -WorkingDirectory "$PWD"
$trigger = New-ScheduledTaskTrigger -Daily -At "07:00"
Register-ScheduledTask -TaskName "RSSDigest" -Action $action -Trigger $trigger -RunLevel Highest
```

---

## Adding / Removing Feeds

Edit the `feeds` array in `config.json`:

```json
{
  "url": "https://example.com/feed.rss",
  "category": "AI"
}
```

Any category name works. Colors for new categories default to grey; to add a custom color, extend `_CATEGORY_COLORS` in [html_builder.py](html_builder.py).

---

## Security Notes

- `credentials.json` and `token.json` contain sensitive OAuth data. **Do not commit them to version control.**
- Add both files to `.gitignore`:
  ```
  credentials.json
  token.json
  ```
- The Gmail API scope used (`gmail.send`) only allows sending mail — it cannot read your inbox.
