# RTL – GDS Chip AI Agent

**Live Web & Installable PWA:** https://rtl-gds-chip-agent.netlify.app

An autonomous **RTL-to-GDSII Chip Design AI Agent & Studio** built on Node.js (`v20+`) and browser ES/IIFE bundles with zero external npm dependencies. It takes a natural-language hardware specification, generates synthesizable Verilog-2001 RTL and a testbench, runs cycle-accurate simulation with VCD waveforms, synthesizes to **SkyWater Sky130 (`sky130_fd_sc_hd`)** standard cells, performs floorplanning, site-legalized placement, Manhattan metal routing (`met1`/`met2`/`met3`), Static Timing Analysis (STA), DRC/LVS checks, **real binary `.gds` GDSII stream export**, and **OpenLane** configuration export.

## Features

- **Autonomous 7-Stage AI Pipeline:** Spec & Architecture Planning → Verilog RTL & Testbench Generation → Lint, Simulation & Self-Healing Repair Loop → Sky130 Technology Mapping → Floorplan, Placement & Routing → STA & PPA Optimization → DRC/LVS & Binary GDSII Signoff.
- **Interactive Hardware & VLSI Visualizers:**
  - **Final Chip (IC + Die):** Packaged QFN IC with Pin-1 marker, bond wires, I/O pad ring, routed silicon core, and pinout table.
  - **Layout Diagram (GDSII):** Toggleable Sky130 layers (`nwell`, `diff`, `poly`, `li1`, `met1`–`met3`, power rails, text), zoom/pan, and cell inspector.
  - **Circuit Diagram:** Topological gate-level schematic (click any gate to jump to its CMOS Stick Diagram).
  - **Stick Diagram:** Color-coded CMOS P-diff, N-diff, Poly gates, Metal1 interconnects, and contacts (`×`).
  - **Waveforms (VCD) & PPA Signoff:** Cycle-accurate signal timing waveforms, verification table, $F_{\max}$, WNS, power, DRC, and LVS.
- **Gemini AI + Built-in Local Architect:** Configure a `GEMINI_API_KEY` (via environment variable or the UI's **AI Key & Config** modal) for custom natural-language chip generation & LLM self-healing, or run immediately offline using the built-in Chip Architect (`alu_8bit`, `uart_tx`, `mac_unit`, `pwm_ctrl`, `spi_master`, `hamming_ecc_8b`, `traffic_fsm`, counters, comparators, parity, shift registers).
- **Real Binary GDSII Stream Generator:** Encodes valid big-endian GDSII stream records (`HEADER`, `BGNLIB`, `UNITS`, `BOUNDARY`, `TEXT`, `ENDLIB`) using Sky130 GDS layer/datatype mappings (`64/20`–`83/44`).
- **Offline PWA & Single-File Studio:** Runs on Netlify/static hosting, as an installable offline Chrome/Edge PWA (`public/`), via standalone `RTL-GDS-Chip-Studio.html`, or with the local Node.js server (`runs/` disk export + OpenLane bundle).

## Quick Start

```bash
# Rebuild standalone browser bundle + PWA icons
npm run build

# Start the local RTL-GDS Chip AI Studio server ([https://rtl-gds-chip-agent.netlify.app/])
npm start
```

To enable Gemini LLM generation from the CLI environment:

```powershell
$env:GEMINI_API_KEY="your-api-key"
npm start
```

## Run Tests

```bash
npm test
```

## Real Silicon Flow with OpenLane (Optional)

Each run writes an OpenLane-ready folder under `runs/<runId>_<module>/`. On Linux or Windows WSL2 with Docker/OpenLane installed:

```bash
cd runs/<runId>_<module>
bash run_openlane.sh
```
