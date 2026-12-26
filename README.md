# Rustify Monostar

An unofficial edit of [Rustify](https://github.com/Davidonchik/rustify) 0.1.8 that brings the look of the Spicetify theme [Monostar](https://github.com/brutaltobko/monostar) (scheme "Clean") to it, plus a zoom level, resizable panels, system-wide hotkeys and a song overlay.

> **The foundation is not my work.** The app itself is [Rustify](https://github.com/Davidonchik/rustify) by Davidonchik and its contributors. I only extended it. The list below and `monostar.patch` show what is different.

![Playlist and lyrics with invented songs](preview.png)

## What I added to Rustify

- Night sky with stars, twinkles and shooting stars that react to the music
- Accents and the night sky take the color of the current cover. Settings → Appearance → Colors from the cover turns it off, a slider sets how strong the color is.
- Six color themes: Midnight, Forest, Sunset, Lavender, Cherry and Ocean
- Your own color theme: Settings → Appearance → Color theme → Own colors. Pick four colors, save them as a file and share it. Backgrounds stay dark and highlights light, so text stays readable.
- Weather in the sky: snow, rain, fog or northern lights, with a slider for the strength. At first it snows in December only.
- Songs can fade into each other over 2 to 12 seconds. It is off at first. When the next song is not loaded yet, the change is a normal one.
- A part of a song can repeat: press `A` for the start, `A` for the end and `A` to stop, or right-click the progress bar. You can choose another key in Settings → Hotkeys.
- Quiet and loud songs play equally loud. Settings → Playback → Same loudness for all songs turns it off.
- Mark several songs with `Ctrl` + click or `Shift` + click, `Ctrl` `A` takes the whole list. A bar then adds them to a playlist, the queue or your Liked Songs. In your own playlists it also moves and removes them.
- Stars and a short note for every song, in its right-click menu. They stay on your computer.
- Your own picture (JPG or PNG) behind the cards, with a slider for the blur: Settings → Appearance → Background picture
- Game mode (Windows, and Plasma 6 on Wayland): effects and Canvas videos rest while a game or video fills a screen, except while you use Rustify. Settings → Performance → Game mode turns it off.
- Statistics in Recents: your most played songs and artists of the last 7 days, 30 days or all time. They count from the first start of this version and stay on your computer.
- Your profile shows how long you listened in the last 7 days, 30 days and altogether, plus your favorite artists and songs on Spotify from all your devices.
- Spotify gives out the time from other apps only as a file. Request "Extended streaming history" in your [Spotify privacy settings](https://www.spotify.com/account/privacy/), unpack it and choose its folder in your profile. The statistics then count it too, and it stays on your computer.
- Lyrics that fill while they are sung, with a glow on the current line
- Lyrics in a panel of their own beside the page: click the pin in the lyrics, or Settings → Lyrics. They stay open while you browse.
- The player shows the album and where the song plays from, such as Liked Songs or a mix. Click one to open it.
- Versions of Discover Weekly, Release Radar and the radios, for example by genre, with buttons above the songs. "Your taste" is the usual list. Spotify remembers the choice for your account.
- Discover Weekly also has a "Rustify" button: 30 songs that Rustify picks from what you play most, without those it has already counted.
- Flat dark cards, light grey accents and smaller corner radii
- Stronger text that stays readable on the dark background
- Your Library shows everything you saved as cover tiles; folders open like folders. The arrow next to "Saved" folds the list in the sidebar away, a click on "Saved" opens the tiles.
- The [oneko](https://github.com/adryd325/oneko.js) cat on the progress bar. It runs along the bar, hops to the beat and comes to your click. Both can be turned off in the settings. A rabbit, a dog or a fox can take its place: Settings → Appearance → Animal.
- Zoom from 70 to 130 %: `Ctrl` `+`, `Ctrl` `-`, `Ctrl` `0`, or Settings → Layout → Zoom level
- Your own sidebar: Settings → Layout changes the order and hides entries you do not need, also the list of saved items.
- The photo at the top opens your profile, the gear next to it the settings, which are sorted into groups.
- Resizable panels: drag the edge of the library, the side panel or the player, in steps of 5 pixels. The size in pixels shows at the pointer, a double click brings the default back. The same sizes are in the settings below the zoom level.
- The window opens in the size it had when you closed Rustify
- A slim volume slider that shows the value in percent and snaps to even numbers and multiples of five. When there is no room for it, it slides up from the speaker button.
- A plus button in the player adds the current song to a playlist and marks the playlists that already have it
- A search field in every playlist for title, artist and album. A match you play continues with the whole playlist.
- "Duplicates" next to it shows only the songs that are in the playlist more than once
- Updates inside the app come only from this repository, so the normal Rustify does not replace this edit
- Hotkeys that work everywhere in Windows and in KDE on Linux (see below)
- An overlay with the current song on top of other windows, also on Linux with KDE (see below)
- The same look for sign-in and the Windows setup window

![Lyrics beside a playlist, and the album and the mix in the player, with invented names](preview-lyrics.png)

![Buttons for the versions of a mix, with invented songs](preview-versions.png)

![Saved items with invented names](preview-library.png)

![Settings in groups, with the order of the sidebar and one hidden entry](preview-sidebar.png)

![Accents in the color of a purple cover](preview-colors.png)

![Two color themes, rain and northern lights](preview-themes.png)

![Statistics with invented songs](preview-statistics.png)

![Profile with invented listening times](preview-profile.png)

![Two marked songs and the bar with actions](preview-marks.png)

![A picture behind the cards and its settings](preview-picture.png)

![Rabbit, dog and fox on the progress bar: sitting, running and asleep](preview-animals.png)

![Enlarged player while its edge is dragged](preview-sizes.png)

## Hotkeys and overlay (Windows)

**Settings → Hotkeys:** click the button next to an action and press a key or a combination. `Esc` cancels, the X removes it. There are hotkeys for play/pause, next, previous, volume up and down, mute, like, overlay on/off and the loop. Nothing is set at first. A key you choose does nothing else in other programs while Rustify runs. Mouse buttons cannot be used.

**Settings → Overlay:** off, short (when the song changes and after a hotkey) or always. It shows a single line, the song with cover, or the song with lyrics, in a corner of your choice or where you drag it, from 75 to 200 % in size. Clicks go through it. It cannot appear over games in exclusive full screen; use borderless window there.

## Linux

Tested with KDE Plasma 6.3 on Wayland, not on other desktops.

- **Settings → Hotkeys:** click a button and choose the keys in the system settings of KDE, which also stores them.
- **Settings → Overlay:** the same as on Windows. It also shows over programs in full screen. It needs a Wayland desktop with the layer shell protocol, which GNOME does not have.
- Canvas videos play in Now Playing when they are turned on in the settings.
- Closing the window keeps Rustify in the tray. On Wayland this needs Plasma 6; elsewhere closing quits.
- Media keys and desktop widgets also control music that plays on another device. Widgets then show its name, for example "Rustify · Phone".

## Download (Windows)

**[Download Rustify Monostar](https://github.com/L1onm4n/rustify-monostar/releases/download/v0.1.8-monostar.22/Rustify-0.1.8-monostar.22-windows-x86_64.exe)** and open the file. It installs Rustify to the same place as the normal Rustify and replaces it. After that the app updates itself.

The file is not signed, so Windows SmartScreen may show a warning. To use it without installing, rename it to `Rustify.exe` first.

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

## Build it (Linux)

Install the packages from Rustify's `LINUX.md`, then use the same commands as above. The program is then `target/release/Rustify`. A ready program for x86_64 is in the [latest release](https://github.com/L1onm4n/rustify-monostar/releases/latest) when it has a file ending in `linux-x86_64`; make it executable with `chmod +x` and start it.

## Colors only

Without building anything, `custom.css` gives the normal Rustify 0.1.8 the colors. Save it as `%LOCALAPPDATA%\rustify\custom.css` and turn on Custom CSS in the settings. Everything else in the list above needs the edit.

## Options

Edit `%LOCALAPPDATA%\rustify\custom.css`; changes apply when you save.

| Variable | Effect |
| --- | --- |
| `--stars` | Strength of the night sky, 0 to 1 |
| `--lyrics-sweep` | 1 fills the words while they are sung |
| `--oneko` | 1 shows the animal on the progress bar |
| `--panel-bg`, `--panel-radius`, `--cover-radius` | Color and corners of cards and covers |
| `--hide-play-count`, `--hide-expand-button` | 1 hides the element |

## Please note

Not affiliated with Spotify, Rustify, Spicetify or Monostar. Rustify is an unofficial client that does not use Spotify's public API. Using it may break Spotify's terms and can put your account at risk.

## Credits

- [Rustify](https://github.com/Davidonchik/rustify) by Davidonchik and contributors: the original app that this edit builds on, MIT, see `LICENSE`
- [Monostar](https://github.com/brutaltobko/monostar) by Tobko: design, colors and effect timings. The effects were rewritten in Rust for this edit.
- [oneko.js](https://github.com/adryd325/oneko.js), MIT, see `oneko-LICENSE.txt`
- [SpotiRip-Lossless](https://github.com/mcbabel/SpotiRip-Lossless): the setup file contains Rustify's PlayPlay resources from this project, unchanged, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Do not use or share the setup file commercially.
