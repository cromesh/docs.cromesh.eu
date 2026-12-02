---
slug: ne-vidim-mrezu-discovery
date: 2026-12-01
categories:
  - Vodiči
---

# Novi node ne vidi lokalnu mrežu? Probaj Discovery

Najčešći razlog nije kvar uređaja, nego postavke: node-ovi se čuju samo ako imaju isti
**preset** i istu frekvenciju. Aplikacije za Android i Apple imaju funkciju **Discovery**
koja ti to pomaže provjeriti.

<!-- more -->

Discovery redom prolazi kroz presete, sluša na svakom određeno vrijeme i rangira ih po
broju node-ova koje je aplikacija čula. Skenira samo zadani slot i javni kanal, pa prazan rezultat ne
znači da nikoga nema u blizini.

Korisni koraci, kratko:

1. Provjeri regiju (`EU_868`) i preset (`LongFast`, kako je dogovoreno u CroMeshu).
2. Ne preimenuj primarni kanal: preimenovanjem se mijenja frekvencijski pojas.
3. Privatne grupe drži na sekundarnim kanalima, ne na primarnom.
4. Isprobaj izravnu poruku. Samo potvrda primatelja dokazuje isporuku.

Cijeli postupak je u [Čestim pitanjima](../../faq/index.md#novi-node-ne-vidi-mrezu).
Izvor: [Meshtastic blog](https://meshtastic.org/blog/finding-your-local-mesh/).
