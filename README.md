# Lab Rats

A physics-based ragdoll brawler for the browser, built with HTML5 Canvas and [Matter.js](https://brm.io/matter-js/). Pick one of twelve scientists, each with a physics-themed special ability, and knock your rival into the pit. First to 5 ring-outs wins.

Play against a CPU (Easy, Normal or Hard) or against a friend on the same keyboard.

## Play

Open `index.html` in any modern browser, or visit this repository’s GitHub Pages site.

### Versus CPU

| Action | Control |
|---|---|
| Move | A / D |
| Jump (press again in the air) | W |
| Drop through a platform | S |
| Punch toward the cursor | Left-click (or F) |
| Special ability | Right-click (or G) |

### Two players

| Action | Player 1 | Player 2 |
|---|---|---|
| Move | A / D | ← / → |
| Jump | W | ↑ |
| Drop through a platform | S | ↓ |
| Punch | F | K |
| Special ability | G | L |

Press Esc to pause during a match.

## The scientists

| Scientist | Ability | What it does |
|---|---|---|
| Isaac Newton | Gravity Slam | Throws a heavy apple; the victim gets extra gravity |
| Albert Einstein | Relativity Bubble | Slows enemies and their projectiles inside a field |
| Nikola Tesla | Tesla Coil | Lightning bolt that launches the first foe in its path |
| Marie Curie | Radioactive Pulse | Shockwave that shoves enemies toward the stage edge |
| Galileo Galilei | Leaning Tower Drop | Drops a small and a big sphere that land together |
| Archimedes | Buoyancy Wave | A wave rolls along the floor and floats enemies away |
| Charles Darwin | Natural Selection | Evolves: harder punches, less knockback taken |
| Michael Faraday | Faraday Cage | Blocks all hits and zaps enemies who get close |
| Stephen Hawking | Black Hole | Pulls enemies in, then bursts outward |
| Johannes Kepler | Planetary Orbit | Three planets orbit him and hit anyone they touch |
| Robert Hooke | Spring Law | A spring reels a foe in and slingshots them away |
| Ada Lovelace | Analytical Engine | Fires a spread of three bouncing gears |

## Tweaking

Every gameplay number (gravity, punch force, jump height, balance strength, joint stiffness, CPU behaviour, ability cooldowns and power) is in the `CONFIG` object at the top of the script in `index.html`.

## Publishing with GitHub Pages

In the repository, go to **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save. The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute or two.
