---
name: sams-animation-roblox
description: 'Make short narrated 3D kids'' animation with blocky avatar characters (Roblox-like 2x2x1-stud torso, rounded bevel limbs & head with 8 swappable HD expressions, chunky hair) in toy-like 3D sets built in three.js. Supports town-rule (''In this town, ...'' / ''Di kota ini, ...'') and superpower-day formats with fast kid-pitched narration, moving camera, crowds, whip pans, and 2-3 word pop captions. Flow: theme + length -> synopsis -> copy-ready VO script for user TTS -> user audio -> build film -> HTML preview player -> approved MP4 render (GPU/CPU fallback). Free and offline by default: procedural PBR Canvas2D textures + bump maps, varied houses, scenic backdrops, reflective puddles, numpy cartoon SFX, -14 LUFS mix, ffmpeg captions. Use when the user asks for ''sams-animation-roblox'', ''animasi roblox'', Roblox-style or blocky-avatar animation, ''kayak Max Phase Through'', kids'' blocky shorts, or porting Blender blocky animation to three.js. Not for 2D stickman, flat ink, or pure motion graphics.'
license: MIT
metadata:
  author: Sams
  author_url: https://github.com/samsarie
  version: "1.7.1"
  updated: "2026-12-29"
---

# Sams Animation Roblox: blocky-avatar kids' shorts in three.js

Short vertical (9:16, 1080x1920, 30 fps) narrated cartoons with blocky avatar characters in small toy-like 3D sets,
built in code and rendered in the browser. The worked example is **"Max Phase Through"** (a boy who falls through his
bed and can phase through anything): its first shot is in `assets/starter/scene.js`.

Talk to the user in their language; everything inside the video (VO, captions, names, signs) is English for a global
audience unless the user asks otherwise.

## The flow with the user (default, no connectors)

| # | who | what | stop for |
|---|---|---|---|
| 1 | user | asks for a story: a theme and a length ("a kid who can pause time, 40 seconds") | |
| 2 | skill | **short synopsis**: title (= the rule), format and tone, the 9 beats, characters, sets, estimated length (`references/script.md`) | the user's OK or changes |
| 3 | skill | **voice-over script, ready to copy**: one plain block with only the spoken words, plus voice and TTS settings to use; the kid sound comes later from the pitch shift (`references/script.md`) | |
| 4 | skill (auto) / user | generates narration WAV + MP3 automatically using built-in TTS (`system:speech-generate`, bright young storyteller voice) — or uses the user's own uploaded audio if they prefer | |
| 5 | skill | **builds the film**: word timings, shot list, cast lineup, sets, animation, sound effects + mix, captions config | |
| 6 | skill | **HTML preview**: starts `three/serve.py` and gives the player link (`http://localhost:8800/`): live render, seek bar with chapters, play/pause, volume, subtitles on/off, speed, quality, fullscreen (`references/render.md`) | the user's OK, or fixes by chapter / time |
| 7 | skill | **MP4 render** only after the OK: `scripts/render.py` renders on the GPU, falls back to the CPU when there is none, encodes on a GPU encoder or libx264, burns the subtitles, adds the soundtrack | |
| 8 | skill | sends the MP4 and says what the render used (GPU or CPU, encoder) | |

Never render the MP4 before the user approved the preview. Changes after the preview loop back to step 5 for the
affected chapters only, then a new preview. When a built-in TTS tool is available (`system:speech-generate`), generate the WAV + MP3 narration automatically once the script is ready; otherwise ask the user for their audio file.

## Default = free. Connectors are optional

| part | default (free, offline) | optional upgrade |
|---|---|---|
| narration | automatic built-in TTS (`system:speech-generate`, WAV + MP3) | user's own recording or external TTS (e.g., VoxCPM / ElevenLabs) |
| clothing, faces, set textures | Canvas2D generators, `lib/codetex.js` | image model -> PNG in the same slots, `references/characters.md` |
| sound effects | numpy synthesis, `scripts/sfx.py` | real recordings the user licenses |
| music | none: the user chooses; their own file goes in sound.json (`from`, `loop`, `fade_out`) | music through a connector |
| preview + render | three.js in the browser, `serve.py`, `render.py`, ffmpeg | none needed |

## Building the film (step 5)

| # | step | output | reference |
|---|---|---|---|
| a | **Word timings** of the user's narration | `audio/words.json` (`scripts/word_times.py`) | `references/animation.md` |
| b | **Shot list** locked to the words, with chapter titles | `shots.json` | `references/animation.md` |
| c | **Cast**: build every character, check them side by side | `three/lineup.js` stills | `references/characters.md` |
| d | **Sets + lights** in set coordinates | `three/scene.js` | `references/sets-and-lighting.md` |
| e | **Animate** shot by shot; stills at key frames | `three/scene.js` | `references/animation.md` |
| f | **Sound**: narration pitched up (+3 to +5 semitones), SFX cues on frames (+ the user's own music, if they send one) -> master | `sound.json`, `audio/soundtrack.wav` | `references/sound.md` |
| g | **Captions** config shared by the preview and the render | `captions.json` | `references/render.md` |

## Hard rules (learned on the Max project)

1. **Original characters, look and stories only.** No Roblox name, logo, UI, sounds, catalog items or real players'
   avatars in a video. "Roblox-like" means blocky proportions, not their assets. Every premise, twist and line is new:
   never retell or lightly change someone else's video, and never name another channel or video as the model.
   Names are international (Max, Lily, Sam) unless the story is told in another language.
2. **One stud = 0.25 m** and the avatar proportions in `lib/avatar.js` are fixed for every character; size differences
   come from `scale` (kids 0.9-0.95, adults 1.1-1.2), never from changing part sizes per character. Everything else is
   **designed per character from the story**: hairdo (built from parts), face recipe, colours, patch, accessories.
   No two main characters share a hairdo or face, and nothing is copied from the worked example (Max's messy hair,
   orange hoodie, bolt patch). See `references/characters.md`. **Only the townspeople are blocky avatars**: monsters,
   giants, animals, aliens and props are designed freely from the story (round, organic, proportional; cute or scary),
   with `lib/creature.js` as a kit of parts, never a fixed look and never a scaled-up avatar. **Sets the same**: the place comes from the story,
   houses get real roofs (no flat-lid box houses), and no street is empty: props in front, buildings in the middle,
   trees or a skyline behind, something moving, and never a flat sky: clouds by day, clouds, stars and a moon at night
   (`lib/sky.js`, `references/sets-and-lighting.md`).
3. **Faces are stickers**: one 4x2 sheet, 8 expressions, swapped with `expr` keys. Mouths never animate per syllable;
   the narrator speaks, characters react.
4. **Frame 1 = 0.00 s.** Shot boundaries and every big action sit on word timings from `words.json`, not guesses.
   Town-rule stories cut on every clause (a new shot each 1-2 s) and the camera keeps moving (`references/animation.md`).
5. **Set coordinates everywhere** (x right, y depth, z up, faces look -y). Camera keys are `[px, py, pz, tx, ty, tz]`.
6. **Check before the preview**: stills at the first, middle and last frame of each shot and at every contact. Fix
   floating feet and bodies inside furniture before showing the user anything.
7. **Preview first, MP4 second.** The preview player renders live without motion blur; the MP4 adds motion blur
   (5 sub-frames, shutter 0.25 frame) and burns the subtitles in.
8. **GPU first, CPU fallback, both said out loud.** `render.py --gpu auto` and `--encoder auto` pick the GPU when it
   works; tell the user which renderer and encoder were used. On the CPU path warn that it is much slower.
9. **Captions**: Bangers capitals at size 160, white with a black outline, keywords yellow, centred at y = 1240 (above
   the Shorts UI, below most faces), inside a safe area of 15% on each side (`"safe": 0.15`: wider captions wrap to two
   lines, then shrink); 2-3 word chunks (`"chunk": 3`) for fast narration, single words for slow. One `captions.json`
   drives both the preview and the burn-in.
10. **Sound you cannot hear**: say which sounds are synthesized and that nobody listened to them; with the earshot skill
    installed, check each sound against a description first (`references/sound.md`). The kid voice is a pitch shift of
    the user's narration (`"pitch": 4` in sound.json, same length). Master to -14 LUFS, -1.5 dBTP.
11. **Toy-realism look by default**: every scene ends with `createCinematic(E, { sky })` just before `E.start()`:
    depth of field focused on what the camera aims at (strong in close-ups, almost none in wide shots), reflections of
    the sky, relief (normal maps) from the tiled code textures, glossier toy-plastic avatars, and haze outdoors. **No
    bloom and no colour grading**: both were tried and rejected. `?look=flat` in the URL compares without the layer
    (`references/sets-and-lighting.md`).

12. **Procedural PBR textures + bump/normal maps (`references/pbr-realism-and-fixes.md`)**: pair Canvas2D textures with tangent-space bump/normal maps for roof tiles, dry soil/grass, paving road, stucco walls, bricks, wood, furrowed tree bark (`texBark`), layered foliage (`texFoliage`), cross-weave shirts (*lurik*, *batik*, aprons), denim/twill pants with stitched seams & sneakers, and combed hair strands.
13. **Sculpted rounded avatars & HD expressive faces**: use `RoundedBoxGeometry` (`seg: 4–5`) with shoulder caps, collar ring, rounded hands/sneakers, and neck cylinder — never stiff sharp cubes. Render the 4×2 sticker face sheet at `256×288` per cell with dual white specular catchlights, soft radial blush, mood brows/mouths, optional mustaches, glasses, and wrinkles.
14. **Varied architecture, safe signs & exact Z-up rotations**: mix house styles (`joglo`, `limasan`, `warung`, `tingkat`, `kampung` gable) on one street. For extruded Z-up gable roofs, center depth then `rotateY(PI/2)` → `rotateX(PI/2)` (**never** `rotateZ(PI/2)`). Mount every signboard on a solid wooden backing frame with `maxWidth` padding strictly **above** awnings/porches, and place street lamps *between* house lots. Roll upright spoked wheels along X with **`wheel.rotation.y`**, **never** `rotation.z`.
15. **Anti-collision, natural facing & camera clearance**: push opposite-side houses back so cameras never clip foreground roofs; explicitly position every nearby actor per shot so bodies never intersect; vary crowd yaw angles naturally instead of all facing `-Y`; keep prop-holding arms angled slightly outward; replace opaque low-poly steam balls with soft radial-gradient translucent mist planes.
16. **Scenic vistas, reflective puddles, lower captions & smooth motion**: add a distant valley/river/volcano/mist backdrop behind northern houses when outdoors (`camera.far >= 420`). Merge coplanar road puddles into **one shared `Reflector`** pass (`THREE.Shape[]`) for 4× faster real-time reflections, with `shadow.radius = 4.2`. Prefer lower, cleaner subtitles (`y: 1495`, `size: 116`) so faces stay unobstructed, and drive playback with continuous floating `f` + `easeInOutCubic`/`easeOutBack` + breathing/breeze sway.


17. **Automatic built-in TTS narration (default when speech tool is available)**: after the user approves the synopsis and VO script, automatically generate the narration audio directly using the built-in TTS capability (`system:speech-generate` / `text_to_speech:generate_speech`) with a bright, energetic young storyteller tone matching the story's language (e.g., `id-ID` with voice `Puck` for Indonesian), export both WAV and MP3, then proceed immediately to word timings, 3D build, and HTML preview. Only ask the user to upload audio if they explicitly prefer their own recording/external TTS or if no TTS tool is available in the current environment.

18. **Realistic alternating-leg walk cycle**: every walking/running character must alternate legs smoothly (`legL.rotation.x = +s`, `legR.rotation.x = -s`) with opposite arm counter-swing (`armL = -s*0.72`, `armR = +s*0.72`), vertical double-frequency stride bounce (`abs(sin(ph)) * 0.035`), subtle hip weight shift (`hips.rotation.z = sin(ph) * 0.055`), and head stabilization bob (`neck.rotation.x = cos(ph*2) * 0.035`) matched to travel speed so feet never skate. See `references/pbr-realism-and-fixes.md` Section 10.

## Files

```
assets/starter/            copy this folder into the project as three/
  player.html              the preview player the user reviews (opened at http://localhost:8800/)
  index.html               the scene page for editing and stills (?f=45, ?scene=s02.js); render.py uses ?export=all
  scene.js                 worked example: Max Phase Through, shot S01 (house cut-away, fall through the floors)
  street.js                catalogue of lib/buildings.js: every roof type, porches, a shop, chimney smoke, props (?snow=1)
  town.js                  12 s demo of the town-rule visual grammar: aerial, rule poster, whip pan, tracking run,
                           crowd turning and jumping, close-up, cheer, end card
  lineup.js                cast check: every character side by side, turning (landscape)
  serve.py                 serves the project folder (byte ranges for audio seeking), receives frames and render status
  shots.example.json       the 13-shot list of the full example, with the chapter format
  lib/engine.js            renderer, AgX + grade, GTAO, lights, camera aim/pan, motion blur (+ per-frame boost), 2D overlay
                           (end cards), export, player/export modes
  lib/player.js / .css     player UI: chapters on the seek bar, volume, subtitles, speed, quality, keys, fullscreen
  lib/captions.js          caption events (same rules as scripts/captions.py)
  lib/fonts/               Bangers caption font (SIL OFL 1.1, licence in fonts/license/), used by the player and ffmpeg
  lib/kit.js               set blocks, box-projected textures, materials, rounded boxes, tapered tubes, panels (posters)
  lib/buildings.js         houses and shops (gable / hip / shed / flat roofs, porches, chimneys, awnings, signs, snow) and
                           street props (trees, bushes, fences, mailboxes, lamps, cars, benches, snowmen) + dress() scatter
  lib/sky.js               sky dome with day / dusk / night / overcast palettes, drifting puffy clouds, stars, moon or sun
  lib/cinematic.js         toy-realism layer: depth of field on the aim target, sky reflections, code-texture relief,
                           toy-plastic avatars, outdoor haze (no bloom, no colour grading); ?look=flat turns it off
  lib/creature.js          sculpted non-human characters from parts: skull, muzzle, nose, hinged jaw (cavity, tongue,
                           teeth/fangs), cheeks, 1-3 eyes in sockets (round/slit, glow) with lids and brow ridges, horns,
                           ears, crest, spikes, tail, claws; real fur (shells) or smooth skin; 8 expressions; face/palm points
  lib/avatar.js            blocky avatar, hair built from parts (fringe, top, back, sides, ties), expressions, phase glow,
                           portrait camera
  lib/anim.js              tracks (Blender-like Bezier), actor (loc/rot/pose/walk/phase/expr), camera cuts + whip pans, ripples
  lib/crowd.js             extras: random cheap outfits, idle sway, react('look' | 'jump' | 'cheer'), clearPath()
  lib/codetex.js           code-drawn textures: hoodie, t-shirt, sleeve, jeans+sneakers, face sheet (eyes, brows, lashes, freckles,
                           blush, glasses, moustache, wrinkles), wallpaper, tiles, wood, quilt,
                           bricks, rule poster (sign), subscribe button
  lib/three/               three.js r187 (MIT) + the addons used; works offline
assets/scripts/
  word_times.py            narration -> word timings (openai-whisper)
  sfx.py                   cartoon SFX in numpy (alarm, slide whistle, boing, bloop, shimmer, whoosh, pop, thud, ...)
  soundtrack.py            sound.json (VO with pitch shift + music + SFX cues on frames) -> mastered WAV + stems
  render.py                final MP4: headless Chrome/Edge (GPU, CPU fallback) + soundtrack + subtitles, one command
  encoders.py              picks NVENC / Quick Sync / AMF / VideoToolbox, else libx264
  captions.py              captions.json -> burned-in captions, 1 word or 2-3 word chunks (also used by render.py)
  encode.py                frames -> MP4 by hand; --compare a.mp4 b.mp4 for side-by-side checks
references/
  script.md  characters.md  sets-and-lighting.md  animation.md  sound.md  render.md
  pbr-realism-and-fixes.md
```

## Quick start

```
cp -r <skill>/assets/starter  <project>/three
python <project>/three/serve.py 8800                    # preview player: http://localhost:8800/
python <skill>/assets/scripts/render.py <project>/three  # after the OK: <project>/render/film.mp4
```

Requirements: Chrome, Edge or Chromium; Python 3 with numpy; ffmpeg. Optional: `pip install openai-whisper` (word
timings), the earshot skill (sound checks). The caption font (Bangers, SIL OFL) is included in `lib/fonts/`.
