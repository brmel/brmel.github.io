# Prompt templates

Fill the brackets. Paste the Locked Prompt Block verbatim at the top of every Gemini or Veo prompt.
Personal lane: Gemini and Veo make b-roll and inserts only, never Brahim.

## Locked Prompt Block (v0.1)

```
STYLE LOCK, personal brand v0.1. Calm, documentary, natural light. Neutral white and soft grey
surfaces (#ffffff, #f1f3f4), near-black ink tones (#1f1f1f), one rust accent (#a8431a) on a
single small object only. Generous empty space, uncluttered. Vertical 9:16. Leave the upper and
lower thirds quiet for captions. NO text, letters, numbers, signs, logos, barcodes or QR codes.
NO screens facing the camera. NO identifiable faces; people only from behind or out of focus.
No brand names. Photographic, not illustrated.
```

## 1. Character sheet

Not used in the personal lane (no AI likeness of him). For an object that recurs (a boarding
pass holder, a notebook), use:

```
[LOCKED BLOCK]
Object sheet: [object], three views on one sheet (front, side, three-quarter), plain #f1f3f4
ground, soft daylight. The object is identical in all views. No text anywhere.
```

## 2. Keyframe (Gemini image)

```
[LOCKED BLOCK]
Scene: [place, past and generic, never a routine spot]. One action: [action]. Emotion: [one word].
Camera: [eye level / low / top-down], [lens feel: 35mm / 50mm]. Vertical 9:16 with empty space at
[top/bottom] for a caption. Any phone in frame faces away from the camera. No text, signs or logos.
```

## 3. Animate (Veo, image-to-video from an approved keyframe)

```
[LOCKED BLOCK]
Animate the attached keyframe. One action only: [action]. One camera move only: [slow push-in /
slow pan left / static]. Length [5-8] seconds. Keep the first and last half-second almost still
(edit handles). Ambient sound only: [room tone / airport hall murmur]. No dialogue, no music.
No text appears. Do not change the composition.
```

## 4. Voice

His real voice, recorded on his phone in a quiet room, one take per line, 2 s of silence before and
after. Line lengths are timed to shot seconds in `script.md`. Read-aloud test: if a line sounds
written, rewrite it before recording. AI Studio TTS is never used for him.

## 5. Assembly spec (Claude local, Remotion)

```
Inputs: episodes/<NN>/ script.md, shots.md, captions.md; media from the Drive episode folder.
- 1080x1920, 30 fps, master + cover frame (PNG).
- Captions burned in from brand-video.yaml `captions`; the one number in accent.
- Real UI = real screenshots composited (never AI-drawn). Numbers, the mark and the end card are
  rendered in code from brand-video.yaml.
- Signature transition: aperture match cut, mark ticks 6 frames in accent, at the cut named in shots.md.
- End card 1.5 s: mark, claim, CTA.
- Audio: his voice; ambient from Veo or field audio; music only added later in CapCut, licensed.
- Exports: <NN-slug>_master_1080x1920.mp4, <NN-slug>_cover.png, <NN-slug>_<lang>.srt
- Record brand-video.yaml version in generation-log.md.
```
