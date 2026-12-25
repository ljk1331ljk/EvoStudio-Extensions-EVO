# EvoIDE extensions for the EVO X1 robots

Blocks that are not in the default EVO toolbox of [EvoIDE](https://evo-studio-browser-ide.replit.app/), as
[extensions](FORMAT.md):

| Extension | Blocks | What it is |
| --- | --- | --- |
| `mecanum` | 14 | Four-wheel mecanum drive (`EvoMecanum`), for the EVO X1E and X1P |
| `controller` | 6 | The Bluetooth game controller (`EvoGameController`) |
| `espnow` | 9 | ESP-NOW radio messages between ESP32 boards |

EvoIDE lists this repo under **🧩 Extensions** in EVO programs. Press **Add**, then **Use in this program**. A program that
uses an extension carries a copy of it, so it opens on any computer.

An extension is data, not a program: EvoIDE only fills in each block's Python template. Make your own the same way:
add a `something.extension.json` (keep `"targets": ["evo"]`) and see [FORMAT.md](FORMAT.md).
