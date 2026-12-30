<div align="center">

<img src="desktop/assets/sdd_logo.png" alt="Simulation Development Division (SDD), MCEME" height="110">
&nbsp;&nbsp;
<img src="desktop/assets/logo.png" alt="Military Drill Analysis System" height="110">

# DrillVision AI | Military Drill Evaluation System

**Automatic, précis-based evaluation of military foot drill, live from two cameras**

Simulation Development Division (SDD), MCEME

![Windows](https://img.shields.io/badge/platform-Windows%2011-4b5d2a)
![Python](https://img.shields.io/badge/Python-3.11%2B-4b5d2a)
![NVIDIA CUDA](https://img.shields.io/badge/GPU-NVIDIA%20CUDA-4b5d2a)
[![Licence](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[Features](#features) · [Screenshots](#screenshots) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Documentation](#documentation) · [Licence](#copyright-and-licence)

</div>

![Evaluate page: a correct Vishram passes](docs/images/evaluate_pass.png)

## Overview

The system watches one cadet with a **front and a side camera**, measures the posture in degrees and centimetres, and compares it with the drill précis (*Drill Précis, Terminal Behaviour: NH Course*). The instructor sees a clear **PASS** or **FAIL**, what to correct, and the précis paragraph behind each check. If the cameras could not see enough, the app says **DO IT AGAIN** instead of guessing.

Everything runs on one Windows computer. Pictures, voices and cadet records are evaluated and stored there.

## Features

- **Twelve drills**, judged live (see below)
- **Follows one cadet**: the cadet locks on with a hand signal, and bystanders are ignored
- **Voice commands**: call the drill by name; start and stop live, and open the 3D view or show it full screen, by voice
- **Coach**: every fault becomes a short instruction; an optional AI coach on this computer adds simple words and a practice tip
- **Self-learning**: the drill master says whether a result was right, and the app adjusts its limits by itself
- **3D view**: a lifelike 3D soldier shows the correct drill beside the live cadet
- **Records and reports**: results are saved by themselves; PDF for one drill or for the whole day, CSV export
- **English, Hindi and Hinglish**
- **Phone camera**: an Android phone can stand in for a camera

| Positions | Salutes | Marching | Turns and halt |
|---|---|---|---|
| Savdhan | Samne Salute | Tej Chaal | Dayne Mudh |
| Vishram | Dayne Salute | Dhire Chaal | Baye Mudh |
| Aaram Se | Baye Salute | | Piche Mudh |
| | | | Tham |

## Screenshots

The pictures use demo names, and the app's own 3D avatar takes the place of a cadet.

| Wrong drill: FAIL, with the reason | 3D view: correct drill and live cadet |
|---|---|
| ![Evaluate page with FAIL](docs/images/evaluate_fail.png) | ![3D view](docs/images/view3d.png) |
| **Dashboard** | **History** |
| ![Dashboard](docs/images/dashboard.png) | ![History](docs/images/history.png) |
| **In Hindi** | **Report of the day (PDF)** |
| ![Evaluate page in Hindi](docs/images/evaluate_hindi.png) | <img src="docs/images/report.png" alt="Report of the day" width="420"> |
| **Launch screen** | |
| ![Launch screen](docs/images/launch.png) | |

## Quick start

**You need:** Windows 11, Python 3.11 or newer, two cameras, and an NVIDIA graphics card (developed on an RTX 5070; RTX 50-series cards need driver 570 or newer). macOS and Linux are not supported.

1. Install [Python](https://www.python.org/downloads/) and tick *Add to PATH*.
2. Right-click `setup_windows.ps1` and choose *Run with PowerShell*. It installs everything and puts a **Drill Evaluation** shortcut on the Desktop.
3. Open the shortcut, set the front and side camera on the **Cameras** page, and add a cadet.
4. On **Evaluate**, choose the cadet, press **Start live**, and say the drill or press its button.

The first evaluation downloads the pose model, so internet is needed once. Everyday use is described in the [user guide](docs/USER_GUIDE.md).

## How it works

```mermaid
flowchart LR
    C[Front and side camera] --> P[Pose estimation<br/>RTMPose on the GPU]
    P --> L[Lock on to<br/>one cadet]
    L --> M[Measure angles<br/>and distances]
    M --> R[Compare with the<br/>précis rules]
    R --> V{PASS / FAIL /<br/>DO IT AGAIN}
    V --> S[(Records)]
    V --> D[PDF reports]
    V --> T[Coach and 3D view]
```

The verdict comes from readable rules, not from a language model: the AI coach only words the corrections. The limits of the rules start from the précis and move only within one tolerance, when the drill master's answers show that this makes fewer results wrong. Small details that cameras measure poorly give advice and do not fail a drill. Details: [architecture](docs/ARCHITECTURE.md) and [every rule](docs/RULES.md).

**Built with** Python, PySide6, RTMPose, ONNX Runtime, TensorRT, OpenCV, SQLite, Whisper, Ollama, Unity and Kotlin.

## Documentation

| Document | Contents |
|---|---|
| [User guide](docs/USER_GUIDE.md) | Every page, cameras, voice, coach, reports, shortcuts |
| [Drill rules](docs/RULES.md) | Every check, its target and its précis paragraph |
| [Camera placement](docs/camera_placement.svg) | Where to put the cameras, with distances |
| [Phone camera](docs/PHONE.md) | Android phone as a camera |
| [Architecture](docs/ARCHITECTURE.md) | Pipeline, modules, design decisions |
| [Development](docs/DEVELOPMENT.md) | Running the tests, building the 3D view, local training |
| [Recording protocol](docs/RECORDING_PROTOCOL.md) · [Model card](docs/MODEL_CARD.md) | Recording drills and training on them |

## Limitations

- **Mistakes by real cadets are little tested.** The rules were checked mostly on recordings of correct drills. The instructor's judgement comes first.
- **Not every check comes from the précis.** The salute's hand position follows standard practice, and a drill master still has to approve it and the avatar's movements.
- **Some things cameras cannot judge**, such as eyes and closed fists. They are listed for the instructor.
- **Vishram and Aaram Se look the same** to a camera, so one is accepted for the other.
- **Distances depend on the cadet's height** being entered correctly (about ±10 %).
- **One cadet at a time.** Squad mode exists in the code but is switched off.

## Privacy

Footage, cadet photos, the database and trained models stay in the local `data` folder, which git ignores. Back that folder up to keep your records.

## Copyright and licence

Developed by Mothe Navadeep Reddy, Pitta Shankumar and Komreddy Sai Shreya.

The project-owned code is available under the [MIT License](LICENSE), based on the maintainers' authorization. Third-party software, models and assets retain their own terms; see [third-party notices](THIRD_PARTY_NOTICES.md). The SDD, MCEME and project logos remain the property of their respective owners; no trademark rights are granted.

For Windows, double-click `Setup.cmd` once, then `Start.cmd`. The launcher keeps startup errors visible.
