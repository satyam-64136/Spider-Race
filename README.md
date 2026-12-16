[**Play Spider Race in your browser**](https://satyam-64136.github.io/Spider-Race/spider-race.html)

# Spider Race

A 3D practice simulator for a homemade, manually driven RC robot. Drive a 46 cm-wide, 28.12 m obstacle course through seven sectors, or repeat a bridge drill to compare robot designs.

## Getting started

1. Open the play link above and select **Configure build**. Choose a chassis, motor family, and output speed. **Fit build & restart** applies your selection.
2. Select **Wheels** or **Tracks**. Drive forward to start the clock.
3. Follow the course through the checkpoints in order. The whole robot must cross each checkpoint line in the direction of travel.

## Controls

| Action | Input |
| --- | --- |
| Drive forward or reverse | W / S or ↑ / ↓ |
| Steer left or right | A / D or ← / → |
| Use precision speed | Hold Shift |
| Cycle through cameras | C |
| Zoom | Mouse wheel |
| Lift or replace the deck | H |
| Toggle course labels or sound | L for labels, M for sound |
| Recover at the last checkpoint | R (+20 s in a race) |
| Skip the current sector | K (+40 s in a race) |
| Start a new run | N |

Touch devices have on-screen driving controls.

## Comparing builds

Choose a chassis, motor family (N20, 25D, 37D), gear ratio, supply voltage (6 to 12 V), wheel type, driven wheels and round time limit. Motor figures scale linearly with voltage. The workbench shows estimated size, mass, top speed and whether the build passes inspection limits.

Races apply penalties for wall touches, crossing the boundary tape and leaving the lane.

Under **Controls & practice**, choose **Bridge climb from rest** to compare motors or **Bridge hole recovery** to compare chassis and drivetrains. Change one variable between attempts, then open **Configure build → Recent trials** to compare times and setups.

Chassis masses and surface grip are estimates. Use **Measured overrides** to enter your assembled robot’s mass and motor data. Practice results are most useful when checked against a physical run.

## Running locally

From the repository folder, run:

```powershell
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/). The simulator uses Three.js for rendering and Rapier for physics. Both load from public CDNs, so local play requires an internet connection and a WebGL-capable browser.
