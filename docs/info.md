<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a programmable hardware protocol emulator designed for the Jane Street x Tiny Tapeout ASIC competition on the IHP 130nm process (8x4 tiles). It will implement a custom minimal programmable engine capable of emulating serial communication protocols including UART, SPI, and I2C via reloadable program memory and configurable I/O pins.

*(Work in progress: currently running the verified baseline template module while the ISA and Verilog RTL are under development.)*

## How to test

During initial bring-up, run the included cocotb testbench (`test/test.py`) to verify the baseline template build, module wiring, and GitHub Actions flow. Once the programmable protocol engine RTL is integrated, load the protocol bytecode over the input pins after asserting reset (`rst_n`) and observe the generated UART, SPI, or I2C waveforms on the output and bidirectional pins.

## External hardware

No external hardware is required for simulation. For physical silicon testing of open-drain protocols such as I2C, external pull-up resistors (or a Pmod breakout board) will be connected to the 3.3V digital I/O pins.
