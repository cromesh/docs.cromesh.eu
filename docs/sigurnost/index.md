---
title: Sigurnost i enkripcija
description: Što je u Meshtasticu zaštićeno, a što nije — kanali, zadani ključ, izravne poruke, potpisani paketi i praktične preporuke za CroMesh.
tags:
  - sigurnost
  - enkripcija
  - privatnost
---

# <font color="#50EB97">Sigurnost i enkripcija</font>

Kratki vodič kroz to što Meshtastic štiti, a što ne. Namijenjen je korisnicima, a ne
kriptografima. Tehnički detalji su u
[službenoj dokumentaciji](https://meshtastic.org/docs/overview/encryption).

## Poruke na kanalima

Svaki kanal ima zajednički ključ (PSK). Poruke se šifriraju AES-om (AES-128 za 16-bajtni, a
AES-256 za 32-bajtni ključ), a **tko ima ključ, čita sve poruke na kanalu**.

!!! warning "Zadani ključ je javan"
    Ključ zadanog primarnog kanala (`AQ==`) objavljen je u dokumentaciji, pa **svatko može
    čitati promet na njemu**. CroMesh koristi javni `LongFast` na zadanom ključu, zato na
    njemu ne piši ništa osjetljivo. Vidi [Kanali](../mreza/kanali.md).

Privatnu grupu napravi kao **sekundarni kanal** s vlastitim ključem, a primarni kanal
ostavi netaknut.

Bez dodatnog potpisa, poruku na kanalu može krivotvoriti svatko tko ima ključ, pa je
pošiljatelj tvrdnja, a ne dokaz. Firmware 2.8.1+ omogućuje da kanal koristi AES-CCM (opcija
*Use AEAD*), koji otkriva neovlaštene izmjene; svi node-ovi na kanalu moraju imati istu
postavku.

## Izravne poruke (PKC)

Izravne poruke (DM) imaju vlastitu zaštitu: svaki node ima par ključeva (X25519), a poruku
mogu pročitati samo pošiljatelj i primatelj (AES-256-CCM), pri čemu primatelj zna tko ju je
poslao. Node ne šalje DM node-u čiji javni ključ nije dobio. Prije verzije 2.5 DM-ovi su bili
zaštićeni samo ključem kanala.

Za provjeru da razgovaraš s pravim node-om firmware 2.7 uvodi **Key Verification**:
šesteroznamenkasti kod koji potvrđuje da dva node-a komuniciraju sa svojim ključevima
(podrška u aplikacijama stiže postupno).

## Potpisane emitirane poruke (2.8)

Firmware 2.8 potpisuje emitirane poruke ključem identiteta. Zadano pravilo (*Compatible*)
prihvaća i nepotpisane pakete; *Balanced* i *Strict* ga pooštravaju. Veće poruke koje ne stanu
u LoRa okvir šalju se nepotpisane, a DM-ovi se ne potpisuju jer ih ionako identificira
zajednički ključ. Pogledaj i [Firmware 2.8](../firmware/index.md#firmware-28-sto-ceka).

## Što nije zaštićeno

- **Zaglavlja paketa nisu šifrirana**, pa ih vide i node-ovi koji samo prosljeđuju.
- **Nema forward secrecy:** snimljen promet može se dešifrirati kasnije ako ključ procuri.
- **Identitet node-a je "trust on first use":** nema središnjeg tijela koje jamči ključeve.
  Novi ključ znači novi broj node-a.
- **Fizički pristup:** s node-a bez nadzora koji ima ključeve kanala ključeve je moguće
  izvući.
- **Baza node-ova je ograničena** (oko 120 node-ova na većini nRF52840 i ESP32 uređaja),
  pa se stariji zapisi brišu; favoriti se čuvaju.
- **Remote Admin** koristi iste ključeve kao DM, prihvaća se od najviše tri administratorska
  ključa, a svaka promjena traži jednokratni kod valjan 5 minuta.

## MQTT

Node dešifrira pakete prije nego ih preda klijentu. Postavka *Encryption Enabled* određuje
šalju li se paketi preko MQTT-a šifrirani ili dešifrirani. U CroMeshu je uplink preporučen
na javnom `LongFast` kanalu (potreban je za kartu), dok ga na **privatnim kanalima ne
uključuj**, jer bi njihov (šifrirani) promet izašao na MQTT server. Detalji u
[Kanali](../mreza/kanali.md), [MQTT](../mqtt/index.md) i
[MQTT postavke](../postavke/mqtt-postavke.md).

## Kratka pravila za CroMesh

1. Na javnom `LongFast` kanalu pretpostavi da **sve čita svatko**.
2. Privatne razgovore vodi **izravnim porukama** ili **sekundarnim kanalom** s vlastitim ključem.
3. Ključeve privatnih kanala dijeli samo izvan mreže (osobno, QR kod).
4. Ne ostavljaj node s osjetljivim ključevima bez nadzora ako ga netko može fizički doseći.
5. Nakon nadogradnje na 2.8 očekuj novi broj node-a.

Obrada osobnih podataka na map.cromesh.eu i mqtt.cromesh.eu opisana je na stranici
[Zaštita privatnosti](../privatnost/index.md).
