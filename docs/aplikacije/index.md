---
title: Aplikacije
description: Više o client aplikacijama
tags:
  - Android
  - ios
  - web
---

# <font color="#50EB97">Aplikacije</font>

Pregled razlika između Meshtastic software-a na web sučelju, GTK clientu, Android i iPhone
aplikaciji — sličnosti, poznati bugovi i najčešći problemi.

## Web client (client.meshtastic.org) { #web-client }

Radi izravno u pregledniku bez instalacije, ali oslanja se na **Web Bluetooth** i **Web
Serial API**, koje podržavaju samo preglednici bazirani na Chromiumu (Chrome, Edge) —
Firefox i Safari ne rade. Spajanje je moguće preko HTTP-a (kad je node na istoj mreži),
Bluetootha ili serijskog USB kabela. Najveći nedostatak: **web client je privremen** —
osvježiš li stranicu, izgubiš prikazane poruke jer se ništa lokalno ne sprema, a node u
memoriji drži tek ograničen broj zadnjih poruka (kružni buffer). Poznati bugovi
uključuju povremenu neuspješnost u prosljeđivanju Bluetooth postavki na uređaj nakon
spremanja te grešku "This connection type requires Web Bluetooth" na Linuxu čak i uz
podržani Chrome (obično zbog isključenog Bluetootha na razini OS-a ili blokiranog
`chrome://flags` eksperimenta).

**Poveznice:** [client.meshtastic.org](https://client.meshtastic.org) ·
[službena dokumentacija](https://meshtastic.org/docs/software/web-client/)

## GTK client (Linux desktop) { #gtk-client }

Ovo je **neslužbena**, zajednička aplikacija (`gtk-meshtastic-client`, GTK4/Libadwaita,
autor kop316), dostupna kroz Debian/Ubuntu pakete, a Flatpak se gradi sam iz izvornog
koda (nije na Flathubu). Radi preko istog Python API-ja kao
[CLI](https://meshtastic.org/docs/software/python/cli/), pa podržava Serial, Bluetooth i
TCP/IP spajanje. Dizajn joj je
adaptivan — radi jednako dobro na Linux mobilnim uređajima (npr. Librem 5) kao i na
desktopu. Kako nije službeni Meshtastic proizvod, funkcijski katkad kasni za
Android/iOS aplikacijama (nove postavke firmware-a stižu prvo tamo), a dokumentacija i
broj korisnika su znatno manji, pa je rješavanje problema sporije.

**Poveznice:** [izvorni kod (GitLab)](https://gitlab.com/kop316/gtk-meshtastic-client) ·
[Debian paket](https://packages.debian.org/trixie/gtk-meshtastic-client) ·
[Ubuntu paket](https://packages.ubuntu.com/resolute/gtk-meshtastic-client) ·
[upute za Flatpak](https://gitlab.com/kop316/gtk-meshtastic-client#build-flatpak)

## Android aplikacija { #android }

Najzrelija je i najkorištenija aplikacija — bogata funkcijama, s kartom, upravljanjem
cijelom mrežom i mogućnošću spajanja preko Bluetootha, USB-a i WiFi-ja. Uobičajeni
problemi: BLE veza zna otpasti nakon nadogradnje firmware-a (rješenje je zaboraviti
Bluetooth uređaj u sistemskim postavkama i ponovno ga upariti — sigurnosna mjera bez
zaobilaznog rješenja), a razlike među proizvođačkim Android nadogradnjama ponekad
utječu na pouzdanost pozadinskog BLE skeniranja.

**Poveznice:** [Google Play](https://play.google.com/store/apps/details?id=com.geeksville.mesh) ·
[APK (GitHub releases)](https://github.com/meshtastic/Meshtastic-Android/releases) ·
[izvorni kod (GitHub)](https://github.com/meshtastic/Meshtastic-Android) ·
[službena dokumentacija](https://meshtastic.org/docs/software/android/)

## iPhone/iPad/macOS aplikacija (Apple) { #apple }

Funkcijski prati Android, ali s manjim zaostatkom u pojedinim značajkama (dugogodišnja
pritužba zajednice da Android i iOS timovi ne uvode nove opcije istovremeno). Podržava
zadnje dvije glavne verzije iOS-a/iPadOS-a/macOS-a. Isti BLE re-pairing problem kao na
Androidu — nakon ponovnog flash-anja firmware-a treba zaboraviti uređaj u Bluetooth
postavkama sustava i ponovno ga upariti.

**Poveznice:** [App Store](https://apps.apple.com/app/meshtastic/id1586432531) ·
[izvorni kod (GitHub)](https://github.com/meshtastic/Meshtastic-Apple) ·
[službena dokumentacija](https://meshtastic.org/docs/software/apple/)

## Zasloni na uređaju (BaseUI, MUI, InkHUD) { #zasloni }

Uz aplikacije, sam uređaj može imati sučelje. Postoje tri službene varijante
([dokumentacija](https://meshtastic.org/docs/configuration/device-uis/)):

- **BaseUI** je zadano sučelje za OLED i jednostavne TFT zaslone. U verziji 2.7 je
  preimenovano i iznova dizajnirano: regija i vremenska zona postavljaju se izravno na
  uređaju, digitalni sat (12 ili 24 h), ikona za favorite i izbornik koji se sam skriva. Na
  podržanim TFT uređajima moguće je **prebacivanje između BaseUI i MUI bez flashanja
  zasebnog firmwarea**. Firmware 2.8 donosi obojeni BaseUI za TFT zaslone.
- **Meshtastic UI (MUI)** je zasebno sučelje prilagođeno dodiru: poruke, karta, navigacija
  i osnovne postavke bez mobilne aplikacije.
- **InkHUD** je sučelje za **e-ink** zaslone, zamišljeno kao brz pogled "na prvu".
  Upravlja se jednom tipkom: kratki pritisak mijenja aplet, a dugi otvara izbornik. Apleti
  prikazuju različite informacije i mogu se uključiti ili isključiti, a "tiling" prikazuje
  više apleta odjednom (Options → Layout).

**InkHUD instalacija:** u web flasheru odaberi firmware 2.6+ i uključi "Install InkHUD
display", ili preuzmi gotov firmware s nastavkom `-inkhud` u nazivu. To je zaseban
firmware, ne postavka u standardnom. Nakon flashanja postavi regiju i vremensku zonu.

Prema službenoj stranici (stanje iz lipnja 2025.) InkHUD podržava, među ostalima,
**LilyGo T-Echo**, Elecrow ThinkNode M1, LilyGo T3 S3 E-Paper, Heltec MeshPocket, Heltec
Vision Master E213/E290 i Heltec Wireless Paper. Popis se širi, pa ga provjeri na
[stranici InkHUD-a](https://meshtastic.org/docs/configuration/device-uis/inkhud/).

## Zajedničke karakteristike { #zajednicke-karakteristike }

Sve četiri varijante koriste isti temeljni protokol i istu logiku konfiguracije (LoRa regija,
kanali, uloge node-ova), pa QR kod/URL za pridruživanje kanalu generiran u jednoj
aplikaciji radi i u ostalima. **PKC (Public Key Cryptography) enkripcija za direktne
poruke** aktivno se uvodi u svim clientima, ali brzina uvođenja varira. Najčešći opći
problem korisnika: nepodudaranje verzije firmware-a i verzije aplikacije/web clienta —
nakon nadogradnje firmware-a gotovo uvijek treba i najnoviju verziju clienta, inače
dolazi do neuspjelog spajanja ili netočno prikazanih postavki.

<figure class="cromesh-doc-photo">
  <img src="../assets/images/v371-software.jpg" alt="SenseCAP trackeri korišteni u speleološkoj ekspediciji" loading="lazy">
  <figcaption>SenseCAP trackeri korišteni u speleološkoj ekspediciji by Damjan</figcaption>
</figure>
