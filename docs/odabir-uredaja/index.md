---
title: Odabir pravog uređaja za Meshtastic
description: Vodič kroz najčešće mikrokontrolere i uređaje koji se koriste s Meshtastic-om, uz usporedbu konkretnih modela korištenih u CroMesh zajednici.
tags:
  - Hardware
  - Uređaji
  - Početnici
---

# <font color="#50EB97">Odabir uređaja</font>

Odabir pravog uređaja za Meshtastic ključan je korak za svakog početnika.  
Iako na prvu svi uređaji djeluju slično, razlikuju se po **srcu svoje elektronike — mikrokontroleru (čipu)**.

## Prvo pravilo: nRF52 ili ESP32?

Najvažnija odluka pri kupnji nije brand nego **čip**:

| Čip | Prednosti | Nedostaci | Kada ga uzeti |
|---|---|---|---|
| **nRF52840** | Vrlo mala potrošnja (dani/tjedni na bateriji), stabilniji rad | Nema WiFi | **Preporuka zajednice** za mobilne i solarne node-ove |
| **ESP32 / ESP32-S3** | Ima WiFi (potreban za MQTT gateway bez mobitela), jeftiniji | Znatno veća potrošnja, deep sleep zna raditi probleme | Fiksni node na stalnom napajanju, MQTT gateway |

> **Napomena:** Službena preporuka zajednice za početnike: **nRF52 uređaj** (npr. Seeed
> Wio nRF, ~23 € + antena) ako ti WiFi nije nužan — "puno štedljivije i stabilnije
> rješenje".

Za dublji pregled prednosti i mana pojedinog čipa vidi [ESP32](esp32.md),
[nRF52](nrf52.md), [RP2040](rp2040.md) i [Zaključak](zakljucak.md).

## Uređaji korišteni u zajednici

### Stacionarni / univerzalni

| Uređaj | Čip | Komentar zajednice |
|---|---|---|
| **Heltec V3** | ESP32-S3 | Najjeftiniji ulaz u Meshtastic; provjeren, masovno korišten u mreži. Sa stock antenom 1–2 km kroz urbanu sredinu. Dijeli konfiguraciju s TLora T3-S3. Prijave resetiranja i gubitka postavki (uzrok nepotvrđen) — vidi [Rješavanje problema](../rjesavanje-problema/index.md) |
| **Heltec V4** | ESP32-S3 | WiFi, snažniji; do 27–28 dBm TX (≈ 4× više od V3), ali **vidi upozorenje ispod** |
| **RAK4631 WisBlock** | nRF52840 | Modularni sustav (senzori, GNSS, Ethernet...); base ploča ima **ugrađen solarni ulaz**; 40–45 h rada na staroj 18650 s GNSS + BME280. Pouzdan (godina rada u vinogradu); potreban baseboard. Preporuka za ozbiljne solarne routere |
| **Seeed SX1262 + XIAO ESP32S3** | ESP32-S3 | Povoljan kit; nema bateriju (napajanje powerbank/USB) |
| **Seeed XIAO nRF52 + SX1262 kit** (XIAO nRF52840 + Wio-SX1262) | nRF52840 | Štedljiva varijanta, kompaktna i jeftina (oko 15 € s PDV-om), pogodna za solar i routere; nema ugrađen solarni ulaz — solar ide preko vanjskog MPPT-a i BMS-a. Zahtijeva lemljenje B2B/pinova |
| **Heltec T114 / Mesh Node T114** | nRF52840 | Štedljiv, službeno podržan |
| **Heltec MeshPocket** | nRF52840 | Kompaktna gotova varijanta |
| **Heltec T096** | nRF52840 | Dobra štednja baterije; nema WiFi-ja (Bluetooth 5 LE); SX1262 do 28 dBm i GNSS |
| **Station G2** | — | ⚠️ Zabilježeni isti problemi "gluhoće" prijema kao Heltec V4 s vanjskim antenama |
| **SenseCAP Solar Node P1-Pro** | nRF52840 | Gotov solarni node (XIAO nRF52840 + Wio-SX1262, do 22 dBm), solar 5 W i četiri ćelije 18650 od 3350 mAh u kompletu (verzija P1 dolazi bez baterija); dostupan kod Seeeda; potvrđeno besprijekorno radi u mreži |
| **Heltec MeshTower V2** | nRF52840 | Gotov solarni outdoor node prema podacima proizvođača: SX1262 do 30 dBm (postoji i opcija 22 dBm), solar 18 V / 10 W, 3 × 2800 mAh, aluminijsko kućište IP66. Provjerenih iskustava zajednice za sada nema, a u grupi su se pojavila upozorenja o kvaliteti |

### Mobilni / džepni

| Uređaj | Čip | Komentar zajednice |
|---|---|---|
| **LILYGO T-Echo / T-Echo Plus** | nRF52840 | E-ink, odličan battery life; Plus verzija: veća baterija, bolja antena, bolji standby. Popularan mobilni uređaj u zajednici; zabilježen domet do 50 km direktno s Medvednice |
| **Seeed T1000-E (card tracker)** | nRF52840 | Mali tracker; dokazan i kao GPS tracker za kućne ljubimce (custom 3D print nosač). Baterija 700 mAh: oko 2 dana uz GPS i telemetriju (oko 3 dana bez njih, do tjedan dana u power save načinu); nema ekrana |
| **Seeed Wio Tracker L1 / L1 Pro** | nRF52840 | GPS tracker; verzija L1 Pro ima ugrađenu bateriju od 2000 mAh, može raditi bez mobitela, USB-C; cijena oko 50 € iz Njemačke; ⚠️ GPS bug u beta firmware-u (ispravljen u alphi) |
| **Elecrow ThinkNode M1** | nRF52840 | GPS + e-paper; mala potrošnja, izdržljiv, prihvatljiva cijena — preporučen kao mobilni node. Pri neuspjelom ažuriranju koristiti web flasher |
| **LILYGO T-Deck Plus** | ESP32-S3 | Samostalan uređaj s tipkovnicom i ekranom (ne treba mobitel); dostupan i iz EU (DE) skladišta |

> **Novo:** firmware je dobio podršku za **Heltec Tracker V2** (u alphi 2.7.12). Iskustava
> zajednice još nema. Za e-ink uređaje (npr. T-Echo, ThinkNode M1) postoji zasebno sučelje
> **InkHUD**, vidi [Aplikacije](../aplikacije/index.md#zasloni). Firmware 2.8 uklanja
> nRF52832 target; uređaji s nRF52840 (većina iz tablice) to se ne tiče.

> **Upozorenje — Heltec V4:** Revizija ploče **4.2** ima ozbiljan hardware-ski problem sa
> šumom (noise floor ~ −83 dB) — pojačava signal, ali i šum, pa je s većim vanjskim
> antenama (40 cm+) praktički gluh; s malim antenama do 20 cm radi korektno. Revizija
> **4.3** problem rješava (noise floor ~ −110 dB). Dodatno: pojačalo (PA) ne radi
> ispravno na firmware-u starijem od **2.7.12** (koristi 2.7.13+), a za prijem postoji
> LNA fix u novijoj alphi. Kod kupnje provjeri reviziju ploče; kontrola kvalitete
> proizvodnje Helteca je po iskustvima članova promjenjiva.

## Gdje kupiti

- Službene stranice proizvođača (Heltec, LILYGO, Elecrow, Seeed, RAK) — uredno
  dostavljaju u Hrvatsku; LILYGO i Seeed imaju i EU (njemačko) skladište, iz kojeg se
  može naručiti direktno (potvrđeno iskustvom člana zajednice).
- **Seeed Studio** ima EU skladište (Njemačka). Dostava se razlikuje po skladištu (EU, SAD, Kina).
- **DIYKits.eu:** trgovina u Zagrebu, u ponudi je ESP32 inačica.
- AliExpress — često znatno povoljnije (npr. Heltec V4 + kućište + 3000 mAh baterija +
  whip antena ≈ 52 €); [diykits.eu](https://www.diykits.eu) za gotove kitove.
- **Tržnica Novo/Rabljeno** topic u Telegram grupi — članovi redovito prodaju/poklanjaju
  opremu (npr. rabljeni T-Echo ~25 €, Meshnology N37 s Wio Tracker L1 ~30 €).
- **Kućišta za vanjsku montažu:** nadžbukna kutija za vanjsku upotrebu (Bauhaus), kutije za
  optiku (Nuškalo). Zajednica 3D-printa kućišta za Heltec (uključujući magnetne nosače) —
  vidi [3D print kućišta](../hardver/3d-print.md).
- **Kabeli i konektori:** vidi [Antene](../antene/index.md#kabeli-i-konektori). U CroMesh
  zajednici dostupni su i doniraju se sleeve dipoli i pigtaili.

> **Napomena:** Prije kupnje "jeftinog čuda" s AliExpressa pitaj u grupi — velika je
> vjerojatnost da je netko taj točno model već testirao.

<figure class="cromesh-doc-photo cromesh-doc-photo--narrow">
  <img src="../assets/images/v361-odabir-uredaja-pwrd.jpg" alt="Meshtastic uređaj s antenom" loading="lazy">
  <figcaption>Seeed WIO Tracker L1 by Damir</figcaption>
</figure>
