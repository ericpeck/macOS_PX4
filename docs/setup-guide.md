# Setup guide

Paths use `~` for your home folder. Each step starts with a **📁 Run from** line that says which folder to be in. The `cd` is included in the commands, so you can paste them from anywhere.

Some steps need several things running at once. A **🖥️ Terminal** line says whether to reuse the current tab or open a new one (`Cmd+T` in Terminal). Never close a tab that's running PX4 or Gazebo unless a step says to.

## 0. Prerequisites

Check what you have:

```bash
sw_vers
python3 --version
brew --version
xcode-select -p      # prints a path if Command Line Tools are installed
```

Tested with:

| Tool | Version |
|---|---|
| macOS | 27.4 (build 26D5036g) |
| Homebrew | 7.0.20 |
| Python (Homebrew default) | 3.15.3 |
| Xcode | full app (version _TBD_) |

- [x] macOS
- [x] Homebrew
- [x] Xcode: `xcode-select -p` → `/Applications/Xcode.app/Contents/Developer`. The full Xcode app is installed and selected, which includes the command line tools.
- [x] Python 3.15 works for PX4 + Gazebo (confirmed on the first attempt and again on this run).

### Before your first commit (public repo)

Hide your email in commit history:

1. GitHub → profile picture → **Settings** → **Emails** → tick **Keep my email addresses private**.
2. Copy the `noreply` address GitHub shows under that box.
3. In this repo:

   ```bash
   git config user.email "johndoe@users.noreply.github.com"   # use your own noreply address
   ```

## 1. PX4 Autopilot + Gazebo

Source: PX4's official [macOS dev environment guide](https://docs.px4.io/main/en/dev_setup/dev_env_mac.html).

### 1.1 Raise the open-file limit

📁 **Run from:** anywhere

The PX4 build opens many files at once, and the macOS default (256) is too low. Without this you can get `LD: too many open files`.

```bash
echo "ulimit -S -n 2048" >> ~/.zshrc
source ~/.zshrc
```

### 1.2 Get the PX4 source

📁 **Run from:** `~/playground/sandbox/PX4-project`. PX4 goes *next to* the `macOS_PX4` docs repo, not inside it.

```bash
cd ~/playground/sandbox/PX4-project
git clone https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot
git submodule update --init --recursive --force
git log -1 --oneline        # record this commit in the README
```

> We build from `main`, the development branch. The macOS Gazebo install (the pixi environment) is part of current `main`. Record the exact commit so this setup can be reproduced.

### 1.3 Run PX4's macOS setup script

> ⚠️ **Using conda?** If your prompt starts with `(base)`, run `conda deactivate` first and check that `which python3` starts with `/opt/homebrew`. See [gotcha #1](gotchas.md#1-condas-base-environment-hijacks-python3).

📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`

```bash
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
./Tools/setup/macos.sh --sim-tools
```

What this does:

- Installs the build tools and the NuttX cross-compiler through Homebrew. It trusts PX4's third-party Homebrew taps (`brew trust`).
- Creates a Python virtual environment at `PX4-Autopilot/.venv` from your default `python3` and installs PX4's Python dependencies into it.
- With `--sim-tools`: installs **Gazebo Harmonic** from a locked conda-forge environment (pixi) into `Tools/setup/macos/.pixi`. Gazebo does *not* come from Homebrew. This step also installs **XQuartz**, and it will ask for your password.

> After XQuartz is installed for the first time, macOS may need you to log out and back in.

A successful run ends with:

```
[macos.sh] All set! The PX4 Autopilot toolchain was installed.
```

A few warnings along the way are normal. See [expected warnings](gotchas.md#expected-warnings-safe-to-ignore).

### 1.4 Verify

📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`. `source .venv/bin/activate` uses a relative path, so it only works from inside the PX4-Autopilot folder.

```bash
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate          # needed in every new terminal; prompt then starts with (.venv)
arm-none-eabi-gcc --version
cmake --version
ninja --version
gz sim --versions
```

### 1.5 Smoke test: build and fly in Gazebo

📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`, with `.venv` active

```bash
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
make px4_sitl gz_x500
```

This builds PX4 SITL and opens Gazebo with the x500 quadcopter. The first build takes a few minutes.

✅ **Success looks like:**
- The Terminal ends at a `pxh>` prompt. That's the PX4 shell, and it means PX4 is running.
- A Gazebo window opens with the x500 quadcopter sitting on the ground.

**Quick flight test** (type at the `pxh>` prompt):

```
commander takeoff
commander land
```

![Gazebo with the PX4 x500 quadcopter](images/gazebo-x500-px4.png)

The drone should climb to about 2.5 m, hover, then land.

> **Expected on a fresh setup:** `commander takeoff` is refused with `Arming denied: Resolve system health failures first`. The health failure is `Preflight Fail: No connection to the GCS`: PX4 won't arm until a ground station is connected. Open QGroundControl (section 2) and try again. To stop everything, type `shutdown` at `pxh>` or press `Ctrl+C`.

## 2. QGroundControl

QGroundControl (QGC) is the ground control station: the map, flight controls and status screen. PX4 won't arm until a ground station is connected.

### 2.1 Check whether it's already installed

🖥️ **Terminal:** open a **new tab** (`Cmd+T`). Leave PX4 and Gazebo running in the first tab.
📁 **Run from:** anywhere. The command only looks in your Applications folder. To keep things uniform, `~/playground/sandbox/PX4-project` works well.

```bash
cd ~/playground/sandbox/PX4-project
ls /Applications | grep -i qground
```

✅ If it prints `QGroundControl.app`, it's installed. Skip to 2.3.
❌ If it prints nothing, go to 2.2.

### 2.2 Install

> On the test machine QGC was already installed from the first attempt, so this step is written from the [official install guide](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html) and not re-run.

1. **Download** the stable release (`QGroundControl.dmg`):

   🖥️ **Terminal:** same tab as 2.1
   📁 **Run from:** `~/Downloads`

   ```bash
   cd ~/Downloads
   curl -L -o QGroundControl.dmg https://d176tv9ibo4jno.cloudfront.net/latest/QGroundControl.dmg
   ```

   Or download it in a browser from the [QGroundControl download page](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html). The build is universal, so it runs natively on Apple Silicon.

2. **Install:** double-click `QGroundControl.dmg` in Finder, then drag the **QGroundControl** icon onto the **Applications** folder shortcut in the window that opens. Eject the disk image afterwards.

3. **If macOS blocks the first launch** ("cannot be opened" / "unidentified developer"): open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to the QGroundControl message. Recent builds are signed and notarized, so this may not come up.

> **Stable vs. daily build:** PX4's docs suggest the QGC *daily build* for developers, because it shows extra developer tools. For a reproducible setup we use the stable release. The daily build is at `https://d176tv9ibo4jno.cloudfront.net/builds/master/QGroundControl.dmg`. Note that it needs macOS 14.4 or later.


### 2.3 Open and connect

🖥️ **Terminal:** same tab as 2.1
📁 **Run from:** anywhere

Record the version, then open it:

```bash
defaults read /Applications/QGroundControl.app/Contents/Info.plist CFBundleShortVersionString
open -a QGroundControl
```

✅ **Success looks like:** within a few seconds QGC connects to PX4 by itself, with no setup needed:
- The top-left status changes from **Disconnected** to **Ready**.
- The top bar shows GPS satellites and **100%** battery.
- The map centers on the drone at PX4's default simulated home: **Irchelpark, Zurich, Switzerland**. That's normal and isn't your location.

![QGroundControl connected to PX4 SITL](images/qgc-connected-px4.png)

> A small orange **Warning** tag above *Ready* is normal in simulation. Click it to see the details.

## 3. First flight: PX4 SITL + Gazebo + QGroundControl

Everything from sections 1 and 2 running together. You need two Terminal tabs:

| Tab | What's running |
|---|---|
| 1 | PX4 + Gazebo (`make px4_sitl gz_x500`), sitting at the `pxh>` prompt |
| 2 | Used to open QGroundControl. It's free to reuse after that. |

### 3.1 Start PX4 + Gazebo

🖥️ **Terminal:** tab 1
📁 **Run from:** `~/playground/sandbox/PX4-project/PX4-Autopilot`

```bash
conda deactivate                 # only if your prompt shows (base), see gotcha #1
cd ~/playground/sandbox/PX4-project/PX4-Autopilot
source .venv/bin/activate
make px4_sitl gz_x500
```

Wait for the `pxh>` prompt and the Gazebo window.

### 3.2 Open QGroundControl

🖥️ **Terminal:** tab 2 (`Cmd+T`)
📁 **Run from:** anywhere

```bash
open -a QGroundControl
```

Wait until QGC's top bar says **Ready** (see 2.3).

### 3.3 Take off and land

🖥️ **Terminal:** tab 1, at the `pxh>` prompt

```
commander takeoff
```

✅ **Success looks like:** the drone arms and climbs in Gazebo (you'll see it lift away from its shadow). QGC's status changes to **Flying**, the flight mode to **Hold**, and the altitude readout climbs to roughly 8 ft (2.5 m).

![PX4 first flight: Gazebo (top) and QGroundControl (bottom)](images/px4-first-flight.png)

```
commander land
```

✅ **Success looks like:** the drone comes back down, and PX4 prints that it disarmed by landing. QGC goes back to **Ready**.

> You can also do this from QGC: click **Takeoff** in the left toolbar, then confirm with the slider at the bottom.

### 3.4 Shut down

- In tab 1 at `pxh>`: `shutdown` (or `Ctrl+C`). That closes PX4 and Gazebo.
- Quit QGroundControl normally (`Cmd+Q`).

> From now on, use [Daily use](daily-use.md) for the everyday start-up and shut-down routine.
