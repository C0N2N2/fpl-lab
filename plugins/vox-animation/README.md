# 🎬 Vox Animation — a Claude Code plugin

Make a narrated, Vox-style explainer video with Claude Code. You bring an
idea; Claude turns it into a finished ~60-second motion-graphics video:
bold editorial collage (or cinematic paper diorama), documentary narrator,
tight fact-driven script.

## Install

```
/plugin marketplace add C0N2N2/fpl-lab
/plugin install vox-animation@vox-animation-marketplace
```

## Start

In any folder, run:

```
/vox-animation:make-video
```

…or just say **"let's make a video about …"**. Claude guides every step.

## How it works (about 15 minutes of your time)

| Step | What happens | Who does it |
|---|---|---|
| 1 | You give an idea (or ask for a trending one). Claude writes the angle and script. | Claude |
| 2 | **Style key**: Claude gives you one image prompt; you run it in your image generator. This image locks the look of the whole video. | You (1 generation) |
| 3 | **Scenes**: one prompt per 10-second scene; you run each in your video generator with the style key attached, and save them as `block01.mp4`, `block02.mp4`, … | You (6 generations) |
| 4 | **Voiceover**: Claude generates the narration on your machine, free. You pick the voice. | Claude |
| 5 | **Final cut**: Claude stitches scenes + narration into one MP4. | Claude |

## What you need

- Claude Code with this plugin installed
- Any AI image + video generator that accepts a reference image
  (Higgsfield, Veo, Kling, Runway, …), about 6 video generations per video
- Two free tools, `ffmpeg` and `edge-tts`. Claude checks for them and offers
  to install them.

The plugin only writes prompts and generates local audio. It never submits
paid generations anywhere; you run the video prompts yourself.

## Where your videos live

Each video is a folder under `vox-projects/<name>/` in the folder you are
working in: `pack.md` (script + prompts), `clips/`, `voice/`, `final.mp4`.

## Contents

| Path | What |
|---|---|
| `skills/make-video/SKILL.md` | The staged guided flow |
| `skills/make-video/references/vox-prompts.md` | `mixed` look: editorial collage vocabulary and prompt templates |
| `skills/make-video/references/diorama-doc.md` | `diorama` look: paper-diorama documentary playbook |
| `skills/make-video/scripts/assemble.sh` | ffmpeg assembly: clips + voice → `final.mp4` |
