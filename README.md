# ByteOasis: Code to Escape

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/badge/Hackathon-HackRush_2nd_Place_Overall_Winner-blue?style=for-the-badge&labelColor=1a1a1a" alt="HackRush 2nd Place Winner">
    <img src="https://img.shields.io/badge/Engine-Unreal_Engine_5.6-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white&labelColor=1a1a1a" alt="Unreal Engine 5.6">
    <img src="https://img.shields.io/badge/Genre-3D_Survival_&_Puzzle_Adventure-orange?style=for-the-badge&labelColor=1a1a1a" alt="3D Survival & Puzzle">
    <a href="https://karthikveeranala.github.io/portfolio/">
      <img src="https://img.shields.io/badge/Portfolio-Interactive_Site-0066A1?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=1a1a1a" alt="Portfolio">
    </a>
  </p>

  <img src="Media/Art/final.png" width="95%" alt="ByteOasis Title Banner" style="border-radius: 8px; border: 1px solid #333;" />

  <p align="center">
    <br>
    <a href="Media/Videos/byte_oasis_gameplay.mp4">
      <strong>[Watch Gameplay Video: Media/Videos/byte_oasis_gameplay.mp4]</strong>
    </a>
    &bull;
    <a href="https://karthikveeranala.github.io/portfolio/demo-reel/">
      <strong>[Watch on Portfolio Demo Reel]</strong>
    </a>
  </p>
</div>

---

## Overview

**ByteOasis: Code to Escape** is a 3D third-person survival puzzle adventure developed during the 48-hour **HackRush** game hackathon, winning **2nd Place Overall**.

The player assumes the role of a stranded programmer whose aircraft has crash-landed on an isolated island. To survive and secure escape, the player must navigate the rugged island terrain, recover operational hardware components, interface with terminal workstations to solve logical code puzzles, and route electrical relays to restore facility power.

---

## Gameplay Video

A full high-definition gameplay demonstration is included directly in this repository:

- Local File: [Media/Videos/byte_oasis_gameplay.mp4](Media/Videos/byte_oasis_gameplay.mp4)
- Live Portfolio Reel: [karthikveeranala.github.io/portfolio/demo-reel/](https://karthikveeranala.github.io/portfolio/demo-reel/)

---

## Core Systems & Engineering

### 1. Terminal Emulation & Puzzle Validation
- **Interactive Workstations**: In-game terminal screens implemented with custom UI widgets and collision trace interactions.
- **Input & State Logic**: Players inspect variable states, decipher logical sequences, and submit code inputs to trigger environmental gates, bridge extensions, and emergency beacons.

### 2. Environmental Interaction & Relays
- **Relay Flow**: Hierarchical power-routing mechanics requiring players to energize junction boxes in a predetermined sequence.
- **Physical Feedback**: Visual status indicators (emissive materials transitioning from dormant red to active cyan) and synchronized audio hums confirm circuit completion.

### 3. Third-Person Locomotion
- **Character Controller**: Custom third-person character implementation utilizing animation blend spaces for directional jogging, sprinting, crouching, and environmental mantle checks.
- **Trace Interaction Pipeline**: Line-trace detection queries interactive objects within a forward cone, prioritizing terminal interfaces and survival resource crates.

### 4. Audio Atmosphere
- **Spatial Ambience**: Layered 3D positional audio featuring custom night ambience, coastal wave attenuation, wind velocity dampening, and metallic resonance inside technical bunkers.

---

## Screenshot Gallery

| Terminal Puzzle & Crash Site | Interior Facility & Workstation |
| :---: | :---: |
| <img src="Media/Screenshots/action_captures/byte_oasis_frame_01_00m06s.jpg" width="100%" alt="Crash Site Exploration" /> | <img src="Media/Screenshots/action_captures/byte_oasis_frame_02_00m13s.jpg" width="100%" alt="Facility Interior" /> |

| Environmental Relays & Traversal | Terminal Code Interface |
| :---: | :---: |
| <img src="Media/Screenshots/action_captures/byte_oasis_frame_03_00m21s.jpg" width="100%" alt="Relay Routing" /> | <img src="Media/Screenshots/action_captures/byte_oasis_frame_04_00m30s.jpg" width="100%" alt="Terminal UI" /> |

<div align="center">
  <img src="Media/Screenshots/action_captures/byte_oasis_frame_05_00m37s.jpg" width="80%" alt="Power Activation State" />
</div>

---

## Controls

| Action | Primary Input | Description |
| :--- | :--- | :--- |
| Move | W / A / S / D | Directional character locomotion |
| Camera / Aim | Mouse | Free third-person orbital camera |
| Sprint | Left Shift | Increased traversal velocity |
| Jump | Space | Vertical jump across gaps |
| Interact | E | Open terminal workstation / Trigger switch |
| Close UI / Pause | Esc / Tab | Exit terminal window / Open pause menu |

---

## Repository Structure

```
ByteOasis/
├── Config/                  # DefaultEngine, DefaultGame, DefaultInput configuration files
├── Content/                 # Blueprints, Maps, Materials, Meshes, and Audio
├── Media/
│   ├── Art/                 # Promotional title cards and banners
│   ├── Audio/               # Atmospheric ambience and sound effects
│   ├── Screenshots/         # High-resolution gameplay captures
│   └── Videos/              # Full gameplay demonstration video (MP4)
├── .gitignore               # Unreal Engine cache & build exclusions
├── ByteOasis.uproject       # Unreal Engine project descriptor (UE 5.6)
└── README.md                # Project documentation and engineering overview
```

---

## Getting Started

### Prerequisites
- **Unreal Engine 5.6** (or compatible 5.x build)
- **Windows 10 / 11 (64-bit)**
- **DirectX 11 / 12 compatible GPU**

### Opening the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/KarthikVeeranala/ByteOasis.git
   cd ByteOasis
   ```
2. Double-click `ByteOasis.uproject` to open the project in Unreal Editor.
3. If prompted to compile or generate project files, select **Yes**.
4. In the Content Browser, navigate to `Content/ThirdPerson/Maps` and open the main level.
5. Click **Play in Editor (PIE)** to begin the game.

---

## Developer & Accolades

- **Award**: 2nd Place Overall Winner — HackRush Game Hackathon
- **Developer**: **Karthik Veeranala** (Game Developer & Designer)
- **Portfolio**: [karthikveeranala.github.io/portfolio](https://karthikveeranala.github.io/portfolio/)
- **LinkedIn**: [linkedin.com/in/karthikveeranala](https://www.linkedin.com/in/karthikveeranala/)
- **GitHub**: [@KarthikVeeranala](https://github.com/KarthikVeeranala)

---

<div align="center">
  <sub>Copyright 2024-2026 Karthik Veeranala. Developed during HackRush.</sub>
</div>
