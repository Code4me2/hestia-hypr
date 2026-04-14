# Hestia-OS Hyprland configuration

Modular Hyprland compositor config for Hestia-OS, wired to
`hestia-shell` (Quickshell). Each file has a single responsibility:

| File             | Purpose                                                 |
|------------------|---------------------------------------------------------|
| `hyprland.conf`  | Compositor config; sources the files below              |
| `keybinds.conf`  | Window management + shell global shortcuts              |
| `rules.conf`     | `windowrule` / `layerrule` blocks (0.54+ block syntax)  |
| `plugins.conf`   | Hyprland plugins and touch-gesture bindings             |

## Target Hyprland version

`v0.54.0` and later. Flat `windowrule = …` and `layerrule = …` syntax
and the `gestures { }` block are all unsupported in 0.54 — use block
syntax everywhere.

## Install

Symlink into `~/.config/hypr/` (these files *are* that directory in
the canonical install):

```sh
ln -s $(pwd)/hyprland.conf ~/.config/hypr/hyprland.conf
# …repeat for the other files, or just `ln -s $(pwd) ~/.config/hypr`
```

On a Hestia-OS image the post-install script owns this.

## Related

- `hestia-shell`: <https://github.com/Code4me2/hestia-shell>
- `hestia-OS` top-level spec: `~/Desktop/hestia-OS/implementation.md`
