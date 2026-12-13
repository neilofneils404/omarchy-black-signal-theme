# Black Signal

A true-black theme for [Omarchy](https://omarchy.org/) with oxide-red window borders, vermilion accents and deep cobalt selections.

[![Relic — a fractured Roman head wired into industrial machinery against a red sun](backgrounds/1-relic.jpg)](backgrounds/1-relic.jpg)

## Install

On a new machine, make sure Git can access this private repository. If you use the GitHub CLI, run `gh auth login` and `gh auth setup-git` once before installing.

```bash
omarchy theme install https://github.com/neilofneils404/omarchy-black-signal-theme
```

The installer applies Black Signal immediately. To switch back to it later, run `omarchy theme set "Black Signal"`.

## Wallpapers

**Relic** is the default. Press **Super + Ctrl + W** to pick a wallpaper, or run `omarchy theme bg next` to cycle through all three.

| Redline | Dead Air |
| --- | --- |
| [![A black coupe underneath a concrete expressway](backgrounds/2-redline.jpg)](backgrounds/2-redline.jpg) | [![A radio signal cutting across a mountain range](backgrounds/3-dead-air.jpg)](backgrounds/3-dead-air.jpg) |

The three wallpapers are 2560 × 1664. See [Artwork](ARTWORK.md) for the original image prompts and export details.

## Palette

| Background | Text | Accent | Selection | Focused border |
| --- | --- | --- | --- | --- |
| `#000000` | `#bcbdbb` | `#f4581a` | `#091d40` | `#b63713` |

Omarchy generates app colors from [colors.toml](colors.toml). The four `shell.*.toml` files style controls, the launcher, menus and the lock screen. Tested on Omarchy 4.6.
