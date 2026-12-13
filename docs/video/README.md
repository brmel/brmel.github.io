# Video

Branded story videos for Brahim's personal brand (LinkedIn, Instagram, Facebook, X). Text,
prompts and scripts live here; heavy media (keyframes, clips, renders) lives in a private Drive
folder, linked from each episode folder. Strategy stays in that private folder; this folder is the
production system only.

System version: see `brand-video.yaml` (`version`). Every episode records the version it was made with.

## Why it exists

A video earns its slot only if it makes a reader open the site: the article behind the story, then
the resume. Every episode points at a published ibraverse page that proves the claim.

Tracking issue: #31.

## Gate

Production waits on decision D0 (a personal milestone). Writing on paper (briefs, scripts, prompt
packs) is allowed; filming, generation and publishing wait.

## Open decisions

| ID | Question | Blocks |
|---|---|---|
| D0 | Does production wait on a personal milestone? | filming, generation, publishing |
| D1 | Does "no work content" mean employer material only? | format F5, episode 10 |
| D2 | Are past places (Algiers, Montréal) allowed on screen? | format F4, episode 09, the match cut |

## Tool routing

| Who | Does |
|---|---|
| CEO agent (this lane) | research, story, script, prompts, QA, packaging, analytics |
| Brahim | films himself (face, hands, voice), generates b-roll in Gemini/Veo on his quota, approves |
| Gemini (image) | keyframes for b-roll and inserts only. Never Brahim's face, never a character standing in for him |
| Veo (image-to-video) | animates approved b-roll keyframes |
| Google AI Studio TTS | not used for his voice. Personal lane = his real voice, always |
| Claude (local, Mac) | Remotion assembly, captions, code-rendered numbers, UI composites, end card, localization renders, repo work |
| Claude Design | static covers and cards |
| CapCut | final polish and licensed or trending audio only |

Built-in video generation in agent tools is storyboard and overflow only, never a published scene.

## Workflow states

`brief → script → keyframes awaiting approval → scenes → assembly → QA → awaiting approval → published → measured → retrospective`

- Each state is a line in the episode's `generation-log.md`, with date.
- QA uses `checklist.md`. Any "no" sends the shot back; nothing publishes with a "no".
- Retrospective: ONE versioned system change per cycle. A flop changes `brand-video.yaml` or a
  template in `prompts.md`, not only the post. Bump `version`, log the change at the bottom of this file.

## Episode folder

`episodes/NN-slug/`: `brief.md`, `script.md`, `shots.md`, `prompt-pack.md`, `generation-log.md`,
`captions.md`, `post-copy.md`, `metrics.md` (after publish). Media: the episode's folder in the
private Drive `video` folder, linked at the top of `generation-log.md`. The ranked bank is
`episodes/README.md`.

## Measurement

Per post: sends per reach (the first metric), saves, comments, profile taps, link clicks from the
first comment. Per cycle: GA4 `contact_click` on ibraverse.ca. Only the second line moves the score.

## Changelog

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-13 | First draft from the Dec 12 directive. |
