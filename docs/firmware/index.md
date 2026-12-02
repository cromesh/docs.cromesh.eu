---
title: Meshtastic firmware
description: Deep dive u Meshtastic firmware
tags:
  - Firmware
  - github
  - compile
  - build
---

## <font color="#50EB97">Meshtastic Firmware</font>

Meshtastic Firmware je službeni software (open‑source) koji pokreće Meshtastic uređaje.

### Metode flash-anja firmware-a

- **Web Flasher**  
  Najlakši način za ESP32 (i druge) uređaje: koristi se web sučelje koje komunicira preko serijskog porta. [Više o tome ovdje](https://flasher.meshtastic.org/)
- **CLI skripte**  
  Za naprednije korisnike: koristi se `esptool` i skripte koje su dio Meshtastic alata. [Više o tome ovdje](https://meshtastic.org/docs/getting-started/flashing-firmware/esp32/cli-script/)
- **UF2 Drag & Drop**  
  Za nRF52 i RP2040: uređaj postane USB disk, i .uf2 datoteka se jednostavno kopira na disk. [Više o tome ovdje](https://meshtastic.org/docs/getting-started/flashing-firmware/nrf52/drag-n-drop/)
- **OTA (Over-The-Air) flash-anje**  
  Kod nRF52 uređaja podržano je flash-anje firmware-a preko Bluetootha. [Više o tome ovdje](https://meshtastic.org/docs/getting-started/flashing-firmware/nrf52/ota/)

### Verzije firmware-a

Meshtastic firmware se izdaje u nekoliko verzija, kako bi korisnici mogli birati između stabilnosti i novih funkcionalnosti:

- **Beta (stabilna)**  
  Preporučena za većinu korisnika. Testirana i pouzdana verzija firmware-a.
- **Alpha**  
  Najnovije promjene i netestirane funkcionalnosti. Može sadržavati bugove i ne preporučuje se za svakodnevnu upotrebu.

### Preporučena verzija za zajednicu { #preporucena-verzija }

Stanje na **1. 12. 2026.**; prije nadogradnje provjeri aktualno stanje na
[flasher.meshtastic.org](https://flasher.meshtastic.org).

| Grana | Status | Napomena |
|---|---|---|
| **2.7.x (beta)** | Preporučena za većinu korisnika | Heltec V4: koristi 2.7.13+ (pojačalo ne radi ispravno na starijima od 2.7.12). Iskustva s betom 2.7.26 su različita, vidi [Poznati problemi](#poznati-problemi-pri-azuriranju) |
| **2.8.0** | Povučena | Službeno povučena zbog greške u potpisivanju paketa; ne instaliraj |
| **2.8.1** | Alpha | Prema službenoj objavi (8. 10. 2026.) "nije spremna za široku uporabu"; pričekaj betu |

### Firmware 2.8 — što čeka { #firmware-28-sto-ceka }

Nova glavna verzija mijenja nekoliko stvari koje se tiču cijele mreže. Prema službenoj
objavi, 2.8 donosi:

- **potpisane pakete:** node potpisuje emitirane poruke ključem identiteta; pravila su
  *Compatible* (zadano, prihvaća i nepotpisane), *Balanced* i *Strict*;
- **privatnost lokacije:** na javnim kanalima se ne šalje precizna lokacija, a za točnu
  lokaciju treba koristiti privatni kanal;
- **veće mreže:** baza node-ova prilagođena memoriji ploče, filtriranje duplikata,
  ograničenje učestalosti slanja i hop limit ovisan o zagušenju;
- **zaslone:** obojeni BaseUI za TFT uređaje i InkHUD s offline kartama (vidi
  [Aplikacije](../aplikacije/index.md#zasloni));
- **radio:** "Tiny" presete, amaterske opsege s *Ham Modeom* i način samo za prijem.

!!! warning "Prije nadogradnje na 2.8"
    - **Brojevi node-ova se mijenjaju**, jer se izvode iz javnog ključa. Nakon
      nadogradnje ažuriraj favorite, MQTT topice i dashboarde.
    - Pozicija i telemetrija su po defaultu isključene; dugi nazivi su ograničeni na
      24 bajta.
    - Format datotečnog sustava se promijenio. Ako node upadne u bootloop, napravi
      **full erase**, flashaj i vrati konfiguraciju. Prije nadogradnje **spremi
      konfiguraciju**.
    - Ne ostavljaj node na 2.8.0: potpisi 2.8.0 i 2.8.1 nisu kompatibilni. Node-ovi na 2.7
      mogu komunicirati s 2.8.1.
    - Node-ovi sa starim firmwareom koji ne prati hopove neće biti prosljeđivani.
    - Uklonjeni su target nRF52832 (većina uređaja iz ove dokumentacije koristi nRF52840
      i to se ne tiče) i regija UA_868 (prelazi u EU_868).

**Što to znači za CroMesh:** karta map.cromesh.eu oslanja se na pozicije koje node-ovi
šalju na javnom kanalu `LongFast`. Zbog privatnosti lokacije i isključene pozicije po
defaultu, prikaz node-ova na karti će se vjerojatno promijeniti. Zajednica treba
dogovoriti preporučene postavke kad 2.8 postane stabilan (vidi
[Standardi](../mreza/standardi.md)).

!!! note "Ham Mode"
    Amaterski opsezi i Ham Mode novost su u 2.8. Dogovora zajednice o njihovom korištenju
    zasad nema. Prije uključivanja provjeri HAKOM propise i imaš li potrebnu radioamatersku
    licencu.

Izvor: [Meshtastic blog — Let's talk about 2.8](https://meshtastic.org/blog/lets-talk-about-2-8/).
Kratki sažetak: [Novosti — Firmware 2.8](../novosti/posts/2026-12-01-firmware-2-8.md).

### Poznati problemi pri ažuriranju { #poznati-problemi-pri-azuriranju }

- Prije OTA ažuriranja potrebno je jednokratno flashati **OTA bootloader**:
  <https://meshmonitor.org/firmware-ota-prerequisites.html#one-time-ota-bootloader-setup>.
- WiFi OTA ažuriranje prema iskustvima nije pouzdano.
- Za XIAO nRF52 koristi **web flasher**. Ako se uređaj ne oporavi, na MeshCore web
  flasheru pod XIAO nRF52 + Wio Kit postoji opcija popravka bootloadera, nakon čega
  slijedi puno brisanje (full erase) i flashanje Meshtasticom.
- **Beta 2.7.26:** različita iskustva. Za jedan XIAO nRF uređaj nakon nadogradnje node
  više nije radio ni nakon full erasea (vraćanje na 2.7.15 pomoglo je), dok je drugim
  članovima na XIAO nRF52 i Heltec V4 radila bez problema.
- Alat zajednice za OTA: <https://github.com/vedranius/meshtastic-ota-updater> (nije
  službeni, koristiti oprezno).

Općenito, iskustva s ažuriranjem razlikuju se od verzije do verzije firmwarea.

Ostali problemi s uređajima: [Rješavanje problema](../rjesavanje-problema/index.md).

### Razvoj i doprinos

- Firmware je razvijen uz pomoć **PlatformIO** alata, što omogućava [buildanje](https://meshtastic.org/docs/development/firmware/build/) za različite platforme i mikrokontrolere.  
- Kao open-source projekt, članovi zajednice mogu sudjelovati u poboljšanjima,
  dodavanju novih značajki te podršci za nove tipove uređaja.

Za više informacija i detaljne upute o tome **kako flash-ati firmware**, možete posjetiti službenu dokumentaciju:  
[Meshtastic - Flashing Firmware](https://meshtastic.org/docs/getting-started/flashing-firmware/)
