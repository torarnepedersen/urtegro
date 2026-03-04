# Komponentliste - Urtegro

Status: UNDER ARBEID - ikke komplett

## Bekreftet hardware (du har allerede)

| Komponent | Spesifikasjon | Antall | Merknad |
|-----------|---------------|--------|---------|
| Mikrokontroller | ESP32-C3 SuperMini | 1 | |
| Lead screw | T8, pitch 2mm, lead 2mm, 500mm | 2 | |
| LED vekstlys | TBD (oppgi modell/watt) | 1 | |

## Må bestilles / avklares

| Komponent | Kandidat(er) | Antall | Status |
|-----------|-------------|--------|--------|
| Steppermotor | NEMA 17 17HS4401 | 2 | Avklares |
| Motordriver | TMC2209 (anbefalt) / A4988 | 2 | Avklares |
| Høydesensor | VL53L1X ToF | 1 | Avklares |
| Jordfuktsensor | Kapasitiv v2.0 | 1-2 | Avklares |
| Vannnivåsensor | XKC-Y25 kapasitiv | 1 | Avklares |
| Solenoidventil | 12V NC 1/4" | 1 | Avklares |
| Slange | Silikon 6mm ID | TBD | Avklares |
| Strømforsyning | 12V 5-10A | 1 | Avklares |
| Buck converter | 12V → 5V for ESP | 1 | Avklares |
| T8 mutter (brass) | T8 2mm pitch | 2 | Sjekk om medfølger |
| Lager | 608ZZ eller KFL08 | 4 | Avklares |
| Rammeprofil | **3D-print** (PETG/ABS anbefalt) | TBD | Bekreftet: 3D-print |
| Endestop-brytere | Mikrobryters (limit switch) | 2-4 | Avklares |
| Kondensatorer | 100µF for motordriver | 2 | Avklares |
| Kabler | Dupont, silikonledning | div | |
| Skruer/muttere | M3, M5 div lengder | div | |

## Designvalg (bekreftet)

- **Ramme og struktur**: Mest mulig 3D-print (PETG anbefalt - temperaturbestandig og sterkere enn PLA)
- **Vannsystem**: Solenoidventil + slange, gravitasjonsdrevet fra opphøyd kar

## Avventer avklaring fra bruker

- LED-lys: modell, watt, dimensjoner og vekt (viktig for å dimensjonere ramme og motor)
- Motordriver: har bruker A4988 eller TMC22xx liggende?

## Notater

- T8 "lead 2mm" betyr at akselen beveger seg 2mm per omdreining (1 start)
  - Ved 1/16 mikrosteg: 3200 steg per 2mm → høy nøyaktighet
- Solenoidventil bør være normalt stengt (NC) - åpner kun ved aktiv strøm = tryggere
- TMC2209 anbefales over A4988 pga. støy (planter i hjemmet)
- VL53L1X rekker ~4m i mørk, ~60cm i sterkt lys - vurder plassering
