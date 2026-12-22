# edit-reels-with-ai
# Edit a Reel with AI: the prompts

These are the prompts I used to turn two phone clips and one separate mic recording into a finished 45-second vertical reel, with captions, color and sound.

- **Claude Code** did the editing in DaVinci Resolve.
- **Codex** reviewed each version as a second opinion.
- **I** made the decisions.

Replace anything in `[BRACKETS]` with your own details. The examples come from my reel: a talking-to-camera video, filmed in the car, about becoming a great-uncle.

## What you need

- **DaVinci Resolve Studio.** I used the paid version and haven't tested this with the free one.
- **Claude Code**, with a Claude subscription. I used the $20 plan.
- **Codex CLI**, with a ChatGPT account, for the reviews.
- **A connection between Claude and Resolve.** I used a DaVinci Resolve MCP server.
- **Python and ffmpeg** for the review bot.

Install Claude Code on Windows (PowerShell):

```
irm https://claude.ai/install.ps1 | iex
```

On Mac or Linux:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Install Codex (needs Node.js), then sign in:

```
npm install -g @openai/codex
codex login
```

## Before you start

1. Make a new folder and **copy** your clips and audio into it. Keep the originals somewhere else.
2. Open a terminal in that folder and type `claude`.
3. Don't move or rename the folder later. Resolve links to the files, it doesn't copy them.

---

## 1. Look at the footage

```
Look at the files in this folder and tell me what footage and audio I have.
```

## 2. Connect to Resolve

```
We're going to edit these files in DaVinci Resolve Studio. Check whether you can connect to it, and tell me what you need.
```

## 3. Create the project

```
Create a new Resolve project called [PROJECT NAME]. Import all the video and audio from this folder, and build one master timeline with them. Don't edit anything yet.
```

## 4. Sync, transcribe and propose a cut

```
The separate audio file is mic audio from the same shoot. Transcribe all the clips to confirm, then sync it to the video and use it as the main audio. Mute the camera audio, don't delete it.

This is a [talking-to-camera reel about MY TOPIC], posting as a vertical [Instagram Reel]. Target [30-60 seconds]. Open with the strongest line in the first 3 seconds.

Build one master timeline with everything synced. Then show me the transcript and a proposed cut list. Don't cut anything until I approve. Check whether the footage is HDR and tell me before any color work.
```

## 5. Approve the rough cut

Read the cut list first, then change this to match what you want.

```
Approved with these changes. Work on a duplicate timeline and keep the synced master untouched.

1. Hook: use line [NUMBER]. Tighten the pauses and aim for [4] seconds or less without cutting words.
2. [Line 5 into 6]: keep the gap tight so the joke lands.
3. [Line 8]: too long. Trim the pauses, but keep a short beat before the punchline.
4. After line [NUMBER]: hold about half a second, so the change in tone has room.
5. If any line has distorted audio, compare it with the other takes. Use the one with clean audio and a complete ending. If they're all flawed, tell me.
6. If the footage is HDR, convert it to SDR Rec.709. Conversion only, no creative grade yet.

Don't cut off any words or breaths unnaturally. No captions, music or zooms yet. Report the final runtime and any cuts that look or sound rough. Don't export yet.
```

Now watch it yourself, with sound.

## 6. Hide a name (optional)

```
Duplicate the current timeline and keep the old one untouched.

1. Replace only the spoken name with a bleep. No part of the name can be audible, including on the muted camera track.
2. Add a small black censor bar over my mouth for about half a second, starting 2-3 frames before the bleep. Track my mouth if my head moves. Check every frame.
3. Show the name as [BLEEP] in captions.

Never write the name in captions, timeline or file names, markers or your replies.
```

> **If you're recording your screen:** the name can still show up in your transcript or chat. Blur it before you publish.

## 7. Build the review bot

```
Build me a second-opinion review bot for my video edits using the Codex CLI. You're the editor; Codex is the independent reviewer.

First check that Codex is installed and logged in, and that ffmpeg and Python are available. Ask before installing anything.

Make a codex_review folder with:

1. A script that turns an exported video into a review packet: time-stamped frames every half second on contact sheets, one frame per shot, a transcript with word times, and a technical report (size, frame rate, color tags, duration, loudness, true peak).

2. A PROMPT.md checklist covering:
- Hook, pacing, story order and weakest line
- Captions against the transcript, and whether the highlighted word matches the spoken word
- Skin, clothing and brightness matching from shot to shot
- Private info on screen
- Technical specs
Ask for a score out of 100, a verdict, timestamped findings with evidence, a list of moments I should listen to, and what it couldn't check. Tell it to find real problems, not give praise.

3. Stage rules. On a rough cut, missing captions, color and final loudness are notes, not failures. On a finished cut, don't suggest story changes unless something is broken.

4. A script that sends the packet to "codex exec" in read-only mode and saves the review as Markdown. Attach the sheets as images and paste the text into the prompt. Stop after 2 reviews per version and ask me before running more.

5. A privacy check that stops the review if a name I choose appears in any outgoing text. Tell me it can't check images.

The change log for each version must list the stage and my intentional choices, so Codex doesn't report them as mistakes.

Test it on my latest export. Tell me which findings you agree with and why. Don't edit until I approve.
```

> **Good to know:** the frames and transcript are sent to OpenAI. The video file itself isn't. Codex can't hear the audio or judge motion here, and it does raise false alarms.

## 8. Fix what the review found

```
Apply notes [NUMBERS]. Skip [NUMBERS]. Build it as a new version and keep the old one untouched.

[Add your own changes here.]

Export a draft and run Codex once. Show me the new score, what improved and anything that got worse. Don't edit further until I approve.
```

When the story works, lock the cut. Everything after this gets redone if the cut changes.

## 9. Finish it in one pass

I did these steps separately and it cost me extra rounds. Do them together.

```
The cut is locked. Duplicate it as FINISH v1 and keep the rough cut untouched.

1. HEADLINE: "[YOUR HEADLINE]" from the first frame until the hook ends. Keep it off my face and clear of the captions.

2. CAPTIONS: highlight each word in yellow (#FFD700) as I say it. Other words stay white.
- Use each word's real start time, checked against the waveform. Never space words evenly.
- Turn each word back to white when I stop saying it. No yellow during pauses.
- Montserrat ExtraBold, black outline, soft shadow, 3-6 words, two lines max, always in the same spot.
- Keep them clear of my mouth and the app's buttons.

3. AUDIO: go easy on noise reduction. A natural voice with some background noise beats a thin or watery one.
- Check every cut for clicks, clipped words, half breaths and jumps in tone or background noise. Use crossfades of about 3 frames and steady background noise under gaps.
- Aim for -15 LUFS, with true peak below -1 dB.
- Give me a 10-second before and after clip of the noise reduction.

4. COLOR: match skin, exposure and white balance across all shots, using the best-looking one as the reference. Keep it natural. Leave blown-out areas bright, not grey.

No music. Export one draft tagged Rec.709, run ONE Codex review, then stop. Show me the score, every note, one frame per shot, and 6 frames comparing the yellow word with the word being spoken. Don't fix anything else until I choose which notes to apply.
```

Listen on headphones, then on your phone. Neither AI could hear my audio, so this part is on you.

## 10. Export the final

```
Apply notes [NUMBERS]. Skip the rest. The cut stays locked and the audio is approved as is.

Build it as a new version and keep the old one untouched. No new Codex review. Check it yourself: headline, captions, any bleep and censor bar, loudness and Rec.709 tags.

If everything passes, export the final as [PROJECT NAME]_FINAL.mp4 in a Final_Export folder: 1080x1920, [30] fps, H.264, high quality, around 20 Mbps. Check the exported file itself, not just the timeline.
```

## 11. Write the post

```
Write an Instagram caption for this reel in my voice: short, funny, then warm. End with a question people will want to answer. Add 5 hashtags and suggest a cover frame with its time. Don't name anyone.
```

---

## What I'd do differently

- **Lock the cut first.** Captions, color and sound all depend on it.
- **Finish in one pass.** Ask for captions, audio and color together.
- **Limit the reviews.** Two rounds per version is plenty.
- **Listen early.** Good loudness numbers don't mean it sounds good.
- **Don't chase the score.** Mine went 83, 84, 85, 87. The notes mattered more than the number.
- **Disagree with the AI.** Codex wanted to cut a line that set up my ending. I kept it.

## Before you share your own project

Leave out anything with private information: footage, transcripts, review frames, review reports, and the list of names you're hiding. That includes scrambled or hashed name lists, because short names are easy to guess.

