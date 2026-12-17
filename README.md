# Bare-Metal Preemptive Microkernel with Hardware MPU Fault Isolation

> **Status:** Early Learning & Architecture Phase. No kernel source code has been committed yet. Files will be pushed incrementally only after each component is written, run, and verified from scratch.

A bare-metal ARM Cortex-M4 microkernel project focused on hardware-enforced fault containment—designed to sandbox an untrusted IoT telemetry parser task so software crashes cannot starve, hijack, or corrupt critical control tasks or the kernel itself.

---

## Why This Project Exists

In a typical super-loop or unprotected microcontroller firmware setup, every line of code executes with full authority over memory, interrupts, and peripherals. Four common bugs can take down the entire system:

1. **Infinite-loop starvation:** A hung task traps the CPU and prevents critical control loops from running.
2. **Privileged-instruction hijack:** Application code disables interrupts or modifies timer/system registers, breaking scheduling.
3. **Stack overflow corruption:** Recursive or oversized stack usage overwrites the kernel's or ISR's return addresses and variables on a shared stack.
4. **Wild-pointer corruption:** A buggy parser writes outside its memory bounds into another task's RAM or critical peripheral registers.

When third-party parsers or IoT communication stacks crash, many embedded systems rely on a full-chip Watchdog Timer reset—dropping active control state during reboot. This project explores isolating the untrusted IoT UART telemetry parser inside an unprivileged **Memory Protection Unit (MPU)** sandbox, trapping illegal accesses in hardware (`MemManage`), and aiming to recover only the faulting task deterministically without resetting the entire microcontroller.

### Design Philosophy
* **From-scratch bare-metal workflow:** No vendor IDEs (no Keil uVision or STM32CubeIDE), no HAL abstraction libraries, and no copied RTOS templates.
* **Primary-source grounded:** Every register write, linker rule, and exception sequence is studied directly from ARM/ST silicon manuals before writing code.
* **Verified facts only:** No fabricated benchmarks, no empty stub directories, and no committed build artifacts.

---

## Planned Architecture

```text
+-------------------------------------------------------------------+
|  Privileged Handler Mode  (Main Stack Pointer: MSP)               |
|  SysTick | PendSV | SVC | MemManage Fault Handler                 |
|  - Scheduler & task context switching                             |
|  - Dynamic MPU region reconfiguration                             |
|  - Fault forensics (CFSR / MMFAR) & single-task recovery          |
|  - Bounded IPC mailbox (kernel-mediated message passing)          |
+---------------------------------+---------------------------------+
                                  |  Hardware Privilege & MPU Boundary
              +-------------------+-------------------+
              |                                       |
+-------------v--------------+        +---------------v--------------+
| Task 1: Critical Control   |        | Task 2: Untrusted IoT Parser |
| Unprivileged Thread Mode   |        | Unprivileged Thread Mode     |
| Process Stack Pointer: PSP |        | Process Stack Pointer: PSP   |
| MPU: Own stack/data only   |        | MPU: Own stack/data only     |
| (later: actuator control)  |        | (later: ESP UART telemetry)  |
+----------------------------+        +------------------------------+
```

The FPU is kept disabled for the baseline kernel so exception stacking uses the standard 8-word ARMv7-M hardware frame (`R0–R3, R12, LR, PC, xPSR`).

---

## Roadmap & Current Progress

| Stage | Scope | Status |
| :--- | :--- | :--- |
| **Stage 0** | Bare-metal compilation pipeline, `Makefile`, vector table, startup code (`Reset_Handler`), linker scripts (LMA/VMA, exported symbols), `.map` inspection | Concepts studied & applied separately on STM32F407VET6; QEMU base pending in this repo |
| **Pillar 1** | Privilege Separation & Dual Stacks (`MSP`/`PSP`, `CONTROL.nPRIV`, `CONTROL.SPSEL`, `MRS`/`MSR`, `ISB`) | **In Progress** (reading manuals & notebook phase) |
| **Pillar 2** | Preemptive Scheduler (`SysTick` + lowest-priority `PendSV`, 16-word task stack frame) | Planned |
| **Pillar 3** | Hardware MPU Spatial Isolation (ARMv7-M PMSAv7 8-region config via `MPU_RBAR`/`MPU_RASR`) | Planned |
| **Pillar 4** | System Call Gateway (`SVC`) for controlled unprivileged-to-kernel requests | Planned |
| **Pillar 5** | Fault Trapping & Forensics (`MemManage`, `CFSR`, `MMFAR`) | Planned |
| **Pillar 6** | Deterministic Task Recovery (re-initializing and restarting only the faulting task) | Planned |
| **Pillar 7** | Kernel-Mediated IPC Bounded Mailbox | Planned |
| **Hardware Port** | Porting from QEMU to STM32F407VET6 on a custom 2-layer carrier PCB (fault-injection buttons, actuator, ESP UART telemetry) | Planned |

### Pillar 1 Verification Criteria (First Upcoming Code Commit)
* At reset (`Reset_Handler`): `CONTROL == 0x0`, `SP == MSP`.
* After switching to Task 1's stack and dropping privilege: `CONTROL == 0x3`, `SP == PSP`, and `MSP` remains untouched.
* Attempting privileged operations from Task 1 (writing `0x0` to `CONTROL` or executing `CPSID i`) has no effect—verified in `gdb-multiarch`.

---

## Planned Benchmarks

Once Pillars 2–6 are running (and later validated on physical STM32F407VET6 hardware), this project aims to quantify the actual cost of hardware isolation rather than relying on qualitative claims:

* **`PendSV` context-switch overhead:** TBD (CPU cycles)
* **Dynamic MPU region update overhead per switch:** TBD (CPU cycles)
* **`MemManage` trap-to-task-restart recovery time:** TBD (CPU cycles / microseconds, compared against full-MCU reset behavior)
* **SRAM alignment overhead from ARMv7-M power-of-2 MPU sizing:** TBD (bytes)

---

## Development Environment & Targets

* **Host OS:** Ubuntu 24.04.4 LTS (terminal-first workflow)
* **Toolchain:** `arm-none-eabi-gcc`, `gdb-multiarch`, `qemu-system-arm`, `make`, `dfu-util` (for later STM32 flashing)
* **Current Simulation Target:** QEMU `mps2-an386` (ARM Cortex-M4 reference platform with PMSAv7 MPU emulation)
* **Physical Target (Later Phase):** STM32F407VET6 (ARM Cortex-M4) with a custom 2-layer carrier PCB

```bash
sudo apt update
sudo apt install gcc-arm-none-eabi gdb-multiarch qemu-system-arm make
```

---

## Repository Contents

Currently contains only `README.md`. Source directories, linker scripts, Makefiles, and terminal/GDB verification logs will be added commit-by-commit as each pillar is implemented.

* Compiled binaries (`.elf`, `.bin`, `.hex`, `.o`, `.map`) are excluded from version control.
* Copyrighted textbooks and vendor manuals are referenced below rather than hosted in this repository.

---

## Primary References

* **STMicroelectronics PM0214 Rev 10 (March 2020)** — *STM32 Cortex-M4 MCUs and MPUs programming manual*
  * [Official ST PDF Download](https://www.st.com/resource/en/programming_manual/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf)
  * Targeted sections: 2.1 (Modes, Stacks & `CONTROL`), 2.3 (Exception Model), 2.4 (Fault Handling), 3.11 (`CPS`, `DMB`, `DSB`, `ISB`, `MRS`, `MSR`, `SVC`), 4.2 (MPU), 4.4 (SCB: `ICSR`, `SHPRx`, `SHCSR`, `CFSR`, `MMFAR`), 4.5 (`SysTick`).
* **Joseph Yiu** — *The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors*, 3rd Edition (Elsevier / Newnes, 2014)
  * Targeted chapters: Ch. 4 (4.2.1–4.2.3, 4.4.3), Ch. 10 (OS Support Features), Ch. 11 (MPU), Ch. 12 (Fault Exceptions and Fault Handling), Ch. 20 (20.4.2–20.4.3, 20.5.4 for GNU GCC assembly syntax).
* **FastBit Embedded Brain Academy** — *Bare Metal Embedded C Programming Mini Course* (Lectures 1–5: build process, Makefile/object analysis, startup file, linker script, memory map analysis).

---

## Academic Context & Author

Developed as a 6th-semester Microcontroller & IoT engineering project mapped to **CO1–CO3**: defining a functional safety/isolation problem, prototyping a custom carrier PCB for fault injection and UART telemetry testing, and validating behavior through register-level debugging.

**Author:** Akshay Bhoi — B.Tech. in Electronics & Communication Engineering, Dharmsinh Desai University, Nadiad, Gujarat.
