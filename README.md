<h1 align="center">🚒 RC Fire-Fighting Truck · ESP32</h1>

<p align="center">A 4WD robot that finds a flame, aims a servo-mounted nozzle and pumps water on it.</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-robotics-orange" alt="ESP32">
  <img src="https://img.shields.io/badge/drive-4WD%20L298N-blue" alt="4WD">
  <img src="https://img.shields.io/badge/status-docs%20only-lightgrey" alt="Status">
</p>

> **Status:** design write-up only. Firmware, diagrams and photos aren't in this repo yet
> ([details](#status--known-issues)).

## Overview

- **Finds fire** with IR flame sensors and steers towards it.
- **Avoids obstacles** with ultrasonic and IR sensors on the way.
- **Extinguishes** with a DC pump, aimed by a servo.
- **Two modes:** manual remote control or autonomous.

## How it works

```mermaid
flowchart LR
    F["Flame sensors"] --> E["ESP32"]
    U["Ultrasonic + IR<br/>obstacles"] --> E
    E --> M["L298N → 4 BO motors<br/>drive"]
    E --> S["Servo<br/>aim nozzle"]
    E --> P["Pump<br/>spray"]
```

## Hardware

| Part | Role |
|---|---|
| ESP32 | Controller |
| IR flame sensors | Fire detection |
| HC-SR04 + IR sensors | Obstacles and navigation |
| L298N + 4 × BO motors, 4WD chassis | Drive |
| Micro servo + DC submersible pump | Aim and spray |
| LEDs, resistors | Status |

## Status & known issues

**What's missing from the repo:** source code, diagrams and photos (linked before but never uploaded).

**Problems found while building**
- Sunlight and room lights triggered the IR flame sensors (false positives).
- The pump needed a stable supply and overheated on long runs.
- Servo jitter made aiming imprecise.
- Driving and aiming the nozzle at the same time was hard to coordinate.
- The motors, pump and servo competed for one battery.

## Roadmap

- [ ] Upload firmware, diagrams and photos
- [ ] Separate pump/servo supply from logic
- [ ] Camera-based flame detection; Wi-Fi app control
- [ ] PID steering and battery monitoring with fail-safe stop
