# DMA_With_Interrupt (STM32F103 example)

A small STM32F1 (STM32F103) example project demonstrating how to use DMA together with interrupt-driven handlers using the STM32Cube HAL. The repository includes both a GCC/Makefile build and a Keil MDK (EWARM) project, plus the HAL/CMSIS drivers needed to build the example.

## Features
- Example setup for DMA transfers with interrupt handling
- Uses STM32Cube (STM32F1xx HAL) and CMSIS drivers
- Keil uVision project included (EWARM folder)
- GNU ARM Makefile for building with arm-none-eabi toolchain
- Linker script and startup files included
- Pre-built artifacts in `build/` (elf/hex/bin/map)

## Target board / MCU
- STM32F103 series (board/variant tested against STM32F103xB, check `STM32F103xx_FLASH.ld`, startup files, and project settings)

---

## Stack
- **Language(s):** C (primary), Assembly (startup)
- **Framework / runtime:** STM32Cube HAL (STM32F1xx)
- **Notable libraries:** CMSIS, STM32F1xx HAL drivers (included under `Drivers/`)

## Repository layout
```
.D/
├─ .mxproject                 (project metadata)
├─ DMA_Interrupt.ioc          (STM32CubeMX project file)
├─ Makefile                   (GCC/Make build rules)
├─ STM32F103xx_FLASH.ld       (linker script)
├─ startup_stm32f103xb.s      (startup assembly; also in EWARM/)
├─ Core/
│  ├─ Inc/
│  │  ├─ main.h
│  │  ├─ stm32f1xx_hal_conf.h
│  │  └─ stm32f1xx_it.h
│  └─ Src/
│     ├─ main.c
│     ├─ stm32f1xx_hal_msp.c
│     ├─ stm32f1xx_it.c
│     ├─ syscalls.c
│     ├─ sysmem.c
│     └─ system_stm32f1xx.c
├─ Drivers/
│  ├─ CMSIS/                   (CMSIS headers and core)
│  └─ STM32F1xx_HAL_Driver/    (HAL drivers)
├─ EWARM/
│  ├─ DMA_Interrupt.ewp        (Keil project)
│  ├─ DMA_Interrupt.ewd
│  └─ startup_stm32f103xb.s
├─ build/                      (build outputs: .elf, .bin, .hex, .map, object files)
└─ README.md                   (this file)
```

How it fits together:
- `Core/Src/main.c` contains the project entry point and peripheral/DMA initialization.
- Interrupt handlers live in `Core/Src/stm32f1xx_it.c` with declarations in `Core/Inc/stm32f1xx_it.h`.
- HAL drivers and CMSIS are located under `Drivers/` and are used by the application code.
- The Keil EWARM project in `EWARM/` allows building inside Keil MDK; the Makefile builds with arm-none-eabi GCC.
- Linker script (`STM32F103xx_FLASH.ld`) and startup assembly ensure correct memory layout and vector table.

---

## Prerequisites
- For GCC/Make build:
  - GNU make
  - arm-none-eabi toolchain (gcc, ld, objcopy, gdb) — recommended: arm-none-eabi-gcc from ARM GNU Toolchain
  - A programmer/debugger (ST-Link, J-Link, etc.)
  - Optional: `st-flash` (from stlink-tools) or `openocd`
- For Keil build:
  - Keil MDK (uVision) with ARM toolchain
  - ST-Link or other supported programmer

---

## Build (GNU Make)
From the repository root:

1. Clone the repo:
   ```bash
   git clone https://github.com/anassaahi/DMA_With_Interrupt.git
   cd DMA_With_Interrupt
   ```

2. Build:
   ```bash
   make
   ```
   - Outputs are placed in `build/` (e.g. `build/DMA_Interrupt.elf`, `build/DMA_Interrupt.bin`, `build/DMA_Interrupt.hex`).

3. Clean:
   ```bash
   make clean
   ```

Notes:
- The Makefile in this repo already references the included HAL source and the project layout. If your arm toolchain is not on PATH, set environment variables (e.g., `ARM_TOOLCHAIN_PATH`) or adjust the Makefile.

---

## Build (Keil MDK / EWARM)
1. Open `EWARM/DMA_Interrupt.ewp` in Keil uVision.
2. Select the correct target device (STM32F103xx) and toolchain if required.
3. Build the project with the Build button.
4. Program/debug using Keil's debug adapters (ST-Link/ULINK).

---

## Flashing the firmware
Using st-flash (from stlink tools), assuming ST-Link and `build/DMA_Interrupt.bin`:
```bash
st-flash write build/DMA_Interrupt.bin 0x8000000
```

Using OpenOCD + GDB:
```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg
# in another terminal:
arm-none-eabi-gdb build/DMA_Interrupt.elf
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) monitor reset init
(gdb) continue
```

Using Keil: use the Flash Download/Load option in the Debug session to program the device.

---

## Where to look / modifying the example
- Change DMA/peripheral settings in `Core/Src/main.c` and corresponding headers.
- Interrupt vectors and handlers in `Core/Src/stm32f1xx_it.c` and `Core/Inc/stm32f1xx_it.h`.
- HAL configuration in `Core/Inc/stm32f1xx_hal_conf.h`.
- STM32CubeMX configuration (if you want to regenerate code) is in `DMA_Interrupt.ioc`.

---

## Build artifacts & debugging
- `build/DMA_Interrupt.elf` — full ELF (useful for GDB)
- `build/DMA_Interrupt.bin` / `.hex` — ready to flash
- `build/*.map`, `*.lst` — linker maps and listings for inspection

---

## License
- HAL and CMSIS drivers include their own licenses in `Drivers/*/LICENSE.txt`. The repository itself does not include an explicit top-level license file; add one if you plan to make this public/publishable.

---

## Contributing / Notes
- If you want this README committed, I can prepare a PR that replaces the small existing README.md with this content.
- If you want detailed flash and debug instructions for a specific adapter (ST-Link vs J-Link) or CI-based builds, say which one and I will add precise commands.

---

## Try asking
- "Can you commit this README.md to the repository as a single change?"
- "Which exact board/STM32F103 variant are you using so I can add board-specific wiring and UART pins?"
- "Do you want step-by-step instructions for flashing via ST-Link CLI, OpenOCD, or Keil?"
