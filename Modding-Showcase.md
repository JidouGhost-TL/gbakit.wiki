# `gbakit` Modding Showcase (Live `libmgba.so.0.10` Write-Back Proof)

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Text & Fonts](Text-and-Fonts)** · **[Interactive Modding Showcase ↗](https://jidoughost-tl.github.io/gbakit/modding-showcase.html)**

Every non-destructive ROM write-back pipeline in `gbakit` — **`gbakit gfx replace`**, **`gbakit audio replace`**, and **`gbakit text replace`** — is verified end-to-end by modifying unmodified retail GBA ROMs and booting them in headless **`libmgba.so.0.10`**. Each pipeline supports both **capacity-checked in-place replacement** (preserving original offsets with zero pointer changes) and **automatic `0xFF` free-space relocation** with full 32-bit AGB ROM bus (`0x08000000`) pointer patching.

---

## 1. Visual Write-Back Proofs (`gbakit gfx replace` & `gbakit text replace`)

All **4 graphics write-back proofs** (`BPRE`, `BPEE`, `AWRE`, `BMXE`) and the **VWF dialogue text replacement proof** (`BPRE`) boot cleanly with zero crashes, zero corruption, and verified framebuffer pixel diffs in `libmgba.so.0.10`:

| Pipeline & Title | Mode & Offsets | Compression / Size | Frame & Pixel Diff | Before | After |
| --- | --- | --- | --- | :---: | :---: |
| **`gbakit gfx replace`**<br>[Pokemon FireRed Version](Pokemon-FireRed-Version-BPRE) (`BPRE`)<br>_Title screen Pokemon + FireRed logo (BG0 8bpp LZ77 tileset)_ | **In-place**<br>`0xEAB8C4`<br>+1,267 B slack | `lz77-vram` · 8bpp<br>256 tiles (5,590 B / 6,857 B cap) | Frame `540`<br>**19.75%** (7,585 px) | ![BPRE Before](images/modding/bpre_before.png) | ![BPRE After](images/modding/bpre_after.png) |
| **`gbakit gfx replace`**<br>[Pokemon Emerald Version](Pokemon-Emerald-Version) (`BPEE`)<br>_Title screen Pokemon logo (BG2 8bpp LZ77 tileset)_ | **In-place**<br>`0xDDE690`<br>+837 B slack | `lz77-vram` · 8bpp<br>256 tiles (5,052 B / 5,889 B cap) | Frame `720`<br>**14.45%** (5,547 px) | ![BPEE Before](images/modding/bpee_before.png) | ![BPEE After](images/modding/bpee_after.png) |
| **`gbakit gfx replace`**<br>[Advance Wars](Advance-Wars) (`AWRE`)<br>_Title screen Advance Wars logo & Press Start sprites (OBJ 4bpp LZ77 tileset)_ | **Relocated**<br>`0x1374A8` → `0x3F7B80`<br>1 ptr patched | `lz77-vram` · 4bpp<br>506 tiles (8,025 B / 5,879 B cap) | Frame `420`<br>**34.57%** (13,274 px) | ![AWRE Before](images/modding/awre_before.png) | ![AWRE After](images/modding/awre_after.png) |
| **`gbakit gfx replace`**<br>[Metroid: Zero Mission](Metroid-Zero-Mission-BMXE-2) (`BMXE`)<br>_Samus Data helmet & A/B/C slot icons (OBJ 4bpp LZ77 tileset, 2 ROM pointers)_ | **Relocated**<br>`0x45C0F4` → `0x760D38`<br>2 ptrs patched | `lz77-vram` · 4bpp<br>640 tiles (10,957 B / 6,885 B cap) | Frame `480`<br>**1.54%** (593 px) | ![BMXE Before](images/modding/bmxe_before.png) | ![BMXE After](images/modding/bmxe_after.png) |
| **`gbakit text replace`**<br>[Pokemon FireRed Version](Pokemon-FireRed-Version-BPRE) (`BPRE`)<br>_Controls intro VWF dialogue string_ | **Relocated**<br>`0x1C582D` → `0x456734`<br>1 ptr patched | Table `pokemon-gen3-en`<br>72 B → 99 B | Frame `840`<br>**5.21%** (2,002 px) | ![BPRE Text Before](images/modding/bpre_text_before.png) | ![BPRE Text After](images/modding/bpre_text_after.png) |

---

## 2. Live DirectSound Audio Write-Back Proof (`gbakit audio replace`)

Verified in `libmgba.so.0.10` over **600 live emulated frames** on *Pokémon FireRed* (`BPRE`, M4A `WaveData` at `0x4A741C`), replacing an instrument sample with an 880 Hz sine wave both **in-place** and **relocated with 23 voicegroup pointers patched**, then re-extracting the written PCM and diffing live DirectSound stereo mixer output:

| Title & Code | Mode | Offsets & Patched Pointers | Codec & Size | Target vs Re-Extracted Freq | Live DirectSound (600f) Stereo PCM Diff |
| --- | --- | --- | --- | ---: | ---: |
| [Pokemon FireRed Version](Pokemon-FireRed-Version-BPRE) (`BPRE`) | `in_place` | `0x4A741C` (in-place) | `pcm8` / `m4a_wavedata` · 3,361 B (3,344 smp @ 13,379 Hz) | `876.2 Hz` vs `880.0 Hz` | **56.28%** (369,996 / 657,416 smp, max `|12,144|`) |
| [Pokemon FireRed Version](Pokemon-FireRed-Version-BPRE) (`BPRE`) | `relocated` | `0x4A741C` → `0x71A29C` (**23 ptrs**) | `pcm8` / `m4a_wavedata` · 6,706 B (6,689 smp @ 13,379 Hz) | `878.1 Hz` vs `880.0 Hz` | **48.39%** (318,132 / 657,416 smp, max `|12,144|`) |

---

## 3. Copy-Pasteable CLI Workflows

### Graphics Tileset Replacement (`gbakit gfx replace`)
```sh
# In-place 8bpp LZ77 tileset replacement (e.g. Pokemon FireRed BG0 title logo @ 0xEAB8C4):
gbakit gfx replace firered.gba --offset 0xEAB8C4 --image custom_logo.png \
  --bpp 8 --palette-offset 0xEAD4F4 -o firered_mod.gba --json

# Relocated 4bpp LZ77 tileset replacement with automatic 32-bit ROM pointer patching
# (e.g. Advance Wars OBJ logo @ 0x1374A8 -> 0x3F7B80, or Metroid: Zero Mission @ 0x45C0F4 -> 0x760D38):
gbakit gfx replace advance_wars.gba --offset 0x1374A8 --image custom_aw_logo.png \
  --bpp 4 --allow-relocate -o advance_wars_mod.gba --json
```

### DirectSound Audio Sample Replacement (`gbakit audio replace`)
```sh
# In-place M4A WaveData PCM8 replacement (e.g. Pokemon FireRed @ 0x4A741C):
gbakit audio replace firered.gba --offset 0x4A741C --wav tone_880hz.wav \
  --codec pcm8 -o firered_audio_inplace.gba --json

# Relocated M4A WaveData replacement when the new sample exceeds original capacity
# (automatically patches all 23 voicegroup ROM pointers in BPRE):
gbakit audio replace firered.gba --offset 0x4A741C --wav long_tone_880hz.wav \
  --codec pcm8 --allow-relocate -o firered_audio_reloc.gba --json
```

### VWF / Charmap Text Replacement (`gbakit text replace`)
```sh
# Relocate a longer string encoded with pokemon-gen3-en into 0xFF free space
# and automatically patch its 32-bit ROM pointer (e.g. BPRE @ 0x1C582D -> 0x456734):
gbakit text replace firered.gba --offset 0x1C582D --table pokemon-gen3-en \
  --text "Modded with gbakit!\nPress A to continue." --allow-relocate -o firered_text_mod.gba --json
```

*Updated 2026-11-24 21:43 UTC*
