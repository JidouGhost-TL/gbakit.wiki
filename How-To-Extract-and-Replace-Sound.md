# How to Extract, Synthesize & Replace GBA Sound

> **[← Home](Home)** · **[Audio Engines (21 Engines)](Audio-Engines)** · **[Browser Workbench Guide](Workbench-Guide)** · **[GBAKit CLI Examples](GBAKit-CLI-Examples)**

Scan GBA ROMs across **all 21 supported sound engines**, export song sequences and 16-bit WAV audio, compile playable **SoundFont 2 (`.sf2`)** banks, and replace in-ROM audio samples across 5 PCM/ADPCM codecs with optional relocation into `0xFF` free space.

> **Fastest option (no install):** Open the **[Offline Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** → **6. Audio / BGM Player** to drop any `.gba` ROM in your browser, play back discovered tracks via WebAssembly, and download `.wav` files immediately.

---

## 1. Prerequisites

- **`gbakit` CLI** (`v0.2.9+`) installed from **[GitHub Releases ↗](https://github.com/JidouGhost-TL/gbakit/releases)** or built from source (see **[Getting Started](Getting-Started)**).
- An uncompressed `.gba` ROM image.
- *(Optional)* A replacement mono `.wav` file if you plan to inject custom sound effects or voice clips in Step 5.

> **`gbakit audio` vs. `gbakit sound`:**
> - **`gbakit audio`** is the high-level **21-engine** pipeline: auto-detect engines (`scan`), export sequences/WAVs (`export`), compile SoundFont 2 banks (`soundfont`), and replace ROM samples (`replace`).
> - **`gbakit sound`** provides low-level single-offset utilities: dump a raw DirectSound PCM sample at a known offset (`sound wav`) or inspect a raw M4A song header (`sound m4a`).

---

## 2. Scan a ROM's Sound Engine(s) (`gbakit audio scan`)

Detect which of the **[21 GBA sound engines](Audio-Engines)** (Nintendo M4A/Sappy, Shin'en GAX, Factor 5 MusyX, Krawall, Konami KCE, Engine Software EIRE, Logik State, Southpaw, Rareware, Torus Games, etc.) a ROM uses:

```bash
gbakit audio scan game.gba --json
```

For multi-cartridges or titles that bundle a separate sound driver for menus/minigames, pass `--all` to report every detected engine in the ROM:

```bash
gbakit audio scan multicart.gba --all --json
```

`audio scan` reports the detected engine ID, variant/revision, song table offset, and discovered song/sample counts.

---

## 3. Export Sequences & WAV Audio (`gbakit audio export`)

Export discovered sequences (such as Standard MIDI `.mid` for M4A / R&D1 Kaede / Cosmigo Sonix, or MOD/S3M for Krawall) and 16-bit PCM `.wav` files into an output directory:

```bash
# Export all discovered songs/samples
gbakit audio export game.gba -o audio-out/

# Export a single song by ID
gbakit audio export game.gba -o audio-out/ --song 1
```

---

## 4. Compile a Playable SoundFont 2 (`.sf2`) (`gbakit audio soundfont`)

Compile a GBA ROM's extracted DirectSound samples, loop points, and voicegroups directly into a standard **SoundFont 2 (`.sf2`)** instrument bank (works on M4A/Sappy and all other supported sound engines):

```bash
gbakit audio soundfont game.gba -o game.sf2 --json
```

You can load `game.sf2` directly into FluidSynth, Polyphone, MuseScore, FL Studio, or any DAW alongside exported `.mid` files to remix or re-render the soundtrack at full studio quality.

---

## 5. Replace an In-ROM Audio Sample (`gbakit audio replace`)

Replace a DirectSound sample or voice clip in a GBA ROM from a standard `.wav` file using `gbakit audio replace`:

```bash
gbakit audio replace game.gba \
  --offset 0x456780 \
  --wav custom-sfx.wav \
  --codec pcm8 \
  --rate 13379 \
  --allow-relocate \
  -o patched.gba --json
```

### Supported Codecs (`--codec`)

| Codec Value | Format Description | Typical Engines |
| --- | --- | --- |
| `pcm8` | Signed 8-bit linear PCM (default) | Nintendo M4A/Sappy, GAX v1.99d, Krawall, MusyX, most DirectSound games |
| `dpcm` | 4-bit quadratic delta PCM (2× compression) | *Pokémon* Gen 3 (`PokemonGen3` M4A variant) |
| `pcm8-unsigned` | Unsigned 8-bit linear PCM | Shin'en GAX v3.01 / v3.05 |
| `ima-adpcm` | Standard 4-bit IMA ADPCM | Studio streaming voice/SFX engines |
| `ima-adpcm-arm` | High-nibble-first ARM 4-bit IMA ADPCM | Logik State `GBAModPlay` and ARM ADPCM mixers |

### Key Options

| Flag | Description |
| --- | --- |
| `--offset <OFF>` | ROM file offset (hex `0x...` or decimal) of the target sample header/data. |
| `--wav <IN_WAV>` | Replacement WAV file (automatically resampled/converted to the target codec). |
| `--rate <HZ>` | Override playback sample rate in Hz (for example, `13379` or `16000`). |
| `--loop-start <SAMPLES>` | Set loop-start point in samples for looping instruments or BGM clips. |
| `--raw-capacity <BYTES>` | Enforce a strict in-place byte capacity when replacing headerless raw PCM. |
| `--allow-relocate` | If the encoded sample exceeds the original slot, move it into `0xFF` free space and update `0x08xxxxxx` ROM pointers automatically. |

After replacing audio, verify the AGB header checksum and export a distributable `.bps` patch:

```bash
gbakit checksum patched.gba --json
gbakit patch create game.gba patched.gba -o custom-audio.bps --format bps
```

---

## 6. Low-Level Single-Offset Utilities (`gbakit sound`)

When reverse-engineering an unmapped ROM or inspecting a specific M4A song header directly:

```bash
# Dump a raw DirectSound sample at a known ROM offset to 16-bit WAV
gbakit sound wav game.gba --offset 0x3A1200 -o sample.wav

# Inspect a raw M4A/Sappy song header and track pointers
gbakit sound m4a game.gba --song-header 0x694200
```

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| `audio scan` reports `custom` or no engine | The ROM uses a one-off custom sound driver outside the 21 supported engines (about 6.5% of retail titles) | Use `gbakit sound wav` on known DirectSound DMA sample offsets, or inspect `REG_FIFO_A`/`REG_FIFO_B` DMA writes in **[Ghidra (`ghidra-gba`)](Ghidra-GBA-Guide)**. |
| `audio replace` fails with capacity exceeded | New WAV sample is longer than the original ROM slot | Pass `--allow-relocate` (and expand the ROM first with `gbakit rom expand --next-pow2` if free space is tight), or lower `--rate`. |
| Replaced sample sounds pitched too high or too low | Sample rate mismatch between the WAV and the game's M4A/DirectSound header | Pass `--rate <HZ>` matching the original sample's native playback rate reported by `audio scan` / `sound m4a`. |

---

## Related

- **[Audio Engines (21 Engines)](Audio-Engines)** — complete engine table and links to all 21 standalone Rust synth crates
- **[Browser Workbench Guide](Workbench-Guide)** — play and export GBA music in your browser (Tab 6)
- **[GBAKit CLI Examples](GBAKit-CLI-Examples)** — real-game CLI recipes for *Pokémon*, *Golden Sun*, and more
