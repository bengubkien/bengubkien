# Benjamín Gubkien

**Electronic Engineer & Control Systems Researcher**

[bengubkien.github.io](https://bengubkien.github.io) · [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN) · [Email](mailto:YOUR-EMAIL)

---

## Featured Work

### 1. Sensorless IPMSM Control — [`ipmsm-control`](https://github.com/bengubkien/ipmsm-control)

Bare-metal **C11** firmware on **STM32G474RE** (170 MHz) running decoupled FOC alongside concurrent high-speed and low-speed sensorless observers.

```text
  20 kHz TIM2 ISR (50 µs budget · DWT WCET profiling)
  ┌──────────────────┐     ┌─────────────────────────┐     ┌────────────────────┐
  │  Decoupled FOC   │◄───►│  RK4 IPMSM Plant +      │────►│  1 kHz CAN 2.0     │
  │  + Anti-Windup   │     │  STO/PLL + 1 kHz HFI    │     │  FDCAN1 + 2M SLCAN │
  └──────────────────┘     └─────────────────────────┘     └────────────────────┘
```

- **Verified parity:** On-target plant matches MATLAB/Simulink to **0.00873%**; concurrent HFI + STO runs are **4/4 bit-identical** and match host reference to **0.5 LSB**.
- **Telemetry & testing:** Lock-free SPSC ring buffer, DBC-driven CAN (`0x100`, `0x101`), **600,007 frames / 0 drops** over 10 min, **12 Unity C11 test suites** (`-Werror -Wdouble-promotion -pedantic`).

---

### 2. Hybrid Energy Storage System (HESS) Platform

Multi-layer battery/supercapacitor control stack spanning supervisory optimal energy management, 250 kHz FPGA power-stage regulation, and lab-bench orchestration:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    HYBRID ENERGY STORAGE SYSTEM                         │
│                                                                         │
│  [ hess-ems ]  STM32G474RE · C11 · 1 Hz                                 │
│   DA-PMP Supervisory EMS (4D LUT / MLP NN · 100% MATLAB PIL match)      │
│         │  power split / current references                             │
│         ▼                                                               │
│  [ hess-regulation ]  Intel MAX 10 FPGA · Verilog · 250 kHz             │
│   Dual Boost Control (PI + Adaptive Super-Twisting + Decoupling)        │
│         ▲                                                               │
│         │  921.6 kbaud UART (CRC-16/MODBUS + KLV telemetry)             │
│         ▼                                                               │
│  [ hess-gui ]  Python / SSE · Raspberry Pi / Lab Bench                  │
│   Safety-Interlocked UI · FPGA Flasher · Load & PSU Orchestration       │
└─────────────────────────────────────────────────────────────────────────┘
```

| Layer | Repository | Target / Stack | Highlights |
|---|---|---|---|
| **Supervisory EMS** | `hess-ems` *(publishing soon)* | STM32G474RE · C11 · MATLAB PIL | 137 µs 4D LUT / 1.02 ms MLP NN · zero `double` ops |
| **Converter Control** | `hess-regulation` *(publishing soon)* | Intel MAX 10 · Verilog · Quartus | 250 kHz fixed-point · 288/288 DSPs · 0 TNS |
| **Bench & HIL UI** | `hess-gui` *(publishing soon)* | Python stdlib · SSE · JS | Server-side safety interlocks · 14 `pytest` suites |
| **B.Sc. Capstone (2022)** | [`hess-regulation-legacy`](https://github.com/bengubkien/hess-regulation-legacy) | Xilinx Spartan-6 · VHDL *(archived)* | Original single-converter PI thesis & report |

---

## Hardware & Stack

| Domain | Tools & Platforms |
|---|---|
| **Targets** | STM32G4 (Cortex-M4F), Intel MAX 10 FPGA, Xilinx Spartan-6, Raspberry Pi |
| **Languages** | C11, Verilog HDL, VHDL, Python, MATLAB / Simulink |
| **Control & DSP** | FOC, Super-Twisting SMC/STO, Pulsating HFI, Back-EMF PLL, Pontryagin's Minimum Principle (DA-PMP) |
| **Buses & Verification** | CAN 2.0 / FDCAN, SLCAN, UART/CRC-16/KLV, SCPI/USBTMC, Unity TDD, `pytest`, PIL / SIL |
