# Cow Out Now 🐄

A tiny terminal cow that wanders around your screen, blinks, steps, and **dances to whatever music you're playing** — all analyzed locally, with no network access and no microphone.

```
       ^__^
       (oo)\_______
       (__)\       )\/\
           ||----w |
           ||     ||
```

## Features

- Animated ASCII cow that wanders, blinks, and steps around the terminal
-  Detects **dominant pitch** and **beat tempo (BPM)** from your playback output
-  Dances when it hears music (higher tempo = faster movement)
-  Reads the currently playing track title via `playerctl` (MPRIS)
-  100% local — captures your *playback monitor*, not your microphone
-  Zero Python dependencies (standard library only)
-  Configurable audio source, or disable audio entirely

## Requirements

| Requirement | Purpose | Required? |
|---|---|---|
| Python 3.8+ | Runs the script |  Yes |
| `curses` | Terminal UI (usually bundled with Python) | Yes |
| `pw-record` (PipeWire) | Captures the playback monitor | Optional (audio) |
| `pactl` (PulseAudio / PipeWire) | Lists monitor sources | Optional (audio) |
| `playerctl` | Shows "Now playing" title | Optional |

The cow still wanders and blinks fine without any audio tooling — you'll just see *"Audio analysis disabled"* or a message explaining what's missing.

### Installing the optional pieces

```bash
# Debian / Ubuntu
sudo apt install pulseaudio-utils pipewire-bin playerctl

# Fedora
sudo dnf install pulseaudio-utils pipewire-utils playerctl

# Arch
sudo pacman -S libpulse pipewire playerctl
```

## Installation

1. Save the script as `cow-out-now.py`.
2. Make it executable:

   ```bash
   chmod +x cow-out-now.py
   ```

3. *(Optional)* Put it on your `PATH`:

   ```bash
   sudo install -m 755 cow-out-now.py /usr/local/bin/cow-out-now
   ```

## Usage

Run it **inside an interactive terminal** (it uses curses, so pipes and redirects won't work):

```bash
./cow-out-now.py
```

### Options

| Flag | Description |
|---|---|
| `--no-audio` | Disable playback audio analysis (cow just wanders and blinks) |
| `--monitor NAME` | Capture a specific playback monitor source by name |
| `--list-monitors` | List available playback monitor sources and exit |
| `--version` | Print the version and exit |
| `-h`, `--help` | Show help |

### Controls

| Key | Action |
|---|---|
| `q` / `Q` | Quit |
| `Esc` | Quit |
| `Ctrl+C` | Quit |

## Examples

```bash
# Just run it — auto-detects the first playback monitor
./cow-out-now.py

# See which monitors are available
./cow-out-now.py --list-monitors

# Target a specific sink's monitor
./cow-out-now.py --monitor alsa_output.pci-0000_00_1f.3.analog-stereo.monitor

# Run without any audio analysis
./cow-out-now.py --no-audio
```

## How it works

1. **Capture** — `pw-record` streams raw mono 16-bit audio from the chosen playback `.monitor` source into the script at 8 kHz.
2. **Pitch** — Each 2048-sample frame is analyzed with a decimated autocorrelation over ~70–850 Hz, converted to a MIDI note name (e.g. `A4`, `C#5`), and smoothed across recent frames.
3. **Tempo** — A lightweight onset detector watches for sharp loudness rises in the RMS history and averages the intervals between them to estimate BPM.
4. **Animation** — The main loop moves the cow on a timer; when a BPM is detected it switches to the dance poses and speeds up movement proportionally to the tempo. When it's quiet, the cow idles, blinks, and occasionally steps.
5. **Now playing** — `playerctl` is polled roughly twice a second to show the current artist — title in the header.

All of this happens on your machine. Nothing is uploaded, and no microphone is ever opened.

## Troubleshooting

**"Run cow-out-now inside an interactive terminal."**
The script uses `curses`, which requires a real TTY. Don't pipe it into `less`, `tee`, or redirect its output.

**"No playback monitor found; audio analysis is off"**
Make sure PipeWire or PulseAudio is running and something is playing through a sink. Run `./cow-out-now.py --list-monitors` to see what's available, and pass `--monitor <name>` if you have more than one.

**"Audio needs pactl and pw-record; movement still works"**
Install `pulseaudio-utils` and `pipewire-bin` (see [Requirements](#requirements)).

**The cow doesn't dance, but the "Now playing" title shows up**
Some music (e.g. very quiet passages, spoken word, ambient) won't trigger the pitch/onset thresholds. Try a louder, beat-driven track. The thresholds are intentionally conservative to avoid false positives.

**No "Now playing" line**
`playerctl` isn't installed or your player doesn't expose MPRIS metadata. The cow still reacts to audio.

**The cow is cut off / "Enlarge the terminal to see the whole cow."**
Make the terminal at least ~10 columns × 9 rows. The sprite is 5 lines tall and around 25 columns wide.

**Colors look wrong**
The cow is yellow on your terminal's default background. If your terminal can't do colors, it falls back to bold white text automatically.

## Notes & limitations

- The pitch and tempo estimators are intentionally simple (autocorrelation + RMS onsets), not a full beat-tracking library. They're good enough for "make the cow groove," not for music analysis.
- Only the **first** playing MPRIS player is shown in the "Now playing" line.
- The audio thread is a daemon and stops cleanly on exit, but if `pw-record` hangs, it's force-killed after 1 second.
- Tested on Linux with PipeWire. It should work with PulseAudio too (both expose `.monitor` sources via `pactl`). macOS and Windows are not supported — the audio capture uses `pw-record`.

## License

do whatever you want with it 
