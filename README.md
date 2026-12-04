# Science Brawl

A local two-player, physics-based ragdoll brawler that runs in the browser, built with HTML5 Canvas and [Matter.js](https://brm.io/matter-js/).

Pick one of eight scientists, each with a physics-themed special ability, and knock your rival off the stage. First to 5 ring-outs wins.

## Play

Open `index.html` in any modern browser, or visit the GitHub Pages site for this repository.

| | Player 1 | Player 2 |
|---|---|---|
| Move | A / D | ← / → |
| Jump (press again in the air) | W | ↑ |
| Drop through platform | S | ↓ |
| Punch | F | K |
| Special ability | G | L |

On the character select screen, move with your movement keys and lock in with your punch key. Press Esc during a match to go back to character select.

## Characters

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

## Tweaking

Every gameplay number (gravity, punch force, jump height, balance strength, joint stiffness, ability cooldowns and power) is in the `CONFIG` object at the top of the script in `index.html`.

## Publishing with GitHub Pages

In the repository, go to **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save. The site appears at `https://<owner>.github.io/<repo>/` after a minute or two.
