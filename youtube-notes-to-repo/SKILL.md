---
name: youtube-notes-to-repo
description: This skill should be used when the user provides a YouTube video URL and wants it turned into a detailed markdown note that is committed and pushed to their personal notes repository at https://github.com/vnikolae/mynotes. Trigger phrases include "take this video and make a note", "transcribe this YouTube video and push it to my repo", "turn this video into notes", "save this video to my notes repo", or any request that pairs a YouTube link with note-taking + repo publishing. Also trigger when the user invokes /youtube-notes-to-repo.
version: 1.0.0
---

# YouTube → Detailed Note → GitHub Repo

End-to-end workflow that turns a YouTube video into a structured markdown note and pushes it to the user's personal notes repository (`https://github.com/vnikolae/mynotes`).

## When to use

The user supplies a YouTube URL and wants the content captured as a clean, readable note in their `mynotes` repo. Typical phrasings:

- "Take the transcript of this video and turn it into a note, then push to my repo."
- "Transcribe `<youtube-url>` and save it to my notes repo."
- "Make a detailed note from this video and commit it."
- `/youtube-notes-to-repo <url>`

Do **not** use this skill for: videos the user only wants summarized in chat (no file), or non-YouTube sources (podcasts, articles, PDFs).

## Required inputs

1. **YouTube URL** — fully qualified (e.g. `https://www.youtube.com/watch?v=XXXX` or `https://youtu.be/XXXX`). Extract the 11-character video ID from the `v=` query param or the path.
2. (Implicit) **Target repo** — always `https://github.com/vnikolae/mynotes`, branch `main`. Do not ask.

If the URL is missing or malformed, ask the user for it once and stop.

## Workflow

### Step 1 — Ensure dependencies

Check whether `youtube-transcript-api` (Python package) is installed. If not, install it for the current user:

```bash
pip3 install --user youtube-transcript-api
```

(The dependency is small and idempotent. Don't fail loudly if it's already installed — `pip3` will say "already satisfied.")

### Step 2 — Fetch the transcript

Run the following Python snippet (substitute the video ID). Save the raw transcript to `/tmp/yt_transcript_<videoId>.txt` for reference:

```python
from youtube_transcript_api import YouTubeTranscriptApi
api = YouTubeTranscriptApi()
transcript = api.fetch('<VIDEO_ID>')
text = ' '.join(s.text for s in transcript)
with open('/tmp/yt_transcript_<VIDEO_ID>.txt', 'w') as f:
    f.write(text)
print(f'Saved {len(transcript)} snippets, {len(text.split())} words')
```

If the call fails (private video, no captions, geo-block, age gate), report the exact error to the user and stop — don't attempt OCR or audio-transcription fallbacks.

### Step 3 — Get the video title (for filename + heading)

Use the `WebFetch` tool on the canonical URL with the prompt: *"What is the title of this YouTube video and who is the channel/author?"* Use the returned title to:

- Derive a **descriptive kebab-case filename**: lowercase, hyphen-separated, no punctuation, ≤ 70 chars, ending in `.md`. Strip filler like "official video", " | full episode", etc.
- Use the original (Title Case) title as the `# H1` heading of the note.

If `WebFetch` cannot resolve the title, infer one from the first ~200 words of the transcript and proceed.

### Step 4 — Read the full transcript

Read `/tmp/yt_transcript_<VIDEO_ID>.txt` into context. The transcript is auto-captioned and may contain misheard words (e.g. "Cloudcode" for "Claude Code", "cloud.md" for "CLAUDE.md"). Mentally correct obvious mishearings when writing the note, and add a brief parenthetical when the correction is non-obvious.

### Step 5 — Write the note

Create the note at `/tmp/mynotes/<descriptive-filename>.md` (after Step 6 clones the repo) with this structure:

```markdown
# <Video Title>

**Source video:** <full YouTube URL>

<1–3 sentence overview: what the video is, what it covers, who it's for. Note any voice-transcription artifacts up front.>

---

## <Section 1 — derived from video structure>

### <Subsection / numbered item>
- Bullet
- Bullet

### <Subsection>
- ...

---

## <Section 2>

...

---

## Quick-Reference Cheat Sheet

| # | Item | Tier / Tag |
|---|------|------------|
| ... |

## Top Takeaways

- 3–6 high-level synthesis bullets.
```

Guidelines:

- **Match the video's own structure** when it has one (numbered lists, tiers, chapters). Don't force a generic template.
- **Detail over brevity** — the user wants this as a reference, not a TL;DR. Capture sub-points, caveats, examples, command names, exact phrasings the speaker used.
- **Preserve specific commands, file paths, model names, numeric thresholds** verbatim — these are the searchable nuggets the user comes back for.
- **Add a cheat-sheet table** when the video has ≥ 10 enumerated items.
- **Add a "Top Takeaways" section** synthesizing across the video.
- **No emojis** unless the user explicitly asked for them.
- **No filler.** Do not end with "Hope this helps!" or "Let me know if you'd like changes." The note is a reference document, not a message.

### Step 6 — Clone the repo (in /tmp), write the note, commit, push

```bash
cd /tmp && rm -rf mynotes && git clone https://github.com/vnikolae/mynotes.git
```

Write the note file inside `/tmp/mynotes/`, then:

```bash
cd /tmp/mynotes && git add <filename>.md
git commit -m "Add note: <Video Title>

Detailed notes from YouTube video <url>,
covering <one-line description of content>."
git push origin main
```

Use a HEREDOC for the commit message to preserve newlines.

**Do not add Co-Authored-By trailers** unless the user has asked for them globally. The user committed the previous note in this repo without one.

### Step 7 — Report back

In your final message to the user, include:

- The **blob URL** to the new file: `https://github.com/vnikolae/mynotes/blob/main/<filename>.md`
- The **commit URL**: `https://github.com/vnikolae/mynotes/commit/<short-sha>`
- One sentence on what the note covers.

Keep it to ~3 lines.

## Filename examples

| Video title | Filename |
|---|---|
| "32 Tricks to Level Up Claude Code in 16 Mins" | `32-tricks-to-level-up-claude-code.md` |
| "How I Built a $10M SaaS in 6 Months \| Founder Story" | `how-i-built-a-10m-saas-in-6-months.md` |
| "DeepSeek R1 Explained — Architecture, Training, and Why It Matters" | `deepseek-r1-explained-architecture-training.md` |
| "I tested every prompt-engineering technique so you don't have to" | `prompt-engineering-techniques-tested.md` |

## Failure modes & handling

| Failure | Handling |
|---|---|
| Video has no captions / transcripts disabled | Report to user; do not fall back to audio transcription. |
| URL is a playlist, not a single video | Ask the user to pick one video, or refer them to `/youtube-course-transcripts`. |
| `git push` rejected (non-fast-forward) | `git pull --rebase origin main`, then push again. |
| Auth prompt on push | Stop and tell the user — they're authenticated via system credential helper; if it prompts, something's wrong with their keychain. |
| Filename collides with an existing file in repo | Append `-2`, `-3`, … to the filename. Do not overwrite. |

## What this skill does NOT do

- It does not edit existing notes — only creates new ones. If the user wants to update an existing note, do that as a normal edit task without invoking this skill.
- It does not change branch (`main` only) or open a PR. It's a direct push, because `mynotes` is a personal repo.
- It does not save the raw transcript to the repo — only the polished note.
