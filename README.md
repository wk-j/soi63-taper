# Soi 63 Taper

![Soi 63 Taper preview: monospaced Latin with natural-width Thai, in both families](docs/preview.png)

A coding font with monospaced Latin and natural-width Thai, both with stems that narrow toward their free ends.
Latin is Share Tech Mono (via the Nerd Fonts patch, "Shure Tech Mono Nerd Font Mono"), as in
[420 Taper](https://github.com/wk-j/420-taper). Thai is [OpenEkkamai](https://github.com/worachetdee/OpenEkkamai).
The name comes from Sukhumvit Soi 63, the street better known as Ekkamai.

| Family | Thai strokes |
|---|---|
| **Soi 63 Taper** | OpenEkkamai's own weight, lighter than the Latin |
| **Soi 63 Taper Even** | Thickened to sit level with the Latin, at the same widths |

Regular only. Both include the Nerd Font icons, box drawing and Powerline separators, one cell wide and untapered.

## Install

```sh
brew install --cask wk-j/tap/font-soi63-taper
```

This installs both families. Or download `Soi63Taper.zip` from the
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
```

Output: `dist/Soi63Taper/Soi63Taper-Regular.ttf` and `dist/Soi63TaperEven/Soi63TaperEven-Regular.ttf`.
Install by copying them into `~/Library/Fonts`, then pick **Soi 63 Taper** or **Soi 63 Taper Even** in your editor.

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
