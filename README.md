# fujifilm-x-pro1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-PRO1** (`FPUPDATE.DAT`, v3.130).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-PRO1** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v3.130, 38.27 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `709e26f6dd77e922660010628fb20937b269be871b188b8810eb2cb4d5d33236` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x10025c.bin` | `0x10025c` | 32-bit | `0x774000` | `0x8554c4` | 1 | `decompiled/stream_00_0x10025c.c.gz` |
| `stream_01_0x24025c.bin` | `0x24025c` | 32-bit | `0xe0ec80` | `0xf57540` | 1 | `decompiled/stream_01_0x24025c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
