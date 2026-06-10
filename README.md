# RMRS HWP Monthly Progress Recap

**HWP Monthly Progress Recap Agent** — combines Notion attendance, Skool activity, and Google Drive call transcripts for Health Wealth Purpose member progress dashboards with risk assessment.

---

## Table of Contents

- [What This Agent Does](#what-this-agent-does)
- [HWP vs. 10K Club: Key Differences](#hwp-vs-10k-club-key-differences)
- [Two-Stage Workflow](#two-stage-workflow)
  - [Stage 1: Attendance from Notion → Basic CSV](#stage-1-attendance-from-notion--basic-csv)
  - [Stage 2: Enrich with Skool + Drive Transcripts](#stage-2-enrich-with-skool--drive-transcripts)
- [Attendance Risk Levels](#attendance-risk-levels)
- [Output](#output)
  - [Internal Summary Columns](#internal-summary-columns)
  - [Member-Facing Drafts](#member-facing-drafts)
- [Prerequisites](#prerequisites)
- [Step-by-Step Setup](#step-by-step-setup)
  - [1. Clone and Configure Environment](#1-clone-and-configure-environment)
  - [2. Set Up Notion API Access](#2-set-up-notion-api-access)
  - [3. Set Up Google Drive OAuth](#3-set-up-google-drive-oauth)
  - [4. Obtain Skool Cookie Auth](#4-obtain-skool-cookie-auth)
  - [5. Set Up Google Sheets Output](#5-set-up-google-sheets-output)
  - [6. Test: Verify Attendance Data](#6-test-verify-attendance-data)
  - [7. Test: Verify Transcript Access](#7-test-verify-transcript-access)
  - [8. Run the Full Pipeline](#8-run-the-full-pipeline)
- [How to Run](#how-to-run)
- [Output Sheet Columns](#output-sheet-columns)
- [Quality Rules](#quality-rules)
- [Current Status](#current-status)
- [Troubleshooting](#troubleshooting)
  - [General Issues](#general-issues)
  - [HWP-Specific Issues](#hwp-specific-issues)
- [File Inventory](#file-inventory)
- [Reference Documents](#reference-documents)

---

## What This Agent Does

The HWP Monthly Progress Recap agent generates personalized member progress summaries for **Health Wealth Purpose (HWP)**, Antonio Centeno's men's health and wellness community. Every month (or on demand), the agent:

1. **Pulls attendance data** from a Notion database tracking who attended each weekly HWP live call.
2. **Scrapes Skool community activity** — posts authored, comments, contribution signals, last active date, level/points — for each member over the review window (default: 60 days).
3. **Scans Google Drive call transcripts** from HWP weekly sessions, matching speaker names to members and extracting notable updates, challenges, wins, and engagement signals.
4. **Assigns an attendance risk level** (Green, Yellow, Red Low, Red None) based on live-call participation rate.
5. **Produces two layers per member:**
   - **Internal summary** — evidence-based recap with attendance stats, Skool/transcript signals, follow-up recommendations, and a flag for whether Antonio or the team needs to pay attention.
   - **Member-facing draft** — warm, encouraging, ready-to-send message with the member's attendance rate, a summary of recent activity, and one specific, actionable next step.
6. **Writes everything to a Google Sheet** (or CSV) for review before sending.

The agent is designed for Elyssa's workflow as Antonio's community operations manager, surfacing at-risk members and crafting personalized nudges that keep HWP members engaged.

---

## HWP vs. 10K Club: Key Differences

While this agent shares the same core workflow as the 10K Club member progress recap (see `references/recap-workflow.md`), HWP has several important differences:

### Attendance Patterns

- **HWP calls are weekly**, typically every Monday. A 60-day window covers roughly 8–9 calls.
- **10K Club calls are less frequent** (monthly or bi-weekly), so attendance expectations and risk thresholds differ.
- HWP attendance tends to be more variable — many members attend some calls but miss others, creating a broader Yellow band. The 10K Club tends toward bimodal attendance (regulars vs. no-shows).

### Drive Folder Structure

- HWP transcripts live in a **dedicated HWP Drive folder** (`HWP_DRIVE_FOLDER_ID`) with subfolders organized by call date (e.g., `2026-05-12 - HWP Weekly Call` or compact names like `(050526)`).
- 10K Club transcripts use a different folder with `(MM/DD/YY) - 10K Club Live Session - Morning/Evening` naming.
- HWP transcripts are typically `.vtt` files from Zoom or exported Google Doc text files. Chat logs may also be available.

### Member Engagement Signals

- **Skool activity is a major signal in HWP.** Several members (e.g., Michael Gomez) are extremely active in Skool posts/comments but rarely attend live calls. The agent must recognize and celebrate this as valid engagement, not penalize it.
- **Call contribution quality matters.** Members like Mark Mitchiner and Mark Goblowsky provide high-value advice and support to other members during calls — the internal summary should capture this.
- **HWP has a strong peer-support dynamic.** Members encourage each other's fitness challenges (Spartan races, lifting goals), share health updates (CPAP, blood work, recovery), and discuss personal challenges (family stress, job transitions). The recap must reflect this community culture.
- **Time zone challenges** — HWP has international members (e.g., Yevgeniy in Australia) for whom live-call timing may be difficult. The recap should acknowledge this rather than treating it as disengagement.

### Output Tone

- HWP member-facing drafts use the opener: *"Hey [Name], quick HWP progress recap from the past couple of months. You attended X of Y live calls (Z%)."*
- 10K Club drafts use a different opener format. Do not mix them.

---

## Two-Stage Workflow

The agent operates in two stages. Stage 1 produces a basic attendance CSV. Stage 2 enriches it into the final output.

### Stage 1: Attendance from Notion → Basic CSV

**Goal:** Produce a CSV with one row per HWP member, containing attendance counts and risk levels.

**Steps:**

1. **Query the HWP Notion database** using the Notion API. The database has:
   - A member name column (title property).
   - Date columns for each weekly call (e.g., `2026-05-12`, `2026-05-05`, etc.) containing `Yes`/`No` or equivalent attendance markers.
2. **Filter to the recap window** (default: 60 days from today). Identify which date columns fall within the window.
3. **Compute per member:**
   - **Calls attended** — count of `Yes` values across the window.
   - **Calls missed** — count of `No` or empty values.
   - **Attendance rate** — percentage (attended / total calls in window).
   - **Missed dates** — list of specific dates the member missed.
   - **Attendance risk** — assigned based on the thresholds below.
4. **Write the basic CSV** — columns: `Member`, `Calls Attended`, `Calls Missed`, `Attendance Rate`, `Attendance Risk`, `Missed Dates`.

This CSV becomes the input to Stage 2.

### Stage 2: Enrich with Skool + Drive Transcripts

**Goal:** Add Skool activity data, transcript-derived updates, follow-up recommendations, and member-facing drafts.

**Script:** `make_full_transcript_csv.py`

**Steps:**

1. **Load the Stage 1 CSV** as a list of dicts.
2. **Collect Skool activity** for each member:
   - Posts authored within the recap window.
   - Comment/contributor signals.
   - Last active date.
   - Level and points (when visible from Skool metadata).
   - Notable wins, questions, challenges, and support given to other members.
   - Map Skool usernames/slugs back to full member names from the CSV.
3. **Scan Google Drive transcripts** recursively:
   - List all subfolders in `HWP_DRIVE_FOLDER_ID` matching the recap window dates.
   - Download and read transcript files (`.vtt`, `.srt`, `.txt`, Google Docs exported as text).
   - Match speaker names to target members, handling name variants (first name only, lowercase, nicknames).
   - Extract key updates, topics discussed, challenges shared, and support given.
4. **Produce internal columns** per member:
   - `Latest Update Found` — specific, evidence-based summary from Skool + transcripts.
   - `Internal Follow-Up Recommendation` — actionable next step for Antonio/Elyssa.
   - `Antonio/Team Attention Needed` — `Yes`/`No` flag for members needing outreach.
5. **Produce member-facing drafts** — warm, personalized messages with attendance rate, activity highlights, and one specific next step.
6. **Record source notes** — list exactly which transcript dates were reviewed (e.g., *"Google Drive HWP transcripts/chats reviewed for 03/17, 03/24, 03/31, 04/07, 04/14, 04/21, 04/28, 05/05, and 05/12"*).
7. **Write the enriched CSV** and optionally push it to Google Sheets for review.

---

## Attendance Risk Levels

Risk levels are assigned based on live-call attendance rate within the recap window:

| Risk Level | Threshold | Meaning |
|---|---|---|
| **Green** | >=75% attended | Strong engagement. Member is consistently showing up. Celebrate and maintain momentum. |
| **Yellow** | 40–74% attended | Moderate engagement. Member attends some calls but misses others. Look for signals in Skool/transcripts to understand the pattern. May need a light nudge. |
| **Red Low** | <40% attended, but at least 1 call | Low engagement. Member has shown up at least once but is mostly absent. Investigate barriers (timing, life circumstances, content fit) and recommend re-engagement. |
| **Red None** | 0% attended (0 calls) | No live-call attendance. Member may be engaging via Skool or replays (check activity signals before assuming disengagement). If no activity at all, flag for direct outreach. |

**Important:** Risk levels reflect *live-call attendance only*. A member with Red None attendance but high Skool activity (posting daily, commenting, high level/points) is still engaged — the internal summary and member-facing draft should acknowledge this rather than treating them as at-risk.

---

## Output

### Internal Summary Columns

The enriched CSV includes these internal-facing columns for Antonio and Elyssa:

- **Member** — Full name.
- **Calls Attended** / **Calls Missed** — Counts within the window.
- **Attendance Rate** — Percentage (e.g., `67%`).
- **Attendance Risk** — `Green`, `Yellow`, `Red Low`, or `Red None`.
- **Missed Dates** — Specific call dates the member missed.
- **Skool Posts in Window** — Number of posts authored.
- **Skool Comment/Contributor Signals** — Summary of comment activity.
- **Skool Last Active** — Most recent activity date.
- **Skool Level / Points** — Gamification stats.
- **Skool Activity Summary** — Narrative summary of Skool engagement.
- **Latest Update Found** — Specific evidence from Skool and transcripts (e.g., *"shared strong health momentum in the 05/05 call: CPAP/prediabetes/high BP/cholesterol/obesity are being addressed through diet/nutrition guidance from Mike Kola, walking/cardio, gym work, and consistency"*).
- **Internal Follow-Up Recommendation** — Actionable next step for the team (e.g., *"Encourage him to keep daily reports concise, keep using the weighted vest/gym/cardio routine, and pick one measurable health or wealth target for the next call cycle"*).
- **Antonio/Team Attention Needed** — `Yes` or `No`. `Yes` means this member needs proactive outreach.
- **Source Notes** — Exactly which data sources and date ranges were reviewed.

### Member-Facing Drafts

Each member gets a ready-to-send message following this template:

> Hey [Name], quick HWP progress recap from the past couple of months. You attended X of Y live calls (Z%). From your recent activity, we saw [specific evidence from Skool/transcripts]. A good next step would be to [one specific, actionable step]. We appreciate having you in HWP and would love to keep seeing your progress.

Drafts are:
- **Warm and encouraging** — never shaming or punitive.
- **Evidence-based** — cite specific posts, call topics, or updates.
- **Action-oriented** — one concrete, achievable next step.
- **Risk-level agnostic** — internal labels like "Red risk" never appear in member-facing text. Low-attendance members get re-engagement language (e.g., *"even if live calls are hard to attend"*, *"a simple written update"*).

---

## Prerequisites

### Required

- **Python 3.9+** with the following packages:
  ```
  requests
  google-auth-oauthlib
  google-api-python-client
  ```
  Install: `pip install requests google-auth-oauthlib google-api-python-client`

- **Notion API access** — an internal integration with read access to the HWP attendance database. See [Notion Integrations](https://www.notion.so/my-integrations).

- **Google Cloud project** with the **Google Drive API** and **Google Sheets API** enabled.

- **Google Drive folder** containing HWP call transcripts (folder ID required).

- **Skool admin/assistant account** — an authenticated browser cookie for the HWP Skool community is required to scrape member activity.

- **Google Sheet** for output (or write to local CSV).

### Recommended

- Familiarity with the [member progress recap workflow](references/recap-workflow.md) reference document.
- A dedicated Google account for the OAuth token (not a personal account that might lose access).

---

## Step-by-Step Setup

### 1. Clone and Configure Environment

```bash
# Copy the agent files into a working directory
mkdir -p ~/rmrs-hwp-monthly-recap
cp make_full_transcript_csv.py ~/rmrs-hwp-monthly-recap/
cp -r references/ ~/rmrs-hwp-monthly-recap/
cd ~/rmrs-hwp-monthly-recap

# Copy and edit the environment file
cp .env.example .env
chmod 600 .env   # Restrict access — contains secrets
```

Edit `.env` and fill in every required value (see `.env.example` for documentation of each variable).

**Minimum required variables:**
- `NOTION_API_KEY`
- `NOTION_DATABASE_ID`
- `GOOGLE_TOKEN_PATH`
- `GOOGLE_CLIENT_SECRET_PATH`
- `HWP_DRIVE_FOLDER_ID`
- `SKOOL_COOKIE`
- `SKOOL_COMMUNITY_SLUG`
- `SHEET_ID`
- `RECAP_WINDOW_DAYS` (default: `60`)

---

### 2. Set Up Notion API Access

1. Go to [Notion Integrations](https://www.notion.so/my-integrations) and log in.
2. Click **New integration**.
3. Name it (e.g., `HWP Recap Agent`).
4. Select the workspace that contains the HWP attendance database.
5. Under **Capabilities**, enable **Read content** (no write needed for recaps).
6. Click **Submit** and copy the **Internal Integration Secret** — this is your `NOTION_API_KEY`.
7. Open the HWP attendance database in Notion.
8. Click **...** (top-right menu) → **Connections** → **Add connections**.
9. Select your integration (`HWP Recap Agent`) and confirm.
10. Copy the database ID from the URL:
    - The URL looks like: `https://www.notion.so/workspace/<DATABASE_ID>?v=...`
    - The `<DATABASE_ID>` is a 32-character hex string. This is your `NOTION_DATABASE_ID`.

**Verify:**
```bash
python3 -c "
import os, requests
from dotenv import load_dotenv
load_dotenv()
headers = {
    'Authorization': f'Bearer {os.getenv(\"NOTION_API_KEY\")}',
    'Notion-Version': '2022-06-28'
}
r = requests.post(
    f'https://api.notion.com/v1/databases/{os.getenv(\"NOTION_DATABASE_ID\")}/query',
    headers=headers, json={'page_size': 1}
)
print(f'Status: {r.status_code}')
if r.status_code == 200:
    data = r.json()
    print(f'Results: {len(data.get(\"results\", []))} page(s)')
    if data['results']:
        keys = list(data['results'][0]['properties'].keys())
        print(f'Columns: {len(keys)} — {keys[:5]}...')
else:
    print(f'Error: {r.text[:200]}')
"
```

Expected: `Status: 200` with at least one result and visible column names.

---

### 3. Set Up Google Drive OAuth

The agent needs read access to the HWP Drive folder to download call transcripts.

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or use an existing one). Name it something like `HWP Recap Agent`.
3. Enable the **Google Drive API** and **Google Sheets API**:
   - Navigate to **APIs & Services → Library**.
   - Search for each and click **Enable**.
4. Create OAuth consent screen:
   - Go to **APIs & Services → OAuth consent screen**.
   - Choose **External** user type.
   - Fill in app name, support email, developer contact.
   - Add the scopes: `drive.readonly`, `spreadsheets`.
   - Add your email as a test user.
5. Create OAuth client ID:
   - Go to **APIs & Services → Credentials**.
   - Click **Create Credentials → OAuth client ID**.
   - Choose **Desktop application**.
   - Download the JSON and save it as `google_client_secret.json` in the agent directory.
6. Run the auth flow to generate a token:

```bash
# This is a generalized auth pattern. The specific script depends on your setup.
# For google_drive_broader_auth.py (if available):
python3 google_drive_broader_auth.py --auth-url
# Open the URL, authorize, copy the redirect URL
python3 google_drive_broader_auth.py --auth-code 'PASTE_REDIRECT_URL_HERE'
```

> **Scopes:** The token must have broader Drive read access (not just `drive.file`). With `drive.file` scope, the API returns 404 for arbitrary shared folders even when the user can open the link. Reauthorize with broader Drive read access if you encounter 404s on the HWP transcript folder.

**Verify:**
```bash
python3 -c "
import json
data = json.load(open('google_token.json'))
print('Scopes:', data.get('scopes', 'NOT FOUND'))
"
```

---

### 4. Obtain Skool Cookie Auth

The agent scrapes the HWP Skool community using an authenticated browser cookie.

1. Open Chrome/Firefox and log into [Skool](https://www.skool.com) with the admin/assistant account.
2. Navigate to the HWP community (e.g., `skool.com/hwp`).
3. Open Developer Tools (F12) → **Application** tab → **Cookies** → `https://www.skool.com`.
4. Copy the full cookie string. It should include the `session` or `token` cookie value.
5. Set this as `SKOOL_COOKIE` in your `.env` file.

> **Security:** This cookie grants authenticated access to the Skool community. Treat it like a password — never commit it to version control, never share it. If the cookie expires, re-authenticate in the browser and copy the new value.

---

### 5. Set Up Google Sheets Output

1. Create a Google Sheet for the recap output (or use an existing one).
2. Copy the sheet ID from the URL:
   - `https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit`
3. Set this as `SHEET_ID` in `.env`.
4. Share the sheet with the Google account used for OAuth (editor access).

---

### 6. Test: Verify Attendance Data

Before running the full pipeline, verify that Notion attendance data is accessible and correctly structured:

```bash
# Query the Notion database and dump the first row to inspect column names
python3 -c "
import os, requests, json
from dotenv import load_dotenv
load_dotenv()
headers = {
    'Authorization': f'Bearer {os.getenv(\"NOTION_API_KEY\")}',
    'Notion-Version': '2022-06-28'
}
r = requests.post(
    f'https://api.notion.com/v1/databases/{os.getenv(\"NOTION_DATABASE_ID\")}/query',
    headers=headers, json={'page_size': 1}
)
if r.status_code == 200:
    data = r.json()
    if data['results']:
        props = data['results'][0]['properties']
        print('Database columns:')
        for name, prop in props.items():
            print(f'  {name}: {prop[\"type\"]}')
            if prop['type'] == 'title':
                title_parts = prop.get('title', [])
                val = ''.join(t.get('plain_text', '') for t in title_parts)
                print(f'    → Example value: \"{val}\"')
else:
    print(f'Error {r.status_code}: {r.text[:300]}')
"
```

Expected: A list of column names including at least one title column (member names) and multiple date columns.

---

### 7. Test: Verify Transcript Access

Verify that the Google Drive folder is accessible and contains expected transcript files:

```bash
python3 -c "
import os
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

# Load token
import json
tok = json.load(open(os.getenv('GOOGLE_TOKEN_PATH', 'google_token.json')))
creds = Credentials.from_authorized_user_info(tok)
drive = build('drive', 'v3', credentials=creds)

folder_id = os.getenv('HWP_DRIVE_FOLDER_ID')
if not folder_id:
    print('HWP_DRIVE_FOLDER_ID not set in .env')
    exit(1)

# List subfolders
results = drive.files().list(
    q=f\"'{folder_id}' in parents and mimeType='application/vnd.google-apps.folder'\",
    fields='files(id,name)',
    supportsAllDrives=True,
    includeItemsFromAllDrives=True,
    corpora='allDrives',
    pageSize=50
).execute()

folders = results.get('files', [])
print(f'Subfolders found: {len(folders)}')
for f in folders[:10]:
    print(f'  {f[\"name\"]} ({f[\"id\"]})')
if len(folders) > 10:
    print(f'  ... and {len(folders) - 10} more')
"
```

Expected: A list of date-organized subfolders (e.g., `2026-05-12 - HWP Weekly Call`).

---

### 8. Run the Full Pipeline

Once all prerequisites are verified, run the two-stage pipeline:

```bash
# Stage 1 (manual or scripted): Export attendance CSV from Notion
# This step is currently manual — query the Notion DB, parse date columns,
# compute attendance stats, and write the basic CSV.

# Stage 2: Enrich with Skool + Transcripts
python3 make_full_transcript_csv.py
```

The script reads the Stage 1 CSV, enriches it with Skool activity and transcript data, and writes the enriched CSV. The output path and input path are currently hardcoded in the script — see [How to Run](#how-to-run) for details.

---

## How to Run

### Stage 1: Attendance CSV (Manual)

The Stage 1 attendance CSV is currently produced manually by querying the Notion database and computing attendance stats. The expected CSV format:

```
Member,Calls Attended,Calls Missed,Attendance Rate,Attendance Risk,Missed Dates
Thomas Lemay,6,3,67%,Yellow,2026-03-24;2026-04-14;2026-05-05
Mark Mitchiner,3,6,33%,Red Low,2026-03-17;2026-03-31;2026-04-07;2026-04-21;2026-04-28;2026-05-12
...
```

### Stage 2: Enrichment Script

```bash
# Run the enrichment script (paths are hardcoded, edit the script to change)
python3 make_full_transcript_csv.py
```

**Script configuration** (edit `make_full_transcript_csv.py` to adjust):
- `src` — Path to the Stage 1 basic CSV.
- `out` — Path for the enriched output CSV.
- `source` — Source notes string (update with actual dates reviewed).
- `updates` — Dict of per-member internal updates (populated by reviewing Skool + transcripts).
- `custom` — Dict of per-member member-facing drafts.

**Current hardcoded example** (from the script):
```python
src='/opt/data/hwp_recaps/HWP_member_progress_recaps_last_60_days_2026-05-13_v2.csv'
out='/opt/data/hwp_recaps/HWP_member_progress_recaps_last_60_days_2026-05-13_full_transcripts.csv'
```

### After Running

1. **Review the enriched CSV** — spot-check member-facing drafts for tone, accuracy, and actionable next steps.
2. **Upload to Google Sheets** — either manually import the CSV or use the Sheets API to push it to the configured `SHEET_ID`.
3. **Antonio/Elyssa reviews** the sheet, adjusts drafts as needed, and sends them to members.

---

## Output Sheet Columns

The final enriched CSV/Sheet contains these columns (one row per HWP member):

| Column | Description |
|---|---|
| `Member` | Full member name |
| `Calls Attended` | Number of live calls attended in the window |
| `Calls Missed` | Number of live calls missed |
| `Attendance Rate` | Percentage (e.g., `67%`) |
| `Attendance Risk` | `Green`, `Yellow`, `Red Low`, or `Red None` |
| `Missed Dates` | Specific call dates missed (semicolon-separated) |
| `Skool Posts in Window` | Number of Skool posts authored |
| `Skool Comment/Contributor Signals` | Summary of comment and contribution activity |
| `Skool Last Active` | Most recent activity date on Skool |
| `Skool Level / Points` | Gamification level and points from Skool metadata |
| `Skool Activity Summary` | Narrative summary of Skool engagement |
| `Latest Update Found` | Specific, evidence-based update from Skool + transcripts |
| `Internal Follow-Up Recommendation` | Actionable next step for Antonio/Elyssa |
| `Antonio/Team Attention Needed` | `Yes` or `No` — does this member need proactive outreach? |
| `Member-Facing Draft` | Warm, ready-to-send recap message |
| `Source Notes` | Exact data sources and date ranges reviewed |

---

## Quality Rules

When producing recaps, follow these quality rules (from `references/recap-workflow.md`):

1. **Do not imply transcript coverage is complete** if only some transcripts are accessible. Put limitations in `Source Notes`.
2. **Prefer specific evidence over generic praise.** Cite exact post topics, attendance counts, recent goals/challenges, or call action items. Avoid vague statements like "doing great."
3. **Keep member-facing drafts warm but not overconfident.** Avoid sensitive internal labels like "Red risk" — these are for internal use only.
4. **For low/no-activity members, use re-engagement language** rather than blame. Examples:
   - *"even if live calls are hard to attend"*
   - *"a simple written update would help the team support you"*
   - *"let us know what support would help most right now"*
5. **Never save Skool login credentials** to memory, files, or scripts. The cookie is ephemeral and must be treated as a secret.
6. **Verify transcript coverage before finalizing.** Check that the actual transcript dates reviewed match the expected call dates in the window. Record the reviewed dates explicitly in `Source Notes` (e.g., *"reviewed for 03/17, 03/24, 03/31, ..."*).
7. **Match transcript speaker names carefully.** Speaker names may appear as first-name-only, lowercase, or nickname variants. Normalize names and manually inspect speaker counts before writing final updates.
8. **Map Skool usernames to full names.** Skool contributors may appear as username slugs rather than full names. Cross-reference with the attendance CSV member list.
9. **HWP-specific: Celebrate Skool engagement even with low attendance.** A member with Red None attendance but high Skool contribution is still engaged. Acknowledge this in both the internal summary and member-facing draft.
10. **HWP-specific: Acknowledge international time zone challenges.** For members in distant time zones (e.g., Australia), frame low attendance around timing difficulties rather than disengagement.

---

## Current Status

**The agent is currently a manual process.** There is no cron job, automated scheduler, or CI/CD pipeline yet.

**What's automated:**
- `make_full_transcript_csv.py` — the Stage 2 enrichment script merges pre-prepared internal updates and member-facing drafts into the attendance CSV, producing the final enriched output.

**What's manual:**
- **Stage 1 attendance CSV** — produced by manually querying the Notion database and computing attendance stats.
- **Skool activity collection** — scraped manually by browsing the HWP Skool community and reviewing member posts/comments.
- **Transcript review** — manually downloading and reading transcript files from Google Drive, matching speakers to members, and extracting key updates.
- **Writing internal updates and drafts** — the `updates` and `custom` dicts in `make_full_transcript_csv.py` are hand-crafted for each run.
- **Google Sheets upload** — the enriched CSV is manually imported or copy-pasted into the output sheet.

**Future improvements planned:**
- Automate Stage 1 Notion API query and attendance computation.
- Automate Skool scraping with the authenticated cookie.
- Automate Drive transcript download and speaker matching.
- Automate Google Sheets upload via Sheets API.
- Add a cron job or scheduled trigger for monthly runs.

---

## Troubleshooting

### General Issues

| Symptom | Likely Cause | Solution |
|---|---|---|
| Notion API returns 401/403 | Invalid or expired API key, or integration not granted access to the database | Check `NOTION_API_KEY` in `.env`. Verify the integration is added to the database via Notion **Connections** menu. |
| Notion API returns 200 but no results | Database ID is wrong, or the database is empty | Verify `NOTION_DATABASE_ID` from the Notion URL. Check that the database has rows. |
| Google Drive returns 404 for transcript folder | OAuth token has `drive.file` scope, which can't see arbitrary shared folders | Reauthorize with broader Drive read access (`drive.readonly`). See the [Google Drive transcript discovery pattern](references/recap-workflow.md#google-drive-transcript-discovery-pattern). |
| Google Drive returns 403 | Token expired or account doesn't have access to the folder | Refresh the token. Verify the Google account has at least read access to `HWP_DRIVE_FOLDER_ID`. |
| Skool scraping returns no data or auth errors | Cookie expired or invalid | Re-authenticate in the browser, copy the fresh cookie string, update `SKOOL_COOKIE` in `.env`. |
| Transcript speaker names don't match members | Name variants (first name only, nicknames) | Manually inspect speaker counts. Normalize names: map first-name-only speakers to full names, check lowercase variants. |
| Some members have no transcript/Skool updates | Member didn't speak in calls or wasn't active in Skool during the window | This is expected. Use the standard "no recent update found" language in `Latest Update Found`. Recommend re-engagement in the follow-up. |
| Sheet upload fails | Sheets API not enabled, or sheet not shared with the OAuth account | Enable Google Sheets API in the Cloud Console. Share the sheet with editor access to the OAuth account email. |

### HWP-Specific Issues

| Symptom | Likely Cause | Solution |
|---|---|---|
| Michael Gomez shows Red None attendance but is clearly engaged | He's a Skool power-user who doesn't attend live calls | **This is correct.** Flag `Antonio/Team Attention Needed: Yes` with a note that his Skool consistency is strong but he should be invited back to a call or asked if replays work better. |
| International members (Yevgeniy) show low attendance | Time zone mismatch — live calls may be at inconvenient times | Frame this in the member-facing draft: *"if the live-call timing is difficult from Australia, a simple written update in Skool would be great"*. |
| Transcript mentions don't match the recap window dates | Drive folder may have gaps in transcript coverage | Record exactly which dates were reviewed in `Source Notes`. If some weeks are missing transcripts, note it: *"transcripts available for 7 of 9 call dates"*. |
| Member names appear differently in Skool vs. Notion vs. transcripts | Different systems use different name formats | Maintain a manual name-mapping reference. Skool may use username slugs. Transcripts may use first-name-only speaker labels. Normalize to full names from the attendance CSV. |
| "No recent Skool or transcript update found" for a member who attended calls | Member attended but didn't speak, or their contributions weren't captured in the transcript | Check chat logs alongside transcripts. If the member attended but was quiet, note: *"attended X calls but did not have a recent Skool or transcript/chat update in the reviewed sources"*. |
| HWP Drive folder structure differs from expected | Folders may use compact date names like `(050526)` instead of `YYYY-MM-DD` | Parse dates from both formats. `make_full_transcript_csv.py` currently relies on manual review — ensure the human operator checks folder names carefully. |

---

## File Inventory

```
rmrs-hwp-monthly-recap/
├── README.md                        # This file — full documentation
├── .env.example                     # Environment variable template
├── .gitignore                       # Git ignore rules
├── make_full_transcript_csv.py      # Stage 2 enrichment script
└── references/
    └── recap-workflow.md            # Detailed workflow reference (shared with 10K Club)
```

---

## Reference Documents

- **[references/recap-workflow.md](references/recap-workflow.md)** — Detailed member progress recap workflow covering both HWP and 10K Club patterns. Includes input specifications, recommended first pass steps, sheet column definitions, quality rules, Google Drive transcript discovery patterns, common access pitfalls, and 10K Club-specific notes.
