# macOS_PX4

A clean, reproducible setup for running drone flight-control simulation on an Apple Silicon Mac:

- **PX4 Autopilot** (software-in-the-loop simulation)
- **Gazebo Harmonic** (3D physics simulator)
- **QGroundControl** (ground control station)

The official guides don't cover everything you need on macOS. This repo walks through the whole install step by step. It also records every problem hit along the way, along with the fix that worked and why it worked.

![PX4 SITL flying in Gazebo, monitored in QGroundControl](docs/images/px4-first-flight.png)

## Docs

| Doc | What's in it |
|---|---|
| [Setup guide](docs/setup-guide.md) | The install, in order, with exact commands |
| [Daily use](docs/daily-use.md) | Already installed? Start up, fly, and shut down cleanly |
| [Gotchas](docs/gotchas.md) | Every issue hit on macOS, its cause, and the fix |
| [Session log](docs/session-log.md) | Running notes from each work session |

## Test machine

| | |
|---|---|
| Hardware | Apple Silicon MacBook Pro |
| Homebrew | 7.0.20 |
| System Python | 3.15.3 (Homebrew) |
| macOS | 27.4 (build 26D5036g) |
| PX4 | `main` @ `6d0af97bce` (v1.18.0-beta1-2091, 2026-12-15) |
| Gazebo | Harmonic, gz-sim 8.10.0 (via PX4's pixi environment) |
| QGroundControl | 5.2 |

## Folder layout

The source checkouts live next to this repo, not inside it:

```
PX4-project/
├── macOS_PX4/       ← this repo (docs only)
└── PX4-Autopilot/   ← PX4 source + build
```

## Status

🚧 Work in progress: being rebuilt from scratch and documented as it goes.

- ✅ PX4 SITL + Gazebo Harmonic + QGroundControl: **flying**
- Scope is **PX4 only** for now. ArduPilot may come later as its own section.

## Privacy

This repo is public. Examples use `~` for the home folder and placeholders such as `johndoe` / `John Doe` for any username, name or hostname. Keep real names, emails, IP addresses, serial numbers and home GPS coordinates out of docs, screenshots and pasted logs.
