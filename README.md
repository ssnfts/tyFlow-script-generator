# tyFlow script generator

Generates MAXScript that builds complete tyFlow particle setups in 3ds Max:
tyre smoke, crash debris and sparks. The script is written to a file first,
so you read it before anything runs.

Part of [Atlas](https://github.com/ssnfts/atlas). Extracted as a standalone
tool; nothing here imports anything outside this folder.

## What it does

- **Tyre smoke.** One tyFlow emitting from the wheel objects you name, only
  on the frames where the car is above a speed threshold, drifting with a
  wind bearing and speed you supply.
- **Crash debris.** Breaks the named bodywork objects apart from the contact
  frame, inheriting the car's speed and spin.
- **Sparks.** Emits from the car floor where it meets the ground after
  contact.
- **Works out the timing for you.** Given the track centre-line as a list of
  points, `raceanim.py` computes a speed profile, lap time and the frame of
  contact, and the script is generated to match.
- **Writes a reviewable file.** Each script starts with a header listing its
  parameters. Nothing is sent to 3ds Max until you run it.

### Why it generates a script

tyFlow's operators (Birth, Position Object, Force, Spawn and the rest) live
in an event graph that can only be built through tyFlow's own MAXScript
interface. Running arbitrary MAXScript from outside is code execution inside
3ds Max, so this tool leaves that decision to you: it generates, you review,
then you run.

## Prerequisites

- Python 3.11 or later. The generator uses only the standard library.
- 3ds Max with [tyFlow](https://pro.tyflow.com/) installed, to run the
  script (developed against 3ds Max 2027).
- Optional: the
  [3ds Max Python bridge](https://github.com/ssnfts/3dsMax-Python-bridge),
  if you want to run the script from Python instead of by hand. 3ds Max
  must then be started with `ATLAS_ALLOW_MAXSCRIPT=1`.

## Install

```
git clone https://github.com/ssnfts/tyFlow-script-generator.git
```

Nothing to build. `pip install pytest` if you want to run the tests.

## How to use it

**1. Generate the script.**

```python
import sys
sys.path.insert(0, "server")
import tyfx

# The path the car follows, as (x, y) points in metres.
spine = [(0, 0), (120, 0), (220, 60), (260, 180), (180, 300), (40, 320), (-60, 200), (-40, 60)]

result = tyfx.write_smoke_script(
    "out/tyre_smoke.ms",
    ["Car01_Wheel_RL", "Car01_Wheel_RR"],   # scene object names
    spine,
    end_frame=240,
    wind_bearing_deg=331.0,
    wind_speed_ms=7.3,
)
print(result["summary"])
```

**2. Read `out/tyre_smoke.ms`.** The header lists every parameter.

**3. Run it in 3ds Max.** Choose **Scripting > Run Script...** and pick the
file. Or, through the bridge:

```python
from maxbridge import MaxBridge
tyfx.run_smoke_script(MaxBridge(), "out/tyre_smoke.ms")
```

Debris and sparks work the same way with `write_debris_script` and
`write_sparks_script`. They also take a `raceanim.CrashSpec`, which says how
far along the path the contact happens:

```python
import raceanim
crash = raceanim.CrashSpec(at_distance_m=500.0, spinner_slot=0)
tyfx.write_debris_script("out/debris.ms", ["Car01_FrontWing"], spine, crash, end_frame=240)
```

## Getting the best result

- **Emit from the rear wheels only** for tyre smoke, and use the wheel or
  tyre meshes, not the whole car.
- **Match the wind to the shot.** Use the same bearing for smoke, debris
  dust and any Houdini simulation in the scene, or the elements drift apart.
- **Set `end_frame` and the frame rate to the scene's values** before
  generating. The speed gate is computed per frame.
- **Set the speed threshold for your vehicle.** Smoke is emitted only above
  `speed_threshold_ms`, which defaults to 55.56 m/s (200 km/h), and the
  speed model is a racing car's. Lower it for slower vehicles.
- **Give the generator a clean centre-line.** Evenly spaced points with no
  doubled vertices give a smooth speed profile and a correct contact frame.
- **Check the particle count after running.** A tyFlow with no events emits
  nothing and still reports no error; `tyfx.particle_count` and
  `tyfx.smoke_verify` confirm that particles exist on the frames you expect.
- **Shade the smoke as a volume** for final frames (for example a
  VRayVolumeGrid), and keep tyFlow's own preview for blocking.
- **Regenerate instead of hand-editing.** The script deletes and rebuilds
  its own flow by name, so a second run replaces the first cleanly.

## Works well with

**Graphic design.** Freeze a frame of smoke, sparks or flying debris and
render it with alpha as an element for posters, thumbnails and motorsport
key art.

**Product visualization.** A burnout, a drift or a launch for an automotive
shot. Pair it with
[Motorsport vehicle rig](https://github.com/ssnfts/Motorsport-lap-animation),
which bakes the wheel and body motion the effects attach to.

**Film.** Blocking and mid-ground effects that stay inside 3ds Max. For
hero smoke, simulate in Houdini and bring it in with
[Houdini to 3ds Max VDB handoff](https://github.com/ssnfts/Houdini-3dsMax-VDB-handoff).
Add [Cinematic camera moves](https://github.com/ssnfts/Cinematic-camera-moves)
for the shot.

**Automation.** The same three effects are exposed as agent tools in
[3dsmax-mcp](https://github.com/ssnfts/3dsmax-mcp). Because the output is a
text file, it can be generated in a batch, kept in version control and
compared between takes.

## Layout

```
server/   tyfx.py (the generator) and raceanim.py (timing maths)
tests/    offline tests
```

## Tests

```
python -m pytest tests -q
```

2 test files. They are offline and need no 3ds Max and no network.

## Data licensing

This is source code, licensed however you choose. The *data* it fetches is
not:

- OpenStreetMap is ODbL 1.0 -- attribution, and share-alike on derived
  databases.
- Copernicus GLO-30 requires attribution.
- Poly Haven textures are CC0.

`attribution.py`, where included, generates the manifest for you.

## Compatibility

Every 3ds Max and V-Ray parameter name in this code was read off a live
3ds Max 2027 with V-Ray 7 update 3. Names are discovered from the host rather
than recalled, but they were discovered on *that* host. Treat other versions
as unverified until checked.
