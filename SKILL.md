---
name: muse-real-person
description: Create realistic, lived-in, phone-shot person videos with Muse. Use for person videos, realistic "real person" feel, removing the AI look, real-life scenes, boyfriend/friend POV, everyday short drama, street snaps, shop visits, pet and family candid shots, and lifestyle product presentation. First decide who pressed record and why they stop, then lock character/prop references, event causality, gaze targets, camera-operator reactions, lived-in traces, sound distance, and continuity; keep character geometry stable and avoid ad-style performance, background proliferation, dialogue-action contradictions, and temporal jitter.
---

# Muse Real-Person, Real-Life Video

The goal is not to make the person more "polished," but to make the viewer believe: **these people were already living there before recording started, and their life continues after it ends.**

There is only one core question:

> **Who is holding the phone? Why did they press record at this moment? What do they want to keep? And why do they stop here?**

Once the reason for filming holds, gaze, positioning, dialogue pauses, camera reactions, and the ending form a natural causal chain.

## Three modes

Judge the subject first; do not turn every person video into an atmosphere portrait.

### A. Real-life candid (default)

For couples' daily life, friend POV, family, pets, shop visits, lifestyle product presentation, and short dialogue drama.

- The core is **one event already happening**, not the subject displaying herself.
- The subject mainly looks at people, objects, or events, not performing for the lens.
- The camera operator has an identity, a relationship, emotions, and a knowledge boundary.
- The scene carries lived-in traces from before recording.
- The ending comes from a life action or emotional residue, not a posed freeze frame.

### B. Atmosphere portrait

For seaside, sunset, street look-backs, selfie vlogs, and solo emotional close-ups.

- Keep the earlier recipe: one core dynamic, one dominant light, an eye arc, skin imperfections, and secondary physics.
- Even in an atmosphere piece, give the operator a reason: a friend's candid shot, a self-recorded travel memory, waiting for someone.
- Avoid unmotivated continuous staring into the lens, hair-touching, smiling, and posing.

### C. Product / pet / food lifestyle presentation

- Do not have the person recite selling points to camera; let the product or animal be discovered through real use.
- The key is the before/after state, the reaction, and the result.
- Invariant features such as shape, coat color, markings, and packaging must be locked with reference images.

When the user explicitly specifies aspect ratio, duration, dialogue, music, one-take or multi-segment editing, obey the user; do not override explicit requirements with the default workflow. When the user gives only a one-sentence topic, fill in the production plan and generate directly instead of repeatedly confirming.

## Switches: turn modules on/off by description

Modules in this skill can be switched with natural language; no commands to memorize. When the user says "turn on X," "turn off X," "not X this time," "always turn on X from now on," or "reset to defaults," adjust the corresponding module; modules not mentioned keep their defaults.

| Switch | Default | When on | When off |
|---|---|---|---|
| Real-person master switch | On | The full recipe: recording motive, lived-in traces, imperfection system, camera imperfections, sound layers | Generate directly from the user's original description without proactive lifestyle rework; still obey explicit specs |
| Nine-grid preview | On for real-life candid, off for atmosphere one-takes | Produce a nine-grid first to check event and consistency, then crop panels to generate | Lock the first frame/keyframes and generate directly; "one-shot direct generation" / "just generate it" counts as off |
| Character master | On when consistency matters | Build a four-panel character sheet first to lock face, hairstyle, outfit | Use existing references or text description; do not generate an extra master |
| No-enhancer | On | Turn off Prompt Enhancer / beauty enhancement, state no retouching, and check real details survived | Allow the tool's automatic polishing; use when the user wants a polished/ad look |
| Dual-output prompts | On | Produce the setup-image prompt and the video prompt separately | Produce only one combined prompt |
| English framework | On for overseas models, off for Chinese-strong models | English framework + original-language dialogue in quotes | Full Chinese framework; off by default when the user already supplied a complete Chinese prompt |
| Imperfection system | On (moderate) | Pick 1–3 items from each of six layers: skin, hair/clothing, gaze, light traces, secondary physics, imaging | Do not proactively add pores, oil shine, pilling, etc.; "more/less imperfection" adjusts intensity |
| Camera imperfections | On (1–2) | Motivated tracking lag, wrist shake from laughing, etc. | Stable, clean camera; no hand shake or focus drift written in |
| Lived-in traces | On | 3–5 pre-recording traces plus fixed anchors | Keep the scene clean and simple |
| BGM | Off | Add music fitting the topic while keeping ambience | Keep only on-site sound |
| Schematic confirmation | Off | Show the nine-grid/keyframes to the user first and wait for confirmation | Preview internally and continue generating |
| Series continuity | On for series characters, off for one-offs | Character bible + fixed-scene multi-angle assets; each episode reads from the bible and picks a camera angle | Design character and scene independently per video |

Switch rules:

- **Scope**: "this time" affects only the current task; "from now on / by default" changes the long-term default, and the defaults in this table and memory are updated to match. With no scope stated, it affects only the current task.
- **Echo**: Before executing, echo the current switch state in one sentence, e.g. "This time: real-person on, nine-grid off, English framework on, BGM off," so the user can correct it; do not turn the echo into a confirmation gate.
- **Conflict priority**: The user's explicit specs for this task > switch settings > this skill's defaults. For example, if the nine-grid is off but the user then says "show me the storyboard first," showing the storyboard wins.
- **Master switch off**: All sub-switches are void until real-person is turned back on; but single items the user explicitly names (e.g. only BGM) still execute.
- **Reset to defaults**: When the user says "reset to defaults," every module returns to the defaults in the table above.

## Production order

### 1. Write the "recording motive card" first

Before generating, define six things internally:

1. **Camera operator**: age impression, relationship to the subject, height/position, how they hold the phone.
2. **Reason recording starts**: which moment do they want to keep? E.g. "her face when she finds the gift," "the cat sleeping in its new bed for the first time," "her turning back and realizing I'm filming."
3. **Knowledge gap**: what the operator knows that the subject does not yet; the camera must not spoil developments the operator does not know about yet.
4. **Peak moment**: choose only one most important reaction or change for the whole video; everything else is setup and residue.
5. **Reason recording stops**: why is it enough to stop here? E.g. needing both hands to help, not wanting to wake the cat, the subject coming over to grab the phone, laughing too hard to hold it steady, the event being complete.
6. **Before and after recording**: what were they doing before it started? What will they naturally do after?

If these six cannot be answered, redesign the event; do not compensate by piling on skin, lighting, and hand-shake keywords.

### 2. Derive the timeline backward from the peak

Default rhythm, scalable by duration:

- **15 seconds**: 0–4s establish the relationship and unfinished state; 4–9s a change or discovery; 9–15s reaction, relationship progress, and residue.
- **20-second multi-segment**: each segment completes one life action; hard cuts read as a phone-album record; character, outfit, props, and light must stay continuous.
- **30-second dialogue**: one complete conversation event, keeping pauses, interruptions, laughter, and silence; do not stuff it full of lines.
- **60 seconds**: preferably two seamlessly continuing 30-second parts, but spatial relationship, sound, walking pace, and emotion must feel like one continuous record; state quota or tool limits in advance.

Each segment contains one main change. Action, dialogue, and camera reaction must have causal order:

`she hears a sound first → stops what she is doing → looks toward the source → expression changes → the operator catches up half a beat late`

Do not write an unrelated list of actions.

#### Nine-grid storyboard and default workflow

Default workflow: **real-life candid work starts with a nine-grid to confirm event and consistency, then crops single panels for video generation; atmosphere one-takes lock the first frame and generate directly.**

A nine-grid checks in advance: whether the event works, whether gaze always has a target, whether the peak is clear, whether lived-in traces are natural, whether camera distance changes plausibly, and why recording stops. A nine-grid is not nine posed posters; each panel is a moment in progress, with an unfinished action, a different gaze target, and imperfect, not-always-centered phone framing. The same character, outfit, scene, light, and key props must stay continuous.

**Do not feed the whole nine-grid directly to a video model, or it may inherit the grid and separator lines. Crop the selected single panels and use them as each segment's first-frame or keyframe reference.**

Not every video suits a nine-grid:

- **Multi-segment dates, shop visits, family daily life, pet daily life**: nine-grid first.
- **One-take atmosphere portrait**: first frame + peak frame + ending frame is enough.
- **Long side-by-side walking dialogue**: spatial relationship and sound matter more; a nine-grid helps little.
- **User asks for one-shot direct generation**: do not turn the nine-grid into a confirmation gate; generate directly.

Schematic images are internal previsualization by default, not an approval gate that must wait for the user. When topic and direction are clear, generate the nine-grid or keyframes, inspect them internally, crop panels, and continue to video generation. Pause and show the schematic only when the user explicitly asks to see it first, character identity or peak direction is materially ambiguous, or the video is long / quota is tight and choosing the wrong direction would be costly. When the user says "one-shot direct" or "just generate," do not stop for confirmation.

### 3. Lock references, not just the face

#### Character master

When consistency matters, prepare a horizontal character sheet first:

- Face close-up
- Front full body
- True side full body
- Back full body

All four panels: same person, same hairstyle, same outfit; full bodies at the same scale, complete head to toe; plain grey background; no text, logo, watermark, or decoration.

Design the master backward from the final action:

- If she lifts her hair at the end, do not start with it tied up tight.
- If she eats, crouches, holds a pet, or wears a necklace, prepare clothing and hand states accordingly.
- Indoor home scenes use lived-in knitwear, home pants, thick socks; do not pass off an elegant dress as everyday wear.
- Write a small number of visible details: freckles, slight nose/cheek redness, pores, flyaways, sweater pilling, cuff wear, clothing wrinkles, slightly chipped nail polish.

When generating the master, if the tool has a Prompt Enhancer, automatic polishing, or beauty enhancement, turn it off first. Automatic polishing turns freckles, pores, oil shine, flyaways, and sweater pilling back into an influencer face and advertising skin; if it cannot be turned off, state explicitly in the prompt "no polishing, no beauty filter, keep original skin and clothing imperfections," and check item by item after generation that the details survived.

Handle the character sheet's limitations too:

- The grey background and even studio light are a reference state only; they must not carry into the main scene.
- A neutral expression is not the whole video's expression range; when big laughter, crying, or surprise is needed, write the expression range separately and add a 3/4 view and expression references if necessary.
- When hand detail is insufficient, avoid complex finger actions or add hand/prop-contact references.
- Tell the generator explicitly: **the character sheet is only for face, hairstyle, body type, and outfit; do not inherit the grey background, and do not duplicate the same person into multiple people.**

#### Prop and scene references

Lock separately anything that would break continuity if it changed:

- Product: closed/open, before/after use, key-structure close-ups.
- Jewelry: overall shape and pendant close-up; avoid engraved small text, fine chains, tiny clasps, and other high-risk details.
- Pet: face, coat color, markings, body type.
- Food: completion state, container, and portion.
- Scene: first-frame anchor, furniture positions, doors/windows, lamps, fixed reference objects.

More references is not better. Label each one's purpose: `character identity`, `prop closed state`, `prop open state`, `scene first frame`. Do not make the generator guess what each image controls.

Detail-level fidelity rule: one photo per element that must stay faithful, one dedicated close-up per small detail. A detail without its own close-up gets invented by the model and can morph mid-video (a double-heart pendant becoming a single heart). For small structures such as pendant shape, engraving, clasps, or patterns, either supply a dedicated close-up or simplify the action so it cannot be seen clearly enough to break; do not expect one line of text to lock it.

#### First frame

The character sheet answers "who is she"; the first frame answers "where is she when recording starts."

The first frame locks:

- The subject's position, size, and orientation in frame
- The operator's distance and height difference
- The action already in progress but not yet finished
- Key prop states
- Background anchors and light direction
- What she does not know yet

### 4. Let the subject live inside the event

#### Every gaze needs a target

Write clearly who or what each look is aimed at:

- Looks at the gift → finds where to put it → discovers the mechanism → looks at the operator
- Looks at the road → hears her name called → turns back → recognizes the operator and smiles
- Looks at the other person speaking → looks away to think → glances back briefly

Unless the format is a selfie, video call, or direct address, do not keep looking into the lens. An occasional look at camera should mean "discovering she is being filmed," "asking the operator for help / teasing / complaining" — not performing for an audience.

#### Expressions are reactions, not displays

- Stimulus first, expression second; keep the half-second of not having reacted yet.
- Surprise can be a pause, an inhale, or a slower blink; no need for wide eyes and an open mouth.
- Happiness can start at the mouth corners, soften the eyes, and only then become laughter.
- Sadness or a breakup is restrained, stubborn, or deflected through humor, not a theatrical collapse.
- Do not demand a "beaming smile" throughout; when expression falls short, a real small reaction is more believable than exaggerated acting.

#### Keep the body busy with its own business

The subject should have an unfinished life action: opening packaging, eating, walking, tidying a table, holding a cat, searching for keys, adjusting her hair. With something in her hands, the body does not look like it is standing in front of the lens waiting for instructions.

### 5. The camera operator is also a character

Define the operator, but do not put their body in frame without reason:

- Relationship to the subject: boyfriend, friend, family, shop owner, passerby.
- Height and camera position: slightly high looking down, eye level, seated looking up, walking while filming.
- Emotion: anticipation, suppressed laughter, sympathy, urgency, pretending to be calm.
- Knowledge: whether they know the surprise in advance; whether they discover it together with the audience.
- Physical state: walking, sitting, one-handed phone, holding something else in the other hand.

#### Camera errors need a trigger

Choose only 1–2 main imperfections for the whole video; do not shake from start to finish:

- The subject moves suddenly and the camera catches up half a beat late.
- She comes closer and autofocus briefly loses her, then bites back onto her eyes.
- The operator laughs out loud and the wrist wobbles once.
- The zoom pushes a little too far, then pulls back.
- She crouches and her head briefly nears the top of frame before the operator tilts down to correct.
- At the end, to free both hands, the phone naturally tilts down.

Distinguish two things:

- **Camera movement** may be imperfect, but it should be smooth, low-amplitude, and consistent with wrist and footsteps.
- **Character-geometry jitter** is an error: facial contour drift, feature jumps, head-size jumps, shoulder/arm flicker, clothing-edge deformation. Forbid it explicitly; do not dress generation instability up as handheld feel.

### 6. The scene needs a "before recording"

Do not write only a pretty location. Add traces proving life already happened:

- Two cups in different colors, implying another person off-screen
- Opened wrapping paper, an untied ribbon, an uncollected shopping bag
- A half-finished drink or half-eaten food
- A blanket on the sofa, a coat over a chair back
- Laundry basket, slippers, charging cable, remote, tissue box
- Shoes by the door, a parked bicycle, fallen leaves and water stains by the road
- Distant pedestrians, a neighbor's television, vehicles, and shop light

Choose only 3–5 traces relevant to the event. More clutter is not more real; irrelevant piling-up becomes set dressing.

Set fixed anchors at the same time: table corners, door frames, windows, streetlights, railings, tree trunks, bed heads. As the subject moves, anchor perspective stays stable; furniture and props must not spawn, disappear, or change position.

### 7. Light and imaging serve life

Real-life scenes do not need a forced single dominant light. Indoors can mix ceiling light, lamp, television, or window light; a night street can mix streetlights and convenience-store light. What matters is that light sources have an origin, direction, and relative strength.

- State the main and secondary light sources; do not write "cinematic lighting."
- Phone footage usually has deep focus and a recognizable background; do not blur it into an advertisement.
- Allow slight exposure change, white-balance drift, shadow noise, compression, and motion blur.
- Highlights may clip slightly; shadows do not need to be fully lifted.
- Skin keeps pores, redness, oil shine, lip lines, and slight makeup wear; pick only 2–3 items that fit the shooting distance — do not pile microscopic skin words into a wide shot.
- Hair is not fully managed; flyaways, frizz, and clothing wrinkles change with movement but must not clip through skin.

Atmosphere-portrait mode may use one dominant light and shallow depth of field; real-life candid mode prioritizes real light sources, deep focus, and readable space.

#### Imperfection system: concrete, visible, not excessive

All imperfection content from the earlier recipe is kept, used in layers. Pick only 1–3 items per layer that fit the distance and event; do not dump every keyword into one prompt.

1. **Skin and makeup**: visible pores, slight oil shine on nose/forehead, freckles, small moles, slight redness at the nose wings and cheeks, lip lines, a little moist reflection on the lips, slight makeup wear. Skin is mostly matte; only the forehead and nose tip carry a soft reflection; keep real shadow under the brows, at the nose wings, and under the chin. Avoid poster words like "perfect, fair and delicate, flawless, glass lips." Mole and freckle positions must stay fixed — no drifting, disappearing, or turning into floating pores.
2. **Hair and clothing**: flyaways against the cheek, nose, or lips; frizz; natural hair ends; sweater pilling, cuff wear, clothing wrinkles, slightly chipped nail polish. Hair rests on the skin surface only, never through eyes or skin; after movement, hair settles gradually instead of freezing suddenly.
3. **Gaze and microexpression**: eyes move before eyelids; blinking is restrained and non-mechanical. Atmosphere portraits may use the eye arc "lowered eyes → raised eyes, unfocused then focusing → steady direct gaze → slow blink, gaze softens → faintest hint of a smile"; real-life candid lets gaze serve the event target. State the catchlight's source, shape, and position — for example a small windowpane or streetlight reflection — moving slightly with the eyeball and covered by the eyelid when blinking.
4. **Light traces on the body**: nose-tip highlight, hair rim/translucency, eyelash shadows, light spreading from cheek and nose edge to under the eyes during a turn. Real-life scenes allow multiple sources, but every highlight must be traceable to a window, lamp, screen, or shop light.
5. **Secondary physics**: fine hairs move before heavier locks; skirt, clothing edges, pendant, curtains, and leaves obey the same wind as the hair. Add breathing: slight shoulder rise and fall, tiny changes in lips and mouth corners with breath. The environment may move while the person stays relatively still; when she turns away and back, hair and clothing positions change continuously.
6. **Camera imaging imperfections**: slight focus breathing, brief focus loss then re-biting, motion blur consistent with movement direction, exposure and white-balance drift, shadow noise, compression, slight denoising smear. Sharpness is allocated: face and eyes clearest; fingers or cuffs near the lens may be slightly soft. Camera imperfections must not become character-geometry jitter.

### 8. Check prop-action feasibility first

Before generating, check each item:

- The dialogue says "turn the key on the side" — is there really a key on the side, and does her hand really turn it?
- Do the prop's opening method, contact point, and result agree?
- Does it require reading small text, threading a fine chain, fastening a tiny clasp, tying a knot, counting coins, or other high-risk fingertip work?
- Are finger count, grip, and object occlusion likely to break?

When risk is high, change the staging instead of forcing it:

- Remove engraved text; use an unmarked pendant.
- Leave the necklace in its box on display; do not take it out or fasten it on the spot.
- Push open a box lid instead of a complex mechanism.
- Hold with the whole hand instead of pinching a tiny object between fingertips.
- Let the operator put the phone down to help — this avoids the complex action and also provides the reason recording stops.

Principle: **keep the emotional purpose, simplify the mechanical process.**

### 9. Write sound distance and source

Sound has at least three layers:

1. **Close voice**: the operator is nearest the microphone, usually slightly louder and drier than the subject.
2. **Action sounds**: wrapping paper, box lid, clothing, footsteps, chewing, breathing, laughter.
3. **Environment layer**: heating, refrigerator, rain, distant vehicles, a neighbor's television, park voices, insects.

Separate them explicitly:

- `Character dialogue: ...`
- `Sounds made by objects: ...`
- `Environment sound: ...`

Do not put onomatopoeia such as "ガサガサ" or "哗啦啦" into character dialogue, or the model may make the person speak the sound effect. What is needed is the object's actual friction sound, not a person imitating it.

Dialogue should be short and colloquial, keeping pauses, corrections, laughter, and silence. Do not make characters explain the plot or introduce a product. If one line can expose the state, do not use three lines of explanation.

Three hard techniques for writing lines:

- **Unfinished sentences**: real conversation gets interrupted or trails off; one half-finished line reads more like life than complete sentences throughout.
- **Start on the tail of a laugh**: a line begins while the previous laughter is still fading, not after it fully stops; slight overlap between two speakers works the same way.
- **End on a gesture**: the last beat is a spontaneous action (shoving the camera operator, reaching for the phone, turning away); dialogue ends before the gesture, and recording stops mid-life, not on a line or a freeze.

#### Voice cannot be locked by a face

- A reference image constrains the face only; it cannot determine the voice.
- "Young, clear, natural" is not a unique voice; each generation may resample it.
- Before passing reference audio, confirm the tool actually hears it; if the tool reports the audio is muted, do not claim the result was generated in the original voice.
- When a satisfactory voice already exists, prefer keeping the original picture and replacing/aligning the real audio track in post; do not regenerate the whole picture to change the voice, or character jitter may be introduced.
- When only music or the audio track changes, keep the original video stream; do not regenerate the video.

#### BGM

- Real-life candid defaults to no BGM; let the environment sound stand first.
- Add music only when the user asks for street-snap, Reels, or a soundtrack; music must not cover laughter, footsteps, and key action sounds.
- Autumn Japanese street-snap music may use City Pop / lo-fi jazz: Rhodes maj9 chords, walking bass, brushed-drum swing, muted guitar, light vinyl warmth; avoid piling on stereotypical shamisen/shakuhachi markers.
- One video, one musical mood, with a little of the original ambience kept.

### 10. Write the negative list by failure type

Base negative items:

`face change, feature drift, character-geometry jitter, abnormal pupils, over-smoothing, plastic/wax skin, malformed fingers, clipping, subtitles, watermark, logo, mechanical blinking, lip-sync loop, mole or freckle changing position, skin-tone flicker, floating pores, hair through skin or eyes, freeze-frame ending, slow motion, cinematic color grade, HDR, excessive background blur`

Real-life scene items:

`ad-style talking to camera, continuous posing, furniture or props spawning/disappearing, background people melting, garbled signs, garbled small text, prop shape changing, dialogue contradicting action, character speaking onomatopoeia, camera losing the subject for a long time, operator's body entering frame without reason, subject knowing the surprise in advance, camera spoiling the reveal`

Keep only the negative items relevant to this video. A negative list cannot replace positive causal design.

## Series continuity: character bible and fixed-scene multi-angle assets

A single video solves "does this clip look like real phone footage"; a series character must also solve "is episode 50 still the same person in the same home". For a virtual creator, a recurring character, or the same pair appearing repeatedly, build assets first, then make episodes.

### Character bible (the text master)

The character sheet locks the face; the bible locks who she is. One unchanging text profile; every episode's prompt reads values from it instead of reinventing her:

- Name/handle, age impression, height, build
- Face shape, hairstyle, hair color, signature details (moles, freckle placement, glasses, dimples)
- Skin state: bare/ light makeup, degree of shine and redness
- Signature clothing items, usual combinations, shoes, bag
- Pet: species, coat, where it usually stays
- Personality and habits: speech style, sense of humor, fears, catchphrases
- Voice description and where the approved voice track lives (a face reference cannot lock voice; see the sound section)

Bible changes are explicit events: a new hairstyle, moving house, or a new pet is plot, not generation drift. Record the change, update the bible and master sheet, and do not retro-edit old episodes.

### Fixed-scene multi-angle assets

The home is a series character's most important continuity asset. Do not re-describe the living room every episode; turn the fixed scene into a set of camera-angle reference images:

- One or two angles per regularly used space — living room, bedroom, entryway, dining area, balcony — only as many as needed (for example six angles total).
- Each angle fixes furniture positions, doors and windows, lamps, signature props (sofa, mushroom lamp, cat lounger, floor-to-ceiling window), and the default light direction and time of day.
- Angle images lock space and props, not pose; where she stands, what she does, and what she wears are written per episode.
- Before generating an episode, choose the angle and her position first, then write the event. If background and action do not fit, change the angle; do not move furniture to accommodate the action.
- Away-from-home scenes (snow mountains, streets, shops) are one-off scenes and do not enter the fixed assets; but once she is back home, angles must match the assets, creating "went out and came back" continuity.
- Fixed props may change only for a lived reason: a newly bought mug or a replaced blanket can appear, but once it appears it joins the asset list and stays in later episodes.

### Series episode workflow

1. Read from the character bible: face, hairstyle, signature items, pet.
2. Choose a fixed angle or a one-off scene; confirm her position and the light's time of day.
3. Write the episode as usual: recording motive, event, peak moment, stopping reason.
4. After generation, check against the bible and angle images: face, hairstyle, furniture, props, pet position. Do not publish a drifted episode; fix the asset or regenerate.
5. Write new stable elements (a new signature item, prop, or habit) back into the bible.

Series continuity does not mean every episode looks the same. Outfits, time of day, mood, and events should change; identity and space should not. The audience recognizes "still her, still her home" while seeing life move forward.

## Generation strategy and quota

- Default to one complete generation; do not automatically make multiple versions or retry without reason.
- Split into segments only when the script explicitly calls for hard cuts; do not cut a one-take apart for convenience.
- For long-video continuation, lock the previous segment's final spatial relationship, pace, clothing, light, sound, and emotion.
- Before generating, check duration, reference count, total reference-video duration, and quota; if rejected for quota, save the character sheet, first frame, and complete prompts so work can resume after recovery.
- When only music, audio track, or loudness needs changing, do post-production; do not regenerate the picture.
- Picture satisfactory but sound not: replace sound in post first. Sound satisfactory but picture jittering: keep the original picture first; do not resample the whole thing.

## Prompt structure

Organize in this order; do not knead every detail into one lump:

```text
[Spec] Aspect ratio, duration, frame rate; one-take/multi-segment; subtitles, BGM or not
[Recording motive] Who is filming, relationship to subject, why start, what to keep, why stop
[Event] One sentence on what is happening; what the peak moment is
[Reference purposes] Character sheet locks identity/hairstyle/outfit only; prop images lock states; first frame locks space; do not inherit grey background or multi-person arrangement
[Character state] Appearance, outfit, life details, what she knows / does not know yet
[Scene and lived-in traces] Place, season, time, weather; 3-5 pre-recording traces; fixed anchors
[Light and imaging] Light sources, depth of field, phone exposure/focus/noise character
[Operator and camera] Position, height, distance, emotion; 1-2 motivated imperfections
[Timeline] Continuous time segments; each writes stimulus, gaze, action, dialogue, camera reaction
[Sound] Character dialogue / object sounds / environment sound separated; state microphone distance
[Continuity] Face, outfit, prop states, furniture positions, light, pace unchanged throughout
[Avoid] Base negative items + this scene's specific failure items
```

For a short video (around 15 seconds), a fixed ten-block skeleton can be reused: keep the order, swap only the content.

1. **Documentary opener**: one sentence of framing — an unguarded moment of real life, candid vertical phone footage shot by someone who was there.
2. **Precise place and moment**: city + weekday + month + time of day, not an adjective place like "cozy apartment".
3. **Character**: name, age, pointing at the character master, outfit and worn details.
4. **Who is filming**: operator identity and position, stays off camera, honest handheld plus one specific small mistake.
5. **Prop/product**: name every reference image with "keep exactly as in @ImageN".
6. **Living set**: ordinary light source, messy objects, background left alive.
7. **Camera flaws and no acting**: framing a beat late, autofocus hunts once; no poses, no presenting, no theatrical acting.
8. **Sound**: live-sound list, two distinguishable voices, each line once in order, hesitations and breaths kept, no music.
9. **Timing blocks**: three coarse segments, each one physical action plus one short line, including an unfinished sentence.
10. **Ending**: life carries on as recording stops, natural motion and exposure, no slow motion, subtitles, logos, or camera interface.

When changing topic, swap place, character, prop, and lines; leave the camera and sound sentences alone — they are the load-bearing walls of realism.

Choose prompt language by model, not one-size-fits-all:

- For overseas models such as Flow and Muse, an **English framework + original-language dialogue** may be used: spec, recording motive, event, camera, timeline, continuity, and negative items in English; the lines the character actually speaks stay in the original language inside quotes, with speaker and tone labeled, so the model does not translate or rewrite them.
- For models with stronger Chinese understanding, or when the user has already supplied a complete Chinese prompt, keep the Chinese framework; do not translate just to fit a format.
- In either language, dialogue, object sounds, and environment sound stay separated; quotes wrap only what the character says, not onomatopoeia or sound-effect descriptions.

## Internal expansion flow for a one-sentence topic

When the user gives only a one-sentence topic, fill in internally, in order:

1. Who is filming, and why?
2. What is the peak moment?
3. What is the subject busy with at first, and what does she not know yet?
4. Which character, animal, or prop references need locking?
5. What pre-recording traces are in the scene?
6. Which single small camera error is allowed?
7. What are the three sound layers?
8. Why does recording stop here?
9. Which action is most likely to break, and how is it simplified?

Then generate directly. Do not turn the internal expansion into a long confirmation, unless identity, topic, or spec has an ambiguity that would change the result.

Internal expansion produces dual prompts by default, not one kneaded together:

1. **Character/prop setup-image prompt**: only identity, hairstyle, outfit, body type, prop states, and real details, used to generate the character sheet or prop references; no plot action, and nothing inherited into the main scene.
2. **Video prompt**: only recording motive, event, peak, timeline, gaze, camera, sound, and continuity, with each reference image's purpose labeled.

When the user gives only a few plain-language sentences, expand in this same dual-output form. Expansion is not fabrication: identity, outfit, and prop states the user did not give may be filled in, but the result must pass a consistency check; if a filled-in detail would change character identity or event direction, handle it under the schematic-confirmation rule first instead of generating directly.

## Pre-delivery checks

Extract keyframes or a contact sheet, and actually listen to the sound. Check at least:

- Does it read at first glance as a life record rather than an ad or poster?
- Is it understandable why the operator starts and why they stop?
- Does the subject's gaze have targets? Is there unmotivated continuous looking into the lens?
- Does the peak reaction get enough time?
- Do face, hairstyle, outfit, or body type drift?
- Do prop shapes and states change? Do dialogue and hand action agree?
- Do furniture, cups, tables spawn or change position?
- Are camera imperfections motivated, and not excessive?
- Is there character-geometry jitter, not just camera shake?
- Do fingers, hair, or clothing clip through?
- Are dialogue, laughter, object sounds, and environment sound separated? Is anyone speaking onomatopoeia?
- Is the sound distance between operator and subject plausible?
- Does the ending stop naturally in a moment where life continues, rather than a freeze-frame pose?
- Are there subtitles, watermarks, garbled signs, or extra people?

When a problem is found, report the specific time segment and failure type. What post-production can fix, do not regenerate wholesale; when regeneration is unavoidable, change only the variable that caused the failure.

## Hard rules from previous projects

- **Sunset video**: regenerating the whole thing changes the voice at the same time and introduces character temporal jitter; the final version kept the first version's original picture and swapped in the second version's real sound, preserving both picture and voice.
- **Autumn date video**: the five phone-POV segments work not because of any single action, but because of one character master, outfit, ginkgo scene, and one life action per segment; the soundtrack is a post layer and must not destroy the original ambience.
- **Night-walk short drama**: for long dialogue, lock the side-by-side spatial relationship and emotional callback before writing lines; when quota is insufficient, save the master, first frame, and prompts first — do not pretend it was generated.
- **Gift-surprise case**: recording reason, knowledge gap, prop-state references, and stopping reason remove the AI feel better than piling on "ultra HD, perfect light and shadow."
- **Pet case**: background furniture may spawn and the character may speak onomatopoeia; furniture anchors and sound sources must be written separately and checked item by item before delivery.

## Publishing reminder

When the generated people or events are fictional, label the content as AI-generated per platform rules. Do not package fictional people as real buyers, real partners, or real user reviews; ads and PR require explicit disclosure.
