# Member Progress Recap Workflow

Use this for HWP/10K-style member progress recaps that combine attendance, community activity, and call transcripts into member-facing and internal summaries.

## Inputs

- Attendance export, usually CSV from Notion, with one row per member and date columns containing `Yes`/`No` or equivalent attendance status.
- Community URLs and authenticated admin/assistant access for Skool activity.
- Google Drive folder(s) containing call recordings/transcripts. Prefer transcript files (`.vtt`, `.srt`, `.txt`, Google Docs) over video/audio.
- Output preference, commonly Google Sheet for review.

## Recommended first pass

1. Confirm scope: program/community, member list source, and date window. For Elyssa-style HWP recaps, the default is the last 60 days and the member list in the attendance CSV.
2. Parse attendance CSV into: attended count, missed count, attendance rate, missed dates, and risk level.
   - Green: >=75% attended.
   - Yellow: 40–74% attended.
   - Red low attendance: <40% with at least one attendance.
   - Red no attendance: 0 attended.
3. Use authenticated Skool access to collect recent member activity:
   - posts authored in the date window,
   - comment/contributor signals,
   - last active date,
   - level/points when visible,
   - notable wins, questions, challenges, and support signals.
   - For private Skool communities, after login inspect paginated community pages (`/community-slug?p=2`, etc.) and parse `__NEXT_DATA__`/page JSON. Aggregate `post.user`, `post.metadata.title/content/comments/upvotes`, `post.metadata.contributors`, `createdAt`/`updatedAt`, and `user.metadata.spData` (`lv`, `pts`) by member. Contributors may be username slugs rather than full names, so map aliases back to the attendance CSV before writing rows.
4. Scan Drive transcript folders recursively and download/read transcript files for the same date window.
5. Match transcript speakers to target members. Watch for transcript speaker-name variants (e.g. first name only or lowercase); normalize names and manually inspect speaker counts.
6. Produce two layers per member:
   - Internal: concise evidence summary, attendance risk, Skool/activity signal, latest call update, follow-up recommendation, whether Antonio/team attention is needed.
   - Member-facing: warm, encouraging, ready-to-send recap with one specific next step.
7. Create or update a Google Sheet/CSV with one row per member and source notes/limitations. If updating an existing simple single-tab Google Sheet and the Sheets API is unavailable, use the `google-workspace` Drive CSV fallback: export a backup first, replace the sheet with a complete CSV, then re-export and spot-check row/column counts plus key member updates.

## Suggested Sheet Columns

- Member
- Class / cohort
- Period
- Calls attended
- Calls missed
- Attendance rate
- Attendance risk
- Missed dates
- Skool posts in window
- Skool comment/contributor signals
- Skool last active
- Skool level / points
- Skool activity summary
- Latest update found
- Internal follow-up recommendation
- Antonio/team attention needed
- Member-facing draft
- Source notes / limitations

## Quality rules

- Do not imply transcript coverage is complete if only some transcripts are accessible. Put limitations in `Source notes`.
- Prefer specific evidence over generic praise: exact post topic, attendance counts, recent goal/challenge, or call action item.
- Keep member-facing drafts warm but not overconfident; avoid sensitive internal labels like “Red risk.”
- For low/no-activity members, use re-engagement language rather than blame.
- If login credentials are provided for a dedicated admin account, treat them as ephemeral and never save them to memory, files, or scripts.

## Google Drive transcript discovery pattern

When working from a Drive folder of historical call folders, recursively list children with shared-drive flags (`supportsAllDrives=True`, `includeItemsFromAllDrives=True`, `corpora='allDrives'`) and parse dates from both `YYYY-MM-DD` names and compact folder names like `(050526)`. Include transcript/chat candidates whose names contain `transcript`, `chat`, or end in `.vtt`, `.srt`, or `.txt`. Download Google-native text documents with `files().export_media(..., mimeType='text/plain')` and binary text/VTT files with `files().get_media()`.

Before finalizing, verify transcript coverage against the expected date window and record the actual dates reviewed in `Source notes` (for example: `Google Drive HWP transcripts/chats reviewed for 03/17, 03/24, ...`). This prevents stale source notes from saying only one transcript was available after access has been fixed.

## Common access pitfall

Google Drive OAuth with `drive.file` can see app-created/opened files and selected accessible files, but may return 404 for arbitrary shared folders even when the user can open the link. For transcript discovery across existing Drive folders, reauthorize with broader Drive read access or have the user share/move/copy the folder contents into a folder visible to the authorized account.

## 10K Club notes

For Elyssa's 10K Club recaps, see `elyssa-10k-member-recap-notes.md` for the known Drive folder ID, `(MM/DD/YY) - 10K Club Live Session - Morning/Evening` naming pattern, observed transcript/chat coverage, and pitfalls. In particular, do not treat unrelated `MM Attendance` or older generic `Attendance` CSVs found by broad Drive search as the current 10K Club attendance source; ask Elyssa for the explicit 10K Notion attendance CSV if it is missing. Public 10K Skool/about access is insufficient for member-activity coverage; label Skool as unavailable/limited unless authenticated admin access is active.
