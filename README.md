# Instant Offset

**Instant Offset** is a Max for Live (M4L) audio effect for Ableton Live 12 that shifts Arrangement clips earlier (negative offset) or later with **0 samples of plugin latency (zero PDC)**.

![Instant Offset Max for Live Demo](assets/instant_offset_m4l_hero.gif)

**[Download Free Lite (GitHub Releases)](https://github.com/densejuice-art/instant-offset/releases/latest)** · **[Instant Offset Full ($8) on Gumroad](https://densejuice.gumroad.com/l/instant-offset)** · **[maxforlive.com Listing](https://maxforlive.com/library/device/18184/Instant%20Offset)** · **[28s Demo Video (YouTube)](https://youtu.be/t2akgtHrFU4)**

---

## Why Move Clips Instead of Using Negative Track Delay?

In Ableton Live, pulling a track earlier with **Negative Track Delay** works by forcing Plugin Delay Compensation (PDC) to delay every other track in your Set — adding global latency across the whole project. On the other hand, nudging clips back and forth by hand in Arrangement View means repeatedly selecting clips, dragging, and auditioning.

**Instant Offset** takes the direct route: instead of working around PDC, it moves the actual Arrangement clips on release.

- Pull earlier (`-`) or push later (`+`) with **0 samples of plugin latency** (`Latency: 0 samples` in Live's status bar).
- Built for **phase-aligning layered kicks and drums**, **laying back or pushing hi-hats and snares**, and **tightening stacked transients** so they don't flam.
- Single-step `Cmd+Z` / `Ctrl+Z` undo and one-click `COMMIT` to lock your new `0 ms` baseline.

---

## Free Lite vs. Full Version

### Instant Offset Lite (Free)

![Instant Offset Lite](assets/instant_offset_face_lite.png)

### Instant Offset (Full — $8, Lifetime Updates)

![Instant Offset Full](assets/instant_offset_face_full.png)

| Feature | Instant Offset Lite (Free) | Instant Offset (Full — $8) |
| :--- | :---: | :---: |
| Single audio track Arrangement clip shifting | Included | Included |
| Zero plugin latency (`0 samples` of PDC) | Included | Included |
| Range & precision (`-1000.000` to `+1000.000 ms`, `0.001 ms` / up to `1-sample` precision) | Included | Included |
| Single-step `Cmd+Z` / `Ctrl+Z` undo & `COMMIT` | Included | Included |
| Real-time reference oscilloscope with pinch-zoom & direct waveform drag | — | Included |
| Independent Stereo (`L/R`) phase alignment (`0 samples` of PDC) | — | Included |
| Mono-safe Mid/Side (`M/S`) time separation (`0 samples` of PDC) | — | Included |
| **Interval mode** (automatically splits & shifts only inside Live's Loop Brace) | — | Included |
| **MIDI tracks** (shifts Arrangement MIDI clips) | — | Included |
| **Group tracks** (moves up to 32 routed tracks together) | — | Included |
| **Individual Drum Rack pads** (shifts a single pad's MIDI notes) | — | Included |
| Built-in **Gain bar** (Clip Gain on audio / output level on MIDI, Groups, and Pads) | — | Included |
| Updates | Free | Lifetime updates |

---

## Download & Installation

**No serial keys. No online activation.**

1. Download **`Instant_Offset_Lite_1.0.0.zip`** from **[GitHub Releases](https://github.com/densejuice-art/instant-offset/releases/latest)** (or grab the Full version on **[Gumroad](https://densejuice.gumroad.com/l/instant-offset)**).
2. Unzip and copy `Instant Offset Lite.amxd` into your Ableton User Library:
   - **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/`
   - **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\`
3. Drag the device onto any audio track in Ableton Live. Keep the `.amxd` file in that folder so Live can locate it when reopening Sets.

See the included **[Instant Offset Lite User Manual (PDF)](docs/Instant_Offset_Lite_User_Manual.pdf)** for full usage notes.

---

## Requirements

- **DAW:** Ableton Live **12.4.16 or later** with **Max for Live** (Live Suite, or Live Standard with the Max for Live add-on).
- **OS:** macOS (Apple Silicon & Intel) and Windows (64-bit).
- **View:** **Arrangement View only** (Session View clips are not affected).

---

## FAQ

### Does Instant Offset really add 0 samples of PDC?
Yes. Because clip shifting moves the actual Arrangement clips rather than buffering audio in advance, Ableton Live reports `0 samples` of plugin latency — whether you pull earlier (`-`) or push later (`+`). In the Full version, independent Stereo (`L/R`) and Mid/Side (`M/S`) offsets also operate with `0 samples` of PDC.

### How is this different from Ableton's stock Align Delay or Negative Track Delay?
- **Ableton Align Delay** only adds positive delay (pushing a signal later); it cannot pull a track earlier.
- **Ableton Negative Track Delay** can pull a track earlier, but adds global PDC latency across the entire Set.
- **Instant Offset** shifts clips in both directions (earlier or later) with zero global PDC overhead.

### Does Mid/Side (M/S) time separation cause mono phase cancellation?
No. When summed to mono, the Side (`L - R`) signal cancels out completely, leaving the Mid (`L + R`) signal untouched with zero comb filtering. Independent `L/R` offset is intended for phase-aligning misaligned stereo sources rather than artificial Haas widening.

### Can I undo a clip shift in one step?
Yes. Press `Cmd+Z` (macOS) or `Ctrl+Z` (Windows) to revert a shift in a single undo step, or press `COMMIT` to lock the shifted position as the new `0 ms` baseline.

### Does it work in Session View?
No. Instant Offset operates on Arrangement View clips only; Session View clips are untouched.

### Is the source code in this repository?
No. This repository hosts the official documentation, changelog, issue tracker, and the free `Instant Offset Lite` binary release. Both Lite and Full are proprietary software by GridWave DSP (see [`LICENSE`](LICENSE)).

---

## Links & Support

- **Gumroad (Full — $8):** https://densejuice.gumroad.com/l/instant-offset
- **maxforlive.com:** https://maxforlive.com/library/device/18184/Instant%20Offset
- **Demo Video (28s):** https://youtu.be/t2akgtHrFU4
- **Bug reports & compatibility issues:** [GitHub Issues](https://github.com/densejuice-art/instant-offset/issues)
- **Email support:** contact@gridwavedsp.com

*Copyright (c) 2026 GridWave DSP. Ableton, Ableton Live, and Max for Live are trademarks of Ableton AG. Max is a trademark of Cycling '74.*
