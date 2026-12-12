# ESP32 sensor board with a BME280

A small board (40 × 60 mm, 2 layers) with an ESP32-WROOM-32 and a BME280 for temperature, humidity and pressure. It runs from 5 V. I drew it in KiCad 7.

I wanted to go through a complete PCB design once on my own: schematic, footprints, layout, DRC and a BOM. The sensor part is simple on purpose, so I could focus on the board itself: power, reset, boot mode and the antenna area of the ESP32 module.

**Status:** the schematic and the layout are done and the DRC is clean. I haven't ordered the board yet, so nothing here has been tested on real hardware.

![PCB layout](docs/images/pcb_layout.png)

## Schematic

![Schematic](docs/images/schematic_rev_a.png)

The circuit has five parts:

- **Power:** 5 V comes in on J1, and an AMS1117-3.3 (U2) makes the 3.3 V rail for the ESP32 and the sensor. C1 is on the input, C2 and C3 on the output.
- **ESP32:** U1 with a reset button (SW1 on EN) and a boot button (SW2 on GPIO0).
- **Sensor:** the BME280 (U3) on I2C with 4.7 k pull-ups (R2, R3) and a 100 nF cap (C5).
- **LED:** a green LED (D1) with 1 k (R4) on GPIO2, so I can see that the firmware is running.
- **Programming:** J2 with GND, TX and RX for a 3.3 V USB-UART adapter.

## Pins

| Signal | ESP32 pin | Goes to |
|---|---|---|
| SDA | GPIO21 | BME280 SDI, 4.7 k pull-up |
| SCL | GPIO22 | BME280 SCK, 4.7 k pull-up |
| LED | GPIO2 | 1 k → D1 → GND |
| BOOT | GPIO0 | SW2 to GND |
| EN | EN | 10 k pull-up, 1 µF to GND, SW1 to GND |
| UART | GPIO1 / GPIO3 | J2 |

CSB of the BME280 is tied to 3.3 V so it runs in I2C mode, and SDO goes to GND, so the I2C address is 0x76.

## Why I did it this way

- **AMS1117 regulator.** It's cheap and easy for a 5 V input. It's a linear regulator though, so it wastes power. For a battery version I'd use a buck converter.
- **RC on EN.** The ESP32 needs EN to come up after the supply is stable. 10 k and 1 µF delay it enough for a clean power-on reset.
- **Boot button.** Hold SW2 while you press reset, and the ESP32 starts the serial bootloader for flashing.
- **Antenna.** The module sticks out over the top edge of the board, and there's no copper under the antenna, so the PCB doesn't detune it.
- **Ground.** Ground pours on both layers, connected with vias.

## Checks so far

- The netlist from the schematic matches the PCB: all 52 connections.
- KiCad DRC with 0.2 mm clearance: no errors, 19 warnings ([report](docs/drc_report.txt)). The warnings are the antenna overhang, which is on purpose, and footprint library paths.
- Not done yet: ERC, a DFM check at a board maker, and building one.

## Things I already know are wrong or missing

- C2 (22 µF at the AMS1117 output) should be tantalum or low-ESR. Some AMS1117 parts can oscillate with only a ceramic cap there.
- The BME280 is a 2.5 × 2.5 mm LGA. I can't solder that with an iron, so it needs hot air, or I use a breakout module instead.
- There's no USB or auto-reset, so flashing needs the BOOT button and an external adapter.
- The 5 V input has no reverse-polarity or over-current protection.
- The ground zones are saved unfilled. Press **B** in the PCB editor to fill them.

## What I want to do next

- Route the board again by hand and clean up the traces
- Fix C2, then run ERC and a DFM check
- Add USB-C with a CP2102 or CH340 and auto-reset
- Replace the LDO with a buck converter
- Order a few boards and write a small test firmware (read the BME280, blink the LED)

## Files

```
hardware/   KiCad 7 project: schematic and PCB
docs/       BOM, DRC report, images
```

To open it, install KiCad 7 or newer and open `hardware/esp32-sensor-board.kicad_pro`.

Srinath Reddy Kothakapu, M.Sc. Sensor Systems Technology, Hochschule Karlsruhe
