# Lab Rats Arena

A blocky, third-person 3D brawler that runs in the browser. Pick a scientist, learn their four moves, charge your ultimate, and fight friends online or practise against bots. Built with [Three.js](https://threejs.org/) and [PeerJS](https://peerjs.com/); no server or build step needed.

## Play online with friends

1. One person opens the site and clicks **Host an online game**. They get a 5-character room code.
2. Everyone else types that code into **Join a friend’s game**.
3. Fight. Knock-outs are tracked on the scoreboard (hold Tab).

Players connect to each other directly (peer-to-peer, using WebRTC). The free PeerJS cloud service only introduces players to each other. The host relays the game between everyone, so the host’s connection matters most. A few strict school or office networks block peer-to-peer connections; if joining fails on one network, try another.

## Controls

| Action | Key |
|---|---|
| Move | W A S D |
| Jump | Space |
| Look and aim | Mouse (click **Play** to lock it; or hold right-click) |
| Punch combo (4 hits, last one launches) | Left-click, hold to keep swinging |
| Block (takes 20% damage) | F |
| Dash | Q |
| Moves | 1, 2, 3, 4 |
| Ultimate (when the pink bar is full) | G |
| Scoreboard | Tab |
| Menu | Esc |

## Scientists

| Scientist | 1 | 2 | 3 | 4 | Ultimate (G) |
|---|---|---|---|---|---|
| Albert Einstein | E = mc² (energy orb) | Time Dilation (slowing field) | Lorentz Dash | Gravitational Lens (pull) | Spacetime Domain |
| Nikola Tesla | Lightning Bolt | Tesla Coil (turret) | Arc Dash | Chain Lightning | Wardenclyffe Storm |
| Isaac Newton | Apple Lob | Gravity Slam | Third Law (counter) | Inertia Push (cone) | Principia (apple meteor) |
| Marie Curie | Radium Pulse | Polonium Pool (poison zone) | Isotope Step | Half-Life (delayed bomb) | Chain Reaction |

## Tweaking

All the numbers are near the top of the script in `index.html`: `CFG` holds general settings (speed, gravity, punch damage, block, dash, respawn time, bot count, network rate), and `CHARACTERS` holds each scientist’s look and every move’s damage, cooldown, range and knockback.

## Publishing with GitHub Pages

In the repository, go to **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save. The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute or two. Online play needs the site to be opened from that address (or any normal web host), not from a sandboxed preview.
