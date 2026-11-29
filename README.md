# sbx4-control

GTK control panel for the Creative Sound Blaster X4 (USB `041e:3278`) on Linux.

<table>
  <tr>
    <td><img src="screenshots/MainScreen.png" alt="Sound Blaster page: output, EQ curve and sliders, spectrum analyzer" width="200"></td>
    <td><img src="screenshots/Effects.png" alt="Effects page: SBX effects and the subwoofer crossover graph" width="200"></td>
    <td><img src="screenshots/RoomEQ.png" alt="Room EQ: predicted resonances, cuts and test tones" width="200"></td>
    <td><img src="screenshots/Mixer.png" alt="Mixer page: output, monitoring and recording levels" width="200"></td>
  </tr>
  <tr>
    <td align="center">Sound Blaster: EQ and analyzer</td>
    <td align="center">Effects and subwoofer</td>
    <td align="center">Room EQ</td>
    <td align="center">Mixer</td>
  </tr>
</table>

- **Sound Blaster** page: speaker/headphone output, the X4's hardware 10-band
  EQ and pre-amp, built-in presets, and your own presets
  (`~/.config/sbx4-control/presets.json`).
- **EQ curve** (Sound Blaster page): the EQ's overall response, drawn above the
  sliders and updated as you drag them.
- **Spectrum analyzer** (Sound Blaster page): 48 log-spaced bands, 25 Hz–20 kHz,
  from the X4's hardware "What U Hear" loopback read directly through ALSA.
  That keeps it out of PipeWire (so GNOME shows no microphone indicator) and
  shows the output after the X4's own EQ. While it's on screen, the X4's
  recording source is switched to What U Hear; it's restored when the analyzer
  is hidden or the app quits.
  Three styles: **Bars**; a scrolling **Spectrogram** of the last few seconds,
  where room-EQ cuts and kick drums show up; and a **Ring** with the left
  channel on the left half and the right on the right, which swells with the
  bass below the subwoofer's crossover.
- **Effects** page: approximations of Creative's SBX effects (Surround,
  Dialog+, Bass, Crystalizer, Smart Volume). The X4 doesn't do these in
  hardware; on Windows, Creative's driver runs them on the PC. Here they run
  as a PipeWire filter-chain (`pipewire -c ~/.config/sbx4-control/sbx-filter.conf`,
  started by the app) that adds a "Sound Blaster X4 (SBX)" output and makes it
  the default. Turning SBX off stops the filter and makes the X4 the default
  again. Smart Volume needs `lsp-plugins-lv2`.
- **Subwoofer** (Effects page): with the X4 on its 2.1 profile, sends the bass
  below an adjustable crossover (40–200 Hz, 4th-order Linkwitz-Riley) to the
  subwoofer output, with level, polarity, and an option to keep the bass in the
  speakers too. It runs in the same PipeWire filter, so audio has to play
  through “Sound Blaster X4 (SBX)”; with SBX switched off the filter keeps
  running for the sub with the effects bypassed. Bypassed on the headphone
  output.
  A graph shows the speaker and sub curves and their sum as you adjust it, and
  the analyzer shades the sub's range.
- **Room EQ** (Effects page): cuts the bass notes a room makes boom, without
  a measurement microphone. Enter the room's size, and it predicts the
  resonances and suggests up to three cuts. A slow bass sweep and steady test
  tones, played through the same filter as your music, let you find the notes
  that boom and tune each cut's frequency, depth and width by ear. Cuts only,
  never boosts; bypassed on the headphone output.
- **Appearance**: light, dark or follow the system, from the window menu.
- **Mixer** page: the X4's hardware volumes, input monitoring and recording
  source, through ALSA.
- **Tray icon**: output, EQ and preset, SBX and individual effects. Closing the
  window keeps the app in the tray; "Start in the tray at login" (Effects page)
  adds a login item that runs `sbx4-control --background`.

The mic effects (CrystalVoice) aren't available: like SBX, Windows does them
in the driver.

Needs PipeWire 1.0+ for effects (Ubuntu 24.04, Debian 12+). The tray needs a
StatusNotifierItem host: Ubuntu's built-in AppIndicator extension, or
`gnome-shell-extension-appindicator` on Debian.

### SBX4 Visualizer

A second app in the same package (`sbx4-visualizer`, "SBX4 Visualizer" in the
app menu): visualizations of what's playing that can go fullscreen. It listens
to the X4's What U Hear loopback when the X4 is there and free, and otherwise
to PipeWire's default output through `pw-record`.

- **Bars, Spectrogram, Ring**: the control panel's analyzer styles, full size.
- **Rhythm**: transients detected in four lanes (bass, low mids, high mids,
  treble) against a tracked beat, as a scrolling **Timeline**, a step-sequencer
  **Pulse Grid**, or a **Circular Rhythm** that goes round once a bar. Tempo is
  detected (or set by hand, or tapped); the time signature is estimated, and
  shown as an estimate with its confidence, or chosen. Optional markers for
  repeating rhythms, syncopation and suspected polyrhythms.
- **Frequency Tunnel**: rings carrying the spectrum rush outward, one on each
  beat (or bass hit when there's no steady beat).
- **Spectrum Landscape**: a 3D terrain with frequency across, level as height,
  and the last couple of seconds receding into the distance.
- **Plasma**: flowing color fields; the bass drives broad waves, the treble
  fine ripples.
- **Fractal**: a Julia set that morphs as the mids walk it around the
  Mandelbrot set's edge; the bass pushes it toward breaking apart, beats zoom
  in and flash, and the treble spins it and cycles its colors.

Double-click or F11 for fullscreen, Escape to leave; the controls can hide
themselves there. Space freezes the picture, T taps the tempo. Settings are
kept in `~/.config/sbx4-control/visualizer.json`.

## Install

### Debian and Ubuntu: APT repository (recommended)

Set it up once; after that sbx4-control installs and updates like any other
package, and shows up in GNOME Software and Discover:

```sh
sudo install -d /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/sbx4-control.asc https://scott-hiemstra.github.io/SBX4-Control/sbx4-control.asc
sudo curl -fsSLo /etc/apt/sources.list.d/sbx4-control.sources https://scott-hiemstra.github.io/SBX4-Control/sbx4-control.sources
sudo apt update
sudo apt install sbx4-control
```

### Packages

Or download a package from the
[latest release](https://github.com/scott-hiemstra/SBX4-Control/releases/latest):

| Distro                       | Package                          | Install                                   |
|------------------------------|----------------------------------|-------------------------------------------|
| Ubuntu 22.04+, Debian 12+    | `sbx4-control_*_amd64.deb`       | `sudo apt install ./sbx4-control_*.deb`   |
| Fedora 43+                   | `sbx4-control-*.x86_64.rpm`      | `sudo dnf install ./sbx4-control-*.rpm`   |
| Arch Linux                   | `sbx4-control-*.pkg.tar.zst`     | `sudo pacman -U sbx4-control-*.pkg.tar.zst` |

Each package adds a udev rule that gives the logged-in user access to the X4's
control port. If the X4 was plugged in before installing, unplug and replug it
once.

To build the packages yourself (needs Docker): `./build-deb.sh` or
`./build-rpm.sh`; they land in `target/`. For Arch, `packaging/arch/PKGBUILD`
builds from a release's source with `makepkg`.

### Releasing

Bump `version` in `Cargo.toml` and `pkgver` in `packaging/arch/PKGBUILD`,
commit, then tag and push:

```sh
git tag -a v0.4.1 -m "What's new…" && git push origin v0.4.1
```

The tag message (`-a -m`, or `-a` to write it in an editor) becomes the top of
the release notes, followed by GitHub's generated list of changes.

GitHub Actions builds all three packages and publishes the release, then
rebuilds the APT repository on GitHub Pages from every released .deb.

### APT repository

`.github/workflows/apt-repo.yml` builds the repository with
`packaging/apt/build-repo.sh` and signs it with the `APT_SIGNING_KEY`
repository secret: an ASCII-armored private key without a passphrase. GitHub
Pages must be set to deploy from GitHub Actions (Settings → Pages → Source).
The repository can also be rebuilt by hand from the Actions tab.

## Subwoofer (2.1) setup

Out of the box PipeWire gives the X4 a stereo output. For a subwoofer on the
X4's Center/Sub jack, install the 2.1 profile from `contrib/`:

```sh
mkdir -p ~/.config/alsa-card-profile/mixer/profile-sets
cp contrib/alsa-card-profile/sound-blaster-x4.conf ~/.config/alsa-card-profile/mixer/profile-sets/
```

Then the WirePlumber rule that selects it. Which file depends on the
WirePlumber version (`wireplumber --version`). 0.5 and later (Ubuntu 24.10+,
Debian 13, Fedora, Arch):

```sh
mkdir -p ~/.config/wireplumber/wireplumber.conf.d
cp contrib/wireplumber/51-sound-blaster-x4.conf ~/.config/wireplumber/wireplumber.conf.d/
systemctl --user restart wireplumber
```

0.4 (Ubuntu 24.04, Debian 12), which ignores `wireplumber.conf.d`:

```sh
mkdir -p ~/.config/wireplumber/main.lua.d
cp contrib/wireplumber/51-sound-blaster-x4.lua ~/.config/wireplumber/main.lua.d/
systemctl --user restart wireplumber
```

`pactl list cards | grep "Active Profile"` should then show
`sound-blaster-x4-21` for the X4.

Then restart sbx4-control and switch on Effects → Subwoofer.

The profile opens the X4 as six channels in its own USB order rather than
through ALSA's `surround21` device, which drops the LFE channel on the X4. Only
the front and LFE channels are used. If you use EasyEffects, set its output to
“Sound Blaster X4 (SBX)”, or it bypasses the crossover.

## Development

```sh
sudo apt install libgtk-4-dev libadwaita-1-dev libasound2-dev
cargo run
```

`probe_serial.py` is a standalone read-only protocol probe (`sudo /usr/bin/python3 -I probe_serial.py`).

## How it talks to the X4

The X4's CDC-ACM serial port (`/dev/ttyACM*`) takes binary `5a CMD LEN PAYLOAD`
frames after a challenge/response unlock (`whoareyou` → AES-256-GCM `unlock`
→ `SW_MODE1`). The unlock is the one reverse-engineered for the Katana V2X
(<https://blog.nns.ee/2026/02/20/katana-v2x-re>, key material from the `v2x`
crate). The commands are the G6 set documented in
[linuxblaster_control](https://github.com/RizeCrime/linuxblaster_control/blob/main/UsbProtocol.md):

| What            | Frame                                    |
|-----------------|------------------------------------------|
| Read feature    | `5a 11 03 01 96 <id>`                    |
| Write feature   | `5a 12 07 01 96 <id> <f32 LE>`           |
| EQ on/off       | id `09` (0.0 / 1.0)                      |
| Pre-amp         | id `0a`, dB                              |
| EQ bands        | ids `0b`–`14` (31 Hz–16 kHz), ±12 dB      |
| Read output     | `5a 2c 01 01` → `5a 2c 05 01 <code> …`   |
| Set output      | `5a 2c 05 00 <code> 00 00 00`            |
| Firmware        | `5a 09 01 02`                            |

## Contributors

- Scott Hiemstra ([@scott-hiemstra](https://github.com/scott-hiemstra)): idea,
  testing on real hardware, maintainer
- Claude (Anthropic): design and implementation

Contributions are welcome: open an issue or a pull request, and add yourself
here when you do.

## Credits

Thanks to **Creative Technology** for the Sound Blaster X4: a great-sounding
little box with a real hardware EQ, proper 7.1 outputs and a solid build.
This app exists so it can be enjoyed just as much on Linux.

Thanks also to the community work this builds on:

- [Katana V2X reverse engineering](https://blog.nns.ee/2026/02/20/katana-v2x-re)
  and the `v2x` crate, for the control-port unlock.
- [linuxblaster_control](https://github.com/RizeCrime/linuxblaster_control),
  for documenting the command set.

## License

MIT; see [LICENSE](LICENSE).

This is an independent project, not affiliated with or endorsed by Creative
Technology Ltd. Creative and Sound Blaster are trademarks of Creative
Technology Ltd.
