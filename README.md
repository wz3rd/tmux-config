# tmux-config

My minimal tmux configuration for keyboard-driven terminal work across Linux hosts, SSH, Mosh, and mobile sessions.

## Features

* Vim-style copy mode
* `v` to begin selection
* `y` to copy to the local clipboard via OSC 52
* `Y` to copy directly to the X11 clipboard using `xclip`
* OSC 52 compatibility with SSH and Mosh
* Compatible with Blink Shell on iOS
* No plugins required

## Install

```bash
wget -qO ~/.tmux.conf \
  https://raw.githubusercontent.com/wz3rd/tmux-config/main/.tmux.conf
```

This replaces any existing `~/.tmux.conf`.

## Reload

```bash
tmux source-file ~/.tmux.conf
```

Detach and reattach to apply terminal capability changes. Restarting the tmux server is unnecessary.

## Usage

| Key | Action |
| --- | --- |
| `Ctrl+b [` | Enter copy mode |
| `h j k l` | Navigate |
| `v` | Begin selection |
| `y` | Copy via OSC 52 |
| `Y` | Copy via xclip |
| `Ctrl+b ]` | Paste from tmux buffer |
| `q` | Exit copy mode |

## Clipboard compatibility

OSC 52 allows remote terminal applications to write to the local system clipboard.

This configuration includes a terminal override for `xterm-256color` to accommodate Mosh 1.4.0's requirement for an explicit clipboard selector.

The local terminal must support OSC 52 clipboard writes.

`xclip` is only required for the optional `Y` X11 clipboard binding.

## License

Released under The Unlicense. Use it however you want.
