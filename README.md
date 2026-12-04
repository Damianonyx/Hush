# HUSH

A game where you can't see anything until you make a sound.

HUSH was built by MiniMax-M4 from a single prompt, as part of MiniMax M4 Early Access. The whole world is a blank white page. Every sound you make draws the cave around you in black ink for a moment, then it fades back to white. The creatures down here are blind and hunt by sound, so every time you look, you also tell them where you are.

## Play

Open `index.html` in any modern browser, on phone or desktop. There's nothing to install and no build step.

Play online: [link]

## How to play

| | Phone | Desktop |
|---|---|---|
| Move | Left-thumb joystick | WASD or arrow keys |
| Ping | PING button | Space |
| Throw a stone | Drag from THROW | Click |

Collect the three humming notes on each level to open the exit, then go deeper. Standing still is silent, and moving makes soft footsteps. A ping shows you everything around you, and it also tells every Listener exactly where you are. Stones are how you buy yourself a way out.

## How it was made

- Model: MiniMax-M4 at max effort, through MiniMax's Anthropic-compatible API
- One prompt, saved word for word in `prompt.md`
- Output: one self-contained HTML file with no libraries, images, fonts or network requests. Every sound is synthesized live with the Web Audio API
- Build time: [time from notes.md]
- Tokens: [input tokens] in, [output tokens] out
- Fix-up rounds: [number from notes.md]. Every line of game code was written by M4

## Files

- `index.html`: the game
- `prompt.md`: the exact prompt M4 received
- `response.json`: M4's raw response, including its thinking
- `notes.md`: the build log

Built by Damianonyx ([@GeekyDamian](https://x.com/GeekyDamian)) with MiniMax-M4.
