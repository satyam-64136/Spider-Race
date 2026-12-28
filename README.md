# Spider Race

## [Play it live: satyam-64136.github.io/Spider-Race](https://satyam-64136.github.io/Spider-Race/)

Made specially to practice for the Spider Race track at VISION - Beyond Tomorrow (Avantika University - MIT India, Ujjain, 7 January 2027). The seven sectors, the time penalties and the 3-minute qualifying and 4-minute final time caps follow the event's rules.

Source code: [github.com/satyam-64136/Spider-Race](https://github.com/satyam-64136/Spider-Race)

A 3D RC obstacle simulator that runs in the browser. Drive a small workshop RC robot through a seven-sector course with rigid-body physics, tune the build on a workbench, and race the clock. The whole game is a single HTML file, and it can also be driven with an ESP32 joystick controller over USB.

## Features

- Seven-sector obstacle course with a timed run that starts as soon as you move
- Rigid-body physics for the robot, loose rocks, a bridge and a sand section
- Drivetrain choice: wheels or tracks, with 4WD or 2WD rear
- Build workbench: chassis, motor family, gear ratio, supply voltage (6, 7.4, 11.1 or 12 V) and wheel type (65 mm smooth, 85 mm lugged, 100 mm soft off-road)
- Measured overrides for total mass, no-load rpm and stall torque per motor
- Rounds: practice with no limit, qualifying (3 min) and final (4 min). Reaching the time cap ends the run as a DNF
- Practice drills: bridge hole recovery and bridge climb from rest
- Penalties: +5 s for a wall touch (once per wall per attempt), +5 s over the boundary tape, +10 s fully outside the lane
- Several camera views, a deck-lift view of the electronics, course labels and sound
- On-screen touch buttons on touch devices

## Run it

The quickest way is the live link at the top. To run it yourself:

1. Download `spider-race.html`.
2. Open it in a modern browser with WebGL.

The page loads Three.js and Rapier from a CDN, so an internet connection is needed. If your browser blocks features on local files, serve the folder instead:

```
python -m http.server
```

Then open `http://localhost:8000/spider-race.html`.

## Keyboard controls

| Key | Action |
|---|---|
| W / Up arrow | Drive forward |
| S / Down arrow | Reverse |
| A / Left arrow | Steer left |
| D / Right arrow | Steer right |
| Shift | Precision mode (about one third of full drive) |
| Mouse wheel | Zoom |
| C | Change camera view |
| H | Lift the deck to show the electronics |
| L | Show or hide course labels |
| R | Recover to the last checkpoint (+20 s) |
| K | Skip the current sector (+40 s) |
| N | Start a new run |
| M | Sound on or off |

## ESP32 joystick controller (optional)

The game can read two analog joysticks from an ESP32 over USB, using the Web Serial API. This works in desktop Chrome or Edge.

1. Upload a sketch that sends the data format below at 115200 baud.
2. Leave both sticks centered, then press **Connect ESP32** in the setup panel and pick the port.
3. Keep the sticks still for about half a second while the game measures the center.

Stick response is proportional and progressive: a small push gives gentle, fine control, and a full push gives the fastest drive or sharpest turn.

| Control | Action |
|---|---|
| Left stick up / down | Drive |
| Right stick left / right | Steer |
| Boost button (hold) | Full power (without it the sticks are limited to 75 percent) |
| Mode button | Change camera view |
| Left stick click | Recover (+20 s) |
| Right stick click | Toggle the deck view |
| Spare button | Toggle course labels |

If a stick works the wrong way round, tick **Reverse throttle** or **Reverse steering** under the connect button.

Press **Disconnect ESP32** before uploading new code from the Arduino IDE, because only one program can use the serial port at a time. The game ignores the controller while the page is not focused or the workbench is open.

### Data format

The game expects one line per reading, about 50 per second:

```
J,a,b,c,d,m,o,r,l,t,s
```

| Field | Meaning |
|---|---|
| `a` | Left stick up / down, 0 to 4095 |
| `b` | Left stick left / right, 0 to 4095 (not used by the game) |
| `c` | Right stick left / right, 0 to 4095 |
| `d` | Right stick up / down, 0 to 4095 (not used by the game) |
| `m` | Mode button, 0 or 1 |
| `o` | Boost button, 0 or 1 |
| `r` | Arm switch, 0 or 1 (not used by the game) |
| `l` | Left stick click, 0 or 1 |
| `t` | Right stick click, 0 or 1 |
| `s` | Spare button, 0 or 1 |

## Built with

- [Three.js](https://threejs.org/) r128 for 3D rendering
- [Rapier](https://rapier.rs/) 0.14 (`@dimforge/rapier3d-compat`) for physics
- Plain HTML, CSS and JavaScript, with no build step
- Web Serial API for the optional controller
