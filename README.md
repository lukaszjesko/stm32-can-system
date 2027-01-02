# STM32 CAN system

![My USB-CAN adapter in KiCad, as a bare PCB and after soldering](docs/img/usb-can-adapter-stages.jpg)

I'm Łukasz, a second-year microelectronics student at Poznań University of Technology.
I'm building a small CAN system: a USB-CAN adapter, a J1939 node that switches 24 V loads,
and Linux tools to control it. I design the boards in KiCad, solder and measure them myself,
and write firmware in C.

The end goal: I type one command on a laptop, a 24 V motor on the other end of the bus starts,
and its current comes back ten times a second.

![Block diagram: laptop, USB-CAN adapter, CAN bus with two test nodes, J1939 node with three outputs](docs/img/system-overview.svg)

Where it stands now:

- The USB-CAN adapter works on Linux as `can0`. The board is mine, the firmware on it is the
  open-source CANable 2.0.
- My Nucleo firmware sends a J1939 status frame every 100 ms at 250 kbit/s.
- The J1939 node has its requirements, power budget and first schematics.

## USB-CAN adapter

![Assembled adapter with the main parts labelled](docs/img/usb-can-adapter-labeled.jpg)

My first SMD board: 49.5 × 25 mm, 2 layers, 42 parts. I soldered all of it by hand, including
the STM32G431 in LQFP-48 with a 0.5 mm pitch.

Design notes:

- USB takes PA11 and PA12, so CAN RX is on PB8, which is also BOOT0. An idle CAN bus holds RX high,
  and at reset that could start the bootloader instead of the program. The transceiver has no power
  until the firmware turns it on, and a pull-down keeps BOOT0 low.
- 24 MHz crystal for the CAN clock. The internal oscillator can be about 1% off.
- ESD protection on USB and CAN, next to the connectors.
- Same pins as the CANable 2.0, so I could test the board with firmware that is known to work.
- 0805 passives and a test pad on every supply.

Files: [schematic](docs/img/usb-can-adapter-schematic.png),
[KiCad project and Gerbers](hardware/usb-can-adapter),
[requirements](docs/adapter-requirements.md).

### Bring-up

| Check | Expected | Measured |
|---|---|---|
| USB supply | 5 V | 5 V |
| LDO output | 3.3 V | 3.3 V |
| BOOT0 pull-down | 10 kΩ | 9.97 kΩ |
| CAN_H to CAN_L with the termination jumper on | 120 Ω | 120.4 Ω |
| USB with the BOOT0 button held | DFU device | `DFU in FS Mode` (0483:DF11) |
| Transceiver supply, switched on by the firmware | 3.3 V | 3.3 V |

It took four soldering faults and one backwards LED to get there:

| Symptom | Measured | Fault |
|---|---|---|
| no 3.3 V | 0.4 V instead of 5 V on the LDO enable pin | cold joint |
| Windows can't read the USB descriptor | D+ shorted to D- | solder bridge in the USB-C connector |
| blue LED stays dark | 0 V and 3.3 V on its pads | LED soldered backwards |
| no CAN frames | transceiver supply at 1.56 V, ground pin of Q2 at 2.67 V, its pad at 0 V | cold joint on Q2 |
| still no CAN frames | almost 0 V between CAN_H and CAN_L while transmitting | cold joint on the CAN_L pin |

For the last one I first ruled out Linux by sending commands to the adapter from Windows. Then I let it
transmit with no wires connected. The transceiver's RX output followed the signal, so the chip was
alive, but nothing came out on the bus side. Its CAN_L pin was at 1.3 to 1.9 V and the trace next to it
at 2.24 V.

<img src="docs/img/usb-pins-microscope.jpg" width="400" alt="USB pins of the STM32 under a microscope">

USB pins of the STM32 under the microscope.

### Using it on Linux

Hold the BOOT0 button while plugging the adapter in, then run `make flash` in
[canable2-fw](https://github.com/normaldotcom/canable2-fw). Plug it in again, connect GND, CAN_L and
CAN_H, and:

```
sudo slcand -o -c -s5 /dev/ttyACM0 can0    # s5 = 250 kbit/s
sudo ip link set can0 up
candump can0
```

![candump on can0 showing J1939 frames 18FF1080 with a counter in the last byte](docs/img/can0-candump.png)

Frames from `05-j1939-status` running on the Nucleo. The last byte is a counter, here from 2F to 44
with nothing missing.

### Known issues

- The pad of U1 pin 33 (USB D-) got damaged during rework. USB works, but the joint is weak.
- The pad of U1 pin 27 came off. The pin is not used.
- The pad of U1 pin 37 (SWDIO) looks suspicious and I haven't tried SWD yet. I flash over USB.
- The firmware always opens the channel in normal mode, so silent mode (`M1`) doesn't work.
  Until that is fixed I use the adapter only on the bench, not in a car.

## CAN firmware

It runs on a NUCLEO-G431RB, which has the same microcontroller as the adapter in a bigger package,
with an SN65HVD230 transceiver. The second node is an Arduino Nano with an MCP2515 module.

| Project | What it does |
|---|---|
| [01-blinky](firmware/01-blinky) | LED, `printf` over UART, debugger |
| [02-can-loopback](firmware/02-can-loopback) | sends a CAN frame and receives it back inside the chip |
| [03-can-two-nodes](firmware/03-can-two-nodes) | first frames between two nodes on a real bus |
| [04-can-button](firmware/04-can-button) | a button on one node switches an LED on the other, prints the CAN error counters |
| [05-j1939-status](firmware/05-j1939-status) | J1939 status frame with a 29-bit ID every 100 ms |
| [06-gpio-registers](firmware/06-gpio-registers) | a button controls the LED through `IDR` and `BSRR`, without HAL calls |
| [nano-can](firmware/nano-can) | the Arduino side |

One bit takes 4 µs: 170 MHz / 17 gives 100 ns steps, 40 steps per bit, sampled at 87.5%.
This is a frame from the Nano, captured on the STM32's CAN RX pin:

![CAN frame 0x200 with 8 data bytes decoded in PulseView](docs/img/can-frame-0x200.png)

And this is `04-can-button` on the bench:

<img src="docs/img/can-button-demo.gif" width="500" alt="Pressing the button on the Nucleo turns on the LED on the Nano">

The J1939 frame has the ID `0x18FF1080`: priority 6, PGN 0xFF10, source address 0x80.
The first byte is the state of the outputs and the last one is a counter.

I also broke the bus on purpose to see what the CAN controller does:

| Disconnected | Result |
|---|---|
| CAN_H, so nobody acknowledges the frames | the transmit error counter goes up by 8 with every failed frame and stops at 128 (error passive) |
| TX wire to my own transceiver | bit errors, then bus-off, and the node is silent until a reset |

The second case is why the J1939 node has to recover from bus-off by itself.

## J1939 node (in design)

The second board is an output module for 12 V and 24 V vehicles:

- 9-32 V input with a fuse, reverse polarity protection and a TVS diode
- my own buck converter to 3.3 V, and I want to measure its ripple and efficiency
- three MOSFET outputs, 2 A each, that switch off above 2.5 A
- current measurement on every output with the op-amps inside the STM32G4
- J1939 with address claim, commands from the bus and a status frame at 10 Hz
- FreeRTOS, watchdog, 4-layer PCB

So far I have the [requirements](docs/node-requirements.md) with a test for each one,
the [3.3 V power budget](docs/node-power-design.md), and the block diagram and input protection
in [KiCad](hardware/j1939-node). For the converter I chose the TI LMR51606. It takes up to 65 V, which
leaves room for the voltage spikes in a 24 V vehicle, and I can solder its SOT-23-6 package by hand.

## Plan

- [x] Two CAN nodes on a real bus, frames checked with a logic analyzer
- [x] J1939 status frame from the STM32
- [x] Adapter: schematic, PCB, soldering, USB bootloader
- [x] Adapter: CANable firmware, `can0` on Linux, frames from the Nucleo in `candump`
- [ ] Python on Linux with `python-can`, `cantools` and my own DBC file
- [x] Firmware: GPIO through registers
- [ ] Firmware: interrupts, a tested ring buffer for CAN frames, UART with DMA
- [ ] Node: buck converter, 4-layer PCB, assembly, efficiency and ripple measurements
- [ ] Node firmware: FreeRTOS, address claim, current limit, bus-off recovery
- [ ] Demo: a command on the laptop starts a 24 V motor and its current comes back over CAN

## What is where

- `firmware/` has the STM32 projects, one folder per step
- `hardware/` has the KiCad projects, Gerbers and an interactive BOM
- `docs/` has requirements, calculations, photos and my [lab notebook](docs/lab-notebook.md) (in Polish)
- `tools/` is for the DBC file and Python scripts

Projects 01 to 05 are for STM32CubeIDE (File → STM32 Project Create/Import). From 06 on I use VS Code
with CMake: open the project folder, build and flash. They all run on a NUCLEO-G431RB, with serial
output on the ST-LINK COM port at 115200 8N1.

Tools: KiCad 10, STM32CubeMX, STM32CubeIDE, VS Code, Arduino IDE and PulseView.
