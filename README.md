# STM32 Flight Controller

A quadcopter flight controller project in KiCad 10. The first revision will use a regulated 5 V supply from USB-C for bench testing or an external 5 V BEC on the drone. The board will send control signals to four electronic speed controllers (ESCs). Motor current stays off the board.

## Current schematic

Open [the KiCad project](Hardware/STM32_IMU_Board.kicad_pro) and select [Schematic Editor](Hardware/STM32_IMU_Board.kicad_sch). The files retain their original project name.

The schematic currently covers the USB-C power input. J1 exposes VBUS and ground. R1 and R2 each connect one configuration pin to ground through 5.1 kΩ so either plug orientation works. The USB data pins are unused.

## Next steps

- Isolate USB power from the external 5 V input and regulate the selected supply to 3.3 V.
- Add the STM32, a six-axis IMU on I²C, and an SWD programming header.
- Route four timer outputs to the ESC headers and expose a UART for Bluetooth telemetry.
- Verify the schematic and PCB layout, then bench-test the power rails, sensor readings and output timing.

The PCB layout and firmware are pending. This design has no direct LiPo input. Keep the battery off the 5 V rail.
