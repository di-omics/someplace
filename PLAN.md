# Sunday build plan

Researched Aug 8 2026. Prices and latencies checked against vendor docs; verify
nothing changed on the day.

## Stack

| Layer | Ship | Stretch | Skip |
|---|---|---|---|
| Voice | VoiceOS real-time | - | - |
| Brain | one agent, reply + `{ location, mood, time_of_day }` | - | - |
| Worlds | Marble pre-generated, walked via Spark | live Skybox AI panorama (~30-60s) | real-time streamed worlds |
| Scenes | Nano Banana 2 Lite stills (~4s, ~$0.034) | Runway gen4_turbo clip live (~30-90s) | Sora 2 API (dies Sep 24 2026) |
| Motion | CSS Ken Burns + crossfade, hour one | depth parallax: fal depth-anything-v2 + Pixi displacement | in-browser WebGPU depth |
| Audio | bundled CC0 loop pack, ~10 biomes | ElevenLabs SFX v2 seamless loops (~$0.02) | live Freesound lottery |

## Worlds: Marble + Spark

- Marble (marble.worldlabs.ai) is GA: free tier 4 generations, $20/mo for 12.
  ~5 min per world, so pre-generate the destination library Saturday night.
- Export Gaussian splats (.spz, 500k-splat lightweight tier for realtime).
- Render first-person in the browser with Spark (sparkjs.dev, open source,
  three.js): SplatMesh + PointerLockControls + WASD. No account, no keys.
- Cartoon-first trick: generate the style anchor image first, feed it to
  Marble as image input, and the world comes out in the house style.
- Live generation during the demo is stretch only: 5 minutes of narration is
  a long time. Skybox AI (text to 360 panorama, ~30-60s, three.js sky sphere)
  is the mid-conversation option instead.

## Scene stills (everywhere the splat library does not cover)

- Nano Banana 2 Lite (gemini-3.1-flash-lite-image): ~4s, ~$0.034 per image.
  Lock the style by passing the anchor frame as a reference image on every
  call plus a frozen style suffix in the prompt.
- FLUX.2 Klein via fal.ai when sub-second matters (~$0.014, weaker style lock).
- Do NOT build on Imagen 4 (shuts down Aug 17 2026) or Sora 2 API (Sep 24).

## Ambient video loops (optional polish tier)

- Luma Ray 2: the only API with native loop=true. Image-to-video from the
  anchor frame per location.
- Pika 2.2 Pikaframes on fal.ai: same frame as first and last keyframe =
  guaranteed loop, $0.20 per 5s clip. 20-location bank for about $4.
- Veo 3.1 (Gemini API): best style consistency (up to 3 reference images),
  Fast/Lite tiers for the pre-generated bank.
- Live generation mid-demo: Runway gen4_turbo (~30-90s) or LTX-2 on fal.

## The mood beat inside a Marble world

Splats are static; the emotional response is a render-layer job: color grade
plus exposure plus fog in the Spark/three.js pass, audio crossfade, and the
companion moving closer. Same scene directive contract drives all three.

## Demo rules

- Record the backup video before 5 pm. Venue wifi eats live voice demos.
- Audio leads image: start the biome loop at t=0, it masks every wait.
- One scripted emotional beat, rehearsed. Everything else can improvise.
