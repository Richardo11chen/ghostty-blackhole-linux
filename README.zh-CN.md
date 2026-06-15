# Ghostty Blackhole (Linux)

在你的 [Ghostty](https://ghostty.org) 终端中实时光线追踪 Schwarzschild 黑洞。它随着 **Claude Code 的上下文窗口** 填满而逐渐变大——新会话只是一个安静的角落黑洞，而满载的会话则会吞噬半个屏幕。

```text
   ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  ▄▄▄▄▄  █
   █  ▄▄▄▄▄  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  █
   █▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄█
```

这是 [s0xDk/ghostty-blackhole](https://github.com/s0xDk/ghostty-blackhole) 的一个分支，适配了 **Linux (X11)** 和 **Claude Code TUI**。

![demo](demo.gif)

## 与上游版本的差异

| 改动 | 原因 |
|------|------|
| 使用 OSC 4 调色板（槽 251）替代 OSC 12 光标颜色 | Claude Code 的 TUI 会覆盖光标颜色，导致数据通道中断 |
| `yUp = uv.y` + `center.y` 翻转 | Linux X11 的 `fragCoord` y 轴是自底向上的（macOS 是自顶向下） |
| 预设循环（`LOOK_CYCLE`） | 吸积盘外观每 20 分钟循环切换 8 种预设 |
| `?` / `??` pty 检测修复 | Linux `ps` 输出 `?` 表示无终端，macOS 输出 `??` |

其余部分——Schwarzschild 测地线积分、引力透镜、吸积盘、光子环——与上游版本完全一致。

## 系统要求

- Ghostty 1.3+
- Linux（X11 或 Wayland）—— macOS 用户请使用上游仓库
- Claude Code
- Python 3

## 安装

```bash
git clone https://github.com/Richardo11chen/ghostty-blackhole-linux.git ~/ghostty-blackhole-linux
```

### 1. Ghostty 着色器

添加到 `~/.config/ghostty/config`：

```ini
custom-shader = /home/你的用户名/ghostty-blackhole-linux/blackhole.glsl
custom-shader-animation = true
```

重新加载 Ghostty 或打开新窗口。

### 2. Claude Code 钩子

添加到 `~/.claude/settings.json`：

```json
{
  "statusLine": {
    "type": "command",
    "command": "/home/你的用户名/ghostty-blackhole-linux/claude-token.py"
  },
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "/home/你的用户名/ghostty-blackhole-linux/claude-token.py" }] }
    ],
    "SessionEnd": [
      { "hooks": [{ "type": "command", "command": "/home/你的用户名/ghostty-blackhole-linux/claude-token.py" }] }
    ]
  }
}
```

### 3. 启动

打开 Ghostty，运行 `claude`。黑洞会出现在右上角，并随着上下文使用量的增加而逐渐变大。

## 工作原理

```
上下文填充 %  ──→  claude-token.py  ──→  OSC 4 调色板 251  ──→  blackhole.glsl
                                                                    │
                                                          黑洞大小 ∝ 填充%
                                                          漂移速度 ∝ 填充%
                                                          游走框向左下扩展
```

无文件写入、无需重载、无卡顿。数据通过终端调色板传输，着色器每帧解码一次。

## 预设

吸积盘外观每 20 分钟循环切换 8 种预设（将 `LOOK_CYCLE` 设为 `0` 可禁用）：

烈焰 → 卡冈图雅 → M87* 甜甜圈 → 正对余烬 → 类星体 → 耀变体 → 纯透镜 → （循环）

## 调参

编辑 `blackhole.glsl` 顶部的常量。关键参数：

| 常量 | 效果 |
|------|------|
| `LOOK_CYCLE` | 预设循环周期（秒），设为 0 关闭 |
| `TOKEN_AREA_MIN` / `TOKEN_AREA_MAX` | 上下文 0% / 100% 时的阴影大小 |
| `TOKEN_HOME_X` / `TOKEN_HOME_Y` | UV 坐标系中的角落位置 |
| `LENS_DEPTH` | 文字弯曲强度 |
| `DISK_INCL` | 吸积盘倾斜角度（0 = 正面，1.57 = 侧面） |
| `STAR_GAIN` | 背景星空亮度 |

## 许可证

MIT——详见 [LICENSE](LICENSE)。原作者 [s0xDk](https://github.com/s0xDk/ghostty-blackhole)。
