# CroMesh Dokumentacija

Ova dokumentacija koristi [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) za generiranje modernog, responzivnog web sučelja. Stranicu uređuju CroMesh članovi, uz pomoć AI (Claude; ChatGPT) engine-a za izradu, restrukturiranje, lekturu i provjeru dokumentacijskog sadržaja od verzije v2. Debugu i lekturi pristupili su članovi zajednice.

## Struktura dokumentacije

- **Home** — naslovnica s brzim poveznicama i pregledom zajednice
- **Početak** — uvod u Meshtastic i prvi koraci za nove korisnike
- **Česta pitanja** — opća pitanja (Česta pitanja, Rješavanje problema, O zajednici, Pravila)
- **Postavke** — prvi koraci i konfiguracija uređaja (LoRa, kanali, korisnik, uređaj, MQTT)
- **Odabir uređaja** — usporedba čipova (ESP32, nRF52, RP2040) i preporuke uređaja
- **Hardware** — antene, montaža i zaštita, 3D print kućišta, solarno napajanje, oživljavanje i punjenje LiIon ćelija
- **Software** — aplikacije, firmware, MQTT, mapiranje i nadzor, sigurnost i enkripcija
- **Mreža** — dogovoreni standardi, kanali, uloge node-ova, infrastruktura (poznati routeri i repetitori)
- **MeshCore** — pregled protokola, postavke (uključujući usmjeravanje, povezivanje i observere te poznate probleme), rad uz Meshtastic, poveznice i pravna napomena
- **Novosti** — blog zajednice: meetupi, firmware, routing (arhiva i kategorije)

## Licenca

Sadržaj ove dokumentacije dostupan je pod licencom [Creative Commons Imenovanje-Dijeli pod istim uvjetima 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/), osim ako je za pojedini dio izričito navedeno drugačije. Detalji u [LICENSE](./LICENSE) datoteci. Radi se o share alike principu, dakle slobodno je dijeljenje informacija sa stranice sve ukoliko informacija ostaje besplatna.

© CroMesh zajednica 2025.-2026.

## Verzije

```text
v2.0.0   2026-07-17  Prve tematske sekcije
v3.0.0   2026-07-22  Restrukturirana navigacija
├─ v3.1.0  Pretraga, logo i restrukturiran Uvod
│  ├─ v3.1.1  Ispravci pretrage i podnožja, Telegram poveznica, Hardver dodaci
│  ├─ v3.1.2  Vodič Oživljavanje LiIon
│  └─ v3.1.3  Licenca CC BY-SA 4.0
├─ v3.2.0  Tags, MQTT i pravne napomene
├─ v3.3.0  Lektura i terminološka dosljednost
├─ v3.4.0  MeshCore integracija i FAQ restrukturiranje
├─ v3.5.0  Vizualni redizajn i mrežne pozadine
│  ├─ v3.5.1  Vizualne sekcije, pozadine po granama
│  ├─ v3.5.2  Antene vodič
│  └─ v3.5.3  MeshCore spojen u faq.md
├─ v3.6.0  Ispravljen prijelom riječi na naslovnici
│  ├─ v3.6.1  Community fotografije hardvera i uređaja
│  ├─ v3.6.2  Stilizirane SVG ikone u navigaciji
│  └─ v3.6.3  Home poveznice, klikabilne kućice i 18650 fotografija
├─ v3.7.0  Povećana tablica Naše poveznice
│  ├─ v3.7.1  Nove fotografije: postavke, hardver, aplikacije
│  ├─ v3.7.2  QR kod kanala i dovršen 18650 vodič
│  └─ v3.7.3  Final — Migration to a new server
├─ v3.8.0  Stranica spremna za contrib zajednice
│  ├─ v3.8.1  Ispravak: CLIENT_BASE nije zastario
│  ├─ v3.8.2  18650 vodič: napomena o niskom naponu i čišćenje teksta
│  └─ v3.8.3  Listopad 2026 u povijesti zajednice, ispravak README-a
└─ v3.9.0  MeshCore tab, nove stranice i nadopune iz zajednice
   ├─ v3.9.1  Riješeni TODO-i, ikona MeshCore taba, ispravljene tvrdnje
   ├─ v3.9.2  Fotografije, provjera prema službenoj dokumentaciji i preuređenje MeshCore taba
   └─ v3.9.3  Svaka stranica u vlastitoj mapi, lektura i čišćenje MeshCore taba
v4.0.0   2026-10-22  MeshCore tab dovršen, lektura i ispravci
├─ v4.0.1  Stranice obogaćene slikama sa meetupa
├─ v4.0.2  Nove fotografije
├─ v4.0.3  Prelazak na GitHub Pages
├─ v4.1.0  Plakat meetupa na naslovnici
│  ├─ v4.1.1  Novosti, Sigurnost i novosti iz firmwarea 2.7/2.8
│  ├─ v4.1.2  Ikona Novosti i objava o III. meetupu
│  └─ v4.1.3  Lektura novih tekstova
└─ v4.2.0  Trenutna verzija — Sljeme, Radiona, malla.cromesh.eu, prijave za III. meetup
```

## Changelog

### v4.2.0 — Vijesti sa Sljemena, Radiona, malla.cromesh.eu i prijave za III. meetup
- **Novosti:** nova objava „Vijesti sa Sljemena: CroMesh nodovi na zimskom testu” (2. 12. 2026.,
  kategorija Routing, potpis „Zrinko & Amir, CroMesh.eu”): MT router na stupu i MC repetitor na
  ogradi, približno 3 m od routera, izloženi snijegu i ledu.
- **Novosti:** opis solarne izvedbe repetitora: Seeed Studio XIAO nRF52840, dvije Li-Ion ćelije
  18650 (oko 4400 mAh), solarni panel deklariran do 10 W (izmjereno oko 2,5 W), mali solarni
  regulator, BMS modul i sleeve dipol antena od 2 dBi.
- **Fotografije:** nove fotografije `MT_router.jpg` i `MC_router.jpg` s opisima bez imena autora
  (CroMesh.eu).
- **Novosti:** nova objava „Prijave za III. Meetup u Zagrebu” (7. 12. 2026., kategorija Događanja):
  poziv na prijavu dolaska preko Google forme, uz napomenu da je pola od 20 mjesta popunjeno.
- **Novosti:** nova objava „NOVO: malla.cromesh.eu” (6. 12. 2026., kategorija Infrastruktura):
  map.cromesh.eu preselila je na fizički server kolege Sipe, koji je pokrenuo i Mallu
  (analizator Meshtastic mreže), uz skrinšot nadzorne ploče, opis što stranica radi i SLA od 99 %.
- **Novosti:** objava o III. meetupu ima novi odjeljak „Lokacija” iznad „Što je CroMesh meetup?”
  s poveznicom na kartu (Nova cesta 186, Zagreb) i poveznicom na [Radionu](https://radiona.org/).
- **Ispravci:** objava ne koristi polje autora koje blog plugin ne prepoznaje (build je zbog toga
  pao), a putanje slika zamijenjene su apsolutnima (`/assets/images/...`).

### v4.1.3 — Lektura novih tekstova
- **Lektura:** „Uklonjen je nRF52832 target”, „rangira ih po broju node-ova koje je aplikacija
  čula”, „frekvencijski pojas” (umjesto „slot”) i „popunjavanje praznina” (umjesto „rupa”) u
  objavama Novosti, Čestim pitanjima i Ulogama i imenovanju.
- **Novosti:** objava o III. meetupu ima datum 2. 12. 2026. i najnovija je među novim objavama.
- **Novosti:** iz objave o prvom meetupu uklonjena fotografija s opisom „Damjan analizira kutiju za sapun, kućište RPi; by Amir”.

### v4.1.2 — Ikona Novosti i objava o III. meetupu
- **Novosti:** nova ikona taba (tri uskličnika, srednji najveći).
- **Objava:** „III. CroMesh meetup u Zagrebu: povežimo se u mreži!” (2. 12. 2026.) s novim
  plakatom, rasporedom i uputama za prezentacije.

### v4.1.1 — Novosti, Sigurnost i novosti iz firmwarea 2.7/2.8
- **Novosti:** novi tab s blogom (Material blog plugin), pozadina sa svjetlećom narančastom
  3D kartom Hrvatske, arhiva i kategorije. Prve objave: meetup 12. 12. 2026. u Zagrebu, prvi
  meetup u Karlovcu, Firmware 2.8, Zero-Cost Hops i „Novi node ne vidi lokalnu mrežu”.
- **Sigurnost i enkripcija:** nova stranica u Softwareu (kanali i zadani ključ, izravne
  poruke/PKC, Key Verification, potpisani paketi u 2.8, ograničenja, MQTT, pravila za CroMesh).
- **Firmware:** tablica preporučene verzije i odjeljak „Firmware 2.8 — što čeka” (promjene
  brojeva node-ova, lokacija, nadogradnja, Ham Mode).
- **Uloge i imenovanje:** odjeljak o Zero-Cost Hops (2.7.11+).
- **Česta pitanja i Prvi koraci:** „Novi node ne vidi lokalnu mrežu” (preset, slot, Discovery).
- **Aplikacije:** zasloni na uređaju (BaseUI, MUI, InkHUD).
- **Standardi:** kriteriji i postupak za ponovno razmatranje preseta.
- **Solarni uređaji:** kako izmjeriti potrošnju vlastitog noda.
- **Odabir uređaja:** Heltec Tracker V2, InkHUD i nRF52832 u 2.8.
- **Naslovnica i O zajednici:** gumb „Novosti” i unos o meetupu 12. 12. 2026.

### v4.1.0 — Plakat meetupa na naslovnici
- **Objava:** `pages.yml` razdvojen na dva posla (build i deploy), prema službenom predlošku GitHub Pages, kako deploy ne bi tražio artefakt prije nego postane vidljiv.
- **Naslovnica:** plakat „CroMesh meetup” (12.12.2026., Zagreb) zamijenio je prethodnu fotografiju i prebačen je ispod gumba „Pregledaj vodiče”, iznad odjeljka „Mesh mreža”; novi plakat (tekst pozivnice), prikazan s 65 % neprozirnosti, bez opisa.

### v4.0.3 — Prelazak na GitHub Pages
- **Objava:** stranica se objavljuje putem GitHub Pages (`pages.yml`); uklonjen stari `deploy.yml` koji je objavljivao u granu `build`.
- **3D print kućišta i nosača:** fotografija nosača za T1000 zamijenjena novom (svijetla pozadina).
- **3D print kućišta i nosača:** fotografija Heltec kućišta zamijenjena novom (rastavljeno kućište).
- **Build:** MkDocs je fiksiran na verziju 1.x (`mkdocs<2`) kako novo izdanje ne bi prekinulo izgradnju stranice.

### v4.0.2 — Nove fotografije
- **Montaža i zaštita:** fotografija zabrtvljene antene na kraju odjeljka „Brtvljenje” (opis: „Rani projekti by Matija”) i fotografija odvodnika prenapona CA-23RP (opis: „CA-23RP by Amir”) na kraju odjeljka „Gromobranska zaštita”.
- **3D print kućišta i nosača:** fotografija kućišta za Nrf+Wio Seeed (opis: „Nrf+Wio Seeed kućište by Damjan, photo Amir, CGPT obrada”) na dnu stranice i fotografija nosača za T1000 (opis: „Nosač za T1000 by Matija, foto-obrada Gemini”) iznad odjeljka „Kućišta za uređaje”.
- **3D print kućišta i nosača:** uklonjena napomena o dva modela bez opisa namjene.

### v4.0.1 — Stranice obogaćene slikama sa meetupa
- Stranice obogaćene slikama sa meetupa i novim fotografijama.
- **Rješavanje problema:** ilustracija na dnu stranice.
- **O zajednici:** fotografija sa susreta zajednice na dnu stranice.
- **Pravila:** fotografija sa susreta članova na dnu stranice.
- **Česta pitanja:** fotografija s radionice na dnu stranice.
- **Standardi:** fotografija s radionice na dnu stranice (obrezana, uz zadržan omjer slike).
- **Naslovnica:** plakat „Pridruži nam se na mreži i uživo” ispod odjeljka „Naše poveznice”.
- **Opisi fotografija:** opisi (s autorima) dodani fotografijama na Uvodu, Naslovnici, Čestim pitanjima, Rješavanju problema, O zajednici, Pravilima i Standardima.

### v4.0.0 — MeshCore tab dovršen, lektura i ispravci
- **MeshCore:** izbornik ima četiri stavke (MeshCore, Postavke, Meshtastic i MeshCore,
  Poveznice i pravna napomena); Postavke sadrže usmjeravanje, povezivanje i observere te
  poznate probleme. Provjera prema službenoj dokumentaciji, poveznice na landing stranici i
  kratka napomena o neovisnosti na svakoj stranici.
- **Meshtastic i MeshCore:** na stranicu su premješteni odjeljci „Razlika između
  Meshtastic-a i MeshCore-a” i „Kratki pregled razlika” s landing stranice; uklonjena
  ponavljanja i duplicirani odjeljak „Usporedba s Meshtasticom” iz Postavki.
- **Fotografije:** nove fotografije u MeshCore Pregledu, u Postavkama (Base Sljeme i solarni
  repetitor) i na stranici Meshtastic i MeshCore.
- **Lektura:** „karta uživo” i uklonjeno „Zagreb i okolica” u MeshCore poveznicama;
  „dvostruki nodovi” umjesto „dual nodova”; „kontrola kvalitete” (Odabir uređaja).
- **Infrastruktura:** Meshtastic node na Sljemenu prebačen u ulogu routera; uklonjena
  tablica u odjeljku „Zagreb i okolica”; novi odjeljak „Karlovac i Petrinja” i odjeljak
  „Lista nodova prisutna u TG grupi”; fotografija KaR0 na dnu stranice. Naziv lokacije
  ujednačen na „Sljeme”.
- **Mapiranje i nadzor:** dodan screenshot Shared Ka Mesh Monitora.
- **Uvod:** vizualizacija CroMesh mreže (čvorovi i veze) na dnu stranice.
- **Opisi fotografija:** sve fotografije na stranicama dobile su opis s autorom: Hardware
  (naslovnica, 3D print, Montaža i zaštita, Oživljavanje Li-Ion ćelija), Antene, Aplikacije,
  Solarni uređaji, Postavke (naslovnica), Odabir uređaja (naslovnica, ESP32, NRF52, RP2040,
  Zaključak), MeshCore (landing, Postavke, Meshtastic i MeshCore) i Infrastruktura (KaR0).
  Fotografija na naslovnici Aplikacija preuređena iz Markdowna u isti oblik kao ostale.

### v3.9.3 — Svaka stranica u vlastitoj mapi
- **Struktura:** stranice koje su stajale izravno u `docs/` premještene su svaka u vlastitu
  mapu, kao ostale: `faq.md`, `privatnost.md`, `rjesavanje-problema.md`, `tags.md` i
  `uvod.md` sada su `faq/index.md`, `privatnost/index.md`, `rjesavanje-problema/index.md`,
  `tags/index.md` i `uvod/index.md`. `index.md` ostaje u korijenu `docs/`.
- **Adrese:** javni URL-ovi stranica ostaju isti (npr. `/faq/`, `/uvod/`).
- **Poveznice:** sve relativne poveznice i `mkdocs.yml` ažurirani; povijest datoteka
  `privatnost` usmjerena na novu putanju.

### v3.9.2 — Fotografije, provjera prema službenoj dokumentaciji i preuređenje MeshCore taba
- **MeshCore (Pregled):** fotografija unutrašnjosti kućišta solarnog repetitora
  (XIAO nRF52840, dvije ćelije 18650 sa zaštitnom pločicom i modul za punjenje).
- **MeshCore → Postavke:** novi odjeljak „Primjer: Base Sljeme” s fotografijom repetitora
  na stupu (kućište, antena i solarni panel).
- **Preuređenje MeshCore taba:** izbornik sada ima četiri stavke: MeshCore, Postavke,
  Meshtastic i MeshCore te Poveznice i pravna napomena. Stranice „Usmjeravanje”,
  „Povezivanje i observeri” i „Poznati problemi” spojene su u Postavke (redom, ispod
  postojećeg sadržaja); poveznice na njih ažurirane.
- **Provjera prema službenoj dokumentaciji (docs.meshcore.io):** dodani parametri
  presetova EU/UK (Narrow), tablica veličina path hasha s brojem hopova, napomene o
  grupnim kanalima, `flood.max` i room serverima; ispravljena tvrdnja da MeshCore nema
  MQTT (nema ugrađenog MQTT-a, ali observeri šalju pakete na MQTT).
- **MeshCore (Pregled):** novi odjeljak „Poveznice” sa službenim izvorima i hrvatskim
  zajednicama.
- **Pravna napomena:** kratka napomena o neovisnosti na dnu svake MeshCore stranice.

### v3.9.1 — Riješeni TODO-i, ikona MeshCore taba, ispravljene tvrdnje
Obrađeni su svi skriveni `TODO` komentari iz v3.9.0; u izvornim datotekama više nema
otvorenih. Provjere su rađene prema službenoj dokumentaciji i stručnim izvorima, a izvori
su navedeni uz tekst na stranicama.

- **MeshCore tab:** nova ikona (antenski toranj sa signalnim lukovima).
- **Potvrđeno:** najveća dopuštena snaga je 0,5 W (500 mW ERP), a duty cycle oko 10%
  (FAQ); Store & Forward poslužitelj može biti samo ESP32 s PSRAM-om (Mapiranje i nadzor).
- **Uloge:** napomena da su oba izbora, `CLIENT` i `CLIENT_BASE`, prihvatljiva za fiksni node;
  korisnici CroMesha preporučuju `CLIENT_BASE`, a dokumentacija `CLIENT`; ponašanje
  favorita prema službenom Meshtastic članku.
- **MeshCore:** objašnjene naredbe `loop.detect` i `path.hash.mode` (CLI dokumentacija);
  osnove postavljanja observera; poznato o nestanku kontakata; preporuka visinske
  razlike od najmanje 1,5 m između dvije antene u izvedbi s dvostrukim nodom (dva noda, svaki sa svojim sustavom).
- **Hardver i napajanje:** punjači i zaštita baterije (TP4056, CN3791); ispravna uporaba
  λ/4 dionice, plinskog odvodnika i uzemljenja; dopunjena tablica uređaja (Heltec
  MeshTower V2, podaci o P1-Pro, T1000-E, T096 i Wio Tracker L1 Pro).
- **Rješavanje problema:** poznati uzroci resetiranja Heltec V3 i zaobilazna rješenja za
  Bluetooth vezu.
- **Ispravljene tvrdnje:** 1-bajtni path hash ima 256 mogućih vrijednosti (umjesto
  „oko 1200”); uklonjena tvrdnja o razmaku antena od 5 do 20 cm jer proturječi
  preporuci o visinskoj razlici od 1,5 m; uklonjena napomena o carini za AliExpress.
- **Uklonjeno na zahtjev:** popisi lokalnih dobavljača, modela filtera, koordinata i
  vlasnika node-ova te najava uputa za Tailscale most.

### v3.9.0 — MeshCore tab, nove stranice i nadopune iz zajednice
Veća nadopuna sadržaja iz zajednice (dokument „Docs addition 2026-10-18"). Činjenice su
razvrstane po temama i dodane postojećim stranicama; ništa nije uklonjeno. Neprovjerene
tvrdnje i podsjetnici za doradu spremljeni su kao skriveni HTML komentari (`TODO`) u
izvornim datotekama.

- **Novi tab MeshCore** (desno od Mreže, ikona radio-tower): Pregled, Usmjeravanje,
  Postavke (uključujući imenovanje repetitora), Meshtastic i MeshCore, Povezivanje i
  observeri (Tailscale most), Poznati problemi, Poveznice i pravna napomena. Cjelokupni
  MeshCore odjeljak (Što je MeshCore, razlike, poveznice, pravna napomena) preseljen je iz
  FAQ-a u novi tab; u FAQ-u je ostao kratak odjeljak s poveznicama.
- **Nove stranice:** `rjesavanje-problema.md` (tab Česta pitanja),
  `mreza/infrastruktura.md` (poznati routeri i repetitori, tab Mreža),
  `mapiranje/index.md` (mapiranje pokrivenosti i nadzor, tab Software).
- **FAQ:** novi odjeljci „Snaga, regulativa i propusnost", „Poruke i potvrde isporuke" i
  „Uloge noda"; pitanje o Null Islandu uz „Zašto se ne vidim na karti?".
- **Uloge i imenovanje:** odabir uloge prema položaju, slučaj unutarnjeg noda koji preuzima
  promet (`CLIENT_MUTE`), fiksna lokacija; dopuna opisa uloge `CLIENT`.
- **Antene:** kolinearne antene, sleeve dipol, smjerne antene, mjerenje NanoVNA-om,
  postavljanje i kabel, smetnje od LTE baznih stanica.
- **Montaža i zaštita:** zaštita od statike i munje (λ/4 kratkospojna dionica).
- **Solarni uređaji:** kemija baterija, potrošnja, provjerena kombinacija za solarni
  router.
- **Odabir uređaja:** dopunjene tablice uređaja iskustvima zajednice (novi red Heltec
  T096), nabava, kućišta, kabeli i napomena o carini.
- **Firmware:** poznati problemi pri ažuriranju (OTA bootloader, web flasher, beta 2.7.26).
- **Stil/navigacija:** 9. tab dobio ikonu u `extra.css`; `mkdocs.yml` proširen novim
  stranicama.

### v3.8.3 — Listopad 2026 u povijesti zajednice, ispravak README-a
- **O zajednici:** u „Kratka povijest" dodan unos **Listopad 2026.** — 150+ članova
  u Telegram grupi, 400 MQTT node-ova, postavljeni routeri na Sljemenu, Goranova
  Radionica ([radiona.org](https://radiona.org)) i najava novih susreta.
- **README:** ispravljeno stablo verzija (grane `└─` ponavljale su se na istoj razini,
  v3.5.0 bio naveden dvaput) — sada je jedna razgranata struktura pod v3.0.0.
- **README:** popis „Struktura dokumentacije" usklađen s navigacijom (Prvi koraci
  pod Postavke, Oživljavanje LiIon pod Hardware).
- Izmijenjene stranice: `zajednica/o-zajednici.md`, `README.md`.

### v3.8.2 — 18650 vodič: napomena o niskom naponu i čišćenje teksta
- **Oživljavanje 18650:** ispod upozorenja na vrhu stranice dodana napomena da
  će kapacitet ćelije, ako je napon pao ispod 1,8V (50% nazivnog napona), biti
  niži od navedenog, katkad i značajno.
- **Čišćenje:** iz sigurnosnog dijela uklonjen zalutali odlomak koji nije
  pripadao dokumentaciji (poziv na daljnji razgovor o naponu i opremi).
- Izmijenjena je samo stranica `hardver/ozivljavanje-18650.md`.

### v3.8.1 — Ispravak: CLIENT_BASE nije zastario
- **Prijava:** admin Dinko uočio grešku na `postavke/device-postavke.md` — uloga
  `CLIENT_BASE` bila je pogrešno označena kao zastarjela.
- **Provjereno** naspram službene Meshtastic dokumentacije i protobuf izvornog
  koda: `CLIENT_BASE` **nije** zastario — službeno je preporučena uloga (uz
  `CLIENT` i `CLIENT_MUTE`) za dobro pozicioniran "bazni" node koji prioritizira
  promet omiljenih (favorite) node-ova.
- Stvarno zastarjele uloge su `ROUTER_CLIENT` (od firmware 2.3.15) i `REPEATER`
  (od firmware 2.7.11) — obje sada ispravno označene u tablici uloga.
- Ispravljeno na dva mjesta: `postavke/device-postavke.md` (opis uloge Client
  Base) i `mreza/uloge-i-imenovanje.md` (tablica uloga i frontmatter opis).

### v3.8.0 — Poveznice u Aplikacijama (community PR)
- **Doprinos zajednice:** pull request #9 od Marka Filipovića
  ([markfili](https://github.com/markfili)), su-autorstvo Claude Opus 5.
- **Aplikacije:** dodan red "Poveznice" na kraju svake od četiri sekcije:
    - Web client: [client.meshtastic.org](https://client.meshtastic.org/) ·
      [dokumentacija](https://meshtastic.org/docs/software/web-client/)
    - GTK client: [GitLab](https://gitlab.com/kop316/gtk-meshtastic-client) ·
      [Debian paket](https://packages.debian.org/trixie/gtk-meshtastic-client) ·
      [Ubuntu paket](https://packages.ubuntu.com/resolute/gtk-meshtastic-client) ·
      [upute za Flatpak](https://gitlab.com/kop316/gtk-meshtastic-client#build-flatpak)
    - Android: [Google Play](https://play.google.com/store/apps/details?id=com.geeksville.mesh) ·
      [APK izdanja](https://github.com/meshtastic/Meshtastic-Android/releases) ·
      [GitHub](https://github.com/meshtastic/Meshtastic-Android) ·
      [dokumentacija](https://meshtastic.org/docs/software/android/)
    - Apple: [App Store](https://apps.apple.com/app/meshtastic/id1586432531) ·
      [GitHub](https://github.com/meshtastic/Meshtastic-Apple) ·
      [dokumentacija](https://meshtastic.org/docs/software/apple/)
- **GTK client:** povezan [Meshtastic Python CLI](https://meshtastic.org/docs/software/python/cli/);
  ispravljen tekst o Flatpaku — paket **nije** na Flathubu, gradi se iz
  izvornog koda.
- **TOC:** naslovi sekcija (`#web-client`, `#gtk-client`, `#android`, `#apple`,
  `#zajednicke-karakteristike`) dobili kratke, stabilne id-jeve za pouzdanije
  poveznice iz sadržaja (Sadržaj TOC).

### v3.7.3 — Migration to a new server
- **Prvi koraci:** ispravljen tekst o preglednicima za flasher.meshtastic.org —
  "u Chromeu ili Edgeu (WebSerial ne radi u Firefoxu/Safariju)" promijenjeno u
  "u Chrome, Chromium ili Edge pregledniku (WebSerial ne radi u Firefox / Safari)".
- Migracija na novi hosting server.

### v3.7.2 — QR kod kanala i dovršen 18650 vodič
- **Naše poveznice:** dodan red "MeshCore Hrvatska" ([meshcore.com.hr](https://meshcore.com.hr/)) u tablicu na naslovnici.
- **QR kod kanala:** dodana slika QR koda za `cromesh.eu` kanal (dekodirano i
  potvrđeno da odgovara postojećem invite linku) na dvije stranice —
  [Postavke → Channels](https://docs.cromesh.eu/postavke/channel-postavke/) i
  [Mreža → Kanali](https://docs.cromesh.eu/mreza/kanali/#kanal-cromesheu) —
  po zahtjevu zajednice, radi lakšeg dodavanja kanala skeniranjem umjesto
  ručnog upisa/kopiranja dugog URL-a.
- **18650 vodič dovršen:**
    - Naslov sekcije okrenut s "Kada oživljavati" na "Kada ne oživljavati",
      uklonjen pozitivan (zavaravajući) primjer.
    - Dodan kriterij visokog samopražnjenja (~0,5V pad unutar nekoliko dana
      bez opterećenja) kao znak internog kvara.
    - Cijela stranica reorganizirana: nova sekcija "Očitanje napona ćelije"
      s punom tablicom raspona (0,00V do 4,5V+), i nova sekcija "Praćenje
      nakon oživljavanja" (trend stabilizacije, prepoznavanje unutarnjeg
      kratkog spoja).

### v3.7.1 — Nove fotografije: postavke, hardver, aplikacije
- **Sadržaj:** 3 nove fotografije zajednice — `v371-pocetak.jpg`,
  `v371-hardver.jpg`, `v371-software.jpg` — dodane na stranice Postavke,
  Hardware i Aplikacije.
- Debugiranje i build
- **Premještanje sadržaja:** `v371-pocetak.jpg` premještena s
  `/postavke/prvi-koraci/` na `/postavke/` (sekcijsku naslovnu stranicu), na
  zahtjev.
- Sve četiri stranice potvrđene stvarnim browser testom (Playwright) — slike se
  učitavaju (`naturalWidth/Height > 0`), ne samo da putanja postoji na disku.
- Debugirano putem Claude-a

### v3.7.0 — Povećana tablica Naše poveznice
- **Naše poveznice:** tablica na naslovnici povećana — font unutar tablice
  podignut za 50% (s 0.64rem na 0.96rem). Padding u ćelijama definiran je u `em`
  jedinicama u MkDocs Material temi, pa raste proporcionalno s fontom, čime cijela
  tablica (ne samo tekst) postaje vidno veća.
- **Uzrok potrebe za `!important`:** temeljno pravilo teme
  (`.md-typeset table:not([class])`) ima veću CSS specifičnost (2 klase) od
  prvotnog pravila (`.cromesh-home-links table`, 1 klasa), pa je font-size bez
  `!important` bio tiho ignoriran — potvrđeno usporedbom computed stilova prije
  i poslije ispravka.

### v3.6.3 — Home, poveznice i 18650 fotografija
- **Navigacija:** uvedene minimalističke monokromatske SVG ikone u glavnoj navigaciji.
- **Home:** dodane klikabilne kućice za brzi pristup.
- **Naše poveznice:** vraćena tablica poveznica na naslovnicu i postavljena iznad odjeljka **Brzi pristup**.
- **Telegram:** ažurirana Telegram pozivna poveznica na svim relevantnim mjestima.
- **Home fotografija:** uklonjena problematična fotografija s početne stranice.
- **18650:** fotografija za „Punjenje i oživljavanje 18650 Li-ion ćelija” zamijenjena novom slikom.

### v3.6.2 — Stilizirane SVG ikone u glavnoj navigaciji
- **Zamjena:** emoji u nav tabovima (🏠 📖 ❓ ⚙️ 💻 🔧 💾 🌍) zamijenjeni monokromatskim
  SVG ikonama iz Material Design Icons seta (Apache-2.0), umetnutim kroz CSS
  `mask-image` — ikone prate boju teksta i automatski se prilagođavaju light/dark
  temi.
- **Otkriveno usput:** `:material-xxx:` shortcode sintaksa radi unutar sadržaja
  stranica (admonitions, tablice), ali se **ne renderira** u nav naslovima —
  poznato ograničenje MkDocs Material teme, potvrđeno lokalnim buildom prije nego
  je pogrešan pristup dospio u produkciju.
- **Bug uhvaćen tijekom razvoja:** prvi pokušaj koristio je `[href="hardver/"]`
  CSS selektore, no MkDocs generira relativne putanje (`../`, `../..`) ovisno o
  dubini trenutne stranice, a aktivni tab dodatno koristi generički `"./"` href
  neovisno o sekciji — što je činilo href-based targetiranje nepouzdanim.
  Riješeno prelaskom na pozicijski (`nth-child`) CSS odabir temeljen na fiksnom
  redoslijedu iz `mkdocs.yml`, testirano na 12 stranica na različitim dubinama.
- **Opseg:** ikone su primijenjene na desktop tab traku (`.md-tabs__link`).
  Mobilni hamburger-drawer i dalje prikazuje čist tekst bez ikona.

### v3.6.1 — Community fotografije hardvera i uređaja
- **Sadržaj:** 11 fotografija zajednice dodano kroz Hardware, Odabir uređaja,
  Antene, Solarno i naslovnicu, unutar `<figure class="cromesh-doc-photo">`
  blokova.
- **Bug:** slike se nisu prikazivale na 7 od 11 stranica. `use_directory_urls`
  gradi ne-index stranice kao `stranica/index.html`, dvije razine ispod `site/`,
  ali `<img src="../assets/images/...">` je pretpostavljao samo jednu razinu
  (kao index.md stranice).
- **Popravak:** putanje ispravljene u `../../assets/images/...` na svim
  pogođenim stranicama; potvrđeno s `mkdocs build --clean --strict` i ručnom
  provjerom da svih 11 slika resolvea na stvarnu datoteku.
- **Dodatni sitni bug:** `esp32.md` i `zakljucak.md` nisu imali prazan red prije
  `<figure>` bloka, pa Markdown parser HTML blok nije prepoznao — dodan blank
  line.
- **CSS:** `.cromesh-doc-photo` klasa (zaobljeni rubovi, sjena, responzivni
  max-width) dodana u `extra.css`.

### v3.6.0 — Ispravljen prijelom riječi na naslovnici
- **Bug:** na desktop širinama (4-stupčani grid, ~901–1280px+), riječi poput
  "Decentralizirana", "besplatno" i "dokumentacija" lomile su se usred riječi
  (npr. "Decentraliz-irana") jer su kartice bile samo ~142px široke.
- **Uzrok:** `docs/index.md` nije skrivao lijevi i desni sidebar (nav stablo i TOC
  "Sadržaj"), pa su zajedno oduzimali 484px prostora sadržaju, iako stranica već
  koristi vlastite gornje tabove i nema vlastiti TOC koji bi trebao ostati vidljiv.
- **Popravak:** dodano `hide: [navigation, toc]` u frontmatter naslovnice. Širina
  sadržaja porasla s 688px na 1188px (na 1280px viewportu), kartice s 142px na
  267px — riječi se sada lome isključivo na granicama riječi, na svim testiranim
  širinama (901px, 1280px, tablet, mobitel).

### v3.5.3 — MeshCore spojen u FAQ
- **Česta pitanja:** MeshCore tema (Što je MeshCore?, Razlika prema Meshtastic-u,
  Poveznice, pravna napomena) sada je fizički dio `faq.md`, kao zadnja sekcija na
  stranici — ne samo zadnja stavka u nav popisu.
- **Nav:** uklonjena zasebna stavka „MeshCore” iz skupine „Česta pitanja”; `faq.md`
  ostaje jedina i glavna stranica te skupine.
- **Čišćenje:** obrisana samostalna stranica `docs/meshcore/index.md` — sadržaj sada
  postoji samo na jednom mjestu.

### v3.5.2 — Struktura pozadina grana i završnih stranica
- **Home:** postojeća pozadina naslovnice ostaje nepromijenjena.
- **Zelena obitelj:** Uvod, Česta pitanja, Postavke, Odabir uređaja, Hardware, Software i Mreža koriste zelenu pozadinu na svojim glavnim granama.
- **Plava obitelj:** MQTT, Solarno, Firmware, Antene i MeshCore koriste plavu pozadinu.
- **Završne stranice:** ostale ne-početne leaf/end stranice koriste plavu pozadinu.
- **Antene:** dodan vodič za odabir antene prema SWR-u, impedanciji i dBi.
- **Česta pitanja:** MeshCore je jasno označen kao zasebna stavka i premješten na dno FAQ grane.

### v3.5.1 — Vizualne sekcije i završne dorade
- **Pozadine:** plava obitelj za Početak, Česta pitanja, Postavke i Odabir uređaja; zelena za Hardware, Software i Mreža.
- **Naslovnica:** kartice ostaju na `80rem`; tekst kartica je smanjen radi boljeg prijeloma.
- **Tekst:** „Neovisan” i „Montaža čvora” zamijenili su prethodne nazive.
- **FAQ:** zadržana i usklađena revidirana FAQ struktura, uz MeshCore kao zasebnu temu unutar skupine „Česta pitanja”.

### v3.5.0 — Vizualni redizajn naslovnice
- Nova mrežna pozadina i redizajnirane informativne kartice.
- Uvedena vizualna osnova za moderniji izgled dokumentacije.
- Dodana poveznica na CroMesh kartu.

### v3.4.0 — MeshCore integracija i FAQ
- **v3.4.3:** MeshCore dobio vlastiti podtab unutar „Česta pitanja”.
- **v3.4.2:** FAQ restrukturiran i dodana strukturirana MeshCore tema; uveden ChatGPT-assisted dokumentacijski proces.
- **v3.4.1:** MeshCore premješten u FAQ i uklonjeni suvišni linkovi s naslovnice.
- **v3.4.0:** uvedena MeshCore stranica, usporedba s Meshtastic-om i HR poveznice.

### v3.3.0 — Lektura i standardizacija
- Terminologija, naslovi, FAQ i MeshCore HR poveznice usklađeni.

### v3.2.0 — Funkcionalnost i sadržaj
- Tags, MQTT vodič, pravne napomene, lektura i dodatne postavke.

### v3.1.3 — Licenca CC BY-SA 4.0
- Dodana licenca CC BY-SA 4.0 (`LICENSE`); „Struktura dokumentacije” premještena iz
  `docs/index.md` u README.

### v3.1.2 — Oživljavanje LiIon
- Vodič „Oživljavanje LiIon” u sekciji Hardver dodaci (`docs/hardver/ozivljavanje-18650.md`).

### v3.1.1 — Ispravci i dorade
- Ispravljen `search.lang` (hr nije podržan i izazivao je upozorenje pri buildu).
- Copyright u podnožju; „@cromesh.eu” u Long Name pojašnjen kao identifikator zajednice, a
  ne e-mail; dodana Telegram pozivna poveznica.
- Nova naslovna stranica Hardver dodaci (`docs/hardver/index.md`).
- Uklonjen zalutali zip s master brancha; ispravljeno Git autorstvo commitova.

### v3.1.0 — Temeljna struktura (2026-07-22)
- Pretraga, logo i favicon (`assets/logo.png`), opisi (`description`) za 9 stranica.
- Uvod u Meshtastic ugniježđen pod novu sekciju Početak, zajedno s Prvim koracima (koji
  ostaju i pod Postavkama).

### v3.0.0 - Rekonstrukcija navigacijske trake (2026-07-22)
- Broj glavnih tabova smanjen s 13 na 9; svi naslovi ostali dostupni u izborniku.
- Zajednica ugniježđena pod FAQ; nova sekcija Software (Aplikacije, Firmware, MQTT);
  Hardver dodaci (Montaža i 3D print) proširen Solarnim uređajima.

### v2.0.0 - Import iz Telegram grupe, nove teme i sadržaj (2026-07-17)
Doprinos: 9A3CYN, 9A3AVX, 9A3VEX i 9A3WHY.

- **Nove stranice:** FAQ; Postavke → Prvi koraci; Hardver (Montaža i zaštita, 3D print);
  Mreža (Standardi, Kanali, Uloge i imenovanje); Zajednica (O zajednici, Pravila).
- **Popunjene prazne stranice:** Antene (odabir, SWR, ERP limit), Solarno (baterije,
  BMS, MPPT) i Napredno o MQTT (spajanje na mqtt.cromesh.eu, uvjeti za kartu, česti problemi).
- **Nadopune:** naslovnica (poveznice i „Brzi start u 5 koraka”); Odabir uređaja (tablica
  nRF52 i ESP32, uređaji u zajednici, upozorenje za Heltec V4 reviziju 4.2).
- **Poveznice i navigacija:** interne poveznice usklađene s konačnim lokacijama stranica;
  `mkdocs.yml` ažuriran bez dupliciranja sekcija.
