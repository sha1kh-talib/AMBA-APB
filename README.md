# AMBA APB System — Verilog Implementation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HDL: Verilog](https://img.shields.io/badge/HDL-Verilog--2001-blue.svg)]()
[![Simulator: ModelSim / Icarus](https://img.shields.io/badge/Simulator-ModelSim%20%7C%20Icarus-green.svg)]()
[![Standard: ARM IHI0024C](https://img.shields.io/badge/Standard-ARM%20IHI0024C-red.svg)]()

A complete, synthesizable RTL implementation of the **ARM AMBA APB** (Advanced Peripheral Bus) protocol in Verilog-2001. The design includes a 3-state FSM master, two independent 256-byte SRAM slaves with address decoding, and a self-checking testbench covering 10 distinct test scenarios.

---

## Table of Contents

1. [Protocol Overview](#1-protocol-overview)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Signal Descriptions](#3-signal-descriptions)
4. [Module Reference](#4-module-reference)
   - [apb_master](#41-apb_master)
   - [apb_slave](#42-apb_slave)
   - [apb_top](#43-apb_top)
5. [Address Map](#5-address-map)
6. [FSM Diagram](#6-fsm-diagram)
7. [Timing Diagrams](#7-timing-diagrams)
8. [Test Cases](#8-test-cases)
9. [Simulation Guide](#9-simulation-guide)
10. [File Structure](#10-file-structure)
11. [License](#11-license)

---

## 1. Protocol Overview

**AMBA APB** (Advanced Peripheral Bus) is ARM's low-power, low-complexity peripheral bus, designed for low-bandwidth registers and slow peripherals where the overhead of a pipelined protocol (AHB/AXI) is unnecessary.

| Property | Details |
|---|---|
| Topology | Single master, multiple slaves |
| Data width | 8-bit (this implementation) |
| Address width | 9-bit (bit[8] selects slave) |
| Transfer model | Non-pipelined — SETUP then ENABLE phase per transfer |
| Wait states | Slave-driven via `PREADY` |
| Error signalling | `PSLVERR` (slave error) |
| Clock | Single synchronous clock (`PCLK`) |
| Reset | Active-low synchronous reset (`PRESETn`) |

### APB Transfer Phases

Every APB transfer goes through two clock phases:

```
Clock:    __|‾|__|‾|__|‾|__|‾|__
              Cycle 1    Cycle 2
State:    [  SETUP  ][  ENABLE  ]
PSEL:     ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
PENABLE:  __________‾‾‾‾‾‾‾‾‾‾‾
PREADY:   __________________‾‾‾‾   (slave asserts ready to complete)
```

The master holds `PSEL` high and `PENABLE` low during SETUP, then asserts `PENABLE` during ACCESS. The slave responds by asserting `PREADY` when it can complete the transfer (zero or more wait cycles).

---

## 2. Architecture Diagram

```
  ┌──────────────────────────────────────────────────────────┐
  │                        apb_top                           │
  │                                                          │
  │  External                                                │
  │  Interface                        APB Bus                │
  │                                                          │
  │  transfer ─────────►┌────────────┐                       │
  │  read ─────────────►│            │ PSEL1/2 ──────────►  │
  │  write ────────────►│ apb_master │ PENABLE ──────────►  │
  │  apb_write_paddr ──►│            │ PWRITE  ──────────►  │
  │  apb_write_data ───►│  (3-state  │ PADDR   ──────────►  │
  │  apb_read_paddr ───►│   FSM)     │ PWDATA  ──────────►  │
  │                     │            │                       │
  │  apb_read_data_out◄─│            │◄── PRDATA             │
  │  pslverr ──────────►│            │◄── PREADY             │
  │                     └────────────┘◄── PSLVERR            │
  │                                        │    │            │
  │                     ┌──────────────────┘    │            │
  │                     ▼                       ▼            │
  │             ┌───────────────┐   ┌───────────────┐        │
  │             │   apb_slave1  │   │   apb_slave2  │        │
  │             │ (256-B SRAM)  │   │ (256-B SRAM)  │        │
  │             │ PSEL1 select  │   │ PSEL2 select  │        │
  │             └───────────────┘   └───────────────┘        │
  └──────────────────────────────────────────────────────────┘
```

---

## 3. Signal Descriptions

### System Signals

| Signal | Dir | Width | Description |
|---|---|---|---|
| `PCLK` | In | 1 | Bus clock — all signals sampled on rising edge |
| `PRESETn` | In | 1 | Active-low synchronous reset |

### APB Control Bus (Master → Slaves)

| Signal | Dir | Width | Description |
|---|---|---|---|
| `PSEL1` | Out | 1 | Slave 1 select (asserted when `PADDR[8] == 0`) |
| `PSEL2` | Out | 1 | Slave 2 select (asserted when `PADDR[8] == 1`) |
| `PENABLE` | Out | 1 | Enable — high during ACCESS phase only |
| `PWRITE` | Out | 1 | 1 = write, 0 = read |
| `PADDR` | Out | 9 | Transfer address (`[8]` = slave select, `[7:0]` = offset) |
| `PWDATA` | Out | 8 | Write data |

### APB Response Bus (Slaves → Master)

| Signal | Dir | Width | Description |
|---|---|---|---|
| `PRDATA` | In | 8 | Read data from selected slave |
| `PREADY` | In | 1 | 1 = slave ready to complete transfer |
| `PSLVERR` | In | 1 | 1 = slave error condition |

### Processor-Side Interface

| Signal | Dir | Width | Description |
|---|---|---|---|
| `transfer` | In | 1 | Pulse to initiate a transaction |
| `read` | In | 1 | Read enable (mutually exclusive with `write`) |
| `write` | In | 1 | Write enable |
| `apb_write_paddr` | In | 9 | Write address |
| `apb_write_data` | In | 8 | Write data |
| `apb_read_paddr` | In | 9 | Read address |
| `apb_read_data_out` | Out | 8 | Captured read data (registered) |

---

## 4. Module Reference

### 4.1 apb_master

**File:** `Code-files/apb_master.v`

Implements the APB master with a 3-state Moore FSM. Translates the external `transfer`/`read`/`write` interface into compliant APB SETUP → ENABLE phase sequences.

#### Internal FSM

| State | Encoding | Meaning |
|---|---|---|
| `IDLE` | `2'b00` | No transfer in progress |
| `SETUP` | `2'b01` | SETUP phase — PSEL asserted, PENABLE low |
| `ENABLE` | `2'b10` | ACCESS phase — PENABLE asserted, waiting for PREADY |

#### Key Behaviours

- **Address/control latching:** Address, write data, and slave-select decode are latched into registered signals during SETUP. ENABLE uses these registered values to prevent glitches if inputs change mid-transfer.
- **Read data capture:** `apb_read_data_out` is registered from `PRDATA` when `state == ENABLE && PREADY && read_reg`, ensuring stable output at transfer completion.
- **Back-to-back transfers:** When `PREADY` is asserted in ENABLE state and `transfer` remains high, the FSM transitions directly back to SETUP (not through IDLE), enabling zero-gap successive transfers.
- **Slave selection:** `PADDR[8]` determines the slave: `0` = Slave 1 (`PSEL1`), `1` = Slave 2 (`PSEL2`).

---

### 4.2 apb_slave

**File:** `Code-files/apb_slave.v`

A simple 256-byte SRAM slave. Both slave instances are identical modules differentiated only by which `PSELx` signal drives them.

| Parameter | Default | Description |
|---|---|---|
| — | — | No parameters; memory depth fixed at 256 bytes |

#### Internal Memory

- `memory [255:0]` — 256 × 8-bit synchronous SRAM
- Write: `memory[paddr] <= pwdata` when `psel && pwrite && penable`
- Read: `prdata <= memory[paddr]` when `psel && !pwrite && penable`
- `PREADY` is asserted for one cycle after the operation completes (zero wait states by default)
- `PSLVERR` is asserted if `paddr > 8'd255` (address out of range)

---

### 4.3 apb_top

**File:** `Code-files/apb_top.v`

Top-level structural wrapper. Uses `` `include `` directives to pull in `apb_master.v` and `apb_slave.v`. Instantiates one master and two slave instances, wires the APB bus between them, and combines the `PREADY` responses:

```verilog
assign pready = (psel1 && pready1) || (psel2 && pready2);
```

The read data path routes `prdata1` only to the master — `prdata2` is a wired but unused output in the current top-level (both slaves share the port in simulation context).

---

## 5. Address Map

```
 PADDR[8] = 0  →  Slave 1   Addresses: 0x000 – 0x0FF (256 bytes)
 PADDR[8] = 1  →  Slave 2   Addresses: 0x100 – 0x1FF (256 bytes)

 In-range:  0x000–0x0FF (Slave 1), 0x100–0x1FF (Slave 2)  → PREADY=1, PSLVERR=0
 Out-of-range: any address where paddr[7:0] > 255          → PREADY=1, PSLVERR=1
```

---

## 6. FSM Diagram

```
                    ┌──────────────────────────────────────┐
                    │          transfer = 0                 │
                    ▼                                       │
              ┌──────────┐                                  │
   Reset ───► │   IDLE   │                                  │
              └────┬─────┘                                  │
                   │ transfer = 1                           │
                   ▼                                        │
              ┌──────────┐                                  │
              │  SETUP   │  (PSEL asserted, PENABLE = 0)    │
              └────┬─────┘                                  │
                   │ (unconditional, next cycle)            │
                   ▼                                        │
              ┌──────────┐   PREADY=1, transfer=1 ─────────┤
              │  ENABLE  │──────────────────────────────────┘
              │          │   PREADY=1, transfer=0 ──► IDLE
              └──────────┘
              (wait while PREADY=0)

  PSEL/PENABLE/PWRITE output per state:
  IDLE   → PSEL=0, PENABLE=0, PWRITE=0
  SETUP  → PSEL=1, PENABLE=0, PWRITE=read/write
  ENABLE → PSEL=1, PENABLE=1, PWRITE=latched
```

---

## 7. Timing Diagrams

### Write Transfer (No Wait States)

```
         _   _   _   _   _   _
PCLK  __| |_| |_| |_| |_| |_| |__

                ╔═══════╗
PADDR    ═══════╣ 0x005 ╠══════════
                ╚═══════╝
                ╔═══════╗
PWDATA   ═══════╣ 0xAA  ╠══════════
                ╚═══════╝
PSEL1    ________‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾___
PENABLE  ___________‾‾‾‾‾‾‾‾‾‾‾____
PWRITE   ________‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾___
PREADY   ___________‾‾‾‾‾‾‾‾‾‾‾____

State:   IDLE   SETUP    ENABLE    IDLE
```

### Read Transfer (No Wait States)

```
         _   _   _   _   _   _
PCLK  __| |_| |_| |_| |_| |_| |__

                ╔═══════╗
PADDR    ═══════╣ 0x005 ╠══════════
                ╚═══════╝
PSEL1    ________‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾___
PENABLE  ___________‾‾‾‾‾‾‾‾‾‾‾____
PWRITE   ___________________________   (0 = read)
PREADY   ___________‾‾‾‾‾‾‾‾‾‾‾____
                             ╔══════╗
PRDATA   ════════════════════╣ 0xAA ╠  (slave drives on ACCESS phase)
                             ╚══════╝
apb_read_data_out captured on PREADY edge
```

### Write with Wait State

```
PCLK  __| |_| |_| |_| |_| |_| |__

PSEL1    ________‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾___
PENABLE  ___________‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾___
PREADY   ___________________‾‾‾‾‾‾‾‾‾___  ← slave inserts wait cycle

State:   IDLE   SETUP   ENABLE  ENABLE  IDLE
                        (wait)
```

---

## 8. Test Cases

The testbench (`apb_testbench.v`) exercises 10 scenarios and prints a timestamped pass/fail log to the console.

| TC | Name | Description |
|---|---|---|
| TC1 | Basic Write | Single write with no wait states; verifies data lands in slave memory |
| TC2 | Basic Read | Read back the value written in TC1; verifies `apb_read_data_out` |
| TC3 | Address Decoding | Writes to both slave address ranges; verifies `PSEL1`/`PSEL2` selection |
| TC4 | Write + Wait States | Master holds ENABLE until slave asserts `PREADY` after a delay |
| TC5 | Read + Wait States | Same as TC4 but for a read transfer |
| TC6 | Error Handling | Write to high address (`0x1FF`); checks `PSLVERR` behaviour |
| TC7 | Burst Transfers | Three consecutive write-then-read pairs without returning to IDLE |
| TC8 | Out-of-Range Address | Repeat of TC6 logic confirming address truncation behaviour |
| TC9 | Reset Behaviour | Asserts `PRESETn`, verifies all outputs return to defaults on release |
| TC10 | Randomized Transactions | 20 randomized read/write operations; verifies bus stability |

Detailed test-case waveform descriptions are in `testcase_summaries.md`.

---

## 9. Simulation Guide

### Prerequisites

| Tool | Notes |
|---|---|
| **Icarus Verilog** ≥ 0.9.7 | Open-source, recommended |
| **ModelSim / Questa** ≥ 10.x | Commercial, full GUI support |
| **GTKWave** | VCD waveform viewer |

### Option A — Icarus Verilog

```bash
# Compile (apb_top.v uses `include, so only compile the testbench)
iverilog -g2001 -o apb_sim Code-files/apb_testbench.v

# Run simulation — produces apb_wave.vcd
vvp apb_sim

# View waveforms
gtkwave apb_wave.vcd &
```

### Option B — ModelSim / Questa

```tcl
vlib work
vlog Code-files/apb_master.v Code-files/apb_slave.v \
     Code-files/apb_top.v    Code-files/apb_testbench.v
vsim work.apb_testbench
run -all
```

Expected console output (excerpt):

```
APB System Testbench Start
[TC1] start @ 0
Write Operation Completed: Address = 005, Data = aa
[TC1] end @ 30
[TC2] start @ 30
Read Operation Completed: Address = 005, Data Read = aa
[TC2] end @ 60
...
APB System Testbench Complete
```

---

## 10. File Structure

```
AMBA-APB/
├── Code-files/
│   ├── apb_master.v         Master — 3-state FSM (IDLE/SETUP/ENABLE)
│   ├── apb_slave.v          Slave  — 256-byte synchronous SRAM
│   ├── apb_top.v            Top-level structural integration
│   └── apb_testbench.v      Self-checking testbench (10 test cases)
├── APB_Circ_Diagram.pdf     Circuit/architecture diagram (reference)
├── apb.vcd                  VCD waveform output from last simulation run
├── testcase_summaries.md    Per-test waveform descriptions
└── README.md                This document
```

---

## 11. License

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

## References

- [AMBA APB Protocol Specification (ARM IHI0024C)](https://developer.arm.com/documentation/ihi0024/latest/) — ARM Limited
- [AMBA 2.0 Specification (AHB, APB)](https://developer.arm.com/documentation/ihi0011/latest/) — ARM Limited

---

*This implementation is intended for educational and prototyping purposes.
For production SoC integration, validate against the full ARM AMBA APB specification.*
