# Mr. Tinz — Voice-Interactive AI Reception Robot

[![Platform](https://img.shields.io/badge/Compute-Raspberry%20Pi%204%20%2B%20ESP32-A22846?style=for-the-badge&logo=raspberry-pi&logoColor=white)](#hardware-architecture)
[![Voice AI](https://img.shields.io/badge/Voice%20AI-ElevenLabs-111827?style=for-the-badge)](#software--guardrails)
[![Fabrication](https://img.shields.io/badge/Hardware-3D%20Printed%20%2B%20BLDC%20Drive-0D9488?style=for-the-badge)](#two-hardware-generations)

**Research Article:** *Mr. Tinz — A Voice-Interactive AI Reception Robot: Design, Mathematical Modelling and Evaluation of Two Hardware Generations at PCTE*  
**Author:** Manleen Singh · PCTE Group of Institutes, Punjab, India (November 2026)

Mr. Tinz is a low-cost, voice-interactive AI campus reception robot engineered to answer prospective student and parent inquiries (courses, approximate fees, placements, hostels, transport, admissions, eligibility, and campus facilities) while remaining strictly grounded in verified institutional facts.

---

## Hardware Generations

| Version 1 (Foam-Board Tower) | Version 2 (Humanoid Face & PCTE Hoodie) | Live Campus Demo (PCTE) |
| :---: | :---: | :---: |
| <img src="docs/images/v1-foam-tower.jpg" alt="Mr. Tinz Version 1 foam-board tower" width="230"/> | <img src="docs/images/v2-pcte-hoodie.jpg" alt="Mr. Tinz Version 2 humanoid face with cyan LED eyes" width="230"/> | <img src="docs/images/v2-campus-demo.jpg" alt="Mr. Tinz Version 2 on PCTE campus with developer" width="230"/> |

### Version 1 → Version 2 Evolution
- **Version 1:** Foam-board tower on a circular base disc with a 3D-printed black head enclosure, dual lens eye displays, and a servo hinge. Fast to prototype, but susceptible to dents, exposed wiring, and machine-like appearance.
- **Version 2:** Sectionally 3D-printed humanoid face with cyan LED eyes, foam-board neck cavity + servo mount, mannequin torso dressed in a PCTE hoodie (`ESTD. 1999`) to conceal cabling, and a driven multi-wheel **BLDC differential-drive base** with a toggle power switch.

<p align="center">
  <img src="docs/images/v1-vs-v2-radar.png" alt="Design-review comparison radar of Version 1 vs Version 2" width="460"/>
</p>

---

## Hardware Architecture

![Four-layer architecture of Mr. Tinz](docs/images/four-layer-architecture.png)

### Why Split Compute Between Raspberry Pi 4 & ESP32?
- **Raspberry Pi 4 Model B (Raspberry Pi OS, Debian Trixie):** Runs non-real-time Linux tasks—USB audio capture (`PCM2902` codec), wake-word gating (`"Mr. Tinz"`), Bluetooth speaker audio routing (`bluetoothctl`, PulseAudio/`pavucontrol`), ElevenLabs conversational AI sessions, and high-level motion command dispatch.
- **ESP32 Motion Controller:** Executes deterministic hardware PWM loops for BLDC motor drivers (`F / B / L / R` differential drive), head/neck servo angle control, and cyan LED eyes so audio/network load on the Pi never jitters motor timing.

<p align="center">
  <img src="docs/images/audio-bench-setup.jpg" alt="Complete audio bench setup with Raspberry Pi 4, PCM2902 USB adapter, microphone, and Bluetooth speaker" width="380"/>
</p>

---

## Software & Guardrails

- **Wake Phrase Gate:** Responds only when `"Mr. Tinz"` is spoken; remains silent otherwise.
- **8 Prompt Guardrails:** Enforces calm/concise voice-first answers, `"approximately"` / `"may vary"` disclaimers for fees, English default (Hindi only on explicit request), automatic referral of out-of-scope questions to the admission office, and the fixed closing line: *"Thank you for visiting PCTE. Please let me know if you have more questions."*

---

## Mathematical Modelling & Verification Status

The accompanying paper formalizes **11 governing equations** covering:
1. PulseAudio cubic volume-to-decibel mapping ($L_{\text{dB}} = 60\log_{10}(v)$, verified on-device at `63%` → `-12.08 dB` vs `-12.04 dB` predicted)
2. 6-stage end-to-end response latency ($T_{\text{total}}$)
3. Differential-drive kinematics ($v, \omega, R$), wheel linear speed ($v_w$), and BLDC motor tractive torque sizing ($\tau_{\text{motor}}$)
4. 50 Hz servo PWM pulse width ($t_p = 1000 + 1000\theta / 180\ \mu\text{s}$)
5. Eye LED series resistor sizing & battery runtime ($t_{\text{run}}$)
6. Quantitative evaluation metrics (Wake-word TPR/FPR, WER, SNR, and visitor satisfaction)

### Verified Bring-Up & Evaluation Scope
- **Verified on Hardware:** Raspberry Pi 4 Debian Trixie audio stack (`pavucontrol 6.1-1`, `PCM2902` USB codec at `-12.08 dB`), `bluetoothctl` speaker pairing, V1/V2 LED eye illumination, V2 multi-wheel torso assembly, and live campus corridor demonstration with handheld mic.
- **Not Yet Run:** The formal Section 8.4 quantitative trial matrix (25-trial wake-word TPR/FPR, 20-question WER, latency trials, heading error, full battery discharge, and parent/student survey) is defined with targets for final empirical runs, alongside planned LiDAR/ultrasonic obstacle sensing before unattended deployment.
