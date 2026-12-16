# Gotchas

Problems hit while setting this up on an Apple Silicon Mac. Each entry is written so someone searching the error message can find it.

<!--
Template:

## N. Short title

**Step:** which part of the setup guide
**Symptom:** what you saw (paste the key error line)
**Cause:** why it happened
**Fix:** what worked (exact commands)
**Why it works:** one or two lines
-->

## 1. Conda's `(base)` environment hijacks `python3`

**Step:** 1.3, before running `./Tools/setup/macos.sh`
**Symptom:** The Terminal prompt starts with `(base)`, e.g. `(base) johndoe@johndoe-macbook PX4-Autopilot %`. `which python3` points into a conda folder instead of `/opt/homebrew/...`.
**Cause:** Anaconda/Miniconda turns on its `base` environment in every new terminal by default. That puts conda's Python first on your `PATH`. PX4's setup script builds its `.venv` from whatever `python3` it finds first, so PX4 can end up on conda's Python instead of Homebrew's. That mix is a common source of odd dependency and library errors.
**Fix:** Turn conda off in that terminal before running the setup script, then check:

```bash
conda deactivate
which python3        # should start with /opt/homebrew
python3 --version
```

`conda deactivate` only applies to the current tab. Every **new** Terminal tab comes back with `(base)`. That doesn't matter for tabs that only open apps like QGroundControl, but deactivate again in any tab where you run PX4 or ArduPilot commands.

Optional, to stop conda turning on by itself in new terminals:

```bash
conda config --set auto_activate_base false
```

(Run `conda activate base` whenever you do want it.)

**Why it works:** With conda off, `python3` resolves to Homebrew's Python. That's the same one the working first install used, so PX4's `.venv` is built on a known-good base.

> Note: this is preventive. We caught it before running the script. If you skip it and something breaks, add the error here.

## 2. `which python3` can lie: shell aliases don't reach scripts

**Step:** 1.3, checking Python before running `./Tools/setup/macos.sh`
**Symptom:** `which python3` prints something like `python3: aliased to /opt/homebrew/bin/python3`. It looks fine, but the setup script may still use a different Python.
**Cause:** An alias (e.g. `alias python3=/opt/homebrew/bin/python3` in `~/.zshrc`) only changes what happens when *you type* `python3` in an interactive shell. Scripts like `macos.sh` don't load your aliases. They find `python3` by searching your `PATH`, which can point somewhere else (conda, Apple's `/usr/bin/python3`, an older Homebrew Python).
**Fix:** Check what a script will really get, not what the alias says:

```bash
type -a python3                                              # every python3, in PATH order
/usr/bin/env python3 -c "import sys; print(sys.executable)"  # what a script actually runs
```

If the second command doesn't print a path under `/opt/homebrew`, fix `PATH` rather than relying on the alias. Make sure Homebrew comes first in `~/.zshrc`:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Why it works:** `/usr/bin/env python3` does the same `PATH` lookup a script does, so it shows the real interpreter. Putting Homebrew first on `PATH` makes scripts and your typed commands agree, without an alias.

> Status: checked on the test machine. `/usr/bin/env python3` → `/opt/homebrew/opt/python@3.15/bin/python3.15`, so scripts get Homebrew's 3.15. 
>
> `type -a python3` also showed how crowded a Mac's Python setup can get: Homebrew (listed several times), a pyenv shim (`~/.pyenv/shims`), a python.org install (`/Library/Frameworks/Python.framework/Versions/3.14`), `/usr/local/bin` and Apple's `/usr/bin/python3`. Only the **first** one in `PATH` matters to scripts. Repeated entries are harmless, but they usually mean `~/.zshrc` adds the same folders to `PATH` more than once.

## 3. Gazebo's camera won't move: it's locked onto the drone

**Step:** Daily use, after `make px4_sitl gz_x500` (see [Move the camera in Gazebo](daily-use.md#move-the-camera-in-gazebo))
**Symptom:** Gazebo is loaded and the drone is visible, but dragging or scrolling with the mouse in the 3D view does nothing, even with the arrow (select) tool picked. The launch output contains:

```
INFO  [init] Setting camera to follow x500_0
INFO  [init] Camera follow offset set to -2.0, -2.0, 2.0
```

**Cause:** PX4's startup script tells Gazebo's camera to follow the drone at a fixed offset. While follow is on, Gazebo puts the camera back at that offset on every frame, so mouse moves never stick. Choosing **Follow** from the right-click menu turns the same lock on again.
**Fix:** Release the camera with Gazebo's follow service and an empty target. Run it in a second Terminal tab, because the first is busy at `pxh>`:

```bash
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
export GZ_IP=127.0.0.1
gz service -s /gui/follow --reqtype gz.msgs.StringMsg --reptype gz.msgs.Boolean --timeout 3000 --req 'data: ""'
```

It prints `data: true`, and the mouse then moves the view.

To avoid the lock from the start, launch with `PX4_GZ_NO_FOLLOW=1` in front of `make` (read from PX4's startup script, not yet tested here):

```bash
PX4_GZ_NO_FOLLOW=1 make px4_sitl gz_x500
```

**Why it works:** With no follow target, Gazebo stops repositioning the camera each frame, so the normal mouse controls take over.

> What did **not** work: publishing `track_mode: NONE` to the `/gui/track` topic. `/gui/currently_tracked` then reports nothing, which looks like success, but the camera stays locked. To check whether the camera is really free, move it with the `/gui/move_to/pose` service and watch `/gui/camera/pose`. If it snaps back to the drone, follow is still on.


---

## Expected warnings (safe to ignore)

These show up during a successful run. They don't need any action.

### During `./Tools/setup/macos.sh --sim-tools`

| Output | Meaning |
|---|---|
| `[notice] A new release of pip is available` | pip inside PX4's `.venv` is one patch version behind. Harmless. |
| `Warning: libgeotiff ... is already installed and up-to-date` | Homebrew skipping something you already have. |
| `pixi ... is already installed but outdated (so it will be upgraded)` | The script upgrades pixi itself through Homebrew. Expected. |
| `WARN Skipped running the post-link scripts because run-post-link-scripts = false` (`.gdk-pixbuf-post-link.sh`, `.glib-networking-post-link.sh`) | pixi doesn't run package install hooks by default, for security. Gazebo still installs. Only consider `pixi config set --local run-post-link-scripts insecure` if Gazebo later shows missing icons or images, or network/TLS errors. |

### During `make px4_sitl gz_x500`

| Output | Meaning |
|---|---|
| `Warning [Utils.cc:132] ... XML Element[gz_frame_id], child of element[sensor], not defined in SDF` (×4) | PX4's x500 model file uses a tag that this version of the SDF format doesn't define. Gazebo copies it over anyway. Cosmetic. |
| `INFO [commander] LED: open /dev/led0 failed (22)` | No physical LED in simulation. Harmless. |
| `WARN [health_and_arming_checks] Preflight Fail: no heading reference` | Shows up once while the simulated sensors settle, then clears. |
| `WARN [health_and_arming_checks] Preflight Fail: No connection to the GCS` (repeats) | No ground control station is connected yet. Clears once QGroundControl is running. While it shows, PX4 may refuse to arm. |
| `MAVLink only on localhost (set param MAV_{i}_BROADCAST = 1 to enable network)` | Normal for local simulation. QGroundControl on the same Mac still connects. |
