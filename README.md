# STM32 Oscilloscope

## Overview

This project aims to build a functional 2-channel oscilloscope using an STM32F411CEU6 microcontroller. The goal is a usable instrument with real, measured performance.

## Hardware
- **MCU:** STM32F411CEU6
- **Display:** TBD
- **Signal source for calibration/testing:** TBD

## Design decisions
This project was originally built around the STM32F103C8T6, but was moved to the STM32F411CEU6 to address two hard limits the F103 ran into: ADC sample rate and the lack of native USB.

The F411 has three ADC peripherals (ADC1, ADC2, ADC3). Each can only digitize one input at a time, but can "scan" multiple pins in quick succession, not simultaneously. Since a scope needs to preserve accurate phase/timing relationships between channels, this project dedicates one ADC peripheral per channel rather than time-multiplexing a single ADC. This project remains limited to 2 channels by choice, even though a third ADC is available.

The F411's ADC has a max clock of 36MHz, with a fastest total conversion time of 15 ADC clock cycles, giving a max sample rate of ~2.4 MSa/s per channel. At 10x oversampling, this yields a usable bandwidth of ~240kHz — better than the F103's 100kHz, hopefully placeing it on par with low budget portable digital oscilliscopes

The F411 also has native USB and 128KB of RAM versus the F103's 20KB, which reopens the onboard-display option by making a full framebuffer feasible.

## Limitations
- **2 channels maximum** — a design choice, not a hardware limit (the F411 has 3 ADC peripherals)
- **Bandwidth/sample rate ceiling** — ~240kHz

### Display output:
**Option A: Onboard LCD (ST7789 1.54" 240x240 SPI TFT)**
- Pros: no PC required, immediate visual feedback; F411's 128KB RAM can now hold a full framebuffer
- Cons: SPI bandwidth still limits refresh rate at higher resolutions

**Option B: Stream to PC over USB**
- Pros: simpler firmware, offloads rendering/UI to PC software, easier to add features like FFT view or data logging later; F411's native USB means no external USB-serial adapter needed
- Cons: tethers the instrument to a computer