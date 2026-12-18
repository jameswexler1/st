# Modern st build

This is a deliberately small, personal build of [st](https://st.suckless.org/).
It keeps the existing Gruvbox/alpha, HarfBuzz ligature, boxdraw, emoji fallback,
Xresources, and dmenu helper setup, while bringing the terminal core up to the
st 0.9.3 era plus relevant post-release fixes.

## What is modernized

- Mouse selection owns PRIMARY and, by default, also copies to CLIPBOARD.
- Selection reverses the active Xresources foreground/background, so it follows
  pywal automatically. Dragging beyond the window edge scrolls the buffer.
- Ctrl-click opens the URL under the pointer with `xdg-open`. OSC 8 hyperlinks
  work too and receive a subtle dotted underline.
- Scrollback contains 5000 real lines, never blank preallocated history. Full
  history sent to the dmenu helpers is emitted in chronological order.
- Shift-Home/End and Alt-P complement the original shortcuts without replacing
  the existing Alt-based controls.
- OSC 52 clipboard writes work for remote shells and tmux without enabling the
  broader `allowwindowops` switch. Clipboard reads remain disabled.
- Synchronized output (DEC mode 2026 and BSU/ESU) avoids half-drawn application
  frames, with a timeout so a broken application cannot freeze rendering.
- Colored single, double, curly, dotted, and dashed underlines are supported,
  including colon-form SGR colors used by current editors.
- Bracketed paste capabilities, current color reset behavior, UTF-8 C1
  handling, safer child reaping, and recent upstream parser/rendering fixes are
  included.
- The URL and command-output helper scripts handle cancellation and quoting
  more safely.

The resize behavior remains this build's established non-reflowing model. That
keeps full-screen applications and mouse coordinates predictable and avoids
replacing the heavily customized history/resize core with a large reflow patch.

## Keyboard layouts

By default, st uses the first XKB group for keyboard input. This keeps
shell commands and file manager shortcuts on the Brazilian layout when
`change_lang` selects another language in the second group.

This build exports `ST_XKB_MODE=7711`. On the alternate screen a program
can send `CSI ? 7711 h` to use the active XKB group for typing and
`CSI ? 7711 l` to return to the first group. Ctrl and Alt shortcuts keep
using the first group. The setting is local to the window and clears on
terminal reset or when leaving the alternate screen.

## Shortcuts

| Action | Shortcut |
| --- | --- |
| Select / word / line | drag / double-click / triple-click |
| Rectangular selection | Alt-drag |
| Copy selection | automatic or Alt-C |
| Paste CLIPBOARD | Alt-V or Shift-Insert |
| Paste PRIMARY | middle-click or Alt-P |
| Open URL under pointer | Ctrl-click |
| Choose URL to open / copy | Alt-L / Alt-Y |
| Choose command output to copy | Alt-O |
| Scroll | wheel, Shift-PageUp/Down, Alt-arrows, Alt-J/K/U/D |
| Oldest / live line | Shift-Home / Shift-End |
| Zoom | Alt-Shift-K/J; reset with Alt-Shift-0 or Alt-Shift-Home |
| Adjust opacity | Alt-A / Alt-S |

## Build locally

Required development libraries are Xlib, Xft, Xrender, fontconfig, FreeType,
HarfBuzz, and util/pty support. Build without installing anything:

```sh
make
./st -v
```

The resulting binary is `./st`. Installation is intentionally left to the
owner of the build. If `TERM=st-256color` is not already known on a target
machine, its terminfo entry can be compiled for that user with:

```sh
tic -sx -o "$HOME/.terminfo" st.info
```

The optional Alt-L/Y/O helpers additionally use `dmenu` and `xclip`;
Ctrl-click uses `xdg-open`.

## Xresources

The original palette, font, transparency, and latency resources remain. New
settings are:

```text
st.copyOnSelect: 1
st.allowOsc52:   1
st.syncTimeout:  200
st.hyperlinkStyle: 4
```

Selection uses the configured `foreground` as its background and `background`
as its text color; pywal therefore controls it without extra resources. Set
`copyOnSelect` to `0` to keep mouse selections PRIMARY-only. Set
`allowOsc52` to `0` if terminal applications should never write CLIPBOARD.
`syncTimeout` is in milliseconds. `hyperlinkStyle` accepts `0` for no visible
decoration or `1` through `5` for single, double, curly, dotted, or dashed.
