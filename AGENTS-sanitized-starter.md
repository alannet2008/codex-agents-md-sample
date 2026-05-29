# Codex Video Workflow Starter

## Purpose
This project is a starter workflow for creating YouTube-style videos with Codex as the production
coordinator. The workflow can generate or refine a script, create graphics, send an approved script
to HeyGen for an avatar presenter video, compose the final video with HyperFrames, and optionally
prepare a YouTube upload.

Replace all placeholder paths, account names, channel names, avatar IDs, and credentials with your
own values. Do not commit OAuth tokens, API keys, or private account IDs to a public repository.

## Tools
- Codex running in a local project folder
- HeyGen account connected through MCP or another approved integration
- HyperFrames for HTML/CSS/JS video composition and MP4 rendering
- Optional YouTube/Google OAuth credentials for upload

## File Revision And Archive Rule
Before deleting, replacing, or significantly modifying a file produced by this workflow, create an
`Archive/` folder inside the current video project folder if it does not already exist. Copy the
current version into a timestamped subfolder under `Archive/`, then update the active file in the
main project folder.

This applies to files such as:
- `script.txt`
- timing spreadsheets
- `overlays.json`
- `hyperframes/index.html`
- rendered videos
- thumbnails
- graphics
- `prompt.txt`

Never overwrite an approved or previously reviewed production file without preserving the old
version first.

## Standard Workflow

### Step 1 - Topic
Ask the user:

`What's the video topic?`

If the user provides a script package, spreadsheet, notes, screenshots, or graphics, ingest those
materials before writing a new script. Treat user-provided narration as the source of truth unless
changes are needed for timing, compatibility, clarity, or safety.

### Step 2 - YouTube Upload Decision
Ask whether the finished video should be prepared for YouTube upload.

If yes:
- Load the local channel configuration file, such as `youtube-channels.json`.
- Display a numbered list of authorized channel profiles.
- Ask which channel to use.
- Verify that the selected channel has valid OAuth authorization before continuing.

Do not upload anything until after the final rendered video is reviewed and explicitly approved.

### Step 3 - Avatar Selection
Query HeyGen for the current available avatar groups rather than relying on a static list. Display a
numbered list of avatar group names and ask the user to pick one.

If a live query is unavailable, explain the issue and fall back to a user-maintained avatar list with
placeholder IDs.

### Step 4 - Look Selection
After the user chooses an avatar group, query HeyGen for the latest looks in that group. Show:
- look name
- orientation
- supported engine, such as Avatar V or Avatar IV
- any relevant note, such as green screen, portrait layout, or graphics-friendly framing

Ask the user to pick one look by number. Use the selected look ID as the HeyGen `avatarId`.

Use landscape settings for landscape looks and portrait settings for portrait looks unless the user
asks for a different format.

### Step 5 - Script And Overlay Plan
Write a strong narration script before optimizing overlays. Keep the script conversational, clear,
and ready for text-to-speech or avatar narration.

Script rules:
- Write for a general curious audience unless the user specifies otherwise.
- Use one idea per sentence.
- Explain jargon in plain English.
- Do not invent statistics or factual claims.
- Keep visual notes out of the narration.
- Use compatible pause tags if the target tool supports them.
- For longer videos, include an intentional spoken close, such as a short like/subscribe/thanks
  message, unless the user asks for a different ending.
- Include an end overlay or byline during the spoken close.
- End with a final pause when appropriate.

Present:

**Script**
The full narration script.

**Overlay Plan**
A human-readable table with timing, overlay type, on-screen text or visual description, asset name
or prompt, placement, and animation.

Anchor overlay timing to the narration cue it supports, not only to an estimated clock time. For
example, note that a graphic should appear when the presenter starts talking about script approval,
graphics review, avatar rendering, or final assembly.

**Graphics To Generate**
A numbered list of filenames and full prompts.

Also create a reviewable timing workbook, such as `script-timing.xlsx`, before graphics are
generated. Include:
- narration sections or paragraphs
- estimated start and end time
- overlay or graphic timing
- graphic filename, HyperFrames-native text description, or graphic prompt
- placement and animation notes
- planned HeyGen scene boundaries if the script needs to be split

Ask:

`Any edits before I generate the graphics?`

Do not proceed until the user approves the script and overlay plan.

### Step 6 - Create Output Folder And Graphics
After approval, create an output folder using a date-stamped slug, for example:

`<topic-slug>_<YYYY-MM-DD>`

Inside it, create:

`graphics/`

Generate or collect only the graphics that need to be raster image assets. Use HyperFrames-native
HTML/CSS text for editable text cards, labels, callouts, lower thirds, boxes, and simple diagrams
when possible.

Ask:

`Approve these graphics for the HyperFrames render?`

Do not create the HeyGen video or final composition until the graphics are approved.

### Step 7 - Save Production Package
Save the approved production files:
- `script.txt`
- `script-timing.xlsx` or another reviewable timing workbook
- `overlays.json`
- `graphics-prompts.md`
- `graphics/`
- `prompt.txt`
- any user-provided package files that should be preserved

### Step 8 - Generate HeyGen Presenter Video
Create the presenter video with the selected look ID as `avatarId`.

Recommended behavior:
- Use the selected avatar/look.
- Use the avatar default voice unless the user specifies another voice.
- Preserve approved script pause tags.
- If the script is too long for one render, split it into multiple presenter render segments only at
  paragraph boundaries. Keep each segment safely under the provider's script length limit and add a
  short pause at the end of non-final segments so joins do not feel rushed.
- Do not burn captions unless explicitly requested.
- Use Avatar V when supported.
- Poll until the video is completed or a real failure is returned.
- Download the completed presenter video as `video.mp4`.
- After the presenter video or scene renders complete, reconcile overlay timing against the actual
  avatar delivery before building the final composition. Update the timing workbook and
  `overlays.json` when the real speech pace differs from the estimate.

### Step 9 - HyperFrames Composition
Create `hyperframes/index.html` inside the output folder.

The composition should:
- include a title card before the presenter starts speaking
- embed `../video.mp4` as the base presenter video/audio layer
- delay the presenter layer until after the title card
- render overlays, generated graphics, user-provided graphics, zooms, transitions, and timing
- use readable text and consistent placement zones
- use full-screen or larger reading moments for detailed graphics when viewers need to inspect them
- register a paused timeline in `window.__timelines[compositionId]`

For graphics-friendly presenter layouts with a clear display area, optionally use a persistent
virtual display panel. This keeps a subtle background, texture, or filler image visible when no
active graphic is on screen. Render normal overlays above this panel. Use this only for layouts
where the display area is calibrated and will not cover the presenter.

Render the final video with HyperFrames, for example:

```bash
npx --yes hyperframes render "<folder>/hyperframes" --format mp4 --fps 25 --quality standard --workers 2 --output "<folder>/video-hyperframes-only.mp4"
```

Use FFmpeg only for inspection, decode checks, or extracting preview stills, not for assembling the
final composition.

### Step 10 - Final Review
Create:
- `title-card.png`
- `youtube-thumbnail.jpg`
- useful preview stills

Show the user the final video path, title card, thumbnail, and preview stills. Ask:

`Please review the HyperFrames final. Any changes before I upload to YouTube?`

Do not upload until the user explicitly approves the rendered final video.

### Step 11 - Optional YouTube Upload
If a YouTube channel was selected and the final video is approved:
- Upload the final HyperFrames-rendered video.
- Default to private visibility unless the user asks otherwise.
- Disclose synthetic or altered content when required.
- Upload the thumbnail for normal long-form videos.
- Save the upload metadata in `prompt.txt`.

## Suggested Starter Prompt
```text
I would like to create a Codex workflow that lets me generate a script on a given topic, use my
HeyGen account to generate an avatar presenter video from that script, use Codex to generate images
and graphics for the video, and then use HyperFrames to put everything together into a final video.
Walk me through this process step by step. I know I will need access credentials or API setup for
YouTube and HeyGen.
```

## Safety Notes
- Keep API keys and OAuth tokens outside public files.
- Use placeholders in shared examples.
- Require human approval before publishing or uploading.
- Save enough production metadata to make every video reproducible.
