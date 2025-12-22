# Munin Motherboard Design Specification

A carrier board for the Munin time-tracking cube, designed to simplify assembly and improve reliability.

## Design Goals

- **Easy assembly**: Socketed XIAO module, minimal soldering
- **Fault tolerant**: Keyed connectors, protection components
- **JLCPCB compatible**: Use basic/extended parts for SMT assembly
- **Compact**: Fit within existing 3D-printed enclosure

## Board Overview

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│    ┌────────────────────────────────────────────────────┐   │
│    │ ○ ○ ○ ○ ○ ○ ○     XIAO nRF52840 Sense    ○ ○ ○ ○ ○ │   │
│    │                    (socketed)                      │   │
│    │ ○ ○ ○ ○ ○ ○ ○                            ○ ○ ○ ○ ○ │   │
│    └────────────────────────────────────────────────────┘   │
│                                                              │
│                                                              │
│     [C2]           ○ SK6812              ┌───────┐          │
│     10µF           LED                   │  JST  │ Battery  ├──[SW1]
│              [C1]      [R1]              │ PH-2  │          │  Power
│              100nF     330Ω              └───────┘          │  Switch
│                                                              │
│     (○)                                              (○)    │
│     M2 mounting hole                           M2 mount     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                                                         ↑
                                              90° slide switch
                                              protrudes from edge
```

## Schematic

### Power Circuit

```
                                    SW1 (MSK12C02-HB)
    Battery +  ──────────────────────┤○────○├─────────────── XIAO BAT+
    (JST J2)                           OFF  ON

    Battery -  ──────────────────────────────────────────── XIAO GND
```

### SK6812 LED Circuit

```
                    3.3V (from XIAO 3V3 pin)
                        │
          ┌─────────────┼─────────────┐
          │             │             │
       ┌──┴──┐       ┌──┴──┐       ┌──┴──┐
       │ C2  │       │ C1  │       │     │
       │10µF │       │100nF│       │SK6812
       │     │       │     │       │ D1  │
       └──┬──┘       └──┬──┘       │     │
          │             │          │ VDD │
          │             │          │     │
          └──────┬──────┘          │ DIN─│◄────[R1 330Ω]──── XIAO D6 (P1.11)
                 │                 │     │
                GND                │ VSS │
                 │                 └──┬──┘
                 └────────────────────┘
```

### Component Placement Notes

- **C1 (100nF)**: Place as close as possible to SK6812 VDD/VSS pins
- **C2 (10µF)**: Place near power input, provides bulk capacitance
- **R1 (330Ω)**: Place close to SK6812 DIN pin, not near XIAO

## Bill of Materials

### Main Components

| Ref | Component | Value/Part | Package | JLCPCB # | Type | Qty | Notes |
|-----|-----------|------------|---------|----------|------|-----|-------|
| U1 | XIAO nRF52840 Sense | Seeed 102010448 | Module | - | Manual | 1 | Socketed |
| J1 | Female header | 1x7 2.54mm | Through-hole | C124417 | Basic | 2 | XIAO socket |
| J2 | JST PH connector | 2-pin horizontal | SMD | C131337 | Basic | 1 | Battery |
| SW1 | Slide switch | MSK12C02-HB | SMD right-angle | C431541 | Extended | 1 | Power on/off |
| D1 | SK6812 Mini | 3.5x3.5mm RGB | SMD | C2890037 | Extended | 1 | Addressable LED |

### Passive Components

| Ref | Component | Value | Package | JLCPCB # | Type | Qty | Notes |
|-----|-----------|-------|---------|----------|------|-----|-------|
| C1 | Ceramic capacitor | 100nF (0.1µF) | 0402 | C1525 | Basic | 1 | Decoupling |
| C2 | Ceramic capacitor | 10µF | 0603 | C19702 | Basic | 1 | Bulk |
| R1 | Resistor | 330Ω | 0402 | C25104 | Basic | 1 | Data line |

### Optional Protection Components

| Ref | Component | Value/Part | Package | JLCPCB # | Type | Qty | Notes |
|-----|-----------|------------|---------|----------|------|-----|-------|
| D2 | ESD diode | PESD5V0S1BL | SOD-323 | C356540 | Extended | 1 | Data line protection |

## PCB Specifications

| Parameter | Value |
|-----------|-------|
| **Layers** | 2 |
| **Dimensions** | 35mm x 28mm (adjust to enclosure) |
| **Thickness** | 1.6mm |
| **Copper weight** | 1oz (35µm) |
| **Surface finish** | LeadFree HASL |
| **Min trace width** | 0.2mm (8mil) |
| **Min trace spacing** | 0.2mm (8mil) |
| **Min drill** | 0.3mm |
| **Solder mask** | Black (or color to match enclosure) |
| **Silkscreen** | White |

## Net List

| Net Name | Connections |
|----------|-------------|
| VBAT | J2.1 (Battery+), SW1.1 |
| VBAT_SW | SW1.2, U1.BAT+ |
| GND | J2.2, U1.GND, C1.2, C2.2, D1.VSS |
| 3V3 | U1.3V3, C1.1, C2.1, D1.VDD |
| LED_DATA | U1.D6, R1.1 |
| LED_DIN | R1.2, D1.DIN |

## XIAO Pin Mapping

| XIAO Pin | Net | Function |
|----------|-----|----------|
| BAT+ | VBAT_SW | Switched battery power |
| GND | GND | Ground |
| 3V3 | 3V3 | 3.3V regulated output |
| D6 (P1.11) | LED_DATA | SK6812 data |
| USB-C | - | Charging & programming |

Note: All other XIAO pins (D0-D5, D7-D10) are directly exposed via the socket for future expansion but not actively used.

## Mechanical

### Board Dimensions

```
    ←───────── 35mm ──────────→

    ┌──────────────────────────┐  ↑
    │  (○)              (○)    │  │
    │                          │  │
    │   ┌──────────────────┐   │  │
    │   │      XIAO        │   │  28mm
    │   └──────────────────┘   │  │
    │                          │  │
    │  ○ LED    [JST]          ├──┤ SW1
    │  (○)              (○)    │  │
    └──────────────────────────┘  ↓
```

### Mounting Holes

- 4x M2 mounting holes (2.2mm diameter)
- Positioned at corners, 3mm from edges
- For standoffs or direct screw mounting to enclosure

### Switch Placement

The MSK12C02-HB slide switch:
- **Dimensions**: 8.0mm x 2.8mm x 3.5mm (actuator height)
- **Actuator travel**: ~2mm
- Mount at PCB edge, actuator protruding
- Enclosure needs 3mm x 2mm slot for actuator

```
    PCB Edge View:

    ════════════════╤═══════════════
                    │ ←─ Actuator (1.5mm protrusion)
         PCB ───────┴───────
                   SW1
```

## Assembly Notes

### JLCPCB Assembly

1. **SMT Assembly**: Order with SMT assembly for C1, C2, R1, D1, SW1, J2
2. **Through-hole**: J1 headers may need manual soldering (or order pre-assembled)
3. **Manual**: XIAO module inserted after board arrives

### Assembly Order (DIY)

1. Solder SMD components (C1, C2, R1) - smallest first
2. Solder SK6812 LED (D1) - note orientation (corner notch = pin 1)
3. Solder JST connector (J2)
4. Solder slide switch (SW1) at board edge
5. Solder female headers (J1) - ensure they're straight
6. Insert XIAO module into headers
7. Connect battery to JST

### SK6812 Orientation

```
    ┌─────────────┐
    │ ▼           │  ← Corner marking indicates Pin 1 (VDD)
    │   SK6812    │
    │             │
    │  1  2  3  4 │
    └──┴──┴──┴──┴─┘
       │  │  │  └── Pin 4: DOUT (not connected)
       │  │  └───── Pin 3: GND (VSS)
       │  └──────── Pin 2: DIN (data input)
       └─────────── Pin 1: VDD (power)
```

## Design Files

```
hardware/
├── MOTHERBOARD_DESIGN.md    (this file)
├── kicad/
│   ├── munin_motherboard.kicad_pro
│   ├── munin_motherboard.kicad_sch
│   ├── munin_motherboard.kicad_pcb
│   └── symbols/
│       └── munin.kicad_sym
├── production/
│   ├── gerbers/
│   ├── bom.csv              (JLCPCB format)
│   └── positions.csv        (JLCPCB CPL format)
└── docs/
    └── images/
```

## Cost Estimate (JLCPCB, 5 boards)

| Item | Cost (USD) |
|------|------------|
| PCB (5 pcs, 2-layer) | ~$2 |
| SMT Assembly setup | ~$8 |
| Basic parts (C1, C2, R1, J2) | ~$0.50 |
| Extended parts (D1, SW1) | ~$1.50 |
| Shipping | ~$15-20 |
| **Total (5 boards)** | **~$27-32** |
| **Per board** | **~$5-6** |

Note: XIAO module (~$10) and battery (~$5) ordered separately.

## Revision History

| Rev | Date | Changes |
|-----|------|---------|
| 1.0 | 2024-12-22 | Initial design specification |

## References

- [XIAO nRF52840 Sense Wiki](https://wiki.seeedstudio.com/XIAO_BLE/)
- [SK6812 Datasheet](https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf)
- [MSK12C02-HB - JLCPCB](https://jlcpcb.com/partdetail/SHOUHAN-MSK12C02HB/C431541)
- [Adafruit NeoPixel Best Practices](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices)
