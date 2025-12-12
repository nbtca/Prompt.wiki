# Terminal Compatibility

Designed for maximum compatibility with adaptive rendering.

## Advanced Terminals (Full Features)

Image support + Unicode + Colors

- iTerm2 (macOS)
- Kitty
- WezTerm
- Terminals with Sixel support

## Enhanced Terminals (Unicode + Colors)

- GNOME Terminal
- Windows Terminal
- Alacritty
- Hyper
- Konsole
- Terminator

## Basic Terminals (Universal Compatibility)

- xterm
- Terminal.app (legacy)
- Basic SSH sessions
- Screen/tmux multiplexers

## Automatic Adaptation

The application automatically detects your terminal capabilities and adapts:

| Level | Characters | Images |
|-------|------------|--------|
| Basic | Simple ASCII | Text-only references |
| Enhanced | Unicode box-drawing | Formatted image references |
| Advanced | Full Unicode | Image support (when available) |

ASCII-based fallbacks ensure rendering on any terminal emulator.

## System Requirements

- Node.js: >= 16.0.0
- OS: Windows, macOS, Linux
- Terminal: ANSI escape sequence support
