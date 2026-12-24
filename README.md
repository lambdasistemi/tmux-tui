# tmux-tui

A mouse-driven, drag-and-drop layout manager for [tmux](https://github.com/tmux/tmux),
built with [ratatui](https://ratatui.rs). Pop it over your session, rearrange
panes and windows by dragging, and close it — your real tmux layout follows.

> **You drag a schematic, not live panes.** tmux-tui draws boxes that mirror
> your layout and translates each gesture into the matching tmux command
> (`swap-pane`, `select-layout`, `split-window`, `join-pane`, `swap-window`,
> `kill-pane`, `rename-window`). True dragging of *live* pane contents is
> something tmux core itself can't do yet — see
> [tmux#3503](https://github.com/tmux/tmux/issues/3503), where the maintainer
> tried it, couldn't make it work, and parked it on a todo list.

📖 **Documentation:** <https://lambdasistemi.github.io/tmux-tui/>

## Two views

**Pane mode** — the current window's panes as a scaled schematic:

| Gesture / key | Action |
|---|---|
| drag a box onto another | swap the two panes |
| click a box | select it |
| `\|` / `-` | split the selected pane (left-right / top-bottom) |
| `x` | kill the selected pane (click **Yes/No** or `y`/`n`) |
| `1` `2` `3` `4` `5` | layout: side-by-side · stacked · main-left · main-top · tiled |
| `space` | cycle layouts |
| `R` | rename the current window |
| right-click | context menu (New pane ▸, Kill, Layout, Rename) |

**Window mode** (`Tab`, or the `[ windows ]` button) — mission control over every
window, each tile drawn with its own mini pane-layout:

| Gesture / key | Action |
|---|---|
| drag one window onto another | reorder (`swap-window`) |
| drag a pane into another window | move it there (`join-pane`) |
| click a window | switch to it |
| right-click | Rename / New / Close window |
| `n` / `x` / `R` | new / close / rename window |

The top-bar buttons — `[ quit ]`, `[ windows ]`/`[ panes ]`, `[ ? help ]` — and
the kill/rename dialogs are all clickable, so the whole tool is operable with
the mouse alone.

## Install & run

tmux-tui is launched from a tmux popup. Bind it in your tmux config:

```tmux
# Ctrl + right-click on any pane, or prefix + g
bind-key -n C-MouseDown3Pane display-popup -E -w 30% -h 30% tmux-tui
bind-key g                   display-popup -E -w 30% -h 30% tmux-tui
```

### macOS (Homebrew)

```sh
brew tap lambdasistemi/tap
brew install tmux-tui
```

### Linux

Grab a single-file artifact from the
[releases page](https://github.com/lambdasistemi/tmux-tui/releases/latest)
(AppImage / DEB / RPM / static-musl tarball, x86_64 and aarch64). Asset names
carry the version, e.g. for v0.1.0 on x86_64:

```sh
curl -L https://github.com/lambdasistemi/tmux-tui/releases/download/v0.1.0/tmux-tui-0.1.0-x86_64-linux.AppImage -o tmux-tui
chmod +x ./tmux-tui
```

To install for every user, download the DEB or the RPM for your machine and
install it:

```sh
sudo dpkg -i tmux-tui-0.1.0-x86_64-linux.deb                # Debian, Ubuntu
sudo rpm -U --nosignature tmux-tui-0.1.0-x86_64-linux.rpm   # Fedora
```

Only root can change what these packages install. An earlier package is
replaced by installing the new one over it.

### From source (Nix)

```sh
nix build github:lambdasistemi/tmux-tui     # ./result/bin/tmux-tui
# or, from a clone:
nix develop -c cargo build --release        # ./target/release/tmux-tui
```

### NixOS / Home Manager (flake)

The flake exposes a `default` package, an overlay, and modules. Add it as an
input:

```nix
inputs.tmux-tui.url = "github:lambdasistemi/tmux-tui";
```

**Home Manager** — installs the binary and (opt-in) wires the popup keybindings
into your tmux config:

```nix
imports = [ inputs.tmux-tui.homeManagerModules.default ];

programs.tmux-tui = {
  enable = true;
  keybindings = true;   # off by default; needs programs.tmux.enable = true
  # bindKey = "g"; mouse = true; size = "30%";   # defaults
};
```

**NixOS** — system-wide binary only (tmux config is per-user, so wire keybindings
with Home Manager above or your own `programs.tmux.extraConfig`):

```nix
imports = [ inputs.tmux-tui.nixosModules.default ];
programs.tmux-tui.enable = true;
```

> Windows isn't a target: tmux is POSIX-only and doesn't run on native Windows.
> Under WSL, use the Linux build.

## Development

`nix flake check` is the single gate — the same command passes locally and in
CI (clippy, rustfmt, nextest, cargo-deny, rustdoc), with no environment drift.

```sh
just            # = just ci = nix flake check
just build      # build the CLI
just test       # cargo-nextest
just clippy     # clippy -D warnings
just fmt        # format in place
```

## License

[Apache-2.0](LICENSE).
