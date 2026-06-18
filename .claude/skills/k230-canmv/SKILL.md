---
name: k230-canmv
description: Use whenever writing code or making suggestions for the K230 CanMV MicroPython platform, especially for vision and UART communication in this project.
---

# K230 CanMV Platform Knowledge

## Overview

The K230 CanMV platform runs a specific variant of MicroPython. It has severe API differences compared to standard OpenMV/MicroPython. **DO NOT** assume standard APIs work. Use this skill as your absolute source of truth for K230 code generation.

## 🚨 Critical Known Pitfalls (Must Read)

### 1. UART Initialization
**NEVER** use positional arguments for `machine.UART`. Positional arguments swap `parity` and `stop` on CanMV, causing unexplainable byte drops when communicating with strict 8N1 devices (like STM32).
*   ❌ Bad: `UART(UART.UART3, 9600, 8, 1, 0, timeout=1000)`
*   ✅ Good: `UART(UART.UART3, baudrate=9600, bits=UART.EIGHTBITS, parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)`

### 2. Sensor APIs (Unsupported)
The CanMV `media.sensor` object lacks many standard OpenMV methods. Calling them throws exceptions at runtime.
*   ❌ Unsupported: `sensor.set_auto_exposure(True)`
*   ❌ Unsupported: `sensor.set_auto_gain(True)`
*   ❌ Unsupported: `sensor.set_auto_whitebal(True)`
*   ✅ Good: Wrap them in `try/except` if you must attempt to call them, but expect them to fail.

### 3. Display / LCD
*   ST7701 screen is hardcoded to `640x480` (`Display.init(Display.ST7701, width=640, height=480, to_ide=True)`).
*   If sensor resolution is smaller (e.g., `QVGA 320x240`), you must draw it offset to center it: `Display.show_image(img, x=160, y=120)`.

### 4. Hough Circles / cv_lite
*   `img.find_circles()` can be extremely slow.
*   **Hardware Acceleration**: K230 has `cv_lite` module for hardware-accelerated OpenCV functions.
*   ✅ Good: `cv_lite.rgb888_find_circles(shape, img_numpy, dp, min_dist, param1, param2, min_r, max_r)`
*   *Note*: `cv_lite` requires passing the image as a numpy array (`img.to_numpy_ref()`).

## Project Specifics

### Resolution Options
*   `QVGA` (320x240): Fast, recommended when FPS drops.
*   `VGA` / `640x360` (16:9 natively matches gc2093 sensor): Better detail but lower FPS.

### UART Protocol (Project specific)
The project uses a custom 9-byte Protocol B between K230 and STM32.
*   **K230 TX (Protocol B):** `0x66, flags, r_cx>>1, r_cy, g_cx>>1, g_cy, b_cx>>1, b_cy, 0x77`
    *   Coordinates are right-shifted by 1 (`>> 1`) to fit in 8 bits, STM32 left-shifts (`<< 1`) to reconstruct.
*   **STM32 TX (Command):** `0x66, unit, target, checksum` (where checksum is `~(0x66 + unit + target) & 0xFF`)
*   Pins: `IO32` (TX), `IO33` (RX).

## Standard Boilerplate for Main.py

```python
import time, os
from machine import UART, FPIOA
from media.sensor import *
from media.display import *
from media.media import *

# 1. IO Routing for UART3
fpioa = FPIOA()
fpioa.set_function(32, FPIOA.UART3_TXD)
fpioa.set_function(33, FPIOA.UART3_RXD)

# 2. STRICT UART INIT (Keyword args only!)
uart = UART(UART.UART3, baudrate=9600, bits=UART.EIGHTBITS,
            parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)

# 3. Sensor Init
sensor = Sensor(id=2, width=1920, height=1080, fps=60)
sensor.reset()
sensor.set_framesize(width=320, height=240)
sensor.set_pixformat(Sensor.RGB565) # Or RGB888 if using cv_lite

# DO NOT rely on auto exposure/gain/whitebal
try: sensor.set_auto_exposure(True)
except: pass

# 4. Display Init
Display.init(Display.ST7701, width=640, height=480, to_ide=True)
MediaManager.init()
sensor.run()
```
