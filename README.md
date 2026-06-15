# Ghostty Blackhole (Linux)

> **[English](README.md)** · [中文](README.zh-CN.md)

A real-time ray-traced Schwarzschild black hole inside your [Ghostty](https://ghostty.org) terminal. It grows as **Claude Code's context window** fills up—a fresh session is a quiet hole in the corner, a full one swallows half your screen.

Fork of [s0xDk/ghostty-blackhole](https://github.com/s0xDk/ghostty-blackhole), adapted for **Linux (X11)** and **Claude Code TUI**.

![demo](demo.gif)

## What's different from upstream

| Change | Why |
|--------|-----|
| OSC 4 palette (slot 251) instead of OSC 12 cursor | Claude Code's TUI overwrites cursor color, breaking the data channel |
| `yUp = uv.y` + `center.y` flip | Linux X11 `fragCoord` y is bottom-up (macOS is top-down) |
| Preset cycling (`LOOK_CYCLE`) | Disk appearance rotates through 8 presets every 20 minutes |
| `?` / `??` pty detection fix | Linux `ps` outputs `?` for no-tty, macOS outputs `??` |

Everything else—the Schwarzschild geodesic integration, gravitational lensing, accretion disk, photon ring—is identical to upstream.

## Requirements

- Ghostty 1.3+
- Linux (X11 or Wayland) — macOS users should use the upstream repo
- Claude Code
- Python 3

## Install

```bash
git clone https://github.com/Richardo11chen/ghostty-blackhole-linux.git ~/ghostty-blackhole-linux
```

### 1. Ghostty shader

Add to `~/.config/ghostty/config`:

```ini
custom-shader = /home/YOU/ghostty-blackhole-linux/blackhole.glsl
custom-shader-animation = true
```

Reload Ghostty or open a new window.

### 2. Claude Code hooks

Add to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "/home/YOU/ghostty-blackhole-linux/claude-token.py"
  },
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "/home/YOU/ghostty-blackhole-linux/claude-token.py" }] }
    ],
    "SessionEnd": [
      { "hooks": [{ "type": "command", "command": "/home/YOU/ghostty-blackhole-linux/claude-token.py" }] }
    ]
  }
}
```

### 3. Launch

Open Ghostty, start `claude`. The black hole appears in the top-right corner and grows with context use.

## How it works

```
context fill %  ──→  claude-token.py  ──→  OSC 4 palette 251  ──→  blackhole.glsl
                                                                          │
                                                                hole size ∝ fill%
                                                              drift speed ∝ fill%
                                                              roam box expands left+down
```

No files, no reloads, no hitching. Data rides on the terminal palette; the shader decodes it every frame.

## Presets

The disk look cycles through 8 presets every 20 minutes (set `LOOK_CYCLE` to `0` to disable):

Inferno → Gargantua → M87* donut → Face-on ember → Quasar → Blazar → Pure lens → (loop)

![presets-grid](presets-grid.png)

## Tuning

Edit the constants at the top of `blackhole.glsl`. Key knobs:

| Constant | Effect |
|----------|--------|
| `LOOK_CYCLE` | Preset cycle period in seconds (0 = off) |
| `TOKEN_AREA_MIN` / `TOKEN_AREA_MAX` | Shadow size at 0% / 100% context |
| `TOKEN_HOME_X` / `TOKEN_HOME_Y` | Corner position in UV |
| `LENS_DEPTH` | Text bending strength |
| `DISK_INCL` | Disk tilt (0 = face-on, 1.57 = edge-on) |
| `STAR_GAIN` | Background starfield brightness |

## License

MIT — see [LICENSE](LICENSE). Original by [s0xDk](https://github.com/s0xDk/ghostty-blackhole).
