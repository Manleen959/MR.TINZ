# Hardware Design, Bill of Materials & Photographic Record

## 1. Bill of Materials (Version 1 vs. Version 2)

| # | Component | Subsystem Role | V1 | V2 | Qty |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **Raspberry Pi 4 Model B** | Linux host: audio I/O, Bluetooth, internet, ElevenLabs session client, command sender | Yes | Yes | 1 |
| **2** | **ESP32 Development Board** | Real-time motion controller: hardware PWM for motors, servo, and LEDs | Yes | Yes | 1 |
| **3** | **BLDC Motors + Drivers** | Differential-drive wheel propulsion (speed & direction) | Prepared | Yes | Per drive design |
| **4** | **Tires / Wheels** | Floor traction; multi-wheel mobile chassis in V2 | Base disc | Yes | Multiple |
| **5** | **Servo Motor** | Head / neck pan rotation (50 Hz PWM) | Yes | Yes | 1 or more |
| **6** | **LEDs (Cyan Eyes & Status)** | Visual social attention cue & status indication | Display eyes | Yes | As required |
| **7** | **USB Audio Adapter (`PCM2902`)** | Adds analog microphone input & headphone/AUX output to Pi 4 | Yes | Yes | 1 |
| **8** | **Microphone (Desktop / Wireless)** | Visitor voice capture | Yes | Yes | 1 or more |
| **9** | **Bluetooth Speaker (AUX / USB / TF)** | Spoken TTS reply output | Yes | Yes | 1 |
| **10** | **3D-Printed Head / Face** | V1: black enclosure with 2 lenses; V2: sectionally printed humanoid face | Yes | Yes | 1 set |
| **11** | **Foam Board, Glue, Tape** | V1 tower body & base; V2 internal neck mounting plates | Body | Neck plates | As required |
| **12** | **Mannequin Torso + PCTE Hoodie** | Anthropomorphic form factor, cable concealment & PCTE branding | No | Yes | 1 |
| **13** | **Toggle Switch, Wiring & Power Supply** | Main power distribution & emergency cut-off | Yes | Yes | As required |

---

## 2. Reproduction Checklist (Appendix C)

1. Flash **Raspberry Pi OS** (Debian Trixie repositories) onto the Raspberry Pi 4 and update system packages; install PulseAudio volume control (`sudo apt install pavucontrol -y`).
2. Connect the **`PCM2902` USB audio adapter**; select it as default input/output in `pavucontrol`, calibrate output gain (e.g., `63%` / `-12.08 dB`), and verify playback.
3. Launch `bluetoothctl`, run `power on`, pair and connect the Bluetooth speaker (or connect via AUX cable).
4. Create the **ElevenLabs Conversational AI** agent and configure the structured prompt and 8 guardrails from [`PROMPT_SPECIFICATION.md`](PROMPT_SPECIFICATION.md).
5. Wire **ESP32** GPIO/PWM pins to the BLDC motor drivers, neck servo, and cyan eye LEDs (with series resistors per Eq. 7); validate wheel direction, speed, and servo pulse widths against [`MATHEMATICAL_MODELING.md`](MATHEMATICAL_MODELING.md).
6. Mount the 3D-printed head onto the neck servo cavity, route internal cabling cleanly through the mannequin torso and PCTE hoodie, and install the toggle power switch.
7. Execute the Section 8.4 quantitative test protocol (wake-word TPR/FPR, WER, latency, heading error, battery runtime, and visitor survey) and log results.

---

## 3. Complete Photographic Record (Appendix A)

### Version 1 — Foam-Board Tower & 3D-Printed Head

| Front View (Eyes Lit) | Tilted Servo Head | Head Enclosure Close-Up | Rear View & Base Wiring |
| :---: | :---: | :---: | :---: |
| <img src="images/v1-foam-tower.jpg" alt="V1 front view eyes lit" width="180"/> | <img src="images/v1-head-tilted.jpg" alt="V1 head tilted on servo" width="180"/> | <img src="images/v1-head-closeup.jpg" alt="V1 head enclosure lens closeup" width="160"/> | <img src="images/v1-rear-wiring.jpg" alt="V1 rear view and base wiring" width="160"/> |

### Version 2 — Sectionally Printed Humanoid Face, Mannequin Torso & Campus Demo

| V2 Head, Servo Neck & Cyan LEDs | V2 Torso & Multi-Wheel Base | V2 Dressed in PCTE Hoodie | Campus Corridor Demo |
| :---: | :---: | :---: | :---: |
| <img src="images/v2-head-servo-leds.jpg" alt="V2 head servo neck and cyan LED eyes" width="180"/> | <img src="images/v2-torso-wheeled-base.jpg" alt="V2 torso on wheeled base" width="180"/> | <img src="images/v2-pcte-hoodie.jpg" alt="V2 dressed in PCTE hoodie" width="160"/> | <img src="images/v2-campus-demo.jpg" alt="V2 demonstrated on PCTE campus" width="180"/> |

### Electronics & Software Bring-Up

| Raspberry Pi 4 Model B | Desktop Microphone | `PCM2902` USB Audio Adapter | Speaker AUX Interface |
| :---: | :---: | :---: | :---: |
| <img src="images/raspberry-pi-4.jpg" alt="Raspberry Pi 4 Model B" width="150"/> | <img src="images/desktop-microphone.jpg" alt="Desktop microphone" width="180"/> | <img src="images/usb-audio-pcm2902.jpg" alt="PCM2902 USB audio adapter" width="180"/> | <img src="images/speaker-aux.jpg" alt="Speaker ports with AUX cable" width="180"/> |
