---
title: Standardi CroMesh mreže
description: Dogovoreni standardi hrvatske Meshtastic mreže — regija, modem preset, kanali, MQTT topic i uloge node-ova. Izvor istine za konfiguraciju.
---

# Standardi CroMesh mreže (baza odluka)

Ova stranica sadrži dogovorene postavke CroMesh mreže. Ako tvoja
konfiguracija odstupa od tablice ispod, nećeš (pouzdano) moći komunicirati s ostatkom mreže.

## Sažetak dogovorenih postavki

| Parametar | Vrijednost | Napomena |
|---|---|---|
| Regija (LoRa Region) | `EU_868` | Frekvencija primarnog kanala: 869,525 MHz |
| Modem preset | `LongFast` | Zadana (default) postavka firmware-a |
| Primarni kanal | `LongFast` (javni, zadani ključ) | Glavni kanal za komunikaciju cijele mreže |
| Sekundarni kanal | `cromesh.eu` | Kanal zajednice — vidi [Kanali](kanali.md) |
| MQTT server | `mqtt.cromesh.eu` | Alternativa: `mqtt.meshtastic.org` (oba rade za kartu) |
| MQTT root topic | `msh/EU_868/9A` | `9A` je ITU prefiks Hrvatske |
| Hop limit | 3 (zadano) | Ne povećavati bez potrebe — vidi napomenu ispod |
| Uloga mobilnih uređaja | `CLIENT_MUTE` | Preporuka ako imaš više uređaja |
| Interval slanja lokacije | ~2 h | Preporuka za smanjenje opterećenja kanala |
| Interval slanja node info | ~3 h | Preporuka za smanjenje opterećenja kanala |

> **Upozorenje:** Ne povećavaj hop limit iznad zadane vrijednosti 3 bez jasnog razloga.
> Preveliki broj hopova (5–7) zabilježen je u mreži i nepotrebno opterećuje kanal
> ponavljanjem paketa (pozicije, telemetrija, traceroute), što smanjuje prolaznost
> korisnih poruka za sve.

## Odluka: ostajemo na LongFast

Zajednica je **21. 3. 2026. u 00:01** provela dogovoreni test prelaska na `MEDIUM_FAST`
preset (veća propusnost, teoretski stabilniji kanal u gustim mrežama, ali ~30 % manji domet).

**Rezultat: test nije izdržao ni 24 sata.** Mreža je u Hrvatskoj još uvijek prerijetka —
glavni problem je domet (node-ovi se međusobno ne čuju), a `MEDIUM_FAST` domet ga dodatno
smanjuje. Zaključci zajednice:

- `MEDIUM_FAST` ima smisla tek uz **100+ node-ova u urbanom području** i channel
  utilization trajno iznad ~20–50 %. Trenutno stanje mreže (2026.) ne zadovoljava
  niti jedan od tih uvjeta.
- **Službeni preset CroMesh mreže ostaje `LongFast`.** Svaka buduća promjena bit će
  najavljena i dogovorena u Telegram grupi.

### Kada preset ponovno razmotriti { #kada-ponovno-razmotriti }

Službene [Meshtastic smjernice](https://meshtastic.org/blog/why-your-mesh-should-switch-from-longfast/)
navode da prelazak s `LongFast` ima smisla kod više od ~60 node-ova, velikog prometa,
guste urbane pokrivenosti ili zagušenja, uz uvjet da **svi node-ovi u mreži koriste isti
preset**. Za guste mreže preporučuju `MediumFast`/`MediumSlow` (otprilike 3–4× brži od
`LongFast`, uz kraći domet). Zajednica je za sebe zadržala strože uvjete iz gornje odluke
(100+ node-ova u urbanom području i trajno visoko zauzeće kanala).

Ako uvjeti jednom budu zadovoljeni, postupak prema iskustvima Wellingtona i Bay Areae
(prilagodi ga hrvatskim prilikama):

1. **Test na ključnim lokacijama** (npr. Sljeme) kratko vrijeme, zatim **test dan** za cijelu
   mrežu od 24 sata, unaprijed najavljen u Telegram grupi.
2. Promjene na visokim lokacijama radi **Remote Adminom**, redom, uz mogućnost povratka.
3. Unaprijed odredi **datum prelaska** i koristi **zadanu frekvenciju** novog preseta, da
   korisnik mora promijeniti samo jednu postavku.
4. Najavi promjenu svuda (Telegram, javni kanal) s uputom i poveznicom.
5. Neke routere ostavi privremeno na starom presetu (Wellington ~3 mjeseca) za one koji
   kasne.

## Kako smanjiti opterećenje kanala (dogovorene preporuke)

Za zdravlje mreže zajednica preporučuje sljedeće postavke, posebno korisnicima s više
uređaja:

1. Ako imaš više kućnih node-ova, **mobilne uređaje prebaci u `CLIENT_MUTE`** — i dalje
   šalju i primaju poruke, ali ne retransmitiraju tuđe pakete.
2. **Slanje lokacije postavi na ~2 sata, a node info na ~3 sata** — intervali se tako
   izmjenjuju i održavaju node list živim bez spamanja kanala.
3. Ne šalji masovno traceroute pakete — svaki traceroute višestruko opterećuje mrežu.

Detalji o ulogama node-ova (CLIENT, CLIENT_MUTE, ROUTER...) nalaze se na stranici
[Uloge i imenovanje](uloge-i-imenovanje.md).

## Regulatorni okvir (ukratko)

- 868 MHz je ISM pojas — **za Meshtastic uređaje nije potrebna dozvola**.
- Zakonski limit efektivne izračene snage (ERP) je **27 dBm (500 mW)** u podpojasu koji
  koristi LongFast. Upozorenje: uređaj na 22 dBm + antena od 10 dBi prelazi zakonski limit.
  Vidi [Antene](../antene/index.md) i [Pravila](../zajednica/pravila.md).
- Regulator u RH je **HAKOM**; radioamaterske dozvole i pozivni znakovi provjeravaju se
  na HAKOM-ovim stranicama, ali za Meshtastic **nisu potrebni**.

> **Napomena:** Zajednica još nema formalno definiran postupak donošenja odluka o
> promjeni standarda (tko odlučuje, kojom većinom, gdje se glasa). Dosadašnje odluke
> donošene su konsenzusom na meetup-ima i u Telegram grupi.

<figure class="cromesh-doc-photo">
  <img src="../../assets/images/mreza-standardi.jpg" alt="Radionica zajednice: polaznici u dvorani slušaju predavača" loading="lazy">
  <figcaption>Prvi CroMesh Meetup, by Marko</figcaption>
</figure>
