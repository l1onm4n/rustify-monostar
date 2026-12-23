# Rustify Monostar

An unofficial edit of [Rustify](https://github.com/Davidonchik/rustify) 0.1.8 that brings the look of the Spicetify theme [Monostar](https://github.com/brutaltobko/monostar) (scheme "Clean") to it, plus a zoom level.

![Playlist and lyrics with invented songs](preview.png)

## What it adds

- Night sky with stars, twinkles and shooting stars that react to the music
- Lyrics that fill while they are sung, with a glow on the current line
- Flat dark cards, light grey accents and smaller corner radii
- The [oneko](https://github.com/adryd325/oneko.js) cat on the progress bar
- Zoom from 70 to 130 %: `Ctrl` `+`, `Ctrl` `-`, `Ctrl` `0`, or Settings → Appearance → Zoom level
- The same look for sign-in and the Windows setup window

## Download (Windows)

Get `Rustify-Monostar-0.1.8-Setup.exe` from the [latest release](https://github.com/L1onm4n/rustify-monostar/releases/latest). It is not signed, so Windows SmartScreen may show a warning. It installs to the same place as the normal Rustify and replaces it.

## Build it (Windows)

The repository itself holds only the changes, not the Rustify source. You need [Git](https://git-scm.com), [Rust](https://rustup.rs) and the Visual Studio C++ build tools.

```powershell
git clone https://github.com/L1onm4n/rustify-monostar
git clone --branch v0.1.8 https://github.com/Davidonchik/rustify
cd rustify
git apply --whitespace=nowarn ../rustify-monostar/monostar.patch
cargo build --locked --release -p rustify
```

The program is then `target/release/Rustify.exe`. `scripts/package-windows.ps1` turns it into a setup file in `dist/windows`.

An update from inside the app replaces this edit with the normal Rustify.

## Colors only

Without building anything, `custom.css` gives the normal Rustify 0.1.8 the colors. Save it as `%LOCALAPPDATA%\rustify\custom.css` and turn on Custom CSS in the settings. Stars, lyrics effect, cat and zoom need the edit.

## Options

Edit `%LOCALAPPDATA%\rustify\custom.css`; changes apply when you save.

| Variable | Effect |
| --- | --- |
| `--stars` | Strength of the night sky, 0 to 1 |
| `--lyrics-sweep` | 1 fills the words while they are sung |
| `--oneko` | 1 shows the cat |
| `--panel-bg`, `--panel-radius`, `--cover-radius` | Color and corners of cards and covers |
| `--hide-play-count`, `--hide-expand-button` | 1 hides the element |

## Please note

Not affiliated with Spotify, Rustify, Spicetify or Monostar. Rustify is an unofficial client that does not use Spotify's public API. Using it may break Spotify's terms and can put your account at risk.

## Credits

- [Rustify](https://github.com/Davidonchik/rustify), MIT, see `LICENSE`
- [Monostar](https://github.com/brutaltobko/monostar) by Tobko: design, colors and effect timings. The effects were rewritten in Rust for this edit.
- [oneko.js](https://github.com/adryd325/oneko.js), MIT, see `oneko-LICENSE.txt`
- [SpotiRip-Lossless](https://github.com/mcbabel/SpotiRip-Lossless): the setup file contains Rustify's PlayPlay resources from this project, unchanged, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Do not use or share the setup file commercially.
