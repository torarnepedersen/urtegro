# Urtegro

Automatisk plantegromaskin designet fra bunn. Systemet justerer LED-lyshøyde automatisk basert på planthøyde, og håndterer vanning via gravitasjonsdrevet solenoidventil.

## Funksjonalitet

- **Automatisk lyshøyde**: T8 lead screw-system (2x 500mm) løfter LED-vekstlys basert på plantens høyde
- **Automatisk vanning**: Solenoidventil + slange fra opphøyd vannkar (gravitasjonsdrevet)
- **Sensorovervåking**: Vannivå, jordfuktighet, planthøyde
- **Styring**: ESP32-C3 SuperMini med Wi-Fi for fjernovervåking

## Mappestruktur

```
urtegro/
├── docs/           # Dokumentasjon og prosjektbeskrivelse
├── hardware/
│   ├── schematics/ # Koblingsskjema (KiCad)
│   ├── bom/        # Stykkliste (bill of materials)
│   └── datasheets/ # Datablader for komponenter
├── mechanical/
│   ├── cad/        # 3D-modeller (FreeCAD/Fusion)
│   ├── stl/        # Eksporterte STL-filer for 3D-print
│   └── drawings/   # Tekniske tegninger
├── firmware/
│   ├── src/        # Kildekode (ESP32 Arduino/ESP-IDF)
│   ├── lib/        # Biblioteker
│   └── tests/      # Tester
└── planning/       # Planlegging, faser, notater
```

## Hardware

| Komponent | Spesifikasjon |
|-----------|---------------|
| Mikrokontroller | ESP32-C3 SuperMini |
| Lead screws | 2x T8, pitch 2mm, lead 2mm, 500mm |
| Steppermotorer | TBD (NEMA 17 eller lignende) |
| Motordriver | TBD (A4988/TMC2208) |
| Lys | LED vekstlys (TBD) |
| Høydesensor | TBD (VL53L1X ToF eller HC-SR04) |
| Vannsensor | TBD (kapasitiv eller flottørbryter) |
| Ventil | Solenoidventil 12V |
| Strømforsyning | TBD |

## Status

Prosjekt i planleggingsfase. Se [PLAN.md](planning/PLAN.md) for detaljert fremdriftsplan.
