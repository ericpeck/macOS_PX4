# Session log

Running notes, kept as we go: decisions, what was run, what happened. Cleaned-up steps go to the [setup guide](setup-guide.md), and problems go to [gotchas](gotchas.md).

---

## 2026-12-15: Session 1, kickoff

**Goal:** Redo the PX4 + ArduPilot + Gazebo + QGroundControl setup on the MacBook from scratch, and document every step and every fix this time.

**Background**
- The first attempt (Dec 2026) worked, but the install fixes were never written down, and the old chats don't have them either.
- Looked at the old demo folder (`~/playground/sandbox/PX4-demo`):
  - PX4 `main` (post v1.18.0-beta1), unmodified, SITL build finished Dec 11.
  - Gazebo Harmonic (gz-sim 8), installed by PX4's own macOS setup script into a pixi environment inside the repo (`Tools/setup/macos/.pixi`), not through Homebrew.
  - Python virtual environment on **3.15.3**. Worth watching, since 3.15 has broken a dependency in another project.
  - No ArduPilot, QGroundControl, or notes in that folder.

**Decisions**
- New project folder: `~/playground/sandbox/PX4-project/`
- New **public** GitHub repo: `macOS_PX4`, cloned into the project folder. It holds docs only.
- Source checkouts (PX4-Autopilot, ardupilot) sit *next to* the repo, not inside it.
- Privacy rules for the public repo:
  - Use `~` in paths, never the real username.
  - No personal identifiers anywhere: names, emails, usernames, hostnames, serial numbers, IP addresses.
  - Where an example needs one, use a placeholder: `John Doe`, `johndoe`, `johndoe@example.com`, `johndoe-macbook`.
  - No real home coordinates for the sim's home location.
  - Build folders, Python environments, and logs are gitignored from day one.
- Commands are run by hand in Terminal, and the output is captured into these docs.
- Instructions should be **dummy-proof**: every step names its folder (📁 Run from), includes its own `cd`, says which Terminal tab to use (🖥️ new tab vs. same tab), and says what success looks like.
- No `brew upgrade` during setup. Versions stay frozen until everything works, so the notes match what was actually run. Upgrading comes later, as its own documented step.

**Done**
- Created the starter files: README, setup guide outline, gotchas template, `.gitignore`, and this log.

**Next**
- Check prerequisites: `sw_vers`, `python3 --version`, `brew --version`
- Turned on GitHub's "Keep my email addresses private", and set this repo's commit email to the GitHub noreply address (`git config user.email`). Verified.

**Prerequisites checked**
- macOS 27.4 (build 26D5036g), Homebrew 7.0.20, Python 3.15.3 (Homebrew default).
- The build number ends in a letter (`26D5036g`), which usually means a beta build of macOS. Worth noting if something breaks that works for others.

- Xcode: `xcode-select -p` → `/Applications/Xcode.app/Contents/Developer`. The full Xcode app is selected, so the command line tools are covered.

**Python 3.15: what we know**
- The first attempt worked on Python 3.15. Evidence from the old demo folder:
  - PX4's virtual environment (`.venv`) was created from Homebrew's `python3.15`.
  - PX4's build pointed at that 3.15 environment (`PYTHON_EXECUTABLE` in `CMakeCache.txt`).
  - Gazebo came separately, through PX4's pixi environment.
- So for PX4 + Gazebo, 3.15 is **known to work**. Plan: stay on 3.15, and pin an older Python only if a tool actually fails.
- (ArduPilot on 3.15 was an open question. It's out of scope for now, see below.)

**PX4 install, in progress**
- First commit ("Initial docs skeleton") pushed to GitHub.
- Step 1.1 done: added `ulimit -S -n 2048` to `~/.zshrc` and reloaded it.
- Step 1.2 done: cloned PX4-Autopilot into `PX4-project/` and initialized the submodules (all 35 checked out cleanly).
  - Commit: `6d0af97bce` (`v1.18.0-beta1-2091`, 2026-12-15).
- Noticed the Terminal prompt shows `(base)`, which means a conda environment is active. Logged it as **gotcha #1**: run `conda deactivate` before PX4's setup script, so `.venv` is built from Homebrew's Python. Added a warning to setup guide step 1.3.
- Ran `conda deactivate`. `which python3` printed `python3: aliased to /opt/homebrew/bin/python3`, so a shell alias in the zsh config points `python3` at Homebrew. Possibly a leftover fix from the first attempt. Aliases only apply to commands typed by hand, not to scripts, so we still need to check what the setup script will actually get from `PATH`.
- Checked what scripts actually get: `/usr/bin/env python3` → Homebrew `python@3.15`. Good to run the setup script. Logged as **gotcha #2** (an alias isn't what scripts see). The machine also has pyenv, a python.org 3.14 and Apple's Python on `PATH`, but Homebrew comes first.
- Step 1.3 done: `./Tools/setup/macos.sh --sim-tools` finished cleanly ("All set! The PX4 Autopilot toolchain was installed.").
  - `.venv` built on **Python 3.15**. Every PX4 Python dependency installed with no errors (numpy 2.5.5, pymavlink 2.4.50, mavsdk 4.2.1, etc.).
  - Gazebo installed into the pixi environment ("The default environment has been installed.").
  - The script itself **upgraded pixi 0.86.0 → 0.87.0** through Homebrew. So "no brew upgrade" doesn't fully freeze things: the setup script updates whatever it needs.
  - Harmless output: pip "new release available" notices, a `libgeotiff already installed` warning, and a pixi warning about skipped post-link scripts (logged under *Expected warnings* in gotchas).
- Setup guide: every step now has a 📁 **Run from** line and its own `cd`.
- ✅ **Milestone, step 1.5:** `make px4_sitl gz_x500` built PX4 and launched Gazebo with the x500 quadcopter. No errors.
  - Gazebo reported **gz-sim 8.10.0**. PX4 started, spawned `x500_0`, and reached the `pxh>` prompt ("Startup script returned successfully").
  - Warnings seen (all harmless, added to *Expected warnings*): `gz_frame_id` SDF warnings, LED open failed, `no heading reference`, `No connection to the GCS`.
  - Saved a screenshot of Gazebo with the x500 as `docs/images/gazebo-x500-px4.png`. Screenshot rule: milestones only, Terminal output as text not images, and crop out anything showing the username.
- Tried `commander takeoff` with no ground station connected. It was refused, as expected:
  ```
  WARN  [commander] Arming denied: Resolve system health failures first
  INFO  [tone_alarm] notify negative
  ```
  The health failure is `No connection to the GCS`. Next: install QGroundControl, then retry.
- Step 2.1: QGroundControl is already installed (`/Applications/QGroundControl.app`) from the first attempt. Checked from a new Terminal tab, in `PX4-project` for consistency.
- ✅ **Milestone, step 2.3:** opened QGroundControl and it auto-connected to PX4 SITL. Status shows **Ready**, 10 satellites, 100% battery, and the drone is at PX4's default home (Zurich). Screenshot saved as `docs/images/qgc-connected-px4.png`. It shows only the default Zurich location, no personal info.
- QGroundControl version: **5.2** (`defaults read .../Info.plist CFBundleShortVersionString`).
- The new tab came back with `(base)` again: `conda deactivate` only lasts for one tab. Added this to gotcha #1.
- ✅ **Milestone, step 3.3:** with QGC connected, `commander takeoff` armed and the drone **took off**. The full PX4 + Gazebo + QGroundControl stack works on macOS 27.4 / Python 3.15. Wrote setup guide section 3 (two-tab layout, takeoff, land, shutdown).
  - Flight screenshot saved as `docs/images/px4-first-flight.png`: Gazebo with the drone in the air, and QGC showing **Flying / Hold** at about 8 ft. Also used as the README hero image.
- `commander land`: the drone landed and **disarmed by landing** on its own. Section 3 is fully verified: takeoff, hover, land, disarm.
- **Scope decision:** stick to **PX4 only** for now. Took ArduPilot out of the setup guide and the README. It's in the parking lot instead.
- Added **docs/daily-use.md**: the routine for an existing install. Start up (two tabs), fly, shut down in order (land → `shutdown` → quit QGC → `deactivate`), check for leftover Gazebo/PX4 processes, and a quick-reference table. _Shut-down steps written from standard PX4/Gazebo behavior. Verify on the next session._

---

## 2026-12-15: Session 2, Gazebo worlds, camera and first mission

**Goal:** Get a real environment in Gazebo instead of the empty grey world, and learn the camera and QGroundControl basics.

**Done**
- **Baylands world.** Launched with `PX4_GZ_WORLD=baylands make px4_sitl gz_x500`. The first load downloaded the scenery. Added a "Fly in a different world" part to Daily use, with the list of worlds in `Tools/simulation/gz/worlds/`.
- **Gazebo didn't open on the first try.** PX4 printed `gazebo already running world: default`: a Gazebo server from earlier in the evening was still running in the background, so PX4 connected to it, ignored the Baylands setting and opened no window. Fix: `shutdown` at `pxh>`, `pkill -f "gz sim"`, check with `pgrep -fl "px4|gz sim"`, then launch again. Added to Daily use as a troubleshooting note.
- **Camera wouldn't respond to the mouse.** PX4 tells Gazebo's camera to follow the drone at launch, and the camera is put back at the follow offset on every frame. Logged as **gotcha #3**.
  - Publishing `track_mode: NONE` to `/gui/track` did **not** release it, even though `/gui/currently_tracked` then reported nothing.
  - What worked: the `/gui/follow` service with an empty target. Confirmed by moving the camera with `/gui/move_to/pose` and seeing it stay put.
  - Choosing **Follow** from the right-click menu locks the camera again.
- **Chase view from behind.** The default follow offset (2 m back, 2 m to the side, 2 m up) gives an angled view. Publishing a `FOLLOW` message to `/gui/track` with offset `x: -2.5, y: 0, z: 1.0` puts the camera straight behind the drone, and it stays behind as the drone turns. Added to Daily use.
- **Daily use reorganized.** World and camera material now sits under one **Gazebo** section, with a jump table and a note on launch settings (in front of `make`) versus `gz` commands (second tab, never at `pxh>`).
- **Gamepad.** Flew the drone around Baylands with a Logitech F310 through QGroundControl's joystick support.
- **First mission.** Planned and saved a mission in QGroundControl's Plan view. Things learned on the way:
  - The **Fence** tab draws a boundary the drone must stay inside. The route itself is built on the **Mission** tab from waypoints.
  - Each waypoint has its own altitude. A **Pattern → Survey** flies back-and-forth lines at a single altitude.
  - **Flight Speed** on a waypoint applies from that waypoint onward, not on the leg leading to it.
  - **Return** adds a return-to-launch at the end. **ROI** points the drone or camera at a spot while it flies.
  - **Save** writes a plan file on the Mac. **Upload** is what sends the mission to PX4.
- Baylands carries real GPS coordinates (a park in Sunnyvale, California), so QGroundControl shows the drone over the matching spot on its map. Gazebo only models a patch of the park, so it looks like an island.

**Not yet tested**
- `PX4_GZ_NO_FOLLOW=1` (start with a free camera) and `PX4_GZ_FOLLOW_OFFSET_X/Y/Z` (start in chase view). Both were read from PX4's startup script (`px4-rc.gzsim`), not run.
- The `gz` commands in the docs are written to run after `source .venv/bin/activate`. During the session they were run after sourcing `build/px4_sitl_default/gz_env.sh` instead.
- Why the earlier Gazebo server was left running after the previous shutdown.

**Next**
- **Computer vision with ROS 2.** ROS 2 isn't well supported on macOS, so run it in a Linux Docker container, fly a camera model such as `gz_x500_mono_cam`, and bridge the camera feed into ROS 2.
- **More mission planning** in QGroundControl: upload and fly a mission, and watch it in Gazebo.

---

## Parking lot

Things to do later, each written up as its own notes when we do it:

- **ArduPilot SITL** (maybe). Would be its own section. Open question: does its Python tooling (MAVProxy) work on Python 3.15? ArduPilot's macOS script offers a pyenv Python 3.10 as a fallback.

- **pixi post-link scripts were skipped** (gdk-pixbuf, glib-networking). Only enable them if Gazebo shows missing icons or images, or network/TLS errors.
- **`brew upgrade` after everything works.** Record which versions changed, re-run the smoke tests, and log anything that breaks as a gotcha.
