<div align="center">

# Tonelamp

**A music player for the files you already own.**

<img src="docs/images/player.png" width="460" alt="The Tonelamp player: track title and clock, an amber dial with a red needle, a small spectrum and the playback buttons">

</div>

I wanted an app that plays my music. No subscription, no account, no feed telling me what to listen to next. Tonelamp opens the files on your disk and plays them.

The amber strip is the seek bar. It's drawn like the dial of an old hi-fi receiver, with the length of the track printed along it in minutes. Drag the red needle and you're there.

> [!NOTE]
> Tonelamp is young. I build it on a Mac, and nobody has tried it on Windows yet. The app doesn't build on Linux so far. There are no downloads, so for now you compile it yourself.

## The panels come off

The player is small on purpose. The playlist, library, equalizer and visualizer are separate panels you switch on when you need them. They dock around the player, or you can pull one out by its title bar and it becomes a window of its own. Old desktop players used to let you do this and I missed it.

<img src="docs/images/all-panels.png" alt="The player with the playlist, library, equalizer and visualizer panels docked around it">

## What it does

- Plays FLAC, ALAC, WAV, AIFF and CAF, plus MP3, AAC (M4A) and Ogg Vorbis. 24-bit files are decoded at full depth.
- Has a ten-band equalizer with a preamp, a limiter and a light that tells you when you've pushed it too far. You can save your own presets.
- Draws a spectrum or an oscilloscope from the sound after the equalizer, so you can see what your sliders are doing.
- Reads the library XML that iTunes and Apple's Music app export, or scans a folder.
- Keeps playlists as M3U, M3U8 or PLS. Clear one by accident and undo brings it back.
- Shows album art from the file, and follows your system's light or dark mode.

It can't play Opus or WavPack yet. It also refuses copy-protected files, including Apple Music downloads, and says why. Gapless playback and crossfade aren't done. If your sound device runs at a different rate than the file, the conversion is still a basic one that I want to replace.

## Your files stay yours

Tonelamp doesn't go online. It has no telemetry, accounts or update checks. It never moves, renames or edits your music. The only things it writes are its own settings and the playlists you save.

## Build it

You need a current stable [Rust](https://rustup.rs) (I use 1.100).

```sh
cargo run --release -p tonelamp-app
```

To open a file straight away:

```sh
cargo run --release -p tonelamp-app -- song.flac
```

On macOS the settings are in `~/Library/Application Support/tonelamp`. On Windows they go to `%APPDATA%\tonelamp`. Set `TONELAMP_CONFIG_DIR` if you'd rather keep them somewhere else.

## Keys

| Key | What happens |
|---|---|
| Space | Play or pause |
| X, C, V | Play, pause, stop |
| Z, B | Previous, next |
| Left, Right | Jump 5 seconds |
| Up, Down | Volume |
| S, R | Shuffle, repeat |
| Enter | Play the selected track |
| Delete | Remove it from the playlist |
| Alt + Up, Alt + Down | Move it in the playlist |
| Cmd/Ctrl + O | Open files |
| Cmd/Ctrl + Z | Undo a playlist change |

## Inside

There are three Rust crates. `crates/core` does the decoding, the equalizer and the playback, `crates/library` reads your music collection, and `crates/app` is the window, made with [egui](https://github.com/emilk/egui). [Symphonia](https://github.com/pdeljanov/Symphonia) does the decoding and [cpal](https://github.com/RustAudio/cpal) talks to the sound device.

The full feature list, including what hasn't been tested by hand, is in [docs/features.md](docs/features.md). If you want to help, start with [CONTRIBUTING.md](CONTRIBUTING.md). Someone with a Windows machine and ten spare minutes would be very useful.

## Licence

MIT or Apache 2.0, whichever suits you: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE). The crates and fonts it uses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
