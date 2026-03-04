# Urtegro - Prosjektplan

## Oversikt

Automatisk plantegromaskin med:
- Høydejusterbart LED-vekstlys via T8 lead screws
- Gravitasjonsdrevet vanningssystem med solenoidventil
- ESP32-C3 SuperMini som hjerne
- Sensor-basert automatikk

---

## Faser

### Fase 1: Planlegging og kravspesifikasjon
- [ ] Definere alle funksjonskrav
- [ ] Velge endelig komponentliste (sensorer, motordriver, motor)
- [ ] Bestemme mekanisk design (ramme, festepunkter, løpere)
- [ ] Bestemme elektrisk arkitektur (spenningsnivåer, strømbehov)
- [ ] Lage komplett stykkliste (BOM) med priser
- [ ] Skissere systemarkitektur (blokkdiagram)

### Fase 2: Mekanisk design
- [ ] Tegne skisser av ramme og bevegelig lysenhet
- [ ] Velge profiltype for ramme (aluminium ekstrudering, laserskåret, 3D-print)
- [ ] Designe løper/vogn for lead screw-systemet
- [ ] Designe motorfeste for T8-motorene
- [ ] Designe LED-lysbrakett (justerbar)
- [ ] Designe vannbeholder/slangefeste
- [ ] Lage 3D-modeller i FreeCAD eller Fusion 360
- [ ] Eksportere STL for 3D-print av plastdeler
- [ ] Lage tekniske tegninger med mål

### Fase 3: Elektronikkdesign
- [ ] Blokkdiagram over hele systemet
- [ ] Velge og spesifisere alle elektronikkkomponenter
- [ ] Tegne komplett koblingsskjema (KiCad)
- [ ] Beregne strømbehov og velge strømforsyning
- [ ] Vurdere PCB vs. veroboard/protoboard
- [ ] Designe evt. custom PCB
- [ ] Dokumentere pinout for ESP32-C3 SuperMini

### Fase 4: Firmware
- [ ] Sette opp ESP32 utviklingsmiljø (Arduino IDE / PlatformIO)
- [ ] Stepper-kontroll for lead screw (akselerasjon, home-posisjon)
- [ ] Høydesensor-integrasjon (les avstand, kalibrering)
- [ ] Beregne optimal lyshøyde fra planthøyde
- [ ] Vannsensor-lesing og terskellogikk
- [ ] Solenoidventil-kontroll (tidsstyrt åpning)
- [ ] Wi-Fi + enkel webserver for status/overstyring
- [ ] OTA (over-the-air) oppdatering
- [ ] Lagre innstillinger i NVS/flash
- [ ] Feilhåndtering og watchdog

### Fase 5: Prototyping og testing
- [ ] Sette opp testbenk for mekanikk
- [ ] Teste lead screw-bevegelse og nøyaktighet
- [ ] Teste alle sensorer separat
- [ ] Teste vanningssystem
- [ ] Integrert systemtest
- [ ] Kalibrering

### Fase 6: Montering og finpuss
- [ ] Montere ramme
- [ ] Montere elektronikk
- [ ] Kabelføring og ryddig montering
- [ ] Endelig test med plante
- [ ] Dokumentasjon og bruksanvisning

---

## Nøkkelspørsmål som må avklares

1. **Motor**: NEMA 17 (tyngre, mer moment) eller NEMA 14 (lettere, passer bedre)?
2. **Motordriver**: A4988 (billig, noisier) eller TMC2208/TMC2209 (stille, dyrere)?
3. **Høydesensor**: VL53L1X ToF (I2C, nøyaktig, kortere rekkevidde) eller HC-SR04 (ultralyd, lengre rekkevidde, mer støyfølsom)?
4. **Vannsensor**: Kapasitiv (ingen korrosjon) eller flottørbryter (enkelt, pålitelig)?
5. **Ramme**: Aluminium ekstrudering 2020/2040 (dyrt men solid) eller laserskåret/3D-print (billigere)?
6. **Strøm**: 12V system med buck-converter til 3.3V, eller separat 5V og 12V?
7. **LED-lys**: Spesifikasjon på lyset du har?

---

## Komponentkandidater

### Mikrokontroller
- **ESP32-C3 SuperMini** - RISC-V, Wi-Fi, 4MB flash, 400KB SRAM, kompakt

### Steppermotorer
- NEMA 17 (størrelse 42mm) - Standard for dette bruksområdet
- NEMA 14 (størrelse 35mm) - Mer kompakt

### Motordrivere
- A4988 - Billig, opp til 2A, støyende
- TMC2209 - Stille (StealthChop), 2A, UART-konfigurerbar

### Høydesensorer
- **VL53L1X** - ToF laser, 4m rekkevidde, I2C, ±1mm nøyaktighet
- HC-SR04 - Ultralyd, 2-4m, enkel, ±3mm

### Vannsensorer
- Kapasitiv vannivåsensor (XKC-Y25) - Berøringsfri, ingen korrosjon
- Flottørbryter - Enkel og pålitelig

### Solenoidventil
- 12V normalstengt (NO) 1/2" eller 1/4" - Gravity-fed OK

---

## Tidsplan (grov)

| Fase | Estimat |
|------|---------|
| Fase 1: Planlegging | 1-2 uker |
| Fase 2: Mekanisk design | 2-3 uker |
| Fase 3: Elektronikkdesign | 1-2 uker |
| Fase 4: Firmware | 2-4 uker |
| Fase 5: Prototyping | 2-3 uker |
| Fase 6: Montering | 1-2 uker |

---

## Lenker og ressurser

- [ESP32-C3 SuperMini pinout](https://github.com/nodemcu/nodemcu-devkit-v1.0) (fyll inn)
- [T8 lead screw datasheet](hardware/datasheets/)
- [Koblingsskjema](hardware/schematics/)
- [3D-modeller](mechanical/cad/)
