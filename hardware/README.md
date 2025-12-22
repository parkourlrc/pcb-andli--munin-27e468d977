# Munin Motherboard Hardware

Custom carrier PCB for the Munin time-tracking cube.

## Files

```
hardware/
├── README.md                    # This file
├── MOTHERBOARD_DESIGN.md        # Full design specification
├── kicad/
│   ├── munin_motherboard.kicad_pro   # KiCad 8 project
│   ├── munin_motherboard.kicad_sch   # Schematic
│   └── munin_motherboard.kicad_pcb   # PCB layout (starter)
└── production/                  # Output files for manufacturing
    └── (gerbers, BOM, CPL go here)
```

## Getting Started

### Requirements
- KiCad 8.0 or later (free, open-source)
- Download: https://www.kicad.org/download/

### Opening the Project

1. Open KiCad
2. File → Open Project
3. Navigate to `hardware/kicad/munin_motherboard.kicad_pro`

### Workflow

1. **Review Schematic** - Open the `.kicad_sch` file to see the circuit
2. **Update PCB from Schematic** - Tools → Update PCB from Schematic (F8)
3. **Place Components** - Arrange footprints on the PCB
4. **Route Traces** - Connect the copper traces (or use autorouter)
5. **Run DRC** - Inspect → Design Rules Checker
6. **Generate Production Files** - See below

## Component Summary

| Ref | Value | JLCPCB # | Description |
|-----|-------|----------|-------------|
| J1A, J1B | 1x7 Header | C124417 | XIAO socket |
| J2 | JST-PH 2-pin | C131337 | Battery connector |
| SW1 | MSK12C02-HB | C431541 | Power switch (90°) |
| D1 | SK6812MINI | C2890037 | RGB LED |
| C1 | 100nF | C1525 | Decoupling capacitor |
| C2 | 10µF | C19702 | Bulk capacitor |
| R1 | 330Ω | C25104 | LED data resistor |

## JLCPCB Production

### Generate Gerber Files

1. File → Plot (or Fabrication Outputs → Gerbers)
2. Select layers: F.Cu, B.Cu, F.SilkS, B.SilkS, F.Mask, B.Mask, Edge.Cuts
3. Plot format: Gerber
4. Generate drill files: File → Fabrication Outputs → Drill Files

### Generate BOM & CPL for SMT Assembly

KiCad 8 can export JLCPCB-compatible files:

1. **BOM**: File → Fabrication Outputs → BOM
   - Format as CSV with columns: Comment, Designator, Footprint, LCSC Part #

2. **CPL (Component Placement List)**:
   - File → Fabrication Outputs → Component Placement
   - CSV format with: Designator, Mid X, Mid Y, Layer, Rotation

### JLCPCB Order Settings

| Setting | Value |
|---------|-------|
| Layers | 2 |
| Dimensions | 35mm x 28mm |
| PCB Thickness | 1.6mm |
| Surface Finish | LeadFree HASL |
| Copper Weight | 1oz |
| Solder Mask | Black (or preferred) |
| Remove Order Number | Yes (if desired) |

## Board Layout Notes

```
┌──────────────────────────────────────┐
│ (M2)                          (M2)  │
│                                      │
│    ┌──────────────────────────┐     │
│    │  J1A   XIAO MODULE   J1B │     │
│    └──────────────────────────┘     │
│                                      │
│  D1○    C1□  R1□        ┌───┐       ├─SW1
│  LED    C2□             │J2 │ BAT   │
│                         └───┘       │
│ (M2)                          (M2)  │
└──────────────────────────────────────┘
```

- **SW1**: Place at board edge for external access
- **D1**: Position for LED diffuser alignment
- **C1, R1**: Place close to D1 (SK6812)
- **J2**: Battery connector accessible for plugging/unplugging

## Version History

| Version | Date | Notes |
|---------|------|-------|
| 1.0 | 2024-12-22 | Initial design |
