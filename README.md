<div align="center">

# dsPIC33EP512GM710 — Explorer 16/32 Firmware Demo

[![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)](https://en.wikipedia.org/wiki/C_(programming_language))
[![IDE](https://img.shields.io/badge/IDE-MPLAB%20X-red?style=for-the-badge&logo=microchip)](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide)
[![Compiler](https://img.shields.io/badge/Compiler-XC16-orange?style=for-the-badge&logo=microchip)](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers)
[![MCU](https://img.shields.io/badge/MCU-dsPIC33EP512GM710-green?style=for-the-badge)](https://www.microchip.com/en-us/product/dsPIC33EP512GM710)
[![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey?style=for-the-badge)](https://www.apache.org/licenses/LICENSE-2.0)
[![Internship](https://img.shields.io/badge/Internship-ERAM%20Power%20Electronics-purple?style=for-the-badge)](https://github.com)

<br/>

<!-- Explorer 16/32 Development Board Image Placeholder -->
![Explorer 16/32 Development Board](Explorer16_32_DevelopmentBoard_Image.jpg)

</div>

---

## 📋 Overview

This repository contains bare-metal firmware developed during an **Embedded Systems Internship at ERAM Power Electronics**, targeting the **Microchip dsPIC33EP512GM710** Digital Signal Controller mounted on the **Explorer 16/32 Development Board**.

The project demonstrates core embedded systems concepts in a structured, production-style BSP (Board Support Package) architecture: **real-time clock tracking**, **ADC sampling**, **GPIO-driven LED/button control**, **Timer3-based interrupt scheduling**, and **PMP-interfaced LCD display output** — all operating in a cooperative, interrupt-driven bare-metal firmware loop.

The oscilloscope captures included in the repository document verification of key peripheral signals including a 10 MHz reference clock, Timer3-to-ADC timing, and complementary PWM with dead-time control — key waveforms explored during the internship.

> ⚠️ **Note:** The firmware source code (BSP layer) is derived from Microchip Technology's Explorer 16/32 demo framework (Apache 2.0). Application-level integration, peripheral configuration, and all documented experiments were performed as part of the internship.

---

## ✨ Features

| Feature | Implementation Detail |
|---|---|
| 🔴 **Blink-Alive LED** | Timer3 ISR fires every 1 ms; application layer toggles LED_D3 every 500 ticks (500 ms) |
| 🟡 **Button-Triggered LED** | LED_D4 mirrors real-time state of push-button S3 (GPIO polling) |
| 📊 **10-bit ADC Sampling** | On-chip ADC1 reads potentiometer on AN20 (RE9); result displayed on LCD |
| 🕐 **Real-Time Clock** | Hardware RTCC module seeded from `__DATE__`/`__TIME__` macros at build time |
| 🖥️ **LCD Display** | 16×2 character LCD driven via the Parallel Master Port (PMP) using 8-bit mode |
| ⏱️ **Callback-Based Timer** | Timer3 multi-client tick scheduler supporting up to 10 simultaneous callback registrations |
| 🔒 **Trap Handlers** | Exception vectors for oscillator, address, stack, math, and DMA faults |
| 📡 **UART (stdout→LCD)** | `printf()` redirected to LCD via custom `write()` syscall stub in `.libc.write` section |

---

## 🛠️ Hardware Used

| Component | Details |
|---|---|
| **Microcontroller** | Microchip dsPIC33EP512GM710 |
| **Development Board** | Microchip Explorer 16/32 Development Board |
| **Plug-In Module (PIM)** | dsPIC33EP512GM710 PIM |
| **Display** | 16×2 Character LCD (PMP-interfaced, 8-bit mode) |
| **Input** | On-board push-button S3 (RD6), potentiometer (RE9 / AN20) |
| **Output** | On-board LEDs D3 (RG10) and D4 (RG11) |
| **Oscilloscope** | Used for waveform verification (PWM, ADC timing, clock reference) |
| **Programmer/Debugger** | MPLAB SNAP / PICkit — ICSP via PGD1/PGC1 |

---

## 💻 Software Used

| Tool | Version / Notes |
|---|---|
| **MPLAB X IDE** | v6.x (NetBeans-based project) |
| **XC16 Compiler** | v2.x — 16-bit C compiler for dsPIC/PIC24 |
| **Microchip dsPIC33EP Data Sheet** | `dsPIC33EPXXXGM3XX6XX7XX` family reference |
| **Explorer 16/32 Schematics** | Board-level schematic for pin-mapping verification |

---

## 🏗️ Firmware Architecture

The firmware follows a **layered bare-metal BSP architecture** with a clean separation of concerns:

```
┌─────────────────────────────────────────┐
│             Application Layer           │  main.c
│   (ADC read, RTCC poll, LCD update,     │
│    LED/button control, tick callbacks)  │
├─────────────────────────────────────────┤
│         Board Support Package (BSP)     │  bsp/
│   adc · leds · buttons · lcd           │
│   timer_1ms · rtcc · lcd_printf        │
├─────────────────────────────────────────┤
│         System Initialisation           │  system.c
│   (Config bits, clock, trap handlers)  │
├─────────────────────────────────────────┤
│         Hardware Abstraction            │  io_mapping.h
│   (LED/button symbolic name aliases)   │
├─────────────────────────────────────────┤
│         dsPIC33EP512GM710 Hardware      │
│  GPIO · ADC1 · Timer3 · RTCC · PMP    │
└─────────────────────────────────────────┘
```

### Module Relationships

```mermaid
graph TD
    A[main.c<br/>Application Loop] -->|calls| B[SYS_Initialize<br/>system.c]
    A -->|reads| C[ADC BSP<br/>adc.c / adc.h]
    A -->|displays| D[LCD BSP<br/>lcd.c / lcd_printf.c]
    A -->|schedules| E[Timer BSP<br/>timer_1ms.c]
    A -->|reads| F[Button BSP<br/>buttons.c]
    A -->|drives| G[LED BSP<br/>leds.c]
    A -->|reads| H[RTCC BSP<br/>rtcc.c]
    E -->|ISR every 1ms| I[_T3Interrupt<br/>Callback Dispatch]
    I -->|500ms| J[BlinkAliveEventHandler]
    I -->|170ms| K[ScreenUpdateEventHandler]
    B -->|init| D
    C -->|AN20 / RE9| L[Potentiometer]
    D -->|PMP 8-bit| M[16x2 LCD]
    G -->|RG10/RG11| N[LED D3/D4]
    F -->|RD6| O[Button S3]
```

---

## 📐 Project Workflow

```mermaid
sequenceDiagram
    participant HW as Hardware
    participant SYS as system.c
    participant MAIN as main.c
    participant BSP as BSP Modules
    participant ISR as _T3Interrupt

    HW->>SYS: Power-on Reset
    SYS->>BSP: LCD_Initialize() via PMP
    SYS-->>MAIN: SYS_Initialize() returns
    MAIN->>BSP: LED_Enable(D3, D4)
    MAIN->>BSP: BUTTON_Enable(S3)
    MAIN->>BSP: TIMER_SetConfiguration(1ms) - Timer3 armed
    MAIN->>BSP: RTCC_Initialize() seeded from __TIME__
    MAIN->>BSP: ADC_SetConfiguration() + ADC_ChannelEnable(AN20)
    loop Every cycle
        MAIN->>BSP: ADC_Read10bit(AN20) - 0 to 1023
        MAIN->>BSP: RTCC_TimeGet() - HH:MM:SS
        alt ADC or time changed AND screen refresh allowed
            MAIN->>BSP: printf("Time HH:MM:SS  Pot = NNNN")
        end
        alt toggleBlinkAlive == true
            MAIN->>BSP: LED_Toggle(D3)
        end
        alt S3 pressed
            MAIN->>BSP: LED_On(D4)
        else
            MAIN->>BSP: LED_Off(D4)
        end
        ISR-->>MAIN: _T3Interrupt fires every 1ms
        ISR->>MAIN: BlinkAliveEventHandler @ 500ms - set flag
        ISR->>MAIN: ScreenUpdateEventHandler @ 170ms - unlock LCD
    end
```

---

## 🔌 Peripheral Overview

### GPIO

| Signal | Pin | Direction | Function |
|---|---|---|---|
| `LED_D3` (Blink-Alive) | RG10 | Output | Heartbeat LED, toggled every 500 ms via Timer3 |
| `LED_D4` (Button state) | RG11 | Output | Mirrors push-button S3 state in real time |
| `BUTTON_S3` (BUTTON_DEMO) | RD6 | Input | Active-low; polled each main loop iteration |
| `LED_D5…D10` | RG2, RG3, RF4–RF7 | Output | Available in BSP; not driven in this demo |
| `BUTTON_S4, S5, S6` | RD13, RF7, RC9 | Input | Available in BSP; not used in this demo |

> Pin direction is configured via `TRISx` registers in `LED_Enable()` / `BUTTON_Enable()`.

---

### ADC (ADC1 — 10-bit SAR)

| Parameter | Value |
|---|---|
| Channel used | AN20 (`ADC_CHANNEL_POTENTIOMETER`, mapped to `ADC_CHANNEL_12`) |
| Voltage reference | AVDD/AVSS (internal, `VCFG = 0x0`) |
| Conversion trigger | Software (`SSRC = 0x0`, manual `SAMP` toggle) |
| Output format | Right-justified integer (`FORM = 0b00`) |
| Result range | 0 – 1023 (10-bit) |
| Analog pin | RE9 (`ANSELEbits.ANSE9 = 1`) |
| Temperature sensor | AN11 (ANSA11) — enabled in BSP but not polled in application |

`ADC_Read10bit()` asserts `SAMP = 1`, busy-waits for acquisition (1000 NOP cycles), deasserts `SAMP = 0`, busy-waits for conversion, polls `AD1CON1bits.DONE`, then returns `ADC1BUF0`.

---

### Timer3 — 1 ms Tick Engine

Timer3 is configured as the system tick source, generating a 1 ms interrupt. A callback registration table (up to 10 clients) is maintained in `timer_1ms.c`. Each ISR invocation increments all active client counters; when a counter reaches its requested period, the handler is called and the counter resets.

| Parameter | Value |
|---|---|
| Timer mode | 16-bit, internal clock source |
| Prescaler | Auto-selected from 1:1 → 1:256 to keep `PR3 ≤ 0xFFFF` |
| Period register | `PR3 = Fcy / 1000 / prescaler` (`Fcy ≈ 3.685 MHz` from FRC) |
| ISR priority | Level 1 (`IPC2bits.T3IP = 1`) |
| Max registered clients | 10 (`TIMER_MAX_1MS_CLIENTS`) |
| Active clients | `BlinkAliveEventHandler` @ 500 ms · `ScreenUpdateEventHandler` @ 170 ms |

---

### Interrupts

| Vector | Source | Action |
|---|---|---|
| `_T3Interrupt` | Timer3 period match | Dispatch registered callbacks; clear `T3IF` |
| `_OscillatorFail` | Oscillator trap | Clear `OSCFAIL`; halt |
| `_AddressError` | Address error trap | Clear `ADDRERR`; halt |
| `_StackError` | Stack overflow trap | Clear `STKERR`; halt |
| `_MathError` | Math error trap | Clear `MATHERR`; halt |
| `_DMACError` | DMA error trap | Clear `DMACERR`; halt |

All ISRs use `__attribute__((__interrupt__, auto_psv))` — the XC16 compiler manages PSV page selection automatically.

---

### PWM (Observed via Oscilloscope)

> ⚠️ **Note:** The High-Speed PWM module is **not configured in this firmware source**. Complementary PWM waveforms and dead-time were examined as a separate oscilloscope exercise during the internship and are documented in the `oscilloscope/` captures below.

| Capture | Description |
|---|---|
| `4 - Complementary PWM Overview.bmp` | Complementary PWM pair — high-side and low-side signals observed |
| `5 - Dead Time Verification.bmp` | Dead-time insertion between complementary transitions to prevent shoot-through |

---

### UART / stdout Redirection

Standard `printf()` is redirected to the LCD via a custom `write()` syscall stub placed in the `.libc.write` linker section (`lcd_printf.c`). This overrides the XC16 default `libc` output handler, routing all `stdout` characters through `LCD_PutString()` — no UART peripheral is used.

```c
// bsp/lcd_printf.c
int __attribute__((__section__(".libc.write"))) write(int handle, void *buffer, unsigned int len) {
    LCD_PutString(buffer, len);
    return len;
}
```

---

### RTCC (Real-Time Clock and Calendar)

| Parameter | Value |
|---|---|
| Clock source | Secondary Oscillator (SOSC), enabled via `__builtin_write_OSCCONL(0x02)` |
| Initial value | Extracted from `__TIME__` / `__DATE__` compiler macros at build time |
| Register format | BCD (hardware); converted to decimal in `RTCC_BCDToDec()` on each read |
| Polling interval | Every main loop iteration |
| LCD update rate | Rate-limited to 170 ms by `ScreenUpdateEventHandler` flag |

---

## ⚙️ How the Firmware Works

1. **Reset & Initialisation** — On power-on reset, `SYS_Initialize()` configures the PMP interface and initialises the 16×2 LCD. Configuration bits (set in `system.c`) select the internal FRC oscillator (7.37 MHz), disable JTAG, enable Brown-out Reset, and lock PWM registers.

2. **Peripheral Setup** — `main()` enables LEDs D3 and D4 as GPIO outputs, S3 as a digital input, arms Timer3 for 1 ms periodic interrupts, seeds the hardware RTCC from the build timestamp, and configures ADC1 for software-triggered 10-bit conversion on AN20 (potentiometer).

3. **Main Super-Loop** — The infinite loop continuously:
   - Samples the potentiometer via `ADC_Read10bit()` (0–1023).
   - Reads the current time from the RTCC hardware registers.
   - If either value has changed **and** the 170 ms LCD refresh gate (`allowScreenUpdate`) is open, formats and writes a `printf` string to the LCD: `Time HH:MM:SS   Pot = NNNN`.
   - Toggles LED_D3 (heartbeat) if the 500 ms `toggleBlinkAlive` flag was set by the Timer3 ISR.
   - Reflects the instantaneous state of button S3 on LED_D4.

4. **ISR-Driven Timing** — The Timer3 ISR (`_T3Interrupt`) fires every 1 ms and dispatches registered callbacks at their configured periods. Callbacks set `volatile bool` flags read safely in the main loop — a standard bare-metal pattern for ISR-to-foreground communication.

---

## 🔭 Oscilloscope Results

All captures were taken on the Explorer 16/32 development board during the internship.

| # | Filename | Description |
|---|---|---|
| 1 | `1 - 10 MHz Reference Clock.bmp` | 10 MHz reference clock signal verified |
| 2 | `2 - Timer3 vs ADC Overview.bmp` | Timer3 trigger event vs. ADC conversion window |
| 3 | `3 - Timer3 to ADC Delay.bmp` | Delay measurement from Timer3 edge to ADC start-of-conversion |
| 4 | `4 - Complementary PWM Overview.bmp` | Complementary PWM output pair (high- and low-side) |
| 5 | `5 - Dead Time Verification.bmp` | Dead-time gap between complementary PWM transitions |

---

## 🔧 Build and Flash Instructions

### Prerequisites

- [MPLAB X IDE](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide) v5.50 or later
- [MPLAB XC16 Compiler](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers) v1.60 or later
- Microchip Explorer 16/32 Development Board with the dsPIC33EP512GM710 PIM installed
- MPLAB SNAP, PICkit 4, or compatible ICSP programmer connected to PGD1/PGC1

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/<your-username>/dspic33ep512gm710-explorer-demo.git
```

**2. Open the project in MPLAB X IDE**
- `File → Open Project`
- Navigate to `dspic33ep512gm710_pim.x/`
- Select the `.X` project folder → click **Open Project**

**3. Verify the toolchain**
- Right-click the project → `Properties → Compiler Toolchain`
- Confirm **XC16** is selected and points to your installed compiler

**4. Set the programmer/debugger**
- Right-click the project → `Properties → Hardware Tool`
- Select your connected programmer (PICkit 4 / SNAP / ICD 4)

**5. Build**
```
Production → Build Main Project   (Ctrl+F11)
```

**6. Flash**
```
Production → Make and Program Device   (F6)
```

**7. Observe on hardware**
- LCD displays a live clock and the potentiometer ADC value
- LED D3 blinks at 1 Hz (500 ms on / 500 ms off)
- Hold S3 to illuminate LED D4

> 💡 The RTCC is seeded at compile time from `__TIME__`. Rebuild and reflash to update the starting timestamp.

---

## 📂 Project Structure

```
embedded-systems/
│
├── README.md
├── .gitignore
│
├── dspic33ep512gm710_pim.x/          # MPLAB X project root
│   ├── main.c                         # Application entry point & main loop
│   ├── system.c                       # Config bits, SYS_Initialize(), trap ISRs
│   ├── io_mapping.h                   # Symbolic LED/button name aliases
│   ├── Makefile                       # MPLAB X generated build script
│   │
│   ├── bsp/                           # Board Support Package
│   │   ├── adc.c / adc.h             # ADC1 driver — 10-bit potentiometer read
│   │   ├── buttons.c / buttons.h     # Push-button GPIO input driver
│   │   ├── lcd.c / lcd.h             # 16x2 LCD driver (PMP, 8-bit mode)
│   │   ├── lcd_printf.c              # stdout -> LCD write() syscall redirect
│   │   ├── leds.c / leds.h           # LED GPIO output driver (D3-D10)
│   │   ├── power.h                   # Power source abstraction (stub macro)
│   │   ├── print_lcd.h               # PRINT_* macro wrappers over LCD API
│   │   ├── rtcc.c / rtcc.h           # RTCC hardware driver (BCD/decimal)
│   │   └── timer_1ms.c / timer_1ms.h # Timer3 1ms tick + callback scheduler
│   │
│   └── nbproject/                     # MPLAB X IDE metadata (auto-generated)
│       ├── configurations.xml
│       └── project.xml
│
├── oscilloscope/                      # Waveform captures (oscilloscope)
│   ├── 1 - 10 MHz Reference Clock.bmp
│   ├── 2 - Timer3 vs ADC Overview.bmp
│   ├── 3 - Timer3 to ADC Delay.bmp
│   ├── 4 - Complementary PWM Overview.bmp
│   └── 5 - Dead Time Verification.bmp
│
└── docs/                              # Reference documents
    ├── dsPIC33EPXXXGM3XX6XX7XX Data Sheet.pdf
    ├── Explorer 1632 Schematics.pdf
    ├── ITR-Report.docx
    └── Project Diary.pdf
```

---

## 📈 Learning Outcomes

- Configured **Timer3** as a 1 ms tick source with automatic prescaler selection, multi-client callback dispatch, and safe ISR-to-main `volatile` flag communication.
- Implemented **bare-metal ADC1** control: channel selection via `AD1CHS0`, software-triggered conversion with acquisition delay, and result polling via `AD1CON1bits.DONE`.
- Driven a **16×2 LCD** over the **Parallel Master Port (PMP)** in 8-bit mode, including command/data address multiplexing (`PMADDR`), timing management, and cursor control.
- Redirected `printf()` to LCD by overriding the **XC16 `libc` `write()` syscall** via the `.libc.write` linker section — enabling formatted output without a UART.
- Initialised and polled the **RTCC hardware module**, including BCD↔decimal conversion and build-time timestamp seeding from `__DATE__`/`__TIME__` macros.
- Programmed **configuration bits** (`#pragma config`) for oscillator selection (FRC), JTAG disable, Brown-out Reset, PWM key sequence lock, and WDT settings.
- Verified peripheral waveforms using an **oscilloscope**: 10 MHz reference clock, Timer3/ADC timing relationship, complementary PWM with dead-time.
- Gained hands-on experience with the **MPLAB X IDE**, **XC16 toolchain**, and the **Explorer 16/32 development platform** in a professional power-electronics internship environment.

---

## 🚀 Future Improvements

- [ ] **PWM Firmware** — Add High-Speed PWM module configuration for complementary output with programmable dead-time, extending the oscilloscope experiments already documented.
- [ ] **UART Driver** — Stream ADC and RTCC data over UART to a host terminal for data logging without LCD limitations.
- [ ] **Interrupt-Driven ADC** — Replace busy-wait conversion polling with a Timer-triggered, interrupt-driven ADC for deterministic and CPU-efficient sampling.
- [ ] **DMA** — Transfer ADC results to a buffer via DMA without CPU intervention, freeing the main loop for other tasks.
- [ ] **Button Debounce** — Implement a software debounce filter inside the Timer1ms callback to suppress contact-bounce artefacts.
- [ ] **NVM Storage** — Persist RTCC calibration or ADC baseline values across power cycles using on-chip Flash or EEPROM.

---

## 📜 License

The Board Support Package (BSP) source files in `bsp/` are derived from Microchip Technology's Explorer 16/32 demonstration firmware and are licensed under the **Apache License, Version 2.0**.

```
Copyright 2016 Microchip Technology Inc. (www.microchip.com)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```

---

<div align="center">

**Developed during an Embedded Systems Internship at ERAM Power Electronics**

*Microchip dsPIC33EP512GM710 · Explorer 16/32 Development Board*

</div>
