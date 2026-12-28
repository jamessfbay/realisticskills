# muse-real-person-skill

A skill for making AI person videos feel like real life: lived-in, phone-shot, candid footage instead of polished ads and posters.

The goal is not to make the person more "polished," but to make the viewer believe: **these people were already living there before recording started, and their life continues after it ends.**

[The skill and the user brief](#the-skill-and-the-user-brief) · [Theory](#a-theory-of-candid-phone-video) · [Technical architecture](#technical-architecture) · [Series continuity](#series-continuity) · [Quick start](#quick-start)

## The skill and the user brief

The skill defines a reusable way to plan and review a shoot. The user brief gives that method a subject, a purpose, and constraints for this particular clip. A one-sentence idea is enough to begin. The user can also specify a creative decision as precisely as an exact line of dialogue or a camera position.

| Source of a decision | Responsibility |
|---|---|
| **Skill framework** | Defines the questions every scene plan should answer, the available modes and defaults, and the checks to run on the result. For example, it asks what triggers a camera movement and how to check continuity across frames. |
| **User brief** | Sets the creative intent for this shoot. That can include the event, whose point of view to use, details to preserve from a reference, or limits on duration, cuts, dialogue, and sound. An explicit instruction for this clip takes priority over switch settings and defaults. |
| **The assistant applying the skill** | Turns those choices into a concrete plan. It can infer a gaze target or the sound of a moving object from the event. If an open question would change who the subject is or what the scene is about, it resolves that ambiguity with the user. |

### One brief, one change

> Film my grey tabby waking up on my pillow. Ten seconds, one take, no dialogue.

The brief specifies the cat, the setting, the length of the take, and the absence of spoken lines. One possible plan starts on an ear twitch, follows the cat's paw with a small tilt as it stretches, and picks up the rustle of the pillowcase. The tilt and rustle are choices for this shoot. They satisfy two general rules in the skill. The paw gives the camera a reason to move, and its contact with the fabric gives the sound a source.

Now add **“Keep the phone perfectly still.”** Frame the pillow wide enough at the outset for the paw to stretch into view. At review, a drifting frame is a defect because the user asked for a fixed shot. The same movement would have had a purpose in the first version.

### Why divide the decisions this way?

The user can spend a short brief on what makes a clip worth filming and rely on the skill to bring up timing, sound, and continuity on every shoot. The division also gives an editor a way to trace a bad result. A camera tilt in the fixed-shot version points back to a missed instruction in this brief. If props repeatedly change shape across unrelated shoots, the shared reference and continuity checks are the place to investigate. [See how the framework and brief feed the production workflow](#technical-architecture).

## Core principle

> **Who is holding the phone? Why did they press record at this moment? What do they want to keep? And why do they stop here?**

## A theory of candid phone video

A candid clip tells two stories at once. One is what happened between the people in the scene. The other is how one of them came to record this particular part of it. A viewer can follow both when a glance, a sound, a change of framing, and even the cut have causes they can recognize.

![Recording motive leads to event causality, then to operator perspective. Continuity keeps the same people, props, and place recognizable across all three.](images/candid-video-framework.webp)

| Element | What it explains | How to use it |
|---|---|---|
| **Recording motive** | Why this person keeps this stretch of time. Their relationship gives the moment meaning, and their next action gives it an ending. | Name the person holding the phone, what they hope to keep, and what finally draws them away from filming. |
| **Event causality** | Why the subject reacts at this instant. A sound, sight, or touch changes what they know or what they are doing. | Choose one peak. Work backward to the earliest cue the subject could notice, then give them time to look, recognize it, and respond. |
| **Operator perspective** | How the event reaches the viewer. The operator has a particular position, line of sight, and reaction time. The microphone travels with them. | Describe what the operator can anticipate and what catches them by surprise. Time the framing or focus change to that discovery. Place each voice and object sound at its distance from the phone. |
| **Continuity** | How the viewer recognizes the same people and place as the action unfolds. Earlier actions leave traces, and later actions can change them. | Across every beat, track identity, layout, and prop state. Two cups on a bench suggest an earlier stop. A leaf can move from the path into the foreground once someone picks it up. |

### Reading a scene through the framework

In *Autumn Date*, the boyfriend raises his phone to film the ginkgo avenue. His partner is walking ahead. He calls her name, she turns, and her puzzled look becomes a smile when she notices the phone. Later, she brings a leaf so close that focus slips and his wrist wobbles. She reaches for the phone herself, giving the clip its ending. The same leaf connects what she does on the path to what briefly fills his frame. [Read the timed scene](examples/autumn-date.md).

Try having her smile into the lens before he calls her name. She now appears to know she is being filmed, and the call loses its purpose. To recover the moment of discovery, keep the pause between hearing her name and recognizing the phone. If the timing works but the leaf changes shape across a cut, check the prop reference. The first problem concerns what she knows. The second concerns what the viewer can recognize.

## From theory to prompts

- **One event, one peak reaction.** Derive the timeline backward from the peak; each segment contains one main change, with causal order `stimulus → gaze → action → expression reaction → camera reacts half a beat late`.
- **The camera operator is a character** — relationship, height, emotion, knowledge boundary, physical state — even if their body never appears.
- **Every gaze needs a target.** The subject looks at people, objects, and events, not performing for an audience.
- **Lived-in traces** (two different cups, opened packaging, a half-finished drink) prove life existed before recording. Use 3–5, plus fixed spatial anchors.
- **Camera imperfections need triggers** — tracking lag, focus hunting, a wrist wobble from laughing. Character-geometry jitter (face drift, feature jumps) is an error, not realism.
- **Lock references, not just the face**: character master, prop before/after states, scene first frame — each labeled with its purpose.
- **Sound in three layers**: dialogue, object sounds, environment, with microphone distance. The operator's voice is closer and drier than the subject's. A face reference does not lock voice identity.
- **Nine-grid first for candid work, crop panels for generation.** Never feed the whole grid to a video model. Atmosphere one-takes lock first/peak/ending frames instead.
- **Dual-output prompts**: a character/prop setup-image prompt and a video prompt, produced separately. For overseas models, English framework + original-language dialogue in quotes.
- **No enhancer**: turn off Prompt Enhancer / beauty polishing when generating the character master, or freckles, pores, oil shine, flyaways, and pilling get polished back into an influencer face.

## Technical architecture

The skill lives in one file. The YAML front matter in `SKILL.md` gives its name, `muse-real-person`, and describes the requests it applies to. The Markdown body tells the assistant how to turn a brief into prompts, choose references, and review the result. The host supplies the image and video generation tools. [Read the skill definition](SKILL.md).

![The reusable skill framework and the user brief feed mode selection and scene planning. The resulting visual references and video prompt guide generation. Review covers both frames and audio.](images/skill-architecture.svg)

### How the brief becomes a scene plan

The assistant chooses a mode from the subject and applies the settings for this request. Asking for a single take with no storyboard skips the usual candid nine-grid. Turning off the master switch sends the original brief forward with any explicitly requested options. [Three modes](SKILL.md#three-modes) · [Switch rules](SKILL.md#switches-turn-modules-onoff-by-description).

The first planning artifact is the **recording motive card**. It specifies who films, why recording starts, what each person knows, the peak reaction, why recording stops, and what happens outside the clip. Working backward from the peak gives each timed beat one change to stage. The same plan determines which details need a visual reference and which belong in the video instructions. [Production order](SKILL.md#production-order).

### What reaches the generator

| Artifact | Responsibility | Example from *Autumn Date* |
|---|---|---|
| Setup-image prompt | Specifies the character and prop details that should carry across shots. Existing references can supply these details. | The character sheet establishes the brown knit sweater and ivory skirt for all five segments. |
| Reference images | Each image has a stated purpose. A multi-segment candid scene uses individual crops from the preview grid. An atmosphere one-take can use opening, peak, and ending keyframes. | The park's first frame establishes the bench position and the direction of the afternoon light. |
| Video prompt | Combines the requested format with the event, reference purposes, timed actions, camera behavior, sound, continuity, and scene-specific failures to avoid. | From 12 to 16 seconds, the leaf approaches the lens, the operator steps back, and focus hesitates between the leaf and her eyes. |

By default, the assistant writes the setup-image prompt and video prompt separately. Turning off dual output combines them. The exact field order and a filled-in video prompt are available in the [prompt structure](SKILL.md#prompt-structure) and the [timed example](examples/autumn-date.md).

### Generation and review

Before generation, the assistant checks duration, reference limits, and available quota. If quota blocks a run, the character sheet, first frame, and prompts are the materials to save for resuming. After generation, the assistant inspects keyframes or a contact sheet and listens to the audio. It identifies the time and type of each defect so the fix can be local. For example, if the picture works but the voice is too loud, adjust the audio track and preserve the picture. [Generation strategy](SKILL.md#generation-strategy-and-quota) · [Pre-delivery checks](SKILL.md#pre-delivery-checks).

## Series continuity

When a character comes home after three episodes away, viewers may recognize her round glasses and remember which side of the sofa the window is on. The skill uses two kinds of reference to preserve those details. Series continuity is on by default for recurring characters and off for one-off videos.

| Reference | What to record | How to use it in an episode |
|---|---|---|
| **Character bible** | A written profile of appearance, signature clothing, habits, speech, and recurring details such as a pet. Keep the character sheet and a pointer to the approved voice track alongside it. | Read the profile before writing the scene. It can establish a friend's round glasses and way of speaking while leaving today's outfit and dialogue open. |
| **Camera angles for recurring spaces** | One or two reference views of a frequently used room, showing doors, windows, furniture, key props, and the usual direction of light. | Choose a view that fits the action, then place the character in it. A visit to a shop can use a one-off setting. On returning home, pick up the room references again. |

![Series continuity workflow with an illustrative room plan. Two camera positions share the same sofa and window. Review the episode against the character and location references, then record lasting changes for future episodes.](images/series-continuity.svg)

**For each episode**, read the character bible, choose a location and angle, then plan why recording starts, which moment matters, and why it ends. Compare the resulting frames with the references. If the sofa jumps across the room, correct the shot. If the character buys a mug and keeps it, note its first appearance in the bible and update the room reference for future episodes. On a live shoot, these views can also help a camera operator find the original position on a return visit. [Full series workflow](SKILL.md#series-episode-workflow).

### The same two friends in three places

In storyboards 19–21, look for the short bob and round glasses as the friends move from the shopping street to a fitting room and then a record shop. Trying on a blazer changes the outfit for a reason the viewer can see. Sharing headphones in the next location gives the pair a new action while keeping them recognizable. These three grids illustrate character continuity on an outing. The room diagram above is a separate planning example. [Scene-by-scene notes](examples/scene-gallery.md#best-friends-nine-grids-1921).

| 19 · Shopping street | 20 · Clothing store | 21 · Record store |
|---|---|---|
| ![The two friends share a snack and try on a frog hat](images/19-besties-shopping-street-nine-grid.webp) | ![The same friends browse clothes and try them on](images/20-besties-clothing-store-nine-grid.webp) | ![The pair browse records and share headphones](images/21-besties-record-store-nine-grid.webp) |

## Three modes

| Mode | For | Core |
|---|---|---|
| **A. Real-life candid** (default) | Couples' daily life, friend POV, family, pets, shop visits, lifestyle product presentation, short dialogue drama | One event already happening; the subject lives inside it |
| **B. Atmosphere portrait** | Seaside, sunset, street look-backs, selfie vlogs, solo emotional close-ups | One core dynamic, one dominant light, eye arc, skin imperfections, secondary physics — still with a reason for filming |
| **C. Product / pet / food lifestyle** | Commerce, pets, food | Discovered through real use, never reciting selling points to camera; invariant features locked by reference |

## Switches: turn modules on/off by description

Modules can be switched with natural language — "turn off the nine-grid this time," "BGM on," "more imperfection," "reset to defaults." No scope stated means current task only; "from now on" changes the long-term default. Explicit specs for the current task always win over switch settings.

| Switch | Default | When on | When off |
|---|---|---|---|
| Real-person master switch | On | The full recipe | Generate directly from the original description |
| Nine-grid preview | Candid on, atmosphere one-take off | Nine-grid first, then crop panels | Lock first frame/keyframes, generate directly |
| Character master | On when consistency matters | Four-panel character sheet first | Existing references or text only |
| No-enhancer | On | Enhancer/beauty polishing off, details checked | Automatic polishing allowed |
| Dual-output prompts | On | Setup prompt and video prompt separately | One combined prompt |
| English framework | Overseas models on, Chinese-strong off | English framework + original-language dialogue in quotes | Full Chinese framework |
| Imperfection system | On (moderate) | 1–3 items from each of six layers | No proactive pores/oil/pilling details |
| Camera imperfections | On (1–2) | Motivated lag, focus hunting, wrist wobble | Stable, clean camera |
| Lived-in traces | On | 3–5 traces + fixed anchors | Clean, simple scene |
| BGM | Off | Music fitting the topic, ambience kept | On-site sound only |
| Schematic confirmation | Off | Show storyboard and wait for confirmation | Internal preview, keep generating |
| Series continuity | On for recurring characters, off for one-offs | Reuse the character bible and recurring location views across episodes | Plan the character and location independently for each video |

Full switch rules are in [SKILL.md](SKILL.md).

## Quick start

1. Read [SKILL.md](SKILL.md) — the full method: recording motive card, timeline, references, gaze, operator, lived-in traces, light/imaging, imperfection system, prop feasibility, sound, negative list, generation strategy, prompt structure, and pre-delivery checks.
2. See a complete worked example in [examples/autumn-date.md](examples/autumn-date.md) — event design plus a ready-to-use 20-second prompt.
3. Browse [examples/scene-gallery.md](examples/scene-gallery.md) for 21 scene concepts, including three connected best-friends storyboards and before/after comparisons of selected earlier scenes.
4. Give the skill a one-sentence topic; it expands internally into a setup-image prompt and a video prompt, previews with a nine-grid or keyframes when appropriate, and generates.

## Gallery

The contact sheet covers scenes 01–18. The three newer storyboards appear together in [Series continuity](#the-same-two-friends-in-three-places).

![Contact sheet of scenes 01–18](images/contact-sheet.jpg)

A few highlights — full gallery with descriptions in [examples/scene-gallery.md](examples/scene-gallery.md):

| | |
|---|---|
| ![01 Rainy convenience store](images/01-rainy-convenience-store.webp) | ![05 Hokkaido snow station](images/05-hokkaido-snow-station.webp) |
| 01 — Rainy convenience store (triptych) | 05 — Hokkaido snow station (triptych) |
| ![09 Autumn date nine-grid](images/09-autumn-date-nine-grid.webp) | ![16 Home cat selfie nine-grid](images/16-selfie-home-cat-nine-grid.webp) |
| 09 — Autumn date (nine-grid, made into a 20s video) | 16 — Home cat selfie (selfie nine-grid) |
| ![18 Sunset terrace triptych](images/18-sunset-terrace-triptych.webp) | ![03 Christmas gift surprise](images/03-christmas-gift-surprise.webp) |
| 18 — Sunset terrace (atmosphere one-take) | 03 — Christmas gift surprise (triptych) |

> Scenes 01–18 explore different characters and settings. Scenes 19–21 follow the same two friends. Before turning a selected scene into video, lock face, hairstyle, and outfit with a character master, then crop the individual panels you want to use as references.

Before/after with the stricter no-enhancer rules (top BEFORE, bottom AFTER):

![01 Rainy convenience store before/after](images/compare/compare-01-rainy-convenience.jpg)

## Repository structure

```text
muse-real-person-skill/
├── README.md                  # this file
├── SKILL.md                   # the full skill (English)
├── examples/
│   ├── autumn-date.md         # worked example with a ready-to-use prompt
│   └── scene-gallery.md       # numbered 01–21 gallery with descriptions
└── images/
    ├── candid-video-framework.webp # illustrated framework for candid phone video
    ├── skill-architecture.svg      # technical workflow and prompt outputs
    ├── series-continuity.svg       # character and room references across episodes
    ├── 01-rainy-convenience-store.webp
    ├── 02-seaside-bicycle-morning.webp
    ├── 03-christmas-gift-surprise.webp
    ├── 04-cat-steals-pillow.webp
    ├── 05-hokkaido-snow-station.webp
    ├── 06-taipei-night-market.webp
    ├── 07-kitchen-pasta.webp
    ├── 08-riverside-shiba.webp
    ├── 09-autumn-date-nine-grid.webp
    ├── 10-sakura-picnic-nine-grid.webp
    ├── 11-summer-festival-nine-grid.webp
    ├── 12-camping-morning-nine-grid.webp
    ├── 13-aquarium-date-nine-grid.webp
    ├── 14-selfie-commute-nine-grid.webp
    ├── 15-selfie-seaside-sunset-nine-grid.webp
    ├── 16-selfie-home-cat-nine-grid.webp
    ├── 17-selfie-train-trip-nine-grid.webp
    ├── 18-sunset-terrace-triptych.webp
    ├── 19-besties-shopping-street-nine-grid.webp
    ├── 20-besties-clothing-store-nine-grid.webp
    ├── 21-besties-record-store-nine-grid.webp
    ├── contact-sheet.jpg      # scenes 01–18 on one sheet
    └── compare/               # before/after no-enhancer comparisons
        ├── compare-01-rainy-convenience.jpg
        ├── compare-05-hokkaido-snow.jpg
        └── compare-16-home-cat-selfie.jpg
```

## Notes on AI disclosure

The people and events produced with this skill are fictional. Label generated content as AI-generated where platform rules require it. Do not package fictional people as real buyers, real partners, or real user reviews; advertising and PR require explicit disclosure.

## License

License to be chosen by the repository owner.
