# 01 Prompt pack (paste in order)

Save every output in the episode's private Drive folder (`video/01-dark-mode-boarding-pass/`)
with these exact names, then tell the lane they are there.

## Step A: character sheets

None. Brahim films himself (shots 1, 5, 6). Before filming, save one photo of the wardrobe lock as
`_reference/wardrobe-lock.jpg` if it does not exist yet.

## Step B: keyframes (Gemini image)

K1 → save as `01_K1_security-hall.png`
```
STYLE LOCK, personal brand v0.1. Calm, documentary, natural light. Neutral white and soft grey
surfaces (#ffffff, #f1f3f4), near-black ink tones (#1f1f1f), one rust accent (#a8431a) on a
single small object only. Generous empty space, uncluttered. Vertical 9:16. Leave the upper and
lower thirds quiet for captions. NO text, letters, numbers, signs, logos, barcodes or QR codes.
NO screens facing the camera. NO identifiable faces; people only from behind or out of focus.
No brand names. Photographic, not illustrated.
Scene: a modern airport security hall, a short queue seen from behind, people out of focus.
One action: the queue inches forward. Emotion: impatience. Camera: eye level, 35mm feel.
Vertical 9:16 with empty space at the top for a caption. No text, signs or logos.
```

K2 → save as `01_K2_scanner-red.png`
```
[same STYLE LOCK block as K1, verbatim]
Scene: close-up of a boarding-pass scanner's round glass window on a grey kiosk, glowing a faint
red-amber. One action: a hand pulls a phone away from the glass, the phone's screen faces away
from the camera. Emotion: frustration. Camera: low angle, 50mm feel, shallow depth of field.
Vertical 9:16 with empty space at the bottom for a caption. No text, signs, logos or barcodes.
```

Send both keyframes back in one message for approval before Step C.

## Step C: animate (Veo, from the approved keyframes)

V1 from K1 → save as `01_V1_security-hall.mp4`
```
[same STYLE LOCK block, verbatim]
Animate the attached keyframe. One action only: the queue inches forward one step. One camera
move only: slow push-in. Length 6 seconds. Keep the first and last half-second almost still.
Ambient sound only: airport hall murmur. No dialogue, no music. No text appears. Do not change
the composition.
```

V2 from K2 → save as `01_V2_scanner-red.mp4`
```
[same STYLE LOCK block, verbatim]
Animate the attached keyframe. One action only: the hand pulls the phone back from the glass.
One camera move only: static. Length 5 seconds. Keep the first and last half-second almost still.
Ambient sound only: a soft error tone and room murmur. No dialogue, no music. No text appears.
Do not change the composition.
```

## Step D: his footage and voice

- `01_S1_hand-phone.mov`, `01_S5_switch.mov`, `01_S6_corridor.mov` (vertical, 4K or 1080p, 30 fps).
- Voice: `01_VO_en_line01.m4a` … `01_VO_en_line06.m4a`, one file per row of script.md.
