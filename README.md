# ESP32 Firmware Dump & Reverse Engineering  
## Beginner Hands‑On Lab

This repository documents a **step-by-step educational lab** designed to teach the **fundamentals of embedded firmware dumping and reverse engineering**, using an **ESP32** as the learning platform.

The goal is **not** to attack commercial devices, but to:
- understand how embedded firmware is structured
- learn how SPI flash memory works
- safely extract firmware for offline analysis
- build solid foundations for embedded security and reverse engineering

This lab is suitable for **beginners** with basic Linux knowledge.

---

## 🧪 Lab Overview

In this lab you will:

1. Access an ESP32 via UART
2. Identify the SPI flash chip
3. Dump the entire flash memory **safely (read-only)**
4. Perform a first static analysis of the firmware image

---

## 🔧 Hardware Requirements

- ESP32 development board  
  - Chip: **ESP32‑D0WD‑V3**
- USB‑to‑UART bridge (CP2102 / CH340)
- USB cable

No JTAG debugger is required.

---

## 💻 Software Environment

- **Omarchy Linux** (Arch‑based)
- Linux kernel with USB serial support

---

## 🛠️ Tools Used

- `esptool` v5.1.0
- `screen`
- `lsof`
- `binwalk`
- `strings`

---

## 🔌 Lab 1 – UART Access

### 1. Identify a stable serial device

ESP32 USB serial devices may change between `/dev/ttyUSB0`, `/dev/ttyUSB1`, etc.  
To avoid this, always use the **stable by‑id path**:

```bash
ls -l /dev/serial/by-id/
````

Example output:

```
usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0
```

👉 This path is stable and should always be used.

---

### 2. Open the serial console

```bash
screen /dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0 115200
```

* Press **RESET** on the ESP32
* Observe the boot log
* Exit correctly using:

```
CTRL + A
D
```

> ⚠️ Do **not** use `CTRL+A K` unless you want to forcibly kill the session and reset the device.

---

## 🔍 Lab 2 – Flash Identification

Identify the SPI flash memory connected to the ESP32:

```bash
esptool --port /dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0 flash-id
```

### Expected results

* ESP32 ROM bootloader communication working
* SPI flash detected
* Flash size: **4 MB**
* Flash voltage: **3.3V**

This confirms that the device is ready for safe read operations.

---

## 💾 Lab 3 – Full Flash Dump (Read‑Only)

Dump the entire SPI flash memory:

```bash
esptool --port /dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0 \
read_flash 0x00000 0x400000 full_flash.bin
```

### Explanation

* `0x00000` → start of flash
* `0x400000` → 4 MB total size
* `full_flash.bin` → output file

✅ This operation is **read‑only**
✅ The original firmware is **not modified**

Verify the dump:

```bash
ls -lh full_flash.bin
```

Expected size: ~4 MB

---

## 🔬 Lab 4 – First Firmware Analysis

### 1. Extract readable strings

```bash
strings full_flash.bin | less
```

This often reveals:

* log messages
* file paths
* URLs
* configuration values

---

### 2. Identify firmware structure

```bash
binwalk full_flash.bin
```

This helps locate:

* bootloader
* partition table
* application firmware
* embedded filesystems (SPIFFS / LittleFS)

---

## 🧠 What You Learn From This Lab

* UART communication on Linux
* Serial device debugging (`lsof`, `screen`)
* ESP32 ROM bootloader behavior
* SPI flash layout
* Safe firmware extraction techniques
* Foundations of embedded reverse engineering

---

## ⚠️ Disclaimer

This project is **for educational purposes only**.
Do not use these techniques on devices you do not own or without explicit authorization.

---

## 🚀 Next Steps

* Parse and decode the ESP32 partition table
* Extract and mount the filesystem
* Analyze the application firmware with Ghidra
* Learn ESP32 secure boot & flash encryption
* Introduce fault injection & hardware security concepts
