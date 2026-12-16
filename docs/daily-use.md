# Daily use: start up and shut down

For when everything is **already installed and working** (see the [setup guide](setup-guide.md) if not). This page is the routine: start the sim, fly, shut everything down cleanly.

You'll use **two Terminal tabs**:

| Tab | What runs there |
|---|---|
| 1 | PX4 + Gazebo. Stays busy at the `pxh>` prompt. |
| 2 | Opens QGroundControl. Free for other commands after that. |

---

## All the commands, in order

Every Terminal command for a full session, start to finish. The sections below explain each one.

**Tab 1: start PX4 + Gazebo**

```bash
conda deactivate
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
make px4_sitl gz_x500
```

**Tab 2 (`Cmd+T`): open QGroundControl**

```bash
open -a QGroundControl
```

**Tab 1, at `pxh>`: fly**

```
commander takeoff
commander land
```

**Tab 1, at `pxh>`: stop PX4 + Gazebo**

```
shutdown
```

**Tab 2: quit QGroundControl and check for leftovers**

```bash
osascript -e 'quit app "QGroundControl"'
pgrep -fl "px4|gz sim"
```

**Tab 1: leave PX4's Python environment**

```bash
deactivate
```

> `conda deactivate` is harmless if conda isn't active. It may just print a note, so it's safe to always run it.

---

## Start up

### 1. Start PX4 + Gazebo

🖥️ **Terminal:** tab 1
📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`

```bash
conda deactivate                 # only if your prompt shows (base), see gotcha #1
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
make px4_sitl gz_x500
```

✅ **Ready when:** the Terminal shows `pxh>` and the Gazebo window has the quadcopter on the ground. After the first build, this takes seconds instead of minutes.

### 2. Open QGroundControl

🖥️ **Terminal:** tab 2 (`Cmd+T`)
📁 **Run from:** anywhere

```bash
open -a QGroundControl
```

✅ **Ready when:** QGC's top-left status says **Ready**. PX4 won't arm until this connects.

### 3. Fly

🖥️ **Terminal:** tab 1, at `pxh>`

```
commander takeoff
commander land
```

Or use **Takeoff** / **Land** in QGC's left toolbar.

---

## Gazebo

Everything about the simulator window itself: which world the drone flies in, and how the camera behaves. None of it is needed for a basic flight.

| I want to… | Go to |
|---|---|
| Fly somewhere with scenery instead of the grey plane | [Fly in a different world](#fly-in-a-different-world-optional) |
| Pan, zoom and rotate the view | [Move the camera](#move-the-camera) |
| Fix a camera that ignores the mouse | [The mouse does nothing](#the-mouse-does-nothing-the-camera-is-locked-onto-the-drone) |
| Watch the drone from behind while flying | [Chase view](#follow-the-drone-from-directly-behind-chase-view) |

Two kinds of setting are used here:

- **Launch settings** go in front of `make` in tab 1, such as `PX4_GZ_WORLD=baylands`. PX4 reads them once, at start.
- **`gz` commands** talk to Gazebo directly while the sim is running. They go in **tab 2**, never at the `pxh>` prompt, and that tab needs PX4's environment first (the `cd`, `source` and `export` lines shown with each command).

### Fly in a different world (optional)

The normal start command puts the drone in the **default world**, which is just an empty grey ground plane. PX4 ships with other worlds that have scenery. **Baylands** is a park with trees and water.

You choose the world when you **start** the sim, so if it's already running, stop it first (`shutdown` at `pxh>`, see [Shut down](#shut-down)). QGroundControl can stay open. It reconnects by itself.

🖥️ **Terminal:** tab 1
📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`

```bash
conda deactivate                 # only if your prompt shows (base), see gotcha #1
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
PX4_GZ_WORLD=baylands make px4_sitl gz_x500
```

It's the same as the normal start, with `PX4_GZ_WORLD=baylands` written in front of `make` on the same line. That picks the world for this one launch only. Next time, the plain `make px4_sitl gz_x500` gives you the grey default world again.

✅ **Ready when:** the Terminal shows `pxh>` and the Gazebo window shows the quadcopter in the park. The **first** launch of a new world can take a few minutes, because Gazebo downloads the scenery from the internet. After that it's cached.

❌ **Gazebo window never opens, or you still get the grey world:** an old Gazebo is still running in the background. PX4 finds it, prints `gazebo already running world: default`, and connects to it instead of starting the new world, so no window opens. Type `shutdown` at `pxh>`, then clear the leftovers and launch again:

```bash
pkill -f "gz sim"
pkill -x px4
pgrep -fl "px4|gz sim"           # should print nothing
```

#### Other worlds

Each `.sdf` file in `PX4-Autopilot/Tools/simulation/gz/worlds/` is a world. Use its name without `.sdf`:

```bash
ls ~/playground/sandbox/PX4-project/PX4-Autopilot/Tools/simulation/gz/worlds/
```

| World | Use it with |
|---|---|
| `default` | Empty grey ground plane (what you get with no setting) |
| `baylands` | `PX4_GZ_WORLD=baylands make px4_sitl gz_x500` |
| `forest` | `PX4_GZ_WORLD=forest make px4_sitl gz_x500` |
| `lawn` | `PX4_GZ_WORLD=lawn make px4_sitl gz_x500` |
| `walls` | `PX4_GZ_WORLD=walls make px4_sitl gz_x500` |
| `windy` | `PX4_GZ_WORLD=windy make px4_sitl gz_x500` |

Some worlds in that folder are made for other vehicles (for example `rover` and `underwater`), so they may not suit the quadcopter.

### Move the camera

Mouse controls in the 3D view (click once on empty ground first):

| Action | Mouse |
|---|---|
| Pan | Left-drag |
| Zoom | Scroll wheel, or right-drag |
| Rotate | Hold the scroll wheel down and drag, or `Shift` + left-drag |

#### The mouse does nothing: the camera is locked onto the drone

When PX4 starts, it tells Gazebo's camera to **follow the drone** (the launch output shows `Setting camera to follow x500_0`). While follow is on, the camera stays glued to the drone and dragging with the mouse appears to do nothing. Choosing **Follow** from the right-click menu turns the same lock on.

**Fix 1: release the camera in a running sim**

🖥️ **Terminal:** tab 2 (tab 1 is busy at `pxh>`)
📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`

```bash
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
export GZ_IP=127.0.0.1
gz service -s /gui/follow --reqtype gz.msgs.StringMsg --reptype gz.msgs.Boolean --timeout 3000 --req 'data: ""'
```

✅ **Worked when:** it prints `data: true` and the mouse moves the view.

> Publishing `track_mode: NONE` to the `/gui/track` topic looks like it should do the same thing, but it doesn't. It clears what Gazebo reports on `/gui/currently_tracked` while the camera stays locked.

**Fix 2: start without the lock** (read from PX4's startup script, not yet tested here)

```bash
PX4_GZ_NO_FOLLOW=1 make px4_sitl gz_x500
```

It combines with a world: `PX4_GZ_NO_FOLLOW=1 PX4_GZ_WORLD=baylands make px4_sitl gz_x500`.

Without the lock, the camera won't chase the drone when it takes off. To get that back, right-click the drone (or `x500_0` in the entity tree) and choose **Follow**. The mouse stops moving the view again until you release it with Fix 1.

#### Follow the drone from directly behind (chase view)

Handy when flying with a gamepad. PX4's default follow position is 2 m back, 2 m to the side and 2 m up, so you watch the drone from an angle. This puts the camera straight behind it instead, and it stays behind as the drone turns.

🖥️ **Terminal:** tab 2 (tab 1 is busy at `pxh>`)
📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`

```bash
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
export GZ_IP=127.0.0.1
gz topic -t /gui/track -m gz.msgs.CameraTrack -p "track_mode: FOLLOW, follow_target: {name: 'x500_0'}, follow_offset: {x: -2.5, y: 0.0, z: 1.0}, follow_pgain: 1.0, track_pgain: 1.0"
```

The three numbers in `follow_offset` set where the camera sits, in metres:

| Number | Meaning | Try |
|---|---|---|
| `x` | Behind the drone. More negative is further back. | `-2.5` close, `-4.0` further |
| `y` | Sideways. `0.0` is straight behind. | `0.0` |
| `z` | Above the drone. | `1.0` low, `1.5` higher |

Run the `gz topic` line again with new numbers to adjust it while flying. Choosing **Follow** from the right-click menu may put the angled view back.

To start with this view every time (read from PX4's startup script, not yet tested here):

```bash
PX4_GZ_FOLLOW_OFFSET_X=-2.5 PX4_GZ_FOLLOW_OFFSET_Y=0 PX4_GZ_FOLLOW_OFFSET_Z=1.0 make px4_sitl gz_x500
```

---

## Shut down

Do it in this order: **land → PX4 → QGC**.

### 1. Land and disarm

If the drone is in the air, land it first:

```
commander land
```

✅ Wait for PX4 to report it **disarmed by landing**.

### 2. Stop PX4 + Gazebo

🖥️ **Terminal:** tab 1, at `pxh>`

```
shutdown
```

(`Ctrl+C` also works.)

✅ **Done when:** the Gazebo window closes and tab 1 is back to a normal shell prompt (no `pxh>`).

### 3. Quit QGroundControl

🖥️ **Terminal:** tab 2
📁 **Run from:** anywhere

```bash
osascript -e 'quit app "QGroundControl"'
```

(Or click into QGC and press `Cmd+Q`.)

### 4. Tidy up the Terminal

🖥️ **Terminal:** tab 1

```bash
deactivate        # leaves PX4's Python environment; the (.venv) disappears from the prompt
```

Then close the extra tabs.

### 5. Check nothing is left running (optional, but do this if anything misbehaved)

Sometimes Gazebo or PX4 keeps running in the background after a crash or a closed tab, and the **next** launch then fails or opens two drones.

🖥️ **Terminal:** any tab
📁 **Run from:** anywhere

```bash
pgrep -fl "px4|gz sim"
```

✅ **Clean:** prints nothing.
❌ **Leftovers:** it prints process lines. Stop them:

```bash
pkill -f "gz sim"
pkill -x px4
```

Then run `pgrep -fl "px4|gz sim"` again to confirm it prints nothing.

---

## Quick reference

| I want to… | Command | Where |
|---|---|---|
| Start PX4 + Gazebo | `make px4_sitl gz_x500` | Tab 1, in `PX4-Autopilot`, `.venv` active |
| Start in the Baylands world | `PX4_GZ_WORLD=baylands make px4_sitl gz_x500` | Tab 1, in `PX4-Autopilot`, `.venv` active |
| Start with a free camera | `PX4_GZ_NO_FOLLOW=1 make px4_sitl gz_x500` | Tab 1, in `PX4-Autopilot`, `.venv` active |
| Unlock the camera in a running sim | See [Move the camera](#move-the-camera) | Tab 2 |
| Chase view from behind the drone | See [Follow the drone from directly behind](#follow-the-drone-from-directly-behind-chase-view) | Tab 2 |
| Open QGC | `open -a QGroundControl` | Tab 2 |
| Quit QGC | `osascript -e 'quit app "QGroundControl"'` | Tab 2 |
| Take off / land | `commander takeoff` / `commander land` | `pxh>` |
| Stop PX4 + Gazebo | `shutdown` | `pxh>` |
| Leave the Python env | `deactivate` | Tab 1 |
| Find leftovers | `pgrep -fl "px4\|gz sim"` | Any tab |
| Kill leftovers | `pkill -f "gz sim"; pkill -x px4` | Any tab |
