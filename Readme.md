# `README.md`

````md
# Memory Optimized LED Driver using STM32F411CEU6

## Overview

This project demonstrates a memory-optimized LED driver implementation on the STM32F411CEU6 microcontroller using STM32CubeIDE and STM32CubeMX.

The application controls multiple LEDs connected to:
- PA5
- PA6
- PA7

using a lightweight state machine architecture with:
- static allocation only
- minimal stack usage
- no dynamic memory allocation
- UART logging for debugging and monitoring

The project is designed to study:
- embedded memory optimization
- stack analysis
- linker configuration
- efficient state management on Cortex-M4 MCUs

---

# Features

- GPIO LED control
- Sequential LED pattern
- All LEDs ON/OFF modes
- UART logging at 115200 baud
- Static memory allocation only
- Heap disabled
- Reduced stack allocation
- Runtime stack watermarking
- GDB-based stack analysis
- `.map` file memory inspection

---

# Hardware Requirements

- STM32F411CEU6 board (Black Pill or equivalent)
- ST-Link programmer/debugger
- USB-UART converter (optional for UART logs)
- LEDs connected to:
  - PA5
  - PA6
  - PA7

---

# Software Requirements

- STM32CubeIDE
- STM32CubeMX
- STM32CubeProgrammer
- arm-none-eabi-gcc
- GDB debugger

---

# Pin Configuration

| Peripheral | Pin | Description |
|---|---|---|
| GPIO | PA5 | LED1 |
| GPIO | PA6 | LED2 |
| GPIO | PA7 | LED3 |
| USART1_TX | PA9 | UART Logging |

---

# UART Configuration

| Parameter | Value |
|---|---|
| Baud Rate | 115200 |
| Data Bits | 8 |
| Stop Bits | 1 |
| Parity | None |

---

# Project Structure

```text
.
├── Core
│   ├── Inc
│   ├── Src
│   │   ├── main.c
│   │   ├── gpio.c
│   │   ├── usart.c
│   │   └── stm32f4xx_it.c
│   └── Startup
│       └── startup_stm32f411ceux.s
│
├── Debug
│   ├── project.map
│   └── project.elf
│
├── STM32F411CEUX_FLASH.ld
├── project.ioc
└── README.md
````

---

# STM32CubeMX Configuration

## GPIO

Configure:

* PA5 → GPIO_Output
* PA6 → GPIO_Output
* PA7 → GPIO_Output

## USART1

Configure:

* PA9 → USART1_TX
* Mode → Asynchronous
* Baud Rate → 115200

---

# Memory Optimization Strategy

## Static Allocation

The project avoids dynamic memory allocation completely.

Used:

```c
static uint8_t buffer[64];
```

Avoided:

```c
malloc()
calloc()
free()
realloc()
```

---

# Heap and Stack Optimization

The linker script controls stack and heap sizes.

File:

```text
STM32F411CEUX_FLASH.ld
```

Modified values:

```ld
_Min_Heap_Size = 0x0;
_Min_Stack_Size = 0x100;
```

Result:

* Heap disabled
* Stack reduced to 256 bytes

---

# LED State Machine

The driver uses a lightweight state machine:

```c
typedef enum
{
    LED_SEQ,
    LED_ALL_ON,
    LED_ALL_OFF

}LED_State_t;
```

States:

1. Sequential blink
2. All LEDs ON
3. All LEDs OFF

---

# Build Instructions

## 1. Open Project

Open STM32CubeIDE and import/open the project.

---

## 2. Generate Code

If `.ioc` changes:

```text
Project → Generate Code
```

---

## 3. Build Project

```text
Project → Build Project
```

or:

```text
Ctrl + B
```

---

# Flashing the Firmware

Connect:

* ST-Link
* Target board

Run:

```text
Run → Debug
```

or:

```text
Run → Run
```

---

# UART Monitoring

Use any serial terminal:

* PuTTY
* TeraTerm
* minicom

Settings:

```text
115200 8N1
```

Expected output:

```text
SEQ MODE
ALL ON
ALL OFF
```

---

# Stack Usage Analysis

## Runtime Stack Watermarking

The stack is filled using a known pattern:

```c
#define STACK_PATTERN 0xAA
```

Unused stack memory remains `0xAA`.

Overwritten bytes indicate actual stack usage.

---

# GDB Debugging

Useful commands:

```gdb
monitor reset halt
info registers sp
```

---

# .map File Analysis

After build:

Open:

```text
Debug/project.map
```

Search:

```text
._user_heap_stack
```

to inspect:

* stack reservation
* heap reservation
* RAM usage

---

# Compiler Optimization

Recommended optimization level:

```text
-Os
```

Set from:

```text
Project Properties → C/C++ Build → Settings
```

---

# STM32F411CEU6 Specifications

* ARM Cortex-M4F
* 100 MHz CPU
* 512 KB Flash
* 128 KB SRAM
* Hardware FPU

---

# Learning Objectives

This project helps understand:

* embedded memory optimization
* stack/heap management
* linker scripts
* static allocation
* lightweight state machines
* UART debugging
* STM32CubeIDE workflow
* Cortex-M4 embedded debugging

---

# References

* STM32F411 Reference Manual (RM0383)
* STM32F411 Datasheet
* STM32CubeIDE Documentation
* ARM Cortex-M4 Technical Reference Manual

---

# License

This project is intended for educational and embedded systems learning purposes.

```
```
