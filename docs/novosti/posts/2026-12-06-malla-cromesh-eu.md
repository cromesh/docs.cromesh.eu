---
slug: malla-cromesh-eu
date: 2026-12-06
categories:
  - Infrastruktura
---

# NOVO: malla.cromesh.eu

Karta **map.cromesh.eu** preselila je na novi fizički server kolege Sipe, a uz nju je
pokrenut i novi alat za analizu mreže: **malla.cromesh.eu**.

<!-- more -->

## Selidba karte

**map.cromesh.eu** promijenila je fizički server i od sada radi kod kolege **Sipe**.
Adresa karte ostaje ista: [map.cromesh.eu](https://map.cromesh.eu).

Sipe je na istom serveru pokrenuo i projekt **Malla**, koji je zasad dostupan na
[malla.cromesh.eu](https://malla.cromesh.eu). Hvala, Sipe!

**Razina usluge (SLA) za Mallu je 99 %.**

## Što je Malla

[Malla](https://github.com/zenitraM/malla) je open source (MIT) web analizator Meshtastic
mreža. Hvata pakete s MQTT servera, sprema ih u bazu podataka i nudi web sučelje za
pregled i pretraživanje. Podaci dolaze iz iste MQTT infrastrukture kao i karta, više o njoj
vidi u [MQTT](../../mqtt/index.md).

<figure class="cromesh-doc-photo">
  <a href="https://malla.cromesh.eu" target="_blank" rel="noopener">
    <img src="/assets/images/novosti-malla-dashboard.jpg" alt="Snimka zaslona: Malla, Mesh Network Dashboard na malla.cromesh.eu" loading="lazy">
  </a>
  <figcaption>Malla, Mesh Network Dashboard — <a href="https://malla.cromesh.eu" target="_blank" rel="noopener">malla.cromesh.eu</a></figcaption>
</figure>

## Što stranica radi

| Dio | Što prikazuje |
|---|---|
| **Dashboard** | Broj node-ova i gatewaya, broj poruka, zdravlje mreže (pokrivenost, uspješnost poruka, medijan RSSI-ja) i nedavnu aktivnost |
| **Chat** | Pregled poruka s mreže |
| **Packets** | Preglednik paketa s filtriranjem |
| **Nodes** | Popis node-ova s hardverom, ulogom i podacima o signalu |
| **Traceroutes** | Povijest traceroute zahtjeva |
| **Map** i **Network Graph** | Karta node-ova i graf povezanosti: tko koga čuje |
| **Tools** | Analiza hopova, usporedba gatewaya, najduže veze i line of sight |

Malla nadopunjuje kartu: dok **map.cromesh.eu** pokazuje gdje su node-ovi, Malla pokazuje
što se na mreži događa, od prometa i kvalitete signala do toga koliko hopova poruke
prelaze do gatewaya.

!!! note "Napomena"
    Malla je zasad novi projekt u razvoju, pa se izgled i funkcije stranice mogu mijenjati.
