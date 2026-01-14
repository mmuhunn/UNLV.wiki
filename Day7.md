# 2026-01-14 I2S Microphone & Audio Analysis Pipeline

## 1. Hardware Setup

### Sensor
- **I2S Digital Microphone (INMP441 family)**
- Raspberry Pi Zero 2 W

### Wiring

| INMP441 Pin | Raspberry Pi |
|--------------|---------------|
| VDD | 3.3V |
| GND | GND |
| SD (DOUT) | GPIO21 (I2S DIN) |
| WS (LRCLK) | GPIO19 |
| SCK (BCLK) | GPIO18 |
| **L/R** | **GND (Left channel fixed)** |

Note: The L/R pin must be tied to either GND or VDD. Leaving it floating may cause unstable or silent capture.

---

## 2. Kernel Driver Configuration (Raspberry Pi OS Bookworm)

Edit `/boot/firmware/config.txt`:

```txt
dtparam=i2s=on
dtoverlay=googlevoicehat-soundcard
Reboot and verify:
```

```txt
arecord -l
Expected device:
```
```yaml
card 1: snd_rpi_googlevoicehat_soundcard
device 0: Google voiceHAT SoundCard HiFi
```
3. Recording Pipeline
Python Environment
Virtual environment: audio_proj

Libraries: PyAudio, PortAudio, ALSA

Recording Script
record.py

Output files:

rec_key_<timestamp>_raw.wav

rec_key_<timestamp>_lp.wav (Low-pass)

rec_key_<timestamp>_bp.wav (Band-pass)

rec_key_<timestamp>_hp.wav (High-pass)

Filter Meaning
File	Frequency Content
raw	Full-band signal
lp	Low-frequency (vibration, structure resonance)
bp	Mid-band (speech, claps, knocks)
hp	High-frequency (metallic impact, friction noise)

4. Automatic Audio Analysis
analyze_audio.py
Functions:

Total duration

Silence ratio (via Hilbert envelope)

Transient event count (clap/snap/knock-like impulses)

Example output:

```yaml
Duration: 10.31s
Silence ratio (approx): 82.46%
Sharp transients (clap/snap/knock-like): 9
```
5. Visualization
visualize_audio.py
Generates analysis.png with:

Waveform (time–amplitude)

FFT Spectrum (global frequency distribution)

Spectrogram (time–frequency energy map)

Usage:

Clear vertical broadband stripes correspond to short impact events (claps, knocks).

Band-pass filtering isolates human-scale acoustic events.

Note: On headless/SSH systems, plt.show() may cause OOM termination. Saving figures only is recommended.

6. System Architecture
I2S Microphone
      ↓
ALSA (googlevoicehat driver)
      ↓
record.py (recording + band separation)
      ↓
analyze_audio.py (quantitative event analysis)
      ↓
visualize_audio.py (waveform / FFT / spectrogram)

7. Validation
Five hand claps produced five clear broadband transients in the spectrogram.

Band-pass signal emphasizes impulse-like acoustic events.


<img width="1784" height="1181" alt="analysis" src="https://github.com/user-attachments/assets/06d49906-c440-4a28-af66-52eefc564cdf" />
