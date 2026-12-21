# Grand Prix

A 3D F1 racing game for [Omarchy](https://omarchy.org) Game Vibes. Start last of ten cars and climb the order over three laps, without wrecking the car on the way.

![Racing through Harbour Bay at night](screenshots/harbour-bay.jpg)

| Pine Ridge, in a light theme | Solar Dunes, in a dark theme |
|---|---|
| ![Pine Ridge by day](screenshots/pine-ridge.jpg) | ![Solar Dunes at night](screenshots/solar-dunes.jpg) |

## Install

On Omarchy, choose Install > Gaming > Game Vibes from the menu and paste this repository's URL, or run:

```bash
omarchy games vibes install https://github.com/mauriciomenegaz/omarchy-grand-prix-game.git
```

The game opens when it's installed. After that, it's in Game Vibes in the app launcher (Super + Space).

## Controls

| Key | Action |
|---|---|
| ↑ ↓ or W S | Throttle, brake and reverse |
| ← → or A D | Steer, or choose a circuit on the title screen |
| Space | Start the race, then ERS boost |
| C | Chase or onboard camera |
| L | Driving line on or off |
| R | Put the car back on track |
| Esc or P | Pause and resume |
| Q | Back to Game Vibes, from the pause screen |
| M | Sound on or off |
| ? | Help, from the title, pause and end screens |

## Circuits

- **Pine Ridge**: fast and flowing. A good first race.
- **Harbour Bay**: city streets, with the walls close by.
- **Solar Dunes**: long and twisting, with the quickest field.

Your best time and finish are saved for each one.

## Driving tips

- **Launch:** press ↑ just as the lights go out. Holding it early spins the wheels.
- **Braking:** the arrows on the road turn red where you're going too fast.
- **ERS:** boost drains the battery, and braking recharges it.
- **Tow:** follow a car closely for less drag. On a straight, that also opens DRS.
- **Damage:** hard hits wear the car down. First you lose the front wing and some grip, and at zero you're out.

## How it's made

The whole game is `index.html`: the shapes, textures and sounds are all generated in code. It takes its colours from your desktop theme, so dark themes race at night and light themes race by day.

It loads three.js from `../three.min.js`, which Game Vibes keeps in the folder above its games. Without that file, a plain clone won't run.
