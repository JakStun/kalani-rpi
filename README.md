# Project General Kalani – Raspberry Pi

The Raspberry Pi is responsible for controlling the physical robot, capturing audio, detecting human presence and communicating with the main server (Lucrehulk).

## Architecture

```text
Human
  │
  ▼
Microphone → Raspberry Pi → HTTP Request
                              │
                              ▼
                         Lucrehulk
                              │
                              ▼
                         HTTP Response
                              │
                              ▼
                     Raspberry Pi → Speaker
```

## Full Cycle Preview

```text
I.   Human approaches the Servitor (< 55 cm).

II.  Servitor activates after detecting movement through
     the LD2410 radar:
       - Servos move the head into the awake position.
       - LEDs execute the startup animation.
       - Microphone becomes active (not recording yet).
       - Optional greeting.

III. Human speaks the Servitor's name, activating recording.
     LEDs change to Listening Mode.

IV.  After the human finishes speaking and a short silence
     is detected, the recorded request is sent to Lucrehulk.
     LEDs change to Processing Mode.

V.   Lucrehulk processes the request and returns an answer.

VI.  Servitor speaks the response.
     LEDs change to Preaching Mode.

VII. Human leaves the Servitor.

VIII. After approximately 5 minutes without detected activity,
      the Servitor enters sleep mode:
        - Servos move the head into the sleep position.
        - LEDs jitter before shutting down.
        - Microphone is deactivated.
```

## Hardware

### Main Components

- Raspberry Pi 4 (4 GB)
- Adafruit SPH0645LM4H I2S MEMS Microphones (2×)
- PCA9685 Servo Controller
- STS3215 Serial Bus Servos
- Bus Servo Adapter A
- LD2410Cradar sensor
- 2× Adafruit 4 Ω 3 W Speakers
- 2× MAX98357A I2S Mono Amplifiers
- External power supply for servos (this part needs further revision)

For a complete component list and cost breakdown, see [Hardware Documentation](documentation/HARDWARE.md).

## LED Control

The robot's eyes use three WS2812 NeoPixel LED modules.

**Hardware:**
- 3× WS2812 round LED modules (7 LEDs each).
- GPIO10 (SPI MOSI).
- `rpi_ws281x` Python library.

**Notes:**
- GPIO10 has been tested successfully for LED control.
- GPIO18 conflicts with the I2S audio configuration and should not be used for this setup.
- SPI must be enabled in the Raspberry Pi configuration.

LEDs indicate the robot's current operating state:

| Mode | Purpose |
|---|---|
| Startup | Robot activation animation |
| Listening | Waiting for / recording human speech |
| Processing | Request is being processed |
| Preaching | Robot is speaking |
| Sleep | Shutdown animation |

## Initial Raspberry Pi Configuration

Before running `cerebrum.py`, configure the required hardware interfaces.

Open:

```bash
sudo raspi-config
```

Enable the following interfaces where available:

| Interface | Purpose |
|---|---|
| I2C | PCA9685 servo controller |
| SPI | WS2812 LED control |
| Serial Port | LD2410 radar communication |
| I2S | Microphone input |

For the serial port:
- Disable login shell over serial.
- Enable serial hardware.

On newer Raspberry Pi OS versions, I2S configuration may need to be done directly through `config.txt`. See [Microphone Configuration](documentation/MICROPHONE.md).

After changing interface settings, reboot:

```bash
sudo reboot
```

## Audio Configuration

### Microphone

The microphone uses the Google Voice HAT soundcard overlay.

The current working configuration uses:
- Device: `hw`
- Sample rate: 16,000 Hz
- Channels: 2

Audio needs to be captured in 16 kHz for voice processing (especially for wakeword logic to work).

Detailed setup instructions: [microphone_config.md](Documentation/microphone_configuration.md).

### Optional Speaker – JBL Flip 3

Start and enable Bluetooth:

```bash
sudo systemctl start bluetooth
sudo systemctl enable bluetooth
```

Open the Bluetooth control interface:

```bash
bluetoothctl
```

Execute the following commands:

```text
power on
agent on
default-agent
scan on
```

Find the JBL Flip 3 in the scan results and note its MAC address.

```text
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
exit
```

Make sure Bluetooth is enabled on the speaker itself.

Verify the audio output:

```bash
pactl list short sinks
```

Alternatively, depending on the audio system:

```bash
wpctl status
```

The default output is marked with `*` in the output listing.

Test playback:

```bash
speaker-test -c2
```

Or:

```bash
pw-play /usr/share/sounds/alsa/Front_Center.wav
```

#### Bluetooth Troubleshooting

If Bluetooth does not work, check:

```bash
sudo systemctl status bluetooth --no-pager
rfkill list
hciconfig -a
```

Try unblocking and restarting Bluetooth:

```bash
sudo rfkill unblock bluetooth
sudo systemctl restart bluetooth
```

Then retry the pairing process.

## Python Environment

**Do not install packages directly into the system Python environment using `sudo pip install --break-system-packages`.** This can break system-managed Python packages.

Use a virtual environment instead.

Create one:

```bash
python -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Whenever working on the project, activate the virtual environment first.

### PyAudio installation (possible build errors)

PyAudio depends on PortAudio. On Raspberry Pi OS, installing it through `pip` can fail if the PortAudio development libraries and compilation tools are missing.

#### 1. Install system dependencies

Run:

```bash
sudo apt update

sudo apt install -y \
    portaudio19-dev \
    python3-dev \
    build-essential
```

These packages provide:

| Package | Purpose |
|---|---|
| `portaudio19-dev` | PortAudio headers and libraries required by PyAudio |
| `python3-dev` | Python development headers required for compiling Python extensions |
| `build-essential` | Compiler and build tools |

#### 2. Install PyAudio inside the virtual environment

Activate the project's virtual environment:

```bash
source .venv/bin/activate
```

Install PyAudio:

```bash
pip install PyAudio==0.2.14
```

If a compatible prebuilt wheel is unavailable, pip should be able to build PyAudio using the system dependencies installed in the previous step.

#### 3. Verify installation

Run:

```bash
python -c "import pyaudio; print(pyaudio.__version__)"
```

Expected output:

```text
0.2.14
```

#### 4. Alternative: install the Debian package

If building through pip continues to fail, Raspberry Pi OS also provides a system package:

```bash
sudo apt install python3-pyaudio
```

**Important:** A package installed through `apt` may not be visible inside an isolated Python virtual environment. The virtual environment must be configured to access system packages, or PyAudio should be installed through pip instead.

#### Troubleshooting

If installation fails with an error mentioning `portaudio.h`, install `portaudio19-dev`.

If compilation fails because Python headers cannot be found, install `python3-dev`.

After installing the missing dependencies, retry:

```bash
pip install PyAudio==0.2.14
```

### LiveKit WakeWord model installation

The LiveKit WakeWord system requires two separate components:

1. `livekit-wakeword` — Python inference library (in requirements.txt).
2. `hey_livekit.onnx` — pretrained wakeword detection model.

Do not use the older `0.2.1` version. It uses the previous inference implementation and is incompatible with the new streaming model.

#### 1. Download the ONNX model

Create a directory for the wakeword model:

```bash
mkdir -p models/wakeword
```

Download the model directly from LiveKit's repository:

```bash
curl -L \
    https://raw.githubusercontent.com/livekit-examples/hello-wakeword/main/client/models/hey_livekit.onnx \
    -o models/wakeword/hey_livekit.onnx
```

Official repository:

https://github.com/livekit-examples/hello-wakeword

Official model download:

https://raw.githubusercontent.com/livekit-examples/hello-wakeword/main/client/models/hey_livekit.onnx

#### 3. Verify the downloaded model

Check that the file exists and is not empty:

```bash
ls -lh models/wakeword/hey_livekit.onnx
```

Optionally inspect its ONNX inputs:

```python
import onnxruntime as ort

model = ort.InferenceSession(
    "models/wakeword/hey_livekit.onnx"
)

for input_tensor in model.get_inputs():
    print(input_tensor.name, input_tensor.shape)
```

The new streaming model should expose inputs including:

- `chunk`
- `audio`
- `sub0`, `sub1`, `sub2`
- `k`, `v`, `conv`
- `ctx`, `step`

If the model only exposes the old stateless classifier inputs, it is not the correct model version.

#### 4. Load the model in Python

Use the downloaded file when initializing the detector:

```python
from livekit.wakeword import WakeWordModel

self.model = WakeWordModel(
    models=["models/wakeword/hey_livekit.onnx"]
)
```

The model expects mono audio at 16 kHz. The current microphone pipeline already provides this.

**Important:** The `main` branch download URL is mutable. For a reproducible installation, preserve the tested ONNX file in the project or pin its exact Git commit when downloading it. Do not silently replace a working model with a newer version.

## Running the Robot

With the hardware configured and the virtual environment activated:

```bash
python cerebrum.py
```

Make sure Lucrehulk (the AI server) is running and accessible from the Raspberry Pi.

## Documentation

- [Microphone Configuration](Documentation/microphone_configuration.md)

---

**Project:** General Kalani  
**Repository:** kalani-rpi  
**Tested Platform:** Raspberry Pi 4