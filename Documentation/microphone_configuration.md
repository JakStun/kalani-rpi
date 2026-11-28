# SPH0645LM4H I²S Microphone — Raspberry Pi Setup

## 1. Hardware

### Components

- Raspberry Pi 4
- Adafruit SPH0645LM4H I²S MEMS microphone breakout (P3421D)
- Raspberry Pi OS Trixie (Debian 13)

The microphone communicates with the Raspberry Pi through I²S.

### I²S signals

| Microphone signal | Raspberry Pi signal | PIN No. |
|---|---|---|
| 3V | 3.3V | 17 |
| GND | GND | 30 |
| BCLK / SCK | I²S BCLK | 12 |
| LRCLK / WS | I²S LRCLK | 35 |
| DOUT / SD | I²S data input | 38 |
| SEL | Ground (left channel) | 30 |

Check the actual breakout pin labels before connecting it.

## 2. Target audio configuration

The objective is to capture audio directly at 16 kHz, without software resampling.

| Parameter | Value |
|---|---|
| Interface | I²S |
| Sample rate | 16,000 Hz |
| Channels | 2 |
| Sample format | S32_LE |
| Sample size | 32-bit container |
| BCLK | 1.024 MHz |
| LRCLK | 16 kHz |
| Bits per frame | 64 |
| ALSA device | `hw:3,0` |

The BCLK calculation:

`16,000 × 64 = 1,024,000 Hz`

The microphone's audio data is carried in 32-bit I²S slots. The resulting ALSA capture format is `S32_LE`.

**Why use `hw:3,0`?**

The `hw:` interface accesses the hardware device directly. Unlike `plughw:`, it does not introduce ALSA format or sample-rate conversion.

## 3. Raspberry Pi OS configuration

The Raspberry Pi uses a custom Device Tree overlay to configure the I²S soundcard.

The overlay consists of two files:

- `sph0645-16k-overlay.dts` — human-readable Device Tree source.
- `sph0645-16k.dtbo` — compiled Device Tree overlay loaded by Raspberry Pi firmware.

### 3.1 Install Device Tree Compiler

Install the compiler:

```bash
sudo apt update
sudo apt install device-tree-compiler
```

Verify the installation:

```bash
dtc --version
```

### 3.2 Create the DTS source file

Create a working directory:

```bash
mkdir -p ~/sph0645-setup
cd ~/sph0645-setup
```

Create the source file:

```bash
nano sph0645-16k-overlay.dts
```

Paste the following contents:

```dts
/dts-v1/;
/plugin/;

/ {
    compatible = "brcm,bcm2835";

    fragment@0 {
        target = <&i2s_clk_producer>;

        __overlay__ {
            status = "okay";
        };
    };

    fragment@1 {
        target-path = "/";

        __overlay__ {
            sph0645_codec: sph0645-codec {
                compatible = "dmic-codec";
                #sound-dai-cells = <0>;
                num-channels = <2>;
                status = "okay";
            };
        };
    };

    fragment@2 {
        target = <&sound>;

        __overlay__ {
            compatible = "simple-audio-card";

            simple-audio-card,name = "SPH0645";
            simple-audio-card,format = "i2s";

            simple-audio-card,bitclock-master = <&sph0645_cpu>;
            simple-audio-card,frame-master = <&sph0645_cpu>;

            status = "okay";

            sph0645_cpu: simple-audio-card,cpu {
                sound-dai = <&i2s_clk_producer>;

                dai-tdm-slot-num = <2>;
                dai-tdm-slot-width = <32>;
            };

            simple-audio-card,codec {
                sound-dai = <&sph0645_codec>;
            };
        };
    };
};
```

Save with `Ctrl + O`, press Enter, and exit with `Ctrl + X`.

### 3.3 Understanding the overlay

The overlay contains three fragments.

**Fragment 0 — Enable I²S**

```dts
fragment@0 {
    target = <&i2s_clk_producer>;

    __overlay__ {
        status = "okay";
    };
};
```

Enables the Raspberry Pi I²S clock producer.

**Fragment 1 — Define the microphone codec**

```dts
fragment@1 {
    target-path = "/";

    __overlay__ {
        sph0645_codec: sph0645-codec {
            compatible = "dmic-codec";
            #sound-dai-cells = <0>;
            num-channels = <2>;
        };
    };
};
```

Defines the digital microphone codec and exposes two audio channels.

**Fragment 2 — Define the soundcard**

```dts
fragment@2 {
    target = <&sound>;

    __overlay__ {
        compatible = "simple-audio-card";
        simple-audio-card,name = "SPH0645";
        simple-audio-card,format = "i2s";

        simple-audio-card,bitclock-master = <&sound_cpu>;
        simple-audio-card,frame-master = <&sound_cpu>;

        status = "okay";

        sound_cpu: simple-audio-card,cpu {
            sound-dai = <&i2s_clk_producer>;
            dai-tdm-slot-num = <2>;
            dai-tdm-slot-width = <32>;
        };

        simple-audio-card,codec {
            sound-dai = <&sph0645_codec>;
        };
    };
};
```

Defines the soundcard using the `simple-audio-card` driver.

The Raspberry Pi is the clock master. The configuration uses two 32-bit slots per I²S frame.

**Important:** Keep `status = "okay";` before the child nodes. DTS properties must precede subnodes within a node.

### 3.4 Compile the DTS file

From the directory containing the source file:

```bash
dtc -@ -I dts -O dtb \
    -o sph0645-16k.dtbo \
    sph0645-16k-overlay.dts
```

Explanation:

| Argument | Meaning |
|---|---|
| `-@` | Generate symbol information for overlay references |
| `-I dts` | Input format is DTS |
| `-O dtb` | Output compiled Device Tree binary |
| `-o` | Specify output filename |

After compilation, the directory should contain:

```text
sph0645-setup/
├── sph0645-16k-overlay.dts
└── sph0645-16k.dtbo
```

### 3.5 Install the compiled overlay

Copy the compiled file into the Raspberry Pi firmware overlay directory:

```bash
sudo cp sph0645-16k.dtbo \
    /boot/firmware/overlays/
```

The resulting path should be:

```text
/boot/firmware/overlays/sph0645-16k.dtbo
```

Check that it exists:

```bash
ls -l /boot/firmware/overlays/sph0645-16k.dtbo
```

### 3.6 Enable the overlay

Edit the Raspberry Pi configuration:

```bash
sudo nano /boot/firmware/config.txt
```

Add:

```ini
[all]
dtparam=i2s=on
dtoverlay=sph0645-16k
```

Make sure the overlay entry is not inside a `[pi5]` section.

Also make sure the old Google VoiceHAT overlay is disabled:

```ini
# dtoverlay=googlevoicehat-soundcard
```

Save and exit.

### 3.7 Reboot

```bash
sudo reboot
```

After reboot, the firmware should load the custom overlay and initialize the SPH0645 soundcard.

## 4. Verify the soundcard

### List ALSA capture devices

```bash
arecord -l
```

Identify the microphone's card and device number.

The working configuration used:

```text
hw:3,0
```

The device number can change if the available soundcards or their initialization order change.

### Check supported hardware parameters

```bash
arecord --dump-hw-params -D hw:3,0
```

The desired configuration is:

- 16,000 Hz
- 2 channels
- S32_LE

### Record a test WAV

```bash
arecord -D hw:3,0 -f S32_LE -r 16000 -c 2 -d 10 microphone_test.wav
```

This records ten seconds of stereo audio.

The recording command explicitly selects the hardware device and format. It does not use `plughw`.

## 5. Python setup

### Dependencies

Install the required Python packages inside the project's virtual environment if not in requirements.txt:

```bash
pip install sounddevice numpy
```

The existing project also uses other dependencies for VAD and wakeword detection, which should remain installed separately.

### Microphone initialization

The working Python configuration:

```python
SAMPLE_RATE = 16000

self.device = "hw:3,0"
self.sample_rate = 16000
self.channels = 2
self.frame_size = 960

self.stream = sd.InputStream(
    device=self.device,
    samplerate=self.sample_rate,
    channels=self.channels,
    dtype="int32",
    blocksize=self.frame_size,
    callback=self._audio_callback
)
```

### Frame duration

The callback receives 960 samples per channel.

At 16,000 samples per second:

`960 / 16000 = 0.06 seconds`

Therefore, each callback provides 60 ms of audio.

### Extracting one microphone channel

The microphone stream is configured for two channels. The current implementation uses channel 0:

```python
left = indata[:, 0]

frame = left.astype(np.int64)
```

The resulting frame contains 960 samples.

## 6. Converting microphone samples to 16-bit PCM

The microphone capture uses 32-bit samples, but the wakeword model, Silero VAD and WAV recording pipeline use 16-bit PCM.

The conversion used by the working pipeline:

```python
def process_audio_frame(frame: AudioFrame) -> AudioFrame:
    audio = frame.samples.astype(np.int64)

    audio -= int(np.mean(audio, dtype=np.int64))

    audio16 = np.clip(
        audio // 65536,
        -32768,
        32767
    ).astype(np.int16)

    return AudioFrame(
        samples=audio16,
        overflow=frame.overflow
    )
```

### Why do these operations?

1. Convert to `int64` to safely perform arithmetic on the original samples.
2. Subtract the mean to remove the DC offset.
3. Divide by 65,536 to scale the samples to the 16-bit range.
4. Clip to the valid signed 16-bit range.
5. Convert to `np.int16`.

The conversion does not resample the audio. The sample rate remains 16 kHz.
To be honest, I am not skilled that much in this part (steps generated by AI...)

### Main loop integration

The raw microphone frame should be converted once before being passed to the other components:

```python
raw_frame = await microphone.read_frame()

frame = process_audio_frame(raw_frame)

vad.process(frame)
utterance.process(frame)
```

The same processed frame is used by the wakeword detector.

## 7. Recording WAV files

The resulting audio is mono, 16-bit PCM, 16 kHz.

The WAV header must match those properties:

```python
with wave.open("recording.wav", "wb") as wav:
    wav.setnchannels(1)
    wav.setsampwidth(2)
    wav.setframerate(16000)

    wav.writeframes(audio.tobytes())
```

| Property | Value |
|---|---|
| Channels | 1 |
| Sample width | 2 bytes |
| Sample format | 16-bit PCM |
| Sample rate | 16,000 Hz |

Do not label the original 32-bit microphone samples as 16-bit PCM without converting them first.

## 8. Speech detection and recording timeout

The current recording pipeline uses:

- LiveKit WakeWord for wake phrase detection.
- Silero VAD for speech start/end detection.
- UtteranceRecorder for collecting speech and deciding when to finish recording.

The recorder is initialized with:

```python
utterance = UtteranceRecorder(silence_timeout=2.5)
```

The timeout is measured from the moment Silero VAD reports the end of speech.

This allows the user to pause briefly while thinking without immediately submitting the recording.

## 9. Final audio pipeline

```text
SPH0645LM4H microphone
        |
        | I²S
        | 16 kHz, 2 channels, S32_LE
        v
Raspberry Pi ALSA
        |
        | hw:3,0
        v
sounddevice InputStream
        |
        | Extract channel 0
        v
32-bit microphone samples
        |
        | Center + scale + convert
        v
16-bit mono PCM, 16 kHz
        |
        +----------------------+
        |                      |
        v                      v
LiveKit WakeWord          Silero VAD
        |                      |
        +----------+-----------+
                   |
                   v
           UtteranceRecorder
                   |
                   v
             Recorded WAV
                   |
                   v
             SpeechClient
                   |
                   v
             Windows server
```

## 10. Troubleshooting

### Device not found

Check the capture devices:

```bash
arecord -l
```

Check whether the overlay is loaded:

```bash
dtoverlay -l
```

Check the configuration:

```bash
grep -E 'dtparam=i2s|dtoverlay=' /boot/firmware/config.txt
```

### Incorrect sample rate or format

Inspect the hardware parameters:

```bash
arecord --dump-hw-params -D hw:3,0
```

The desired capture configuration is `S32_LE`, 16,000 Hz, 2 channels.

### Audio sounds distorted

Check the raw microphone values before conversion:

```python
print("min:", frame.samples.min())
print("max:", frame.samples.max())
print("mean:", frame.samples.mean())
```

Also inspect the resulting 16-bit samples:

```python
print("16-bit RMS:", np.sqrt(
    np.mean(frame.samples.astype(np.float64) ** 2)
))
```

### Audio capture overflows

Inspect the `overflow` flag passed to the sounddevice callback and monitor dropped frames in the microphone queue.

The callback should remain lightweight; processing should happen outside it.

---

## Configuration summary

| Setting | Working value |
|---|---|
| Microphone | Adafruit SPH0645LM4H |
| Breakout | P3421D |
| Raspberry Pi | Raspberry Pi 4 |
| OS | Raspberry Pi OS Trixie |
| DTS source | `sph0645-16k-overlay.dts` |
| Compiled overlay | `sph0645-16k.dtbo` |
| Device Tree overlay | `sph0645-16k` |
| ALSA device | `hw:3,0` |
| Sample rate | 16 kHz |
| Channels | 2 at hardware capture |
| Hardware format | S32_LE |
| Python capture format | `int32` |
| Python processing format | `int16` |
| Processing channels | Mono, channel 0 |
| Callback block size | 960 samples |
| Callback duration | 60 ms |
| WAV format | Mono, 16-bit PCM, 16 kHz |
| Wakeword | LiveKit WakeWord |
| VAD | Silero VAD |
| Recording silence timeout | 2.5 seconds |