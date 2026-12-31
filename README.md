# NfcStReader

Reads and writes NFC tags on the PC with the ST board **MB1054A** (STM32F103CB and CR95HF). The Windows program finds the board by itself, reads a tag as soon as it is placed on it and shows it in hex. Changed values can be written back, whole tags can be saved and cloned.

![NfcStReader: the whole window](docs/images/hauptfenster.png)

## Key points

- Read and write: ISO 15693 and NTAG/Ultralight
- Identifier (UID) only: MIFARE Classic, 14443A type 4, 14443B and FeliCa
- Manufacturer data and configuration are protected against overwriting

## Structure

| Folder | Content |
|---|---|
| [`nfc-cr95hf/firmware`](nfc-cr95hf/firmware) | Firmware for the STM32F103CB (libopencm3) |
| [`nfc-cr95hf/pc`](nfc-cr95hf/pc) | Windows program (.NET, WinForms) |

Building, flashing and use: [nfc-cr95hf/README.md](nfc-cr95hf/README.md). Branch names: [docs/branch-naming-setup.md](docs/branch-naming-setup.md).
