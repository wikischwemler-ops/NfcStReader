# NfcStReader

Liest und beschreibt NFC-Tags am PC mit dem ST-Board **MB1054A** (STM32F103CB und CR95HF). Das Windows-Programm findet das Board selbst, liest einen aufgelegten Tag sofort ein und zeigt ihn in Hex. Geänderte Werte lassen sich zurückschreiben, ganze Tags speichern und klonen.

## Kurz gesagt

- Lesen und Schreiben: ISO 15693 und NTAG/Ultralight
- Nur die Kennung (UID): MIFARE Classic, 14443A Typ 4, 14443B und FeliCa
- Herstellerdaten und Konfiguration sind gegen Überschreiben gesperrt

## Aufbau

| Ordner | Inhalt |
|---|---|
| [`nfc-cr95hf/firmware`](nfc-cr95hf/firmware) | Firmware für den STM32F103CB (libopencm3) |
| [`nfc-cr95hf/pc`](nfc-cr95hf/pc) | Windows-Programm (.NET, WinForms) |

Bauen, Flashen und Bedienung: [nfc-cr95hf/README.md](nfc-cr95hf/README.md). Branch-Namen: [docs/branch-naming-setup.md](docs/branch-naming-setup.md).
