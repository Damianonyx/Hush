Build a complete, polished browser game called HUSH as one self-contained HTML file. Put all HTML, CSS and JavaScript inline, with no libraries, images, fonts or network requests.

The idea: the world is a blank white page. You can't see anything until you make a sound. Every sound draws the cave around it in black ink for a moment, then the ink fades back to white. The creatures down here are blind and hunt by sound, so every time you look, you also tell them where you are.

Gameplay:
- Top-down cave levels, procedurally generated, bigger and more dangerous with each depth.
- Ping (PING button or Space): an expanding ring that reveals the walls, items and creatures it reaches. Walls stop it, and what it reveals fades over about two seconds.
- Moving makes soft footsteps that reveal a small circle around you. Standing still is silent.
- Stones: throw one (drag from the THROW button, or click on desktop) to make a sound somewhere else and lure creatures away. Start with three and find more in the cave.
- Listeners: blind creatures that wander until a sound reaches them, then rush to where it came from. They're only visible when sound touches them. Touching one ends the run.
- Each level has three notes that hum softly on their own every few seconds. Collect all three to open the exit, then descend.
- A heartbeat that speeds up as Listeners get close.

Look and feel:
- Monochrome only: off-white paper and black ink. Pixel art drawn at a low internal resolution and scaled up with crisp pixels.
- The ink should feel alive: rings that bleed slightly, a splatter when you're caught, subtle paper grain, small screen shake.
- All sound synthesized with the Web Audio API: ping, footsteps, stone clack, Listener clicks, heartbeat and a low ambient drone. Audio starts after the first tap.

Screens and controls:
- Title screen, a short how-to-play, pause, and a game-over screen with the depth reached and best depth (saved in localStorage, wrapped in try/catch).
- Mobile first: a left-thumb virtual joystick, PING and THROW buttons on the right, and no page scrolling or zooming during play. Desktop: WASD or arrow keys, Space to ping, click to throw.
- Runs at 60 fps on a mid-range Android phone.

Make it feel like a finished indie game someone would want to play twice. Reply with only the complete HTML document, starting with <!DOCTYPE html>.
