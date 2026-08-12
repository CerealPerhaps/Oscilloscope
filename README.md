# STM32 Oscilloscope

## Overview

This project aims to build a functional 2-channel oscilloscope using an STM32F103C8T6 microcontroller. The goal is a usable instrument with real, measured performance.

## Hardware
- **MCU:** STM32F103C8T6
- **Display:** TBD
- **Signal source for calibration/testing:** TBD


## Design decisions
The F103 has two ADC peripherals (ADC1 and ADC2). Each ADC peripheral can only digitize one input at a time, however, each peripheral can run a "scan" to quickly sample multiple pins in quick succession, but not simultaneously. Since a scope needs to preserve accurate phase/timing relationships between channels, this project dedicates one ADC peripheral per channel rather than time-multiplexing a single ADC. Limiting this project to only taking 2 channels.

Moreover, the STM32F103C8T6's ADC has a max clock of 14MHz, but its fastest total conversion time is 14 ADC clock cycles, giving a max sample rate of 1 MSa/s per channel. At 10x oversampling, this yields a usable bandwidth of only 100kHz — far short of this project's 1MHz target

## Limitations
- **2 channels maximum** — hard limit imposed by the F103 having exactly two ADC peripherals
- **Bandwidth/sample rate ceiling** — 100kHz

### Display output:
**Option A: Onboard LCD (ST7789 1.54" 240x240 SPI TFT)**
- Pros: no PC required, immediate visual feedback
- Cons: SPI bandwidth limits refresh rate at higher resolutions; F103's ~20KB RAM can't hold a full framebuffer

**Option B: Stream to PC over USART-to-USB bridge**
- Pros: simpler firmware, offloads rendering/UI to PC software, easier to add features like FFT view or data logging later
- Cons: requires an external USB-serial adapter, tethers the instrument to a computer; native USB was considered but requires an HSE crystal, which this board does not have populated, ruling it out