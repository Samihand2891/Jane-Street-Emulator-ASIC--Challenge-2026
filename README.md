# Protocol Emulator ASIC — [Your Project Name]

[![Process](https://img.shields.io/badge/Process-IHP%20130nm%20CMOS5L-blue)](#3-technical-specifications--constraints)
[![Shuttle](https://img.shields.io/badge/Shuttle-Tiny%20Tapeout%20(March%202027)-orange)](#3-technical-specifications--constraints)
[![Area](https://img.shields.io/badge/Tile%20Size-8x4%20(~1.0%20mm²)-green)](#3-technical-specifications--constraints)
[![License](https://img.shields.io/badge/License-Open%20Source-lightgrey)](#license)

> **Main Project:** Submission for the [Jane Street Protocol Emulator ASIC Competition](https://blog.janestreet.com/protocol-emulator-asic-competition/)  
> **Deadline:** January 18, 2027 (11:59 PM AoE)

---

<details>
<summary>Overview</summary>

## 0. Background / Preliminary Part: ASIC Reverse-Engineering Puzzle

Prior to the main design challenge, Jane Street released a standalone **ASIC Reverse-Engineering Puzzle** ([blog post](https://blog.janestreet.com/can-you-reverse-engineer-an-asic/)). It is included here as context/Part 0 for completeness, though the **main focus of this repository is the Protocol Emulator ASIC design** (Sections 1–6).

### Puzzle GDS
The puzzle GDS is provided as `puzzle.gds` and can be previewed using [KLayout](https://www.klayout.de/) or the [TinyTapeout Online GDS Viewer](https://gds-viewer.tinytapeout.com/).

`example_inputs.vcd` shows sample inputs fed to the design (not the correct inputs to make `success` go high). You can inspect it using [Surfer](https://surfer-project.org/) or a similar waveform viewer.

> **Hint:** The region labeled as *"output generator"* in `layout.png` can be ignored during the initial reverse-engineering steps, but must be simulated to get the final answer.

![Layout hint](layout.png)

### Warm-Up Puzzle
To help get familiar with the flow and build tooling, the puzzle includes a smaller reference design (two shift registers, an adder, and a comparator, asserting `success` when `A + B == 496`) run through a similar flow:

* `warmup/00_source.v` — Original Verilog source code of the example design
* `warmup/01_netlist.v` — Synthesized netlist (standard cells and connections)
* `warmup/02_netlist_with_power_rails.v` — Netlist with VDD and GND rails added
* `warmup/03_post_place_and_route.def` — Physical layout of cells and routing connections (with cell and net names)
* `warmup/04_final.gds` — Final manufacturable layout file, with many internal names removed

---

## 1. Main Challenge: Problem Statement

Modern hardware debugging and reverse engineering often rely on "bit-banging" serial protocols (such as UART, SPI, and I2C) with precise cycle-level timing. While dedicated fixed-function peripherals handle known standards well, they lack adaptability.

The objective of this challenge is to design an **open-source, general-purpose, reprogrammable protocol emulator ASIC** (inspired by architectures like the RP2040 PIO state machines or TI Sitara PRU cores) capable of supporting new hardware protocols *after fabrication*—via firmware, configuration, or bitstreams—within strict silicon area and I/O constraints.

Rather than instantiating separate hardcoded blocks for UART, SPI, and I2C, the chip must provide a flexible execution model (e.g., a specialized microcontroller, programmable state machines, eFPGA fabric, or multi-engine pipeline) paired with the software toolchain required to program it.

---

## 2. Target Protocols

| Tier | Protocols | Notes |
| :--- | :--- | :--- |
| **Baseline** | **UART**, **SPI** (Modes 0–3), **I2C** (100 / 400 kHz) | Good initial targets. Concurrent execution and supporting both controller/target roles are bonuses. |
| **Stretch Goals** | **Low-Speed USB**, **10 Mbit Ethernet (10BASE-T)** | Greater on-chip handling of line coding, CRC, and clock recovery is favored. |
| **Other Ideas** | **JTAG**, **SWD**, **PS/2**, **CAN bus** | Any additional protocols or unique use cases enabled by the architecture. |

---

## 3. Technical Specifications & Constraints

All designs must be implemented using the **Tiny Tapeout IHP Verilog Template** (targeting CMOS5L on the `main` branch) with `info.yaml` set to **`8x4`**.

* **Process Node:** IHP 130nm CMOS5L (via Tiny Tapeout, targeting the March 2027 shuttle)
* **Maximum Area:** `8x4` tiles (32 tiles total, ~202 µm × 155 µm per tile ≈ **1.0 mm²** nominal area)
  * Rough logic budget: ~1K logic cells per tile (leave margin for clock-tree buffers and routing)
* **Power Supply:** `1.2V` core supply only for the `8x4` tile allocation
* **I/O Pins (24 digital pins total):**
  * `8` dedicated inputs
  * `8` dedicated outputs
  * `8` bidirectional pins
  * Plus `clk` and active-low `rst_n` (no analog pads; internal mixed-signal blocks like PLLs are permitted if they pass precheck; external pull-ups/transceivers/level-shifters via Pmod at 3.3V I/O)
* **Timing & Clocking:**
  * Estimated pad/mux round-trip delay: ~10 ns; estimated max output frequency: ~66 MHz
  * Demo board clock (RP2350): Confirmed at **60 MHz** (50% duty cycle, ~+92 ppm crystal accuracy on measured board; dedicated oscillator recommended for tight tolerances like ±100 ppm 10BASE-T)
  * Custom SDC constraints supported via `PNR_SDC_FILE` and `SIGNOFF_SDC_FILE` in `src/config.json`
* **Memory (Optional SRAM Macros):**
  * IHP SRAM macros are permitted (multiple allowed if area fits)
  * Requires the `ExtendPowerStripes` step (per Tiny Tapeout CMOS5L SRAM example) to prevent unpowered macros and pass LVS/IR-drop checks
  * KLayout DRC is used for shuttle sign-off (Magic DRC markers strictly inside macros may be made non-fatal)
* **Reset & State Retention:**
  * Must use `rst_n` to initialize flops to a known state (ASIC flops do not default to `0`)
  * Deselecting a design on the demo board powers it down; program memory must be reloadable from a host (e.g., the RP2350 demo board microcontroller)

---

## 4. Deliverables & Evaluation Criteria

### Required Deliverables
- [ ] **Public Repository** with RTL source, tests, and a clean GDS/precheck pass from the Tiny Tapeout flow (`ttihp27a` release if running locally via custom GDS action)
- [ ] **Architecture & ISA Documentation** detailing hardware blocks, pin mapping, and program loading mechanism
- [ ] **Software Toolchain** (assembler, compiler, or bitstream generator) + example programs for demonstrated protocols
- [ ] **Verification Write-Up** (gate-level simulation strongly recommended; open-source tests like cocotb encouraged; document any formal methods, constrained random tests, FPGA prototyping, or AI tools used)
- [ ] **External Hardware Documentation** (if using Pmods or external components)
- [ ] *(Optional)* Demo video or FPGA/hardware prototype walkthrough

### Judging Focus
1. **Flexibility:** How well can the chip be reprogrammed to support unforeseen protocols?
2. **Protocol Coverage & Uniqueness:** Demonstrated protocols and novel architectural capabilities
3. **Verification & Methodology:** Rigor of design and verification approach (including novel EDA/verification workflows)
4. **Documentation Clarity:** Readability of the write-up and clarity of any new techniques introduced

</details>

---

## 5. Proposed Solution

<!-- Replace the sections below with your architecture and implementation details -->

### 5.1 Architecture Overview
