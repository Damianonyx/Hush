# HUSH: build notes

- **Model:** MiniMax-M4, called at `https://api.minimax.io/anthropic/v1/messages` (Anthropic-compatible API)
- **Settings for every round:** `output_config.effort: "max"`, `stream: true`, `max_tokens: 64000`. MiniMax accepted all three as asked, so nothing had to be lowered.
- **Date:** 2026-12-04
- **Prompt:** [`prompt.md`](prompt.md), sent word for word as one user message
- **Game:** [`index.html`](index.html), byte-identical to the text of M4's round 13 reply. No human or other model edited the game code. The only joining was in rounds 5–6, where M4's continuation was appended to its own cut-off text; round 7 then replaced the whole document.
- **Raw output:** [`response.json`](response.json) holds every round's request settings, the user message and the full assistant message (all thinking and text blocks) rebuilt from the stream.

## Summary

| | |
|---|---|
| Rounds | 13 (1 original, 3 fix rounds, 1 creator-requested redesign, 1 continuation, 1 fix round, 1 creator-requested wall outline change, 2 fix rounds, 1 creator-requested thin ping ring, 1 creator-requested colour pass, 1 creator-requested music and sound pass), one conversation |
| Total wall-clock time | 3,714.1 s (about 61.9 min), plus about 402 s for a dropped attempt (see round 5) |
| Total input tokens | 3,440,251 (495,615 uncached + 2,944,636 cache reads) |
| Total output tokens | 568,594 (200,761 thinking) |
| Effort | max |

## Rounds

Each round resent the whole conversation so far: the prompt, every earlier assistant reply in full (thinking included) and every fix message.

| Round | Why | Time | Input tokens (uncached + cache read) | Output tokens (thinking) | Stop reason |
|---|---|---|---|---|---|
| 1 | Original prompt | 688.5 s | 525 + 192 | 64,000 (64,000) | `max_tokens` |
| 2 | Fix: round 1 produced no HTML | 275.0 s | 27,024 + 37,772 | 43,407 (17,149) | `end_turn` |
| 3 | Fix: audio unlock and title buttons | 173.5 s | 223 + 108,200 | 31,460 (4,695) | `end_turn` |
| 4 | Fix: NaN audio exception | 219.7 s | 229 + 139,880 | 36,891 (9,720) | `end_turn` |
| 5 | Creator feedback: readability and character pass | 512.7 s | 93 + 177,536 | 64,000 (42,391) | `max_tokens` |
| 6 | Continue round 5's cut-off HTML | 121.8 s | 235 + 241,628 | 21,772 (9,721) | `end_turn` |
| 7 | Fix: infinite loop freeze in Listener drawing | 185.8 s | 349 + 263,632 | 36,632 (2,607) | `end_turn` |
| 8 | Creator feedback: cave walls as clean outlines | 288.5 s | 426 + 300,612 | 48,023 (12,656) | `end_turn` |
| 9 | Fix: crash in the outline builder | 183.2 s | 357 + 349,060 | 37,183 (1,695) | `end_turn` |
| 10 | Fix: outlines buried under floor dither | 194.0 s | 454 + 386,600 | 37,459 (2,675) | `end_turn` |
| 11 | Creator feedback: ping as a thin ring | 209.2 s | 513 + 424,512 | 38,964 (3,822) | `end_turn` |
| 12 | Creator feedback: colour (dark palette) | 313.8 s | 464,496 + 192 | 50,134 (13,174) | `end_turn` |
| 13 | Creator feedback: music and richer sound | 348.4 s | 691 + 514,820 | 58,669 (16,456) | `end_turn` |

### Round 1: cut off while thinking
M4 spent all 64,000 output tokens on thinking (about 221k characters of design notes) and hit `max_tokens` before writing any HTML.

### Round 2: asked for the HTML
Fix message: the reply hit max_tokens while still thinking and had no HTML. It asked for the complete document now, with brief planning. M4 returned a complete 61.6 KB HTML document. Headless test (Pixel 7 emulation): no JS errors, 60 fps. It also found two bugs:
1. **Audio did not start on the first tap on a phone.** `AudioContext` was created in `pointerdown`, but Chrome only grants user activation for touch on touchend/pointerup. The first tap logged "The AudioContext was not allowed to start…" 9 times, and audio ran only from the second tap.
2. **The title's BEGIN and HOW TO PLAY buttons went invisible** whenever the title ink wave washed over them (black on black).

### Round 3: fixes for both
M4 retried the audio unlock on later events, added a silent-buffer kick, and put paper-colored plates behind buttons, HUD text and on-screen controls. Retest: no audio warnings, the context runs after the first tap, and the buttons stay readable. A longer desktop play test then hit one intermittent uncaught exception:
- `Failed to execute 'linearRampToValueAtTime' on 'AudioParam': The provided float value is non-finite.` The note and exit hum volume was `Math.pow(1 - d / 215, 1.5)`. That gives NaN when a reachable note is more than 215 path-pixels away, and NaN passed the `v < 0.01` early return.

### Round 4: NaN fix
M4 clamped the hum volume (`humVol`), guarded every AudioParam write against non-finite values, and made a few robustness tweaks to level generation. Retest: no errors or warnings in five desktop sessions, a 40-round phone session, or the title and how-to flow.

### Round 5: creator feedback, a readability and character pass
After watching a 45-second demo of the round 4 build, the creator said they couldn't understand how the game works. They asked for real game characters instead of dots. The round 5 message ([full text in response.json](response.json)) listed what was wrong:
- a ping looked like a black blob, not a cave;
- the player was a few pixels;
- notes and the exit were tiny ticks;
- Listeners never read as danger;
- the how-to was a wall of text.

It asked for:
- a hooded explorer sprite of about 12×16, always visible, with walk, creep, idle, ping, throw and caught animations;
- eyeless, long-limbed Listener creature sprites;
- walls as ink outlines with the floor left as paper;
- pulsing note and exit icons, an edge arrow and a 1/3 note counter;
- a guided first level instead of the text how-to.

- **First attempt (not counted as a round):** the connection was reset mid-stream about 402 s in, while M4 was writing the HTML. It came back as HTTP 200 with no error event and no 402 or balance message, so it was a network drop. The request was resent unchanged.
- **Second attempt:** completed, but hit `max_tokens` (42,391 thinking tokens) with the HTML cut off after 50.7 KB.

### Round 6: continuation
Fix message: quoted the last 300 characters and asked M4 to continue from exactly the next character. M4 returned the remaining 28 KB; the join point lined up exactly (`… * 1.` + `01) …`) and the joined document parsed. In testing, though, it froze: about 0.5 s after a tap on empty title space, the page's main thread sat at 100% in JavaScript forever. Pausing it in the debugger showed the same stack every time: `frame → render → drawListeners → dline`. `dline` is a Bresenham loop that exits only when it lands exactly on the end point, and the new Listener legs passed fractional end points (`Math.sin(p) * 1.5 * sp`, `lift * 0.5`), so it never exited.

### Round 7: freeze fix
M4 rounded the inputs and capped the drawing loops. Retest:
- **Freeze:** the title-tap reproduction no longer hangs; script time stays flat.
- **Console:** no errors or warnings in three desktop sessions (key-and-mouse play, about 20 s each), a 40-round phone session (joystick, ping, deaths, restarts) or the title and controls flow.
- **Audio:** runs after the first tap.

### Round 8: creator feedback, clean wall outlines
After the round 7 demo the creator asked for the cave walls to be clean outlines. The message asked for:
- ink outlines about 1 px wide (2 at most) along the wall/floor boundary;
- floor and wall interiors left as paper;
- lines that follow the cave's shape rather than the 8 px tile grid;
- the reveal, fade and ink bleed kept as they were.

M4 added a marching-squares outline builder (`buildOutline`). Testing it: `TypeError: Cannot read properties of null (reading '0')` at `seg` ← `buildOutline` ← `buildLevel`, on every level build. Its case table put case 6 (tr+br) and case 9 (tl+bl), which are vertical boundaries, with the saddle cases 10 and 5, so `seg` was handed a crossing point that doesn't exist.

### Round 9: outline crash fix
M4 fixed the case table and made `seg`/`draw` skip null points. Retest: no errors on phone or desktop. But a 60-second 1920×1080 recording still showed walls as dotted bands, not lines. Two causes:
1. The old floor ink layer was still active. `ink[i] = d <= 3 ? 35 + rnd()*60 : d <= 7 ? rnd()*30 : 0` for floor pixels near walls, still revealed in `paintWave`, buried the outline in dither.
2. The outline itself went through the noisy dither threshold in `renderWorld`, so it broke into dots as soon as it started fading.

### Round 10: outlines made visible
M4 removed the near-wall floor ink, drew outline pixels solid while revealed, and let them dissolve only late in the fade. Retest:
- **Console:** no errors or warnings in three desktop sessions, a 40-round phone session or the title flow. The title-tap freeze reproduction stays fixed.
- **Look:** after each ping the cave is left as thin ink lines with the floor back to paper. During the ping itself, the moving ring still floods narrow corridors with dots for under a second before clearing.

### Round 11: creator feedback, a thin ping ring
After the round 10 PC demo the creator asked for the ping to be a thin ring. The cause of the flood: in `paintWave`, every frame the ring wrote floor pixels within `trail = max(4, w.step + 2)` px behind the front into `spr2`. That's the same slowly fading, dither-thresholded buffer that holds the outlines, so the ring left a dotted wake that filled narrow corridors. The message asked for:
- a 1–2 px solid ring drawn fresh each frame at the front, with no wake;
- the same path distance as before, so it still bends around corners and stops at walls;
- smaller, fainter rings for footsteps and stones;
- everything else unchanged.

Retest:
- **Console:** no errors or warnings in three desktop sessions, a 40-round phone session, the title flow or a 60-second 1920×1080 recording. The freeze reproduction stays fixed.
- **Look:** no flood. Corridors stay paper while the ping travels, and walls are left as clean outlines. The ring is thin but comes out as a broken line of dashes and specks rather than one continuous stroke.

### Round 12: creator feedback, colour
The creator asked for colour and shared a reference video, a dark industrial control-room render. They chose to make HUSH dark like the video rather than keep the paper page. The palette was sampled from the video's frames; the video itself was not sent to M4. Colours:
- darkness: #090d10 near-black navy, with faint grain;
- walls: teal outlines (#3f6c63) that flash cyan (#bfdad7) at the ring;
- ping ring: blue (#5794d8);
- notes: amber-orange (#eb763e);
- exit: blue (#2064b7);
- Listeners: alarm red (#d02624);
- player: pale cyan;
- accents: magenta (#a75a8c).

Glows were to be cheap pixel halos, not blur. The prompt cache had expired by then (two days after round 11), so this round's 464,496 input tokens were billed uncached. Retest:
- **Console:** no errors or warnings in three desktop sessions, a 40-round phone session, the title flow or a 60-second 1920×1080 recording. The freeze reproduction stays fixed.
- **Audio:** starts on the first tap.
- **Look:** dark navy world, teal outlines, glowing amber notes, red Listeners, a red and magenta caught splatter, a magenta edge pulse with the heartbeat, cyan HUD text and amber highlights on pressed buttons.

### Round 13: creator feedback, music and sound
The creator asked for music and more sound. The message asked for a live-synthesized Web Audio score in the dark control-room mood, with no audio files:
- **Layers:** a low pulsing bass ostinato, slow minor pads, sparse panel-light blips and relay ticks, scheduled on the AudioContext clock with a lookahead scheduler.
- **Adaptive:** intensity follows Listener proximity, collected notes and the exit opening; each depth shifts slightly.
- **Other music:** a title theme, a game-over sting and a descend motif.
- **Ducking:** the music drops under the ping, footsteps and Listener clicks.
- **New sound effects:** UI blips, pitched note chimes, an exit unlock, a Listener alert, a stone whoosh and quiet machinery ambience.
- **Controls:** separate MUSIC and SOUND toggles saved in localStorage.

Retest:
- **Console:** no errors or warnings in three desktop sessions, a 40-round phone session, the title flow or a 60-second 1920×1080 recording. The freeze reproduction stays fixed.
- **Audio:** starts on the first tap. The main thread is about 11% busy in the headless test with music running.
- **Toggles:** MUSIC: ON and SOUND: ON appear on the title screen.

Demo audio: Playwright's video recorder captures no sound, so the demo was recorded with an init script that copies everything connected to the AudioContext destination into a MediaStreamAudioDestinationNode and records it with MediaRecorder. ffmpeg then lined the audio up with the video. The pipeline was calibrated on a separate test page that flashes white and clicks at the same instant: raw capture ran about 185 ms late with about 2 ms/s drift. After correction (offset, plus atempo 0.998), the calibration clip lines up within about ±30 ms.

## Browser check (final build)
- Headless Chromium through Playwright, Pixel 7 emulation (412×839 CSS px, DPR 2.625) and 1280×720 desktop
- Console: no errors or warnings. No network requests (the file has no external URLs).
- Desktop: 60-second 1920×1080 keyboard-and-mouse session recorded with no errors
- Frame rate: about 60 fps in the headless browser (not a real mid-range Android device)
- Phone screenshot of the guided first level (round 13 build): [`screenshot.png`](screenshot.png)
