# Mathematical Modelling & Governing Equations

This document collects the **11 governing equations** used to size, calibrate, drive, and evaluate **Mr. Tinz** across its audio, latency, locomotion, servo, power, and empirical evaluation subsystems.

---

## 1. Audio Output Level (PulseAudio Cubic Law)

PulseAudio maps the normalized volume slider fraction $v \in (0, 1]$ to acoustic level in decibels using a cubic amplitude law:

$$L_{\text{dB}} = 60 \log_{10}(v) \qquad (1)$$

- **Worked Device Verification:** On the live Raspberry Pi 4 (`pavucontrol`), the `PCM2902` USB audio codec output slider was set to `63%` ($v = 0.63$):
  $$L_{\text{dB}} = 60 \log_{10}(0.63) = -12.04\ \text{dB}$$
  This closely matches the **`-12.08 dB`** readout displayed by the mixer (difference due to UI percentage rounding).

<p align="center">
  <img src="images/audio-slider-db-curve.png" alt="Slider-to-decibel relation with measured 63 percent setting" width="560"/>
</p>

---

## 2. End-to-End Response Latency Model

The perceived visitor response delay $T_{\text{total}}$ is the sum of six sequential pipeline stages logged by start/end timestamps:

$$T_{\text{total}} = T_{\text{cap}} + T_{\text{wake}} + T_{\text{stt}} + T_{\text{llm}} + T_{\text{tts}} + T_{\text{play}} \qquad (2)$$

Where:
- $T_{\text{cap}}$: Microphone audio capture buffering
- $T_{\text{wake}}$: Wake-phrase detection gate (`"Mr. Tinz"`)
- $T_{\text{stt}}$: Cloud speech-to-text transcription
- $T_{\text{llm}}$: Guardrail-bound LLM response generation
- $T_{\text{tts}}$: Neural text-to-speech synthesis
- $T_{\text{play}}$: Bluetooth/AUX speaker playback

<p align="center">
  <img src="images/response-latency-pipeline.png" alt="Six-stage response latency pipeline" width="640"/>
</p>

---

## 3. Differential-Drive Kinematics

Given left and right wheel linear velocities $v_L$ and $v_R$ and wheel separation track width $b$:

$$v = \frac{v_R + v_L}{2}, \qquad \omega = \frac{v_R - v_L}{b}, \qquad R = \frac{b}{2} \frac{v_R + v_L}{v_R - v_L} \qquad (3)$$

- Equal velocities ($v_L = v_R$) produce straight forward/backward motion ($R \to \infty$).
- Opposite velocities ($v_L = -v_R$) produce an in-place spin ($R = 0$).
- Forward, backward, left, and right commands map directly to the sign and magnitude of $(v_L, v_R)$ on the ESP32.

<p align="center">
  <img src="images/differential-drive-icc.png" alt="Top view of differential-drive geometry with ICC" width="480"/>
</p>

---

## 4. Wheel Linear Speed & BLDC Motor Torque Sizing

For motor shaft speed $n$ (RPM) and wheel radius $r$:

$$v_w = \omega_w r = \frac{2\pi r n}{60} \qquad (4)$$

Total tractive force $F$ and required torque per driven motor $\tau_{\text{motor}}$ for robot mass $m$, target acceleration $a$, gravity $g$, rolling-resistance coefficient $C_{rr}$, number of driven motors $N$, and drivetrain efficiency $\eta$:

$$F = m(a + g C_{rr}), \qquad \tau_{\text{motor}} = \frac{F r}{N \eta} \qquad (5)$$

Sizing the BLDC motors with torque headroom above $\tau_{\text{motor}}$ ensures the heavier **Version 2** chassis (mannequin torso + hoodie + battery) remains responsive and controllable.

---

## 5. Servo Positioning (50 Hz PWM)

The head/neck hobby servo expects a $50\ \text{Hz}$ PWM signal ($T = 20\ \text{ms}$) with pulse width $t_p \in [1000, 2000]\ \mu\text{s}$ mapping linearly to head angle $\theta \in [0^\circ, 180^\circ]$:

$$t_p = 1000 + \frac{1000\,\theta}{180}\ \mu\text{s}, \qquad D = \frac{t_p}{T} \qquad (6)$$

<p align="center">
  <img src="images/servo-pwm-waveforms.png" alt="Servo PWM pulse widths for 0, 90, and 180 degrees at 50 Hz" width="540"/>
</p>

---

## 6. Eye LED Current Limiting & Battery Runtime

Series current-limiting resistor $R$ for supply voltage $V_s$, LED forward voltage drop $V_f$, and target LED current $I_f$:

$$R = \frac{V_s - V_f}{I_f} \qquad (7)$$

Electrical power $P$ and estimated operating runtime $t_{\text{run}}$ from battery capacity $C$, usable depth of discharge $\text{DoD}$, and average draw $I_{\text{avg}}$:

$$P = V I, \qquad t_{\text{run}} = \frac{C \cdot \text{DoD}}{I_{\text{avg}}} \qquad (8)$$

---

## 7. Quantitative Evaluation Metrics

### Wake-Word Confusion Matrix Metrics
Using true positives ($\text{TP}$: wake phrase accepted), false negatives ($\text{FN}$: phrase missed), false positives ($\text{FP}$: false activation), and true negatives ($\text{TN}$: correct silence):

$$\text{TPR} = \frac{\text{TP}}{\text{TP} + \text{FN}}, \qquad \text{FPR} = \frac{\text{FP}}{\text{FP} + \text{TN}}, \qquad \text{Acc} = \frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}} \qquad (9)$$

### Speech Recognition Word Error Rate (WER)
With substitutions $S$, deletions $D$, insertions $I$, and reference word count $N$:

$$\text{WER} = \frac{S + D + I}{N} \times 100\% \qquad (10)$$

### Visitor Satisfaction & Acoustic Signal-to-Noise Ratio (SNR)
Mean visitor rating $\bar{s}$ across $n$ respondents on a 1–5 scale, and corridor SNR comparing speech signal power to background noise power:

$$\bar{s} = \frac{1}{n} \sum_{i=1}^{n} s_i, \qquad \text{SNR}_{\text{dB}} = 10 \log_{10}\left(\frac{P_{\text{signal}}}{P_{\text{noise}}}\right) \qquad (11)$$
