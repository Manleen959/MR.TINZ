# Mr. Tinz — A Voice-Interactive AI Reception Robot

[![Platform](https://img.shields.io/badge/Compute-Raspberry%20Pi%204%20%2B%20ESP32-A22846?style=for-the-badge&logo=raspberry-pi&logoColor=white)](#system-architecture)
[![Conversational AI](https://img.shields.io/badge/Voice%20AI-ElevenLabs%20STT%2FLLM%2FTTS-111827?style=for-the-badge)](#software--prompt-guardrails)
[![Fabrication](https://img.shields.io/badge/Hardware-3D%20Printed%20%2B%20BLDC%20Drive-0D9488?style=for-the-badge)](#two-hardware-generations)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**Research Article:** *Mr. Tinz — A Voice-Interactive AI Reception Robot: Design, Mathematical Modelling and Evaluation of Two Hardware Generations at PCTE*  
**Author:** **Manleen Singh** · PCTE Group of Institutes, Punjab, India · November 2026  
**Keywords:** Social Robot, Reception Assistant, Conversational AI, Wake Word, Raspberry Pi 4, ESP32, ElevenLabs, Differential Drive, 3D Printing, Human-Robot Interaction

---

## Executive Summary

During admission season, prospective students and parents repeatedly ask reception staff the same questions about courses, approximate fees, placements, hostels, transport, eligibility, and campus facilities. Existing kiosks and brochures are passive, while generic voice assistants react to ambient corridor noise and hallucinate unverified answers.

**Mr. Tinz** is an end-to-end, low-cost, student-buildable AI reception robot engineered at **PCTE Group of Institutes** that:
1. **Wakes exclusively** on the wake phrase **`"Mr. Tinz"`** and stays silent otherwise.
2. **Speaks naturally** via **ElevenLabs** speech recognition, guardrail-bound language agent, and neural TTS (English by default; Hindi only on explicit request).
3. **Stays strictly grounded** in verified institutional topics, appending `"approximately"` / `"may vary"` to fee figures and referring out-of-scope queries to the admission office.
4. **Separates intelligence from real-time actuation** across a **Raspberry Pi 4** (Linux audio/wake-word/cloud session) and an **ESP32** (deterministic hardware PWM for **BLDC differential-drive wheels**, **head/neck servo**, and **cyan LED eyes**).

### Mr. Tinz at a Glance

| Metric | Value | Scope |
| :--- | :---: | :--- |
| **Hardware Generations Built** | `2` | V1 Foam-Board Tower → V2 3D-Printed Humanoid Torso |
| **Wake Phrase** | `"Mr. Tinz"` | Strict wake-word gate; silent otherwise |
| **Information Domains Covered** | `8` | Courses, fees, placements, boys/girls hostels, transport, admissions, eligibility, facilities |
| **Movement Directions** | `4` | Forward, Backward, Left, Right (+ servo head/neck turn) |
| **Prompt Guardrails** | `8` | Wake word, accuracy, scope, language, boundaries, format, consistency, ethics |
| **Languages Supported** | `2` | English (default), Hindi (on explicit request) |
| **Media Record Documented** | `17 + 3` | 17 photographs + 3 working campus/bench videos |
| **Governing Mathematical Formulas** | `11` | Audio, latency, kinematics, torque, PWM, LEDs, battery runtime & eval metrics |

---

## Two Hardware Generations

| Version 1 (Foam-Board Tower) | Version 2 (Humanoid Face & PCTE Hoodie) | Live Campus Corridor Demo (PCTE) |
| :---: | :---: | :---: |
| <img src="docs/images/v1-foam-tower.jpg" alt="Mr. Tinz Version 1 foam-board tower" width="230"/> | <img src="docs/images/v2-pcte-hoodie.jpg" alt="Mr. Tinz Version 2 humanoid face with cyan LED eyes" width="230"/> | <img src="docs/images/v2-campus-demo.jpg" alt="Mr. Tinz Version 2 demonstrated on PCTE campus with developer" width="230"/> |

### Version 1 → Version 2 Evolution & Design-Review Comparison

- **Version 1 (Foam-Board Tower):** Stacks a white foam-board body on a circular base disc with a black 3D-printed head housing dual lens displays (animated cyan eyes) on a servo hinge. Quick to prototype and recut, but prone to dents, exposed wiring, and machine-like appearance.
- **Version 2 (Humanoid Face on Mannequin Torso):** Upgrades to a sectionally 3D-printed humanoid face with glowing cyan LED eyes (deliberately stylized under a hood to avoid Mori's uncanny valley while providing clear attention cues), a servo neck cavity, a mannequin torso dressed in a **PCTE (`ESTD. 1999`)** hoodie to conceal cabling, and a driven multi-wheel **BLDC differential-drive base** with a toggle power switch.

<p align="center">
  <img src="docs/images/v1-vs-v2-radar.png" alt="Design-review ratings of Version 1 vs Version 2" width="460"/>
</p>

| Design-Review Criterion (1–5 Ordinal) | V1 | V2 | Engineering Rationale |
| :--- | :---: | :---: | :--- |
| **Human-likeness** | `2` | `5` | Machine head vs. sculpted sectional face & mannequin torso |
| **Approachability** | `3` | `5` | Hooded silhouette and cyan LED eyes feel friendly & non-uncanny |
| **Robustness** | `2` | `4` | Foam board dents easily; torso & rigid wheeled base are sturdier |
| **Cable management** | `2` | `4` | Exposed V1 wires vs. concealed routing beneath clothing |
| **Mobility** | `2` | `5` | Static V1 base disc vs. driven multi-wheel BLDC base |
| **Branding** | `1` | `5` | Unbranded foam tower vs. PCTE `"ESTD. 1999"` hoodie |
| **Ease of repair** | `5` | `3` | Foam parts are faster to recut than reprinted facial sections |
| **Demo readiness** | `2` | `5` | V2 demonstrated live in a PCTE campus corridor |

---

## System Architecture

Mr. Tinz is structured into four decoupled layers (**Perception → Cognition → Expression → Actuation**) with distinct audio and motion paths:

<p align="center">
  <img src="docs/images/four-layer-architecture.png" alt="Four-layer architecture of Mr. Tinz" width="680"/>
</p>

<p align="center">
  <img src="docs/images/system-block-diagram.png" alt="Block diagram showing audio path and motion path" width="760"/>
</p>

### Why Split Compute Between Raspberry Pi 4 and ESP32?
Linux (Raspberry Pi OS) excels at USB audio capture, Bluetooth management, networking, and Python orchestration, **but is not a real-time OS**: heavy audio or cloud I/O can introduce jitter into motor signals. Offloading PWM generation to an **ESP32** running a tight control loop guarantees stable timing for the BLDC motor drivers, neck servo, and LED eyes—the Pi only dispatches high-level commands (`forward`, `backward`, `left`, `right`, speed, head angle).

<p align="center">
  <img src="docs/images/component-mix.png" alt="Subsystem component mix bar chart" width="620"/>
</p>

---

## Functional & Non-Functional Requirements

| ID | Functional Requirement | Verification Method |
| :--- | :--- | :--- |
| **F1** | Respond only when `"Mr. Tinz"` is spoken; stay silent otherwise | Wake-word TPR / FPR (Eq. 9) |
| **F2** | Cover courses, approximate fees, placements, hostels (boys & girls), transport, admissions, eligibility & facilities | Scripted 20-question set |
| **F3** | English by default; Hindi only on explicit request | Language test |
| **F4** | Refer out-of-scope questions to the admission office | Out-of-scope prompt tests |
| **F5** | Always conclude with: *"Thank you for visiting PCTE. Please let me know if you have more questions."* | Transcript check |
| **F6** | Move forward, backward, left, right; turn head/neck | Motion trials (Eqs. 3–4) |
| **F7** | Illuminate cyan eyes as a social attention cue | Visual inspection |

**Non-Functional Requirements:** Simple language for parents (**Clarity**), zero guessed facts (**Honesty**), polite unpressured **Tone**, corridor **Robustness**, low-voltage enclosed wiring & capped speed (**Safety**), and commonly available parts (**Reproducibility**).

---

## Software, Agent Prompt & Mathematical Modelling

For complete technical specifications extracted from the paper, see the dedicated documentation modules:

- **[docs/MATHEMATICAL_MODELING.md](docs/MATHEMATICAL_MODELING.md)** — All **11 governing equations** covering PulseAudio cubic dB mapping ($L_{\text{dB}} = 60\log_{10}(v)$), 6-stage response latency ($T_{\text{total}}$), differential-drive kinematics ($v, \omega, R$), BLDC tractive torque ($\tau_{\text{motor}}$), 50 Hz servo PWM ($t_p$), LED resistor & battery runtime ($t_{\text{run}}$), and evaluation metrics (TPR/FPR, WER, SNR).
- **[docs/PROMPT_SPECIFICATION.md](docs/PROMPT_SPECIFICATION.md)** — Full ElevenLabs conversational agent configuration, interaction decision flowchart, and all **8 strict prompt guardrails**.
- **[docs/HARDWARE_AND_BOM.md](docs/HARDWARE_AND_BOM.md)** — 13-component **Bill of Materials** (V1 vs. V2), complete **17-photo Appendix A Photographic Record**, and the step-by-step **Reproduction Checklist**.

---

## Evaluation & Verification Status

### 1. Hardware & Software Bring-Up Verification Log (Evidence Recorded)

| ID | Subsystem | Verified Observation on Device | Evidence |
| :--- | :--- | :--- | :--- |
| **V1** | Platform | Raspberry Pi 4 Model B running Raspberry Pi OS (Debian Trixie repositories) | `pavucontrol` & terminal logs |
| **V2** | Audio mixer | `pavucontrol` verified at latest version (`6.1-1`); mixer UI operational | Mixer screenshot |
| **V3** | Audio devices | Output Devices lists `PCM2902 Audio Codec Analog Stereo` & `Built-in Audio Stereo` | Mixer screenshot |
| **V4** | Output level | `PCM2902` volume set to `63%` → **`-12.08 dB`** (matches Eq. 1 prediction `-12.04 dB`) | Mixer & Eq. 1 plot |
| **V5** | Bluetooth | `bluetoothctl` started, agent registered, controller powered on & inspected | Pi terminal screenshot |
| **V6** | Audio hardware | Desktop mic, `PCM2902` USB adapter, and Bluetooth/AUX speaker verified on bench | Bench photos |
| **V7** | Eye cues | V1 display-style eyes and V2 cyan LED eyes illuminated in photos & video | Prototype media |
| **V8** | Mechanics | V2 mannequin torso mounted on multi-wheel base with toggle power switch | V2 torso build |
| **V9** | Field demo | Version 2 demonstrated live in a PCTE campus corridor with handheld microphone | Campus demo & video |

| `bluetoothctl` on Raspberry Pi 4 | `pavucontrol` (`PCM2902` @ 63% = `-12.08 dB`) | Audio Bench Setup |
| :---: | :---: | :---: |
| <img src="docs/images/bluetoothctl-pi.jpg" alt="bluetoothctl terminal on Raspberry Pi 4" width="240"/> | <img src="docs/images/pavucontrol-pcm2902.jpg" alt="pavucontrol showing PCM2902 codec at 63 percent (-12.08 dB)" width="220"/> | <img src="docs/images/audio-bench-setup.jpg" alt="Raspberry Pi 4, PCM2902 USB adapter, mic and Bluetooth speaker" width="220"/> |

### 2. Quantitative Test Protocol & Targets (Pending Full Final Run)
To keep claims strictly within measured evidence, the paper distinguishes **recorded bring-up checks (`V1–V9` above)** from the **planned Section 8.4 quantitative trial matrix**:

| Metric | Formula | Planned Trials | Target | Status |
| :--- | :---: | :--- | :--- | :--- |
| **Wake-word TPR** | Eq. (9) | 25 trials with wake phrase | `>= 90%` | Protocol defined; pending full run |
| **Wake-word FPR** | Eq. (9) | 25 trials without wake phrase | `<= 5%` | Protocol defined; pending full run |
| **Word Error Rate (WER)** | Eq. (10) | 20-question script | `<= 10%` | Protocol defined; pending full run |
| **Response Latency ($T_{\text{total}}$)** | Eq. (2) | 20 trials | `< 3 s` typical | Protocol defined; pending full run |
| **Answer Correctness** | Count | 20 questions vs. fact sheet | `0` factual errors | Protocol defined; pending full run |
| **Noise Tolerance (SNR)** | Eq. (11) | Quiet / normal / busy corridor | Small accuracy drop | Protocol defined; pending full run |
| **Heading Error per Direction** | Eq. (3) | 10 trials per direction | Within `10%` | Protocol defined; pending full run |
| **Battery Run Time** | Eq. (8) | Full discharge | Full open-day session | Protocol defined; pending full run |
| **Visitor Satisfaction** | Eq. (11) | $n$ parent/student respondents | Mean `>= 4.0 / 5.0` | Protocol defined; pending full run |

---

## Limitations, Safety & Future Roadmap

### Current Limitations
- **Cloud Dependence:** STT, LLM reasoning, and neural TTS require active internet connectivity; latency fluctuates with network conditions.
- **Corridor Acoustics & Static Knowledge:** Busy corridor reverberation degrades ASR accuracy; institutional fees and dates require periodic prompt updates.
- **No Autonomous Obstacle Avoidance Yet:** Version 2 has no ultrasonic/LiDAR sensing yet and requires speed capping + reachable power switch before unattended operation.
- **Privacy Notice:** Visitor speech is processed via external cloud AI; clear corridor signage is recommended.

### Planned Next Iterations
- Ultrasonic / Time-of-Flight / LiDAR obstacle sensing + physical bumper emergency stop.
- Camera-based face tracking so the servo head turns automatically toward the active speaker.
- Directional microphone array with hardware/DSP noise suppression.
- Animated blinking, facial expressions, and lip synchronization; live database-backed admission knowledge; automatic English/Hindi detection; and battery management with a self-charging dock.

---

## Repository Structure

```text
MR.TINZ/
├── README.md                          # Project overview, architecture, hardware & evaluation
├── LICENSE                            # MIT License
├── .gitignore
└── docs/
    ├── MATHEMATICAL_MODELING.md       # 11 governing equations + worked device checks
    ├── PROMPT_SPECIFICATION.md        # ElevenLabs agent spec, 8 guardrails & flowchart
    ├── HARDWARE_AND_BOM.md            # 13-item BOM, 17-photo record & reproduction checklist
    └── images/                        # 24 extracted diagrams, plots, screenshots & photos
```

---

## References

1. C. Breazeal, *Designing Sociable Robots*, MIT Press, 2002.
2. M. A. Goodrich & A. C. Schultz, *"Human-robot interaction: a survey,"* Foundations and Trends in HCI, 1(3), 203–275, 2007.
3. M. Mori, *"The uncanny valley,"* Energy, 7(4), 33–35, 1970 (IEEE Robotics & Automation Magazine translation, 2012).
4. A. Radford et al., *"Robust speech recognition via large-scale weak supervision,"* Proc. ICML, 2023.
5. A. Vaswani et al., *"Attention is all you need,"* Advances in NeurIPS 30, 2017.
6. D. Jurafsky & J. H. Martin, *Speech and Language Processing* (3rd ed. draft), Stanford University.
7. R. Siegwart, I. R. Nourbakhsh & D. Scaramuzza, *Introduction to Autonomous Mobile Robots* (2nd ed.), MIT Press, 2011.
8. Raspberry Pi Ltd, *Raspberry Pi 4 Model B & Raspberry Pi OS Documentation*.
9. Espressif Systems, *ESP32 Technical Reference Manual*.
10. ElevenLabs, *Conversational AI & Text-to-Speech Documentation*.
