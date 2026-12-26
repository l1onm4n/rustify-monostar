# Rustify Monostar

An unofficial edit of [Rustify](https://github.com/Davidonchik/rustify) 0.2.1 that brings the look of the Spicetify theme [Monostar](https://github.com/brutaltobko/monostar) (scheme "Clean") to it, plus a song overlay, statistics, your own sidebar and more. Everything new in Rustify 0.2.1 is in it too, such as the Spotify look, the theme gallery, downloads and mixes.

> **The foundation is not my work.** The app itself is [Rustify](https://github.com/Davidonchik/rustify) by Davidonchik and its contributors. I only extended it. The list below and `monostar.patch` show what is different.

![Playlist and lyrics with invented songs](preview.png)

The pictures on this page are from versions based on 0.1.8. Some details look different now.

## What I added to Rustify

Most of it is under Settings → Monostar. The night sky, the animal and the colors belong to the Liquid Glass look.

- Night sky with stars, twinkles and shooting stars that react to the music
- Accents and the night sky take the color of the current cover. Settings → Monostar → Colors from the cover turns it off, a slider sets how strong the color is.
- Six color themes: Midnight, Forest, Sunset, Lavender, Cherry and Ocean
- Your own color theme: Settings → Monostar → Color theme → Own colors, with four colors to pick. They can be saved as a file and opened again.
- The key `A` repeats a part of a song: press it at the start, at the end, and once more to stop.
- A plus in the player adds the song to a playlist
- Weather in the sky: snow, rain, fog or northern lights, with a slider for the strength. At first it snows in December only.
- Songs can fade into each other over 2 to 12 seconds. It is off at first. When the next song is not loaded yet, the change is a normal one.
- Quiet and loud songs play equally loud. Settings → Monostar → Same loudness for all songs turns it off.
- Mark several songs with `Ctrl` + click or `Shift` + click and add them to a playlist, the queue or Liked Songs, move them or remove them together. Once one is marked, `Ctrl` + `A` marks all songs of the list.
- Stars and a short note for every song, in its right-click menu. They stay on your computer.
- Your own picture (JPG or PNG) behind the cards, with a slider for the blur: Settings → Monostar → Background picture
- Game mode (Windows): effects rest while a game fills the screen. Settings → Monostar → Rest while a game runs turns it off.
- Statistics in Recents: your most played songs and artists of the last 7 days, 30 days or all time. They count from the first start of this version and stay on your computer.
- Your profile shows how long you listened in the last 7 days, 30 days and altogether, plus your favorite artists and songs on Spotify from all your devices.
- Spotify gives out the time from other apps only as a file. Request "Extended streaming history" in your [Spotify privacy settings](https://www.spotify.com/account/privacy/), unpack it and choose its folder in your profile. The statistics then count it too, and it stays on your computer.
- Lyrics beside the page stay open while you browse.
- The player shows the album and where the song plays from, such as Liked Songs or a mix. Click one to open it.
- Versions of Discover Weekly, Release Radar and the radios, for example by genre, with buttons above the songs. "Your taste" is the usual list. Spotify remembers the choice for your account.
- Discover Weekly also has a "Rustify" button: 30 songs that Rustify picks from what you play most, without those it has already counted.
- Flat dark cards, light grey accents and smaller corner radii
- Stronger text that stays readable on the dark background
- The [oneko](https://github.com/adryd325/oneko.js) cat on the progress bar. It runs along the bar, hops to the beat and comes to your click. Both can be turned off in the settings. A rabbit, a dog or a fox can take its place: Settings → Monostar → Animal.
- Your own sidebar: Settings → Sidebar changes the order and hides entries you do not need, also the list of saved items.
- A gear at the top opens the settings.
- The height of the player: drag its upper edge, or use Settings → Player height
- The window opens in the size it had when you closed Rustify
- "Add to playlist" in the menu of a song marks the playlists that already have it
- A search field in every playlist for title, artist and album. A match you play continues with the whole playlist.
- "Duplicates" next to it shows only the songs that are in the playlist more than once
- Updates inside the app come only from this repository, so the normal Rustify does not replace this edit
- Hotkeys for like and for the overlay, beside those of Rustify that work in other windows
- An overlay with the current song on top of other windows, also on Linux with KDE (see below)

![Lyrics beside a playlist, and the album and the mix in the player, with invented names](preview-lyrics.png)

![Buttons for the versions of a mix, with invented songs](preview-versions.png)

![Saved items with invented names](preview-library.png)

![Accents in the color of a purple cover](preview-colors.png)

![Two color themes, rain and northern lights](preview-themes.png)

![Statistics with invented songs](preview-statistics.png)

![Profile with invented listening times](preview-profile.png)

![Two marked songs and the bar with actions](preview-marks.png)

![A picture behind the cards and its settings](preview-picture.png)

![Rabbit, dog and fox on the progress bar: sitting, running and asleep](preview-animals.png)

## Hotkeys and overlay

**Hotkeys:** the keyboard shortcuts in the settings have a part for other windows: play/pause, next, previous, 5 seconds back and ahead, volume, mute, like and overlay on/off. Turn it on there first. Hotkeys from versions up to 22 have to be set again.

**Settings → Overlay:** off, short (when the song changes and after a hotkey) or always. It shows a single line, the song with cover, or the song with lyrics, in a corner of your choice or where you drag it, from 75 to 200 % in size. Clicks go through it. It cannot appear over games in exclusive full screen; use borderless window there.

## Linux

Version 24 has not been tested on Linux. The overlay needs a Wayland desktop with the layer shell protocol, such as KDE Plasma; GNOME does not have it. The latest ready program is in [version 19](https://github.com/L1onm4n/rustify-monostar/releases/tag/v0.1.8-monostar.19).

## Download (Windows)

**[Download Rustify Monostar](https://github.com/L1onm4n/rustify-monostar/releases/download/v0.2.1-monostar.24/Rustify-0.2.1-monostar.24-windows-x86_64.exe)** and open the file. It installs Rustify to the same place as the normal Rustify and replaces it. After that the app updates itself.

The file is not signed, so Windows SmartScreen may show a warning. To use it without installing, rename it to `Rustify.exe` first.

## Build it (Windows)

The repository itself holds only the changes, not the Rustify source. You need [Git](https://git-scm.com), [Rust](https://rustup.rs) and the Visual Studio C++ build tools.

```powershell
git clone https://github.com/L1onm4n/rustify-monostar
git clone --branch v0.2.1 https://github.com/Davidonchik/rustify
cd rustify
git apply --whitespace=nowarn ../rustify-monostar/monostar.patch
cargo build --locked --release -p rustify
```

The program is then `target/release/Rustify.exe`. `scripts/package-windows.ps1` turns it into a setup file in `dist/windows`.

## Build it (Linux)

Install the packages from Rustify's `LINUX.md`, then use the same commands as above. The program is then `target/release/Rustify`.

## Colors only

Without building anything, `custom.css` gives the normal Rustify 0.2.1 the colors. Save it as `%LOCALAPPDATA%\rustify\custom.css` and turn on Custom CSS in the settings. Everything else in the list above needs the edit.

## Options

Edit `%LOCALAPPDATA%\rustify\custom.css`; changes apply when you save.

| Variable | Effect |
| --- | --- |
| `--stars` | Strength of the night sky, 0 to 1 |
| `--oneko` | 1 shows the animal on the progress bar |
| `--panel-bg`, `--radius`, `--cover-radius` | Color and corners of cards and covers |
| `--hide-play-count` | 1 hides how often a song was played |

## Please note

Not affiliated with Spotify, Rustify, Spicetify or Monostar. Rustify is an unofficial client that does not use Spotify's public API. Using it may break Spotify's terms and can put your account at risk.

## Credits

- [Rustify](https://github.com/Davidonchik/rustify) by Davidonchik and contributors: the original app that this edit builds on, MIT, see `LICENSE`
- [Monostar](https://github.com/brutaltobko/monostar) by Tobko: design, colors and effect timings. The effects were rewritten in Rust for this edit.
- [oneko.js](https://github.com/adryd325/oneko.js), MIT, see `oneko-LICENSE.txt`
- [SpotiRip-Lossless](https://github.com/mcbabel/SpotiRip-Lossless): the setup file contains Rustify's PlayPlay resources from this project, unchanged, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Do not use or share the setup file commercially.
