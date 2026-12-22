<div align="center">

<!-- Animated Custom VLSI × Quantum Hero Banner -->
<img src="./assets/vlsi-quantum-hero.svg" alt="Sharavana Kumar — VLSI and Quantum Computing Animated Hero Banner" width="100%" />

<br />

<!-- Animated Typing Tagline -->
<a href="https://github.com/sharavana864">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=780&lines=EE-VLSI+Undergraduate+%40+RIT+Chennai;Semiconductor+Intern+%40+Scanda+Nexus+(IQPT);Verilog+RTL+%26+Synopsys+ASIC+Synthesis;Quantum+Communications+Simulation+%26+QEC+Hardware" alt="Animated Typing Tagline" />
</a>

<br />

<!-- Profile Badges -->
<p align="center">
  <a href="https://github.com/sharavana864?tab=repositories"><img src="https://img.shields.io/badge/GitHub-sharavana864-0F172A?style=for-the-badge&logo=github&logoColor=38BDF8" alt="GitHub sharavana864" /></a>
  <img src="https://img.shields.io/badge/Location-Chennai%2C%20India-111827?style=for-the-badge&logo=googlemaps&logoColor=FBBF24" alt="Chennai, India" />
  <img src="https://komarev.com/ghpvc/?username=sharavana864&label=PROFILE+VIEWS&color=00F0FF&style=for-the-badge" alt="Profile Views" />
</p>

</div>

<img src="./assets/quantum-vlsi-divider.svg" alt="Animated signal trace divider" width="100%" />

## About Me

```verilog
module engineer_profile (
  input  wire clk,
  input  wire rst_n,
  output wire ready
);

  // Identity & Affiliations
  // Name       : Sharavana Kumar (@sharavana864)
  // Education  : B.E. EE-VLSI (Minor in Quantum Technologies), RIT Chennai
  // Lab        : RIT Quantum Lab
  // Internship : Semiconductor Intern @ Scanda Nexus (IQPT Architecture)
  // Community  : IEI Student Chapter Organizing Committee, RIT EE-VLSI

  // Core Focus
  // [VLSI]     : Verilog RTL, Synopsys ASIC Flow (VCS / Verdi / Fusion Compiler), 3D IC Routing
  // [QUANTUM]  : QKD Protocol Simulation, Surface-Code Error Decoders, QTRNG, PQC
  // [EDGE AI]  : Low-latency hardware & edge semiconductor inspection

  assign ready = clk & rst_n;

endmodule
```

- **Semiconductor & VLSI:** Designing and verifying digital RTL in Verilog, running Synopsys ASIC synthesis and physical flows, and tackling 3D IC routing benchmarks.
- **Quantum Technologies:** Working on Integrated Quantum Photonic Transceiver (IQPT) co-design at Scanda Nexus, hardware surface-code syndrome decoders, and QKD protocol simulation at the RIT Quantum Lab.
- **Open To:** VLSI and semiconductor internships focused on deep technical exposure and innovation.

<img src="./assets/quantum-vlsi-divider.svg" alt="Animated signal trace divider" width="100%" />

## VLSI-to-Quantum Architecture Stack

<div align="center">
  <img src="./assets/tech-architecture-map.svg" alt="VLSI to Quantum Engineering Pipeline" width="100%" />
</div>

<br />

| Domain | Technologies & Tooling |
| :--- | :--- |
| **VLSI & EDA** | ![Verilog](https://img.shields.io/badge/Verilog-1E293B?style=flat-square&logo=amd&logoColor=FBBF24) ![Synopsys VCS](https://img.shields.io/badge/Synopsys_VCS-1E293B?style=flat-square&logoColor=A855F7) ![Synopsys Verdi](https://img.shields.io/badge/Synopsys_Verdi-1E293B?style=flat-square&logoColor=38BDF8) ![Fusion Compiler](https://img.shields.io/badge/Fusion_Compiler-1E293B?style=flat-square&logoColor=10B981) ![Microwind](https://img.shields.io/badge/Microwind-0F172A?style=flat-square&logoColor=F59E0B) ![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white) |
| **Quantum Computing** | ![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white) ![QKD Simulation](https://img.shields.io/badge/QKD_Simulation-0F172A?style=flat-square&logoColor=00F0FF) ![Surface-Code QEC](https://img.shields.io/badge/Surface--Code_QEC-0F172A?style=flat-square&logoColor=38BDF8) ![PQC & CBOM](https://img.shields.io/badge/PQC_%26_CBOM-0F172A?style=flat-square&logoColor=A855F7) |
| **Languages & Environment** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Ubuntu Linux](https://img.shields.io/badge/Ubuntu_Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) ![Eclipse IDE](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=flat-square&logo=eclipseide&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

<img src="./assets/quantum-vlsi-divider.svg" alt="Animated signal trace divider" width="100%" />

## Featured Engineering & Research Work

| Project | Domain | Highlights |
| :--- | :--- | :--- |
| **Surface-Code Syndrome Decoder** | VLSI / Quantum Error Correction | Low-latency Verilog decoder (`surface_decoder_axis` / `surface_decoder_uf_grid`) synthesized via Synopsys ASIC flow — **13-cycle (65 ns @ 200 MHz)** latency and **134.40** total cell area. |
| **Q-LAB** | Quantum Communications | Web-based QKD research simulator covering BB84, B92, E91, SARG04, and Six-State protocols, optical channel physics, decoy states, CASCADE reconciliation, Toeplitz privacy amplification, finite-key bounds, and an interactive 3D Bloch sphere. |
| **EDA 3D IC Routing Challenge** | Electronic Design Automation | Contribution (`submit-sharavana864` on `partcleda/eda-3d-routing-challenge`) passing all 44 benchmark cases across intro, hard, scale, congested, and design suites. |
| **DIRV-QTRNG** | Hardware Security / VLSID 2027 | Quantum shot-noise and ring-oscillator phase-jitter True Random Number Generator with real-time NIST SP 800-90B health attestation targeting C-DAC ARIES v3.0 (THEJAS32 RISC-V SoC). |
| **OptiTrace (ECDAT)** | Post-Quantum Cryptography | Enterprise Cryptographic Discovery & Analysis framework for cryptographic inventory, HNDL quantum risk scoring, CBOM generation, and PQC migration roadmaps. |

<img src="./assets/quantum-vlsi-divider.svg" alt="Animated signal trace divider" width="100%" />

## GitHub Telemetry, Activity Graphs & Contribution Map

<div align="center">

<!-- Stats & Top Languages Side-by-Side -->
<p align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=sharavana864&show_icons=true&theme=tokyonight&bg_color=0D1117&title_color=38BDF8&icon_color=FBBF24&border_color=1E293B&count_private=true" alt="GitHub Stats" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sharavana864&layout=compact&theme=tokyonight&bg_color=0D1117&title_color=38BDF8&border_color=1E293B&langs_count=8" alt="Top Languages" />
</p>

<!-- Contribution Streak Card -->
<p align="center">
  <img src="https://streak-stats.demolab.com?user=sharavana864&theme=tokyonight&background=0D1117&border=1E293B&ring=00F0FF&fire=F59E0B&currStreakLabel=38BDF8" alt="GitHub Streak Stats" />
</p>

<!-- Live Contribution Activity Graph -->
<p align="center">
  <a href="https://github.com/sharavana864">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=sharavana864&theme=tokyo-night&bg_color=0D1117&color=38BDF8&line=00F0FF&point=FBBF24&area=true&area_color=10B981&hide_border=false" alt="GitHub Activity Graph" width="100%" />
  </a>
</p>

<!-- Animated Contribution Snake (Auto-updated via .github/workflows/snake.yml) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sharavana864/sharavana864/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sharavana864/sharavana864/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub Contribution Grid Snake Animation" src="https://raw.githubusercontent.com/sharavana864/sharavana864/output/github-contribution-grid-snake-dark.svg" width="100%" />
</picture>

<br />

<details>
  <summary><b>View GitHub Achievement Trophies</b></summary>
  <br />
  <a href="https://github.com/ryo-ma/github-profile-trophy">
    <img src="https://github-profile-trophy.vercel.app/?username=sharavana864&theme=tokyonight&no-frame=true&no-bg=true&margin-w=10&column=6" alt="GitHub Trophies" />
  </a>
</details>

</div>

<br />

<!-- Sleek Wave Footer -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B14,50:0F172A,100:1E293B&height=110&section=footer&text=Crafted+in+Silicon+%26+Superposition&fontSize=18&fontColor=38BDF8&fontAlignY=72" width="100%" alt="Profile Footer Wave" />
</div>
