# CR95HF NFC tool (MB1054A)

- `firmware/` – STM32F103CB as a USB CDC to SPI bridge to the CR95HF (libopencm3).
- `pc/` – WinForms program: read a tag, show it as hex, write changed blocks back.

Supported: ISO 15693 and NTAG/Ultralight (read and write), MIFARE Classic, 14443A type 4, 14443B and FeliCa (UID only).

## Build and flash the firmware

You need the Arm GNU Toolchain, `make` and Git Bash (libopencm3 is cloned on the first build).

```bash
cd nfc-cr95hf/firmware && make && make flash
```

Determined on the board: USB pull-up through PB0 (active low), CR95HF on SPI1 (PA4 NSS, PA5–7). The firmware finds the pin for the wake-up signal (IRQ_IN) itself at the start (command `F1` reports the connection found). Tested with a MIFARE Ultralight EV1: reading and writing work.

Test on the command line (`--write` changes the last user block and restores it):

```bash
nfc-cr95hf/pc/bin/Debug/net10.0-windows/Cr95hfTool.exe --write          # the port is detected automatically, optionally give COMx
```

## PC software

```bash
dotnet run --project nfc-cr95hf/pc
```

The program finds the MB1054A itself (USB ID 0483:5740) and connects, also after plugging it in again. A tag placed on it is read automatically and shown with a short animation. Then change hex values and press **Zurückschreiben** (write back). Blocks marked grey (manufacturer data and configuration) are locked.

**Cloning:** place the source tag, **Speichern…** (save; text file `*.nfc`), place the target tag, **Klonen aus Datei…** (clone from file). Only the writable blocks of the target tag are written; UID and configuration stay unchanged.
