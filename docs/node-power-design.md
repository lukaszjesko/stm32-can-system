# J1939 node — power supply design

The node runs from 9–32 V DC. A buck converter makes 3.3 V for the MCU, the CAN transceiver
and the LEDs. Requirements: [node-requirements.md](node-requirements.md).

## 1. 3.3 V current budget

| Part | Qty | Source (datasheet, table, page) | Condition | Current per part [mA] | Total [mA] |
|---|---|---|---|---|---|
| MCU STM32G431 | 1 | DS12589 Rev 6, Table 21, p. 76 | Run mode, 170 MHz, max, 125 °C | 44 | 44 |
| Op-amp (inside the MCU) | 3 | DS12589 Rev 6, Table 74, p. 146 | Normal mode, max | 2.2 | 6.6 |
| ADC (inside the MCU) | 1 | DS12589 Rev 6, Table 60, p. 119 | fs = 4 Msps, max | 0.73 | 0.73 |
| CAN transceiver SN65HVD230 | 1 | SLOS346, Electrical Characteristics | dominant, max | 17 | 17 |
| LED | 5 | adapter: (3.3 V − Vf) / R | (3.3 − 2.2) / 470 Ω | 2.34 | 11.7 |
| **Sum** | | | | | 80 |
| **Design current (sum × 2)** | | | | | 160 |

The 3.3 V rail needs about 80 mA. I design the buck converter for 160 mA (× 2 margin,
because the parts of the node can still change).

## 2. Buck converter requirements
- Voltage up to 60 V: 24 V vehicle systems have voltage transients; the TVS diode clamps them around 50 V, so our circuit has to withstand them.  
  
- Current ≥ 0.5 A: 160 mA from our budget plus margin.  
- Package with leads (for example, SOT-23-6): for hand soldering, no QFN.  
  
- Min on-time: when we're converting 32 V to 3.3 V, the transistor needs to be on for only 10% of the time. The higher the frequency, the shorter the pulse.  

## 3. IC selection
I chose TI LMR51606XDBVR (LCSC C21260865). It has high voltage margin (65 V input), 0.6 A output, SOT-23-6 with leads, synchronous (no external diode), 400 kHz version so the on-time at 32 V  (about 250 ns) is far above the 80 ns minimum.  

## 4. Calculations

## 5. Input protection
