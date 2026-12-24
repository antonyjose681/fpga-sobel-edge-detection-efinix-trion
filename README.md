# Real-Time Sobel Edge Detection Accelerator on Efinix Trion T20 FPGA

**Author:** Antony Jose ([github.com/antonyjose681](https://github.com/antonyjose681) · [Portfolio](https://antonyjose681.github.io))  
**Target Platform:** Vicharak Vaaman Board • Efinix Trion T20F324 FPGA (19,728 LEs) + Rockchip ARM CPU  
**Presentation Theme:** FPGA Circuit Slate & Copper Trace *(12-Slide Technical Architecture & Evaluation Case Study)*

> Custom Verilog HDL 3×3 Sobel gradient accelerator synthesized in Efinity IDE 2025.1 and deployed on the Vicharak Vaaman FPGA board — delivering ~265× lower latency than an ARM CPU in just 0.59% of FPGA logic.

---

## View Technical Presentation (12 Slides)

- **[Open 12-Slide Technical Case Study Directly in Browser (PDF)](https://github.com/antonyjose681/fpga-sobel-edge-detection-efinix-trion/blob/main/ANTONY_FPGA_Sobel_Edge_Detection_Trion_T20_Portfolio.pdf)** *(Recommended for instant recruiter & interviewer review)*
- **[Download Editable PowerPoint Presentation (PPTX)](https://github.com/antonyjose681/fpga-sobel-edge-detection-efinix-trion/raw/main/ANTONY_FPGA_Sobel_Edge_Detection_Trion_T20_Portfolio.pptx)** *(Includes timed speaking notes & technical interview Q&A on every slide)*

*Note: This repository publishes the technical case-study presentation deck only (no RTL source code or raw bitstreams are hosted here).*

---

## Key Verified Hardware & Benchmark Highlights

| Metric / Outcome | Verified Technical Scope |
|---|---|
| **38.44 µs** | FPGA Latency (~265× vs 10.19 ms CPU) |
| **0.59% FPGA** | 116 / 19,728 LEs (84 LUT, 58 FF, 0 DSP) |
| **156.94 MHz** | Verified Fmax (+3.628 ns Setup Slack) |
| **106.6 MP/s** | 4.14× Higher Throughput (26,014 FPS) |

### FPGA vs. ARM CPU Comparison (`64×64` Grayscale Benchmark)

| Metric | Efinix Trion T20 FPGA | Vicharak ARM CPU (OpenCV) | Measured Advantage |
|---|---:|---:|---:|
| **Processing Latency*** | **38.44 µs** (3,844 cycles @ 100 MHz) | 10.19 ms | **~265× Lower Latency** |
| **Throughput** | **106.6 MPixels/sec** | 25.72 MPixels/sec | **4.14× Higher** |
| **Frame Rate*** | **26,014 FPS** | 98.13 FPS | **~265× Higher** |
| **Resource Utilization** | **0.59% FPGA** (116/19,728 LEs, 0 DSP) | 16.7% ARM CPU | **99.4% Silicon Free** |
| **Static Timing ($F_{\max}$)** | **156.94 MHz** (+3.628 ns setup / +0.306 ns hold) | OS-Scheduled | Deterministic Timing |

*\*FPGA latency/FPS reflects pure on-chip computation (3,844 clock cycles for 62×62 valid interior pixels) excluding host file transfer.*

### Architectural Decision Summary
> Key Architectural Decision: Using multiplier-free shift-add Sobel kernels with L1 |Gx|+|Gy| magnitude on the Efinix Trion T20 delivers ~265× lower core latency and 4.14× higher throughput than ARM OpenCV while consuming just 0.59% of FPGA logic (0 DSPs) and closing timing at 156.94 MHz.

---

## Hardware & EDA Toolchain Components

### Hardware & FPGA Silicon
- **Target Board:** Vicharak Vaaman Hybrid FPGA + ARM SBC.
- **FPGA Silicon:** Efinix Trion `T20F324` (`19,728` Logic Elements; `116 LEs` = `0.59%` used).
- **Resource Breakdown:** `84 LUTs`, `58 Flip-Flops (Registers)`, `0 DSP Blocks`.
- **Timing Closure:** `100 MHz` constrained clock -> **`156.94 MHz Fmax`** (`+3.628 ns` setup / `+0.306 ns` hold).
- **CPU Benchmark Node:** On-board Rockchip ARM CPU running Linux + OpenCV baseline.

### Software, HDL & Verification Tools
- **HDL & Constraints:** Verilog HDL (`sobel.v`, `tb_sobel.v`) & Synopsys Design Constraints (`sobel.sdc`).
- **FPGA EDA Suite:** Efinity IDE `2025.1` (Synthesis, Placement, Routing, Static Timing, Bitstream `.bit`).
- **RTL Simulation:** Icarus Verilog (`iverilog`, `vvp`) & GTKWave (`sobel.vcd` waveform analysis).
- **Host Vision & Scripts:** Python 3, OpenCV (`cv2.Sobel`), NumPy, PIL (`image_to_hex.py`, `hex_to_image.py`), `psutil`.
- **Board Deployment:** SSH bitstream transfer & Vicharak `vaaman-ctl` FPGA programmer.

---

## ATS Technical Skills & Keywords

`FPGA Acceleration` · `Verilog HDL` · `RTL Design` · `Efinix Trion T20` · `Efinity IDE` · `Vicharak Vaaman` · `Sobel Edge Detection` · `Static Timing Analysis` · `SDC Constraints` · `Synthesis & P&R` · `Icarus Verilog` · `GTKWave Verification` · `Hardware-Software Co-Design` · `OpenCV / Python` · `Computer Vision IP` · `Zero-DSP Datapath`

---

### Presentation Contents (12 Slides)
1. Executive Project Overview & Key Metrics
2. Problem Statement & Hardware Acceleration Motivation
3. Project Objectives, Deliverables & Embedded Vision Applications
4. Image-to-Hex Preprocessing, BRAM Init & GTKWave Verification Flow
5. Proposed End-to-End Hardware-Software System Architecture
6. Sobel RTL Datapath & 10-Stage Efinity IDE Implementation Flow
7. Explainable Architectural & Baseline Comparison Matrix
8. Hardware Components, EDA Toolchain & 16-Chip ATS Skills Matrix
9. Verilog Implementation, SDC Constraints & Board Deployment
10. Experimental Results, GTKWave Traces & CPU vs. FPGA Visual Output
11. Engineering Challenges, Solutions & Antony's Individual Contributions
12. Conclusion, AXI4-Stream Line-Buffer Roadmap & Q&A
