# The Doorbell That Reads Your Hand — Team 17 (Students on Chips)

AI255TBD Edge AI · Assignments 3 and 4 (combined) · ESP32-S3-DevKitC-1 N16R8
Neetu Aekabote · Shreyash Singh · Aayushi Shah · Piyush Devadas

The kit's original instructions are in [KIT_README.md](KIT_README.md).

## What is here

| File | What it is |
|---|---|
| `doorbell_gesture.ipynb` | The notebook with all outputs: tasks 1–9 and our four TODO functions |
| `model_float.npz`, `model_ptq8.npz`, `model_ptq2.npz`, `model_qat2.npz` | The four models |
| `results_float.json`, `results_ptq8.json`, `results_ptq2.json`, `results_qat2.json` | Board measurements from `run_on_board.py` |
| `gestures.png`, `ptq_vs_qat.png`, `placement.png`, `verdict.png` | The four plots |
| `doorbell_gesture/` | The sketch as uploaded (`model.h` currently holds `qat2`, the last model uploaded; `python export_model.py model_<name>.npz` writes the others) |

## Results

Float model: 600 → 64 → 32 → 6, 40,742 parameters, **0.908** on 120 held-out windows.

| Weight bits | 8 | 6 | 4 | 3 | 2 |
|---|---|---|---|---|---|
| PTQ | 0.908 | 0.908 | 0.900 | 0.917 | 0.583 |
| QAT | 0.900 | 0.917 | 0.892 | 0.900 | 0.833 |

| Model | Stored (B) | Board accuracy (c) | Same as our `int_forward` (c) | Fastest | Where |
|---|---|---|---|---|---|
| float | 162,968 | 0.908 | 120/120 | 2,241.8 µs | SRAM + c |
| ptq8 | 41,048 | 0.908 | 120/120 | 758.2 µs | SRAM + simd |
| ptq2 | 41,048 | 0.583 | 120/120 | 758.3 µs | SRAM + simd |
| qat2 | 41,048 | 0.833 | 120/120 | 758.3 µs | SRAM + simd |

ESP-NN SIMD is 4.31× faster than our C loop (ESP-NN ansi 1.46×). **We would ship ptq8, in SRAM, with the SIMD kernel.**

## Setup used

- Python 3.12.10; Arduino core **esp32 3.3.3** (4.0.0 had no ESP-NN).
- Board options: ESP32S3 Dev Module, USB CDC On Boot: Enabled, PSRAM: OPI PSRAM, **USB Mode: USB-OTG (TinyUSB)**. In the default Hardware CDC mode, Windows held back board replies that were a multiple of 64 bytes, so commands received the previous answer.
- Board on **COM7**; uploads through the CH343 port (**COM5**).

```
python export_model.py model_ptq8.npz
(upload doorbell_gesture/doorbell_gesture.ino)
python run_on_board.py --team 17 --port COM7
```
