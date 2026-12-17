# Skyfall Scrap

An original online stick-figure brawler that runs in the browser. Run and double-jump across floating islands, punch, and grab weapons from crates that parachute out of a stormy sky. Knock everyone off the map: the last fighter standing wins the round.

**Play:** open the GitHub Pages link for this repository, type a name and a room code, and press **Fight!** Friends who open the same link and type the same room code join your match live, on any device. No account is needed. If you're alone, two bots fight you.

## Features

- Floppy ragdoll stick fighters, knockback, recoil, explosions and bounce pads
- 7 weapons that drop from the sky: pistol, scattergun, SMG, ricochet rail, rocket launcher (Boomtube), bouncing grenades (Bouncer) and gust cannon. You can throw empty guns.
- 4 arenas that rotate between rounds, with a live scoreboard
- Keyboard and mouse, or touch controls on phones and tablets

## Controls

| Action | Keyboard / mouse | Touch |
| --- | --- | --- |
| Move | A / D or arrows | Left stick |
| Jump / double jump | W, Space or Up | Jump button or push stick up |
| Drop through planks | S or Down | Pull stick down |
| Aim | Mouse | Automatic |
| Shoot / punch | Left click or J | Fire |
| Throw gun | Right click, K or F | Throw |
| Mute | M | Sound button |

## How multiplayer works

The game is one static `index.html`. Players connect directly to each other over WebRTC using [PeerJS](https://peerjs.com/) and its free public signaling server. The first player in a room code becomes the hub that relays everyone's state. If that player leaves, another player takes over within a few seconds.

Some strict school or office networks block peer-to-peer connections. If players can't see each other, try a phone hotspot or a home network.

To test with your own signaling server, run a [PeerJS server](https://github.com/peers/peerjs-server) and open `index.html?peerhost=HOST:PORT`.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
