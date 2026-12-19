# Ocean Harness — V2

> [!WARNING]
> **This branch (`v2`) is a reworked board that has not been built or tested yet.**
> Treat the design as unproven until it has been bench-tested and run in the car.

An ADAS CAN interposer for the **Fisker Ocean**, designed in KiCad. It plugs in between the car's harness and
the ADAS ECU's main connector (CON1), so a comma device can sit between the car and the ECU on the ADAS CAN
bus. Everything else on CON1 passes straight through.

![Isometric render of the V2 board, showing the stacked vehicle-harness and ADAS-ECU connectors and the USB-C connector](3D%20models/Ocean_Harness_V2.png)

![V2 bumper-case enclosure with the HYDRA label and an arrow pointing to the HYDRA connector end](3D%20models/enclosure/FiskerBoxV2_render.png)

## Board

- **Board:** 80.75 × 72.2 mm, 4-layer (F.Cu / In1.Cu=GND / In2.Cu / B.Cu), 27 components, 70 nets,
  every part on the top side. One M3 hole in each gap between the stacked headers
- **Power:** from harness VBAT on J3 pin 1 (Cl.30, always on), fused by F1 (3 A), with reverse-polarity
  protection from Q1 (DMP4015SSS-13 P-FET) and SMAJ16A clamps into `12V_PROT`. VBAT also passes straight
  through to the ECU, unfused
- **Comma link:** USB-C `J1` (JAE DX07S024XJ1R1100) carrying 12 V on VBUS plus three CAN pairs and the `SBU 1`
  control line, comma "OBD-C" style. It is not a USB data port
- **CAN intercept:** the car's ADAS CAN (J3 pins 19/20) goes straight to the comma device's `_C` pair, and the
  ECU side (J4 pins 19/20) to its `_MOD` pair. Two DG419 analog switches (`U1`, `U2`) bridge the two halves
  while `SBU 1` is low (the default, pulled down by R2 + R3). With `SBU 1` high the bridge opens and each half
  gets its own 120 Ω terminator: `R4` on the ECU side, `R8` on the car side
- **Passthrough:** the four corner-radar CAN-FD pairs, the DMS LED drive, the six ultrasonic sensor lines and
  ground run straight through. The mid-range radar CAN has a listen-only tap to J1
- **Protection:** PESD1CAN ESD arrays on both halves of the ADAS CAN, the `_C` pair at J1 and the MRR tap;
  PESD24VS1UB on `SBU 1`
- **Connectors:** Molex 0346910200 (20-way) and 0346910162 (16-way), one of each on the harness side (J3, J5)
  and the ECU side (J4, J6)

## Changes from rev 2

- **Relay removed.** K1, R5, CR1 and C2 are gone. J3 pin 1 is always on, so K1 was energised around the clock
  and drew about 11 mA while parked; V2 draws under 1 mA. The trade-off: if the box loses power while the car
  is on, the ADAS bus stays split until it is fixed, the same as comma's own harness box
- **Car-side termination.** `R8` (120 Ω, U2 pin 8 to `ADAS_CAN_H_C`) terminates the car half when `SBU 1`
  splits the bus. Rev 2 left it with only the gateway's terminator
- **Smaller board.** 80.75 × 72.2 mm (from 89.0 × 72.2). The header stacks and J1 keep rev 2's positions;
  only the strip between the stacks shrank. Fully re-placed and re-routed
- **J1 B-row drills** are 0.40 mm (from 0.45) to meet JLCPCB's hole-to-hole minimum after drill compensation

## Status

| | |
|---|---|
| Design | Complete — 0 DRC errors, 0 unconnected |
| Fabrication | Not started |
| Testing | Not started |

## Files

| | |
|---|---|
| [`PCB Files/`](PCB%20Files/) | KiCad 10 project: `Ocean Harness.kicad_{pro,sch,pcb}` |
| [`3D models/`](3D%20models/) | Board render and STEP model of the assembled board |

## Support

If you'd like to support the project and are planning to order a comma device, using my referral link would be appreciated: [refer.comma.ai/LJ2W8GG](https://refer.comma.ai/LJ2W8GG)

## License

Licensed under the [CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0).

## Disclaimer

This is a community hardware design shared as-is, with no warranty. It's designed for the Fisker Ocean only, and using it on other platforms is unverified. **Use at your own risk.**
