# Soi 63 Taper

![Soi 63 Taper preview: monospaced Latin with natural-width Thai, in all four families](docs/preview.png)

A coding font with monospaced Latin and natural-width Thai, both with stems that narrow toward their free ends.
Latin is Share Tech Mono (via the Nerd Fonts patch, "Shure Tech Mono Nerd Font Mono"), as in
[420 Taper](https://github.com/wk-j/420-taper). Thai is [OpenEkkamai](https://github.com/worachetdee/OpenEkkamai).
The name comes from Sukhumvit Soi 63, the street better known as Ekkamai.

| Family | Thai | Thai strokes |
|---|---|---|
| **Soi 63 Taper** | Loopless | OpenEkkamai's own weight, lighter than the Latin |
| **Soi 63 Taper Even** | Loopless | Thickened to sit level with the Latin, at the same widths |
| **Soi 63 Taper Looped** | Looped | OpenEkkamai Looped's own weight, lighter than the Latin |
| **Soi 63 Taper Looped Even** | Looped | Thickened as far as the loops stay open, a little lighter than the Latin |

Regular only. All include the Nerd Font icons, box drawing and Powerline separators, one cell wide and untapered.

## Install

```sh
brew install --cask wk-j/tap/font-soi63-taper
```

This installs all four families. Or download `Soi63Taper.zip` from the
[latest release](https://github.com/wk-j/soi63-taper/releases/latest).

## Thai is not monospaced

Every Latin character is one cell wide; Thai characters keep the widths they were drawn with. Columns that contain
Thai will not line up. Most terminals force every character into one cell, so wide letters such as ญ and ณ may
overlap or be clipped there.

## Build

Needs [uv](https://docs.astral.sh/uv/) (installs Python 3.11+, fontTools and skia-pathops from the script's inline metadata).

```sh
uv run build.py soi63-taper.toml
uv run build.py soi63-taper-even.toml
uv run build.py soi63-taper-looped.toml
uv run build.py soi63-taper-looped-even.toml
```

Output: one folder per family in `dist/`, such as `dist/Soi63Taper/Soi63Taper-Regular.ttf`.
Install by copying the `.ttf` files into `~/Library/Fonts`, then pick a family in your editor.

Tune the look in the `.toml` files: `taper` for Latin, `merge.taper` for Thai (`amount` 0.35 subtle, 0.5 default,
0.65 near-pointed), and `merge.stem.target` for the Thai stroke width.

## Download

GitHub Actions builds the fonts on every push to `main` and on pull requests.
Download them from the run's **Artifacts** section (`Soi63Taper`).
Push a tag such as `v1.0.0` to publish a Release with `Soi63Taper.zip` and the `.ttf` files attached:

```sh
git tag v1.0.0 && git push origin v1.0.0
```

## License

SIL Open Font License 1.1, see `OFL.txt`.

- Latin: Copyright (c) 2012, Carrois Type Design, Ralph du Carrois, with Reserved Font Name 'Share'.
  Nerd Fonts patch: Ryan L McIntyre.
- Thai: Copyright (c) 2019-2026 Worachet Deeyai, with Reserved Font Name "OpenEkkamai".

Modifications for Soi 63 Taper are released under the same license.

- The family name must not contain "Share" or "OpenEkkamai" (Reserved Font Names).
- Keep `OFL.txt` and the copyright notices with any copy of the fonts.
- The fonts may be bundled with software, but not sold on their own.

### Icons

The Nerd Font icons come from several projects and keep their own terms, listed in the
[Nerd Fonts license audit](https://github.com/ryanoasis/nerd-fonts/blob/master/license-audit.md):

| Icons | License |
|---|---|
| Codicons, Font Awesome | CC BY 4.0 |
| Devicons, Font Awesome Extension, IEC Power Symbols, Octicons, Powerline Extra Symbols, Seti-UI | MIT |
| Material Design Icons | Apache 2.0 |
| Pomicons, Weather Icons | SIL OFL 1.1 |
| Powerline Symbols | Free license |
| [Font Logos](https://github.com/lukas-w/font-logos) | The Unlicense (public domain) |

Brand logos are trademarks of their owners. Use them only to refer to the company or product they stand for.
