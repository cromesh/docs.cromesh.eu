---
slug: zero-cost-hops
date: 2026-12-01
categories:
  - Routing
---

# Zero-Cost Hops: routeri koji ne troše hopove

Od firmwarea **2.7.11** favorizirani routeri prosljeđuju poruke tako da se broj
preostalih hopova ne smanjuje. Poruka koja prijeđe preko dobro postavljene
infrastrukture troši manje hopova, a maksimum od 7 ostaje isti.

<!-- more -->

Funkcija nema zasebnu postavku, uključuje se postavljanjem uloga i favorita:

- `ROUTER` za istaknute lokacije, `ROUTER_LATE` za popunjavanje praznina, `CLIENT_BASE` kod kuće.
- Infrastrukturni routeri međusobno su označeni kao favoriti.
- Na krovnom `CLIENT_BASE` node-u favoriziraj lokalne routere i svoje ručne uređaje.

Firmware 2.7.11+ trebaju samo node-ovi s ulogom `ROUTER`, `ROUTER_LATE` ili
`CLIENT_BASE`; obični klijenti ne trebaju ništa mijenjati.

Detalje i ograničenja vidi u [Uloge i imenovanje](../../mreza/uloge-i-imenovanje.md#zero-cost-hops).
Izvor: [Meshtastic blog](https://meshtastic.org/blog/zero-cost-hops-favorite-routers/).
