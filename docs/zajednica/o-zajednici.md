---
title: O zajednici
description: Povijest i organizacija CroMesh zajednice — hrvatska Meshtastic mreža, Telegram grupa, infrastruktura i meetupi.
---

# O zajednici

!!! info ""
    cromesh.eu i docs.cromesh.eu su neovisni, neslužbeni projekti CroMesh zajednice i
    nisu službeno povezani s niti odobreni od strane Meshtastic LLC. "Meshtastic®" je
    registrirani zaštitni znak tvrtke Meshtastic LLC.

## Kratka povijest

- **17. 8. 2025.** — osnovana Telegram grupa **"CroMesh - Meshtastic Hrvatska"**;
  početna jezgra: Petrinja, Karlovac i Vrbovec, uz postojeće entuzijaste u Osijeku.
- **Rujan 2025.** — definiran kanal zajednice `cromesh.eu`; prve propagacije između
  gradova; pokrenut web [cromesh.eu](https://cromesh.eu).
- **18. 10. 2025.** — **prvi CroMesh meetup** u Karlovcu (Prostorija, Mije Krešića 4),
  u suradnji s Karlovac Developers Group, Radioklubom Karlovac i uz podršku Carpe Diem
  Karlovac.
- **Listopad–studeni 2025.** — podignuta vlastita infrastruktura: `mqtt.cromesh.eu`,
  karta `map.cromesh.eu` i dokumentacija `docs.cromesh.eu`
  ([GitHub repo](https://github.com/cromesh/docs.cromesh.eu) — prvi vanjski PR-ovi
  mergani već u studenom).
- **Siječanj 2026.** — zajednica prelazi 50 članova; node-ovi od Slavonije do Dalmacije.
- **Ožujak 2026.** — proveden test `MEDIUM_FAST` preseta; odluka: ostanak na `LongFast`
  (vidi [Standardi](../mreza/standardi.md)).
- **Srpanj 2026.** — zajednica za sada broji oko **120 članova** u Telegram grupi i
  preko **200 node-ova** diljem Hrvatske.
- **Listopad 2026.** — **150+ članova** u Telegram grupi, **400 MQTT node-ova**,
  postavljeni routeri na Sljemenu, Goranova Radionica ([radiona.org](https://radiona.org)); u planu novi susreti!
- **12. 12. 2026.** — planirani meetup u Zagrebu, u prostoru Radione; vidi
  [Novosti](../novosti/index.md).

## Infrastruktura i tko je održava

| Komponenta | Detalji |
|---|---|
| Web (cromesh.eu) | Platforma carrd.co |
| MQTT + karta + docs | Hostano kod člana zajednice u Karlovcu, objavljeno preko Cloudflare tunela |
| Dokumentacija | MkDocs / GitHub — **doprinosi kroz pull requestove su izričito dobrodošli** |
| community.cromesh.eu | U pripremi / eksperimentalno |

Infrastruktura je volonterska — bez SLA, ali s puno entuzijazma.

## Telegram grupa — organizacija po topicima

Grupa je forum s tematskim topicima. Najvažniji za snalaženje:

| Topic | Namjena |
|---|---|
| Chat | Opća rasprava (offtopic izričito dozvoljen) |
| Hardware preporuke | Preporuke uređaja, posebno za početnike |
| Software | Software i firmware problematika |
| Naši kanali | Službene poveznice kanala mreže |
| Testiranje opreme / Debug opreme | Tx/Rx testovi novih node-ova, rješavanje problema |
| Routeri | Infrastrukturni node-ovi |
| Tržnica Novo/Rabljeno | Kupoprodaja opreme među članovima |
| 3D printanje i design | Kućišta, nosači, dizajn |
| Zanimljivi kontakti | Zabilježeni daleki/neobični kontakti na mreži |
| Meetups | Organizacija okupljanja |
| Developer topic | Za programere (firmware, alati, integracije) |
| Random ideje | Brainstorming ("flood" tema) |
| CroMesh patent office | Razrada ideja iz brainstorminga u konkretne projekte |
| Meshcore | Rasprave o MeshCore protokolu |
| Popis članova | Adresar članova (short/long name node-ova) |

## Susjedne zajednice

CroMesh održava prijateljske odnose sa slovenskom zajednicom
([meshnet.si](https://meshnet.si), MQTT `mqtt.meshnet.si`) — iskustva slovenske mreže
(regionalni MQTT topic, organizacija) bila su uzor pri postavljanju hrvatske. Zabilježene
su i prekogranične propagacije (Slovenija, Italija, Austrija, Srbija).

## Kako se uključiti

1. Pridruži se [Telegram grupi](https://t.me/+LMnznzvgKCg2OTc0).
2. Predstavi se u topicu **Chat** — lokacija (okvirno) i oprema.
3. Za upis u adresar mreže javi svoj **short i long name** u topic **Popis članova**.
4. Nabavi opremu ([vodič](../odabir-uredaja/index.md)), konfiguriraj node
   ([prvi koraci](../postavke/prvi-koraci.md)) i javi se na mreži.

<figure class="cromesh-doc-photo">
  <img src="../../assets/images/zajednica-meetup.jpg" alt="Susret zajednice: razni Meshtastic uređaji, radio-stanice i solarni node na stolu" loading="lazy">
  <figcaption>Damjan analizira kutiju za sapun, kućište RPi; by Amir</figcaption>
</figure>
