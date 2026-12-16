# Setup guide

Paths use `~` for your home folder. Commands assume you start in `~/playground/sandbox/PX4-project` unless a step says otherwise.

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
- [x] Python 3.15 works for PX4 + Gazebo (confirmed on the first attempt). ArduPilot on 3.15 is not confirmed yet.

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

The PX4 build opens many files at once, and the macOS default (256) is too low. Without this you can get `LD: too many open files`.

```bash
echo "ulimit -S -n 2048" >> ~/.zshrc
source ~/.zshrc
```

### 1.2 Get the PX4 source

```bash
cd ~/playground/sandbox/PX4-project
git clone https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot
git submodule update --init --recursive --force
git log -1 --oneline        # record this commit in the README
```

> We build from `main`, the development branch. The macOS Gazebo install (the pixi environment) is part of current `main`. Record the exact commit so this setup can be reproduced.

### 1.3 Run PX4's macOS setup script

```bash
./Tools/setup/macos.sh --sim-tools
```

What this does:

- Installs the build tools and the NuttX cross-compiler through Homebrew. It trusts PX4's third-party Homebrew taps (`brew trust`).
- Creates a Python virtual environment at `PX4-Autopilot/.venv` from your default `python3` and installs PX4's Python dependencies into it.
- With `--sim-tools`: installs **Gazebo Harmonic** from a locked conda-forge environment (pixi) into `Tools/setup/macos/.pixi`. Gazebo does *not* come from Homebrew. This step also installs **XQuartz**, and it will ask for your password.

> After XQuartz is installed for the first time, macOS may need you to log out and back in.

### 1.4 Verify

```bash
source .venv/bin/activate          # needed in every new terminal
arm-none-eabi-gcc --version
cmake --version
ninja --version
gz sim --versions
```

### 1.5 Smoke test: build and fly in Gazebo

```bash
make px4_sitl gz_x500
```

This builds PX4 SITL and opens Gazebo with the x500 quadcopter.

## 2. QGroundControl

_TBD_

## 3. First flight: PX4 SITL + Gazebo + QGroundControl

_TBD_

## 4. ArduPilot SITL

_TBD_

## 5. First flight: ArduPilot SITL + Gazebo + QGroundControl

_TBD_

## 6. Verify everything

_TBD_
