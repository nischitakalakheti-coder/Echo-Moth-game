# 🦋 Echo Moth
**To see the cave, you must sing into it and every song tells the bats where you were.**

Echo Moth brings a fresh approach to the browser's stealth arcade genre, running on HTML5 Canvas with plain CSS and JavaScript. A single file does the whole job: no libraries, no build step and no image files, since all the visuals come from code, and the sound effects are generated live through the Web Audio API.

You're a tiny glowing moth, stuck in a cave with no light at all. Your echo pulses show you the thorny rocks and the sleeping bats, but each pulse also makes a noise, and bats fly toward where the sound came from, not to where you are. So pulse, look, slip away, and keep your glow alive with nectar.

## ▶️ How to play
1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox or Safari).

You don't need to install anything or run a server.

## 🎮 Controls

| Action | Mouse & keyboard | Touch screen | Gamepad |
| --- | --- | --- | --- |
| Fly | Move the mouse, or `WASD` / arrow keys | Drag anywhere (floating joystick) | Left stick or d-pad |
| Pulse (see) | Left-click or `Space` | Big mint button | `A` |
| Drop chime (decoy) | Right-click, `E`, `Q` or `Shift` | Small gold button | `B` |
| Pause | `P` or `Esc` | Pause icon | `Start` |
| Mute / full screen | `M` / `F` | Icons at top right | — |

##✨ Features

- **Original stealth mechanic.** To see the cave you have to make noise, and the noise is what the bats follow.
- **Chime decoys.** Drop a seed that rings a second later, louder than you, and lure the bats away.
- **Glow as your life clock.** Pulses use up your glow. Sip glowing nectar flowers before it runs out.
- **Endless depths.** Each depth adds more bats and thornstones, and from depth 3 bats start waking on their own.
- **Plays on any device.** Mouse, keyboard, multi-touch joystick and gamepad are all supported, with vibration where the device allows it.
- **Runs smoothly.** Glow effects are drawn once in advance, and if the game runs slowly it lowers its sharpness and effects automatically.
- **Works on any screen size**, with full-screen mode and support for the reduced-motion setting.
- **Saves your best score** in your browser.

## 🛠️ Built with

- HTML5 Canvas 2D
- Web Audio API (sound effects made in code)
- Pointer Events (multi-touch) and the Gamepad API
- Vanilla JavaScript, with no frameworks or libraries

  ## 💡 Tips

- Pulse, then **move away**. Bats fly to the echo, not to you.
- Awake bats have glowing red eyes, so watch for them in the dark.
- Use a chime to pull bats away from a flower you want.
- Every second depth gives you back a lost heart.
