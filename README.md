# GridTest — PCB Design, Schematic & Gerbers (HH 4.0)

Carrier PCB design files for **GridTest** — a low-cost, Gerber-driven universal-grid bare PCB electrical tester (**Team 02 · Zeroes**, Problem Statement 10).

- **Demo Video:** https://youtu.be/pIrQina_RH4?si=ijdruz-9N469hi0F

## All Project Repositories

| Repository | Contents |
| :--- | :--- |
| **Code & Web Workbench** | https://github.com/satha027/Hardware_Hackathon4.0_Grid-Test_Code |
| **3D CAD Models (STL)** | https://github.com/satha027/Hardware_Hackathon4.0_Grid-Test_CAD |
| **ESP-IDF Firmware (FirmGen)** | https://github.com/satha027/Hardware_Hackathon4.0_Grid-Test_Frimware |
| **PCB & Schematic** *(this repo)* | https://github.com/satha027/Hardware_Hackathon4.0_Grid-Test_PCB |

## Included Files

| File | Description |
| :--- | :--- |
| [`Team - 02 - Zeroes.epro2`](Team%20-%2002%20-%20Zeroes.epro2) | Complete EasyEDA Pro v2 project (schematic + PCB layout) |
| [`SCH_Schematic4_2026-12-19.pdf`](SCH_Schematic4_2026-12-19.pdf) | Full carrier PCB schematic (`Schematic4`, Rev V1.0) |
| [`Gerber_PCB4_2026-12-17.zip`](Gerber_PCB4_2026-12-17.zip) | Fabrication Gerber & drill bundle (`PCB4`) |

## Carrier PCB Highlights (`Schematic4` · Rev V1.0)

- **3× PCBCUPID Glyph-C6 (`ESP32-C6`) sockets:** `U1` (Z-axis, LEDs, buzzer, limits, 11 probes), `U2` (MG90S servo, I2C master, 16 direct probes + 1 spare TX), `U3` (Y-axis, 16 direct probes).
- **3× `16×2 LCD` PCF8574 I2C backpack headers:** `H1` (`A0` shorted → `0x26`), `H2` (`A1` shorted → `0x25`), `H3` (open → `0x27`), supplying 21 expanded probe channels (`P0=RS, P1=RW, P2=EN, P4–P7=D4–D7`; `P3` backlight unused).
- **64× `2.2 kΩ` series protection resistors** across every probe channel (passive bare-PCB continuity only; `INPUT_PULLUP` / `0xFF` idle).
- **Actuator & I/O headers:** `U4` (`XH2.54-4P` Z stepper `A0–A3`), `U12` (`XH2.54-4P` Y stepper `1A0–1A3`), `U13` (`XH2.54-4P` I2C bus + `3.3 V` supply to `H1–H3`), `U22` (MG90S servo on `D19` + `5 V`), `U36`/`U37` (lid limit switches on `D21`/`D20`), `L1`/`L2` (Red/Green LEDs on `D14`/`D15`), `BUZZER1` (`D18`).

## 8×8 Matrix Probe Mapping (`R1C1–R8C8`)

```text
R1: 2rs    3d7    3d6    3d5    3d4    3en    3rw    3rs
R2: 3gmiso 3grx   3gtx   3gscl  3gsda  3gd8   3gd7   3gd6
R3: 3gd9   3gd15  3gd14  3gd18  3gd19  3gd20  3gsck  3gmosi
R4: 1gscl  1d7    1d6    1d5    1d4    1en    1rw    1rs
R5: 1gd6   1gsda  2d7    2d6    2d5    2d4    2en    2rw
R6: 1gd9   1gd19  1gmosi 1gmiso 1grx   1gtx   1gd8   1gd7
R7: 2gd9   2gd8   2gd7   2gd6   2ga0   2ga1   2ga2   2ga3
R8: 2gd14  2grx   2gd15  2gd18  2gd20  2gsck  2gmosi 2gmiso
```

- `1g` = `U1` (11 ch) · `2g` = `U2` (16 ch) · `3g` = `U3` (16 ch) · `1` = `H1` (`0x26`, 7 ch) · `2` = `H2` (`0x25`, 7 ch) · `3` = `H3` (`0x27`, 7 ch) → **64/64 unique channels**.

## Electrical Safety Notes

- Power **`H1/H2/H3` at `3.3 V`** via `U13` pin 3 (common `GND` pin 4) to match ESP32-C6 logic levels with no level shifter needed.
- Power **`ULN2003` stepper drivers and `MG90S` servo at `5.0 V`** with a shared `GND` to `U1`/`U3`.
- Test **passive unpowered bare PCBs only**.
