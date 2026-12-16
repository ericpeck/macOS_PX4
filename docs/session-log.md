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
- Still unknown: ArduPilot and MAVProxy on 3.15. Its Python tools have more dependencies, so this is the most likely place for trouble.
