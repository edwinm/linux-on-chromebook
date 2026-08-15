# Linux Mint op een HP Chromebook 11 G6 EE (board `snappy`)

[This guide in English](README.md)

Deze handleiding beschrijft stap voor stap hoe je ChromeOS van een HP Chromebook 11 G6 EE verwijdert en vervangt door Linux Mint Xfce. Hij is geschreven voor mensen met weinig Linux-ervaring, en gaat ervan uit dat je een gewone Mac of Windows-pc bij de hand hebt.

Alles is uitgevoerd op een echt toestel; de valkuilen die daarbij naar boven kwamen staan erin, inclusief de dingen die *niet* werkten.

![Een HP Chromebook 11 G6 EE met Linux Mint Xfce, met Firefox open op linuxmint.com](pics/hp-chromebook-with-linux-mint.jpeg)

---

## Inhoud

- [Waarom zou je dit doen?](#waarom-zou-je-dit-doen)
- [Wat werkt er wel en niet na afloop](#wat-werkt-er-wel-en-niet-na-afloop)
- [Woordenlijst](#woordenlijst)
- [Hoofdstuk 0 — Is jouw toestel geschikt?](#hoofdstuk-0--is-jouw-toestel-geschikt)
- [Hoofdstuk 1 — Voorbereiding](#hoofdstuk-1--voorbereiding)
- [Hoofdstuk 2 — Developer Mode aanzetten](#hoofdstuk-2--developer-mode-aanzetten)
- [Hoofdstuk 3 — Write-protect uitschakelen](#hoofdstuk-3--write-protect-uitschakelen)
- [Hoofdstuk 4 — Firmware vervangen](#hoofdstuk-4--firmware-vervangen)
- [Hoofdstuk 5 — Linux Mint installeren](#hoofdstuk-5--linux-mint-installeren)
- [Hoofdstuk 6 — Ruimte besparen op 16 GB](#hoofdstuk-6--ruimte-besparen-op-16-gb)
- [Hoofdstuk 7 — Geluid](#hoofdstuk-7--geluid)
- [Hoofdstuk 8 — Toetsenbord](#hoofdstuk-8--toetsenbord)
- [Problemen oplossen](#problemen-oplossen)
- [Bronnen](#bronnen)

---

## Waarom zou je dit doen?

Chromebooks krijgen maar een beperkt aantal jaren updates. Die einddatum heet **AUE** (Auto Update Expiration). Daarna krijgt het toestel geen beveiligingsupdates meer, en verouderen browser en systeem snel. De hardware zelf mankeert meestal niets.

De HP Chromebook 11 G6 EE is een gewone x86-laptop met een Intel-processor. Er zit alleen andere opstartsoftware in dan in een normale laptop. Door die opstartsoftware te vervangen wordt het toestel een doodgewone laptop waar elke Linux-distributie op draait — met jaren aan updates.

Dit toestel is bescheiden: **4 GB werkgeheugen** en **16 GB opslag**. Dat is genoeg voor browsen, tekstverwerking, e-mail, video kijken en programmeren. Het is niet genoeg voor videobewerking of zware games.

---

## Wat werkt er wel en niet na afloop

Eerlijk zijn hierover is belangrijker dan enthousiast zijn.

**Werkt:**

- Wifi, bluetooth, beeldscherm, toetsenbord, touchpad
- USB-poorten, SD-kaartlezer, webcam
- Accu en opladen
- Alles wat je normaal met een laptop doet

**Werkt met een kanttekening:**

- **Geluid.** Dit is de lastigste stap en de enige die in deze handleiding niet met zekerheid oplost. Zie [hoofdstuk 7](#hoofdstuk-7--geluid). Reken erop dat je óf de interne speakers óf de koptelefoonaansluiting krijgt, en niet zonder meer allebei. Een USB-geluidskaartje van een paar euro of een bluetooth-speaker omzeilt het probleem volledig.
- **Slaapstand.** Werkt, maar de accu loopt in slaapstand sneller leeg dan onder ChromeOS.

**Wat je kwijtraakt:**

- ChromeOS en alles wat op het toestel stond
- De Google Play Store en Android-apps
- De garantie, als die er nog was

---

## Woordenlijst

Deze termen komen in de handleiding terug. Je hoeft ze niet uit je hoofd te kennen — sla dit hoofdstuk over en kom terug als je iets tegenkomt.

| Term | Betekenis |
|---|---|
| **Firmware** | Software die vast in een chip op het moederbord zit en start voordat er een besturingssysteem is. Bepaalt waar de computer van mag opstarten. |
| **BIOS / UEFI** | De firmware van een normale pc. UEFI is de moderne variant. Chromebooks hebben in plaats hiervan Google-specifieke firmware, en dat is precies wat we vervangen. |
| **coreboot** | Vrije, open firmware. MrChromebox' vervangende firmware is hierop gebaseerd. |
| **Write-protect (WP)** | Een hardwarematige blokkade die voorkomt dat de firmware overschreven wordt. Die moet je tijdelijk opheffen. |
| **Developer Mode** | Een ingebouwde stand van ChromeOS waarin Google's beveiligingscontroles uit staan en je een opdrachtregel krijgt. |
| **Terminal / opdrachtregel / shell** | Een venster waarin je opdrachten typt in plaats van klikt. |
| **root** | De beheerdersgebruiker op Linux, met alle rechten. Op ChromeOS in Developer Mode log je hierop in. |
| **`sudo`** | Voorvoegsel dat één opdracht met beheerdersrechten uitvoert. `sudo apt install x` betekent "installeer x als beheerder". |
| **Distributie (distro)** | Een complete Linux-uitgave. Linux Mint, Ubuntu en Debian zijn distributies. |
| **Xfce** | Een bureaubladomgeving: de vensters, het menu, de taakbalk. Xfce is licht en snel, ideaal voor 4 GB geheugen. |
| **ISO** | Eén groot bestand dat een complete installatieschijf bevat. |
| **Flashen** | Nieuwe firmware naar de chip schrijven. |
| **Partitie** | Een afgebakend stuk van een schijf, alsof het een eigen schijf is. |
| **Mounten** | Een schijf of USB-stick toegankelijk maken op een plek in het bestandssysteem. |
| **eMMC** | Het soort opslagchip in goedkope laptops en telefoons. Trager dan een SSD, vastgesoldeerd. |
| **Kernel** | De kern van Linux: praat met de hardware. |
| **Driver** | Software die de kernel laat samenwerken met een specifiek stuk hardware. |
| **Repository (repo)** | Een online softwarearchief waar je distributie pakketten vandaan haalt. |

---

## Hoofdstuk 0 — Is jouw toestel geschikt?

**Doel van dit hoofdstuk:** vaststellen dat deze handleiding op jouw exemplaar van toepassing is.

Deze handleiding is geschreven voor het board `snappy`. Dat is niet hetzelfde als het modelnummer op de sticker — meerdere HP-modellen delen hetzelfde board:

- HP Chromebook 11 G6 EE
- HP Chromebook 11-ae0 / 11-ae1 (x360)
- HP Chromebook 14-ca0 / 14-ca1

### Board controleren

1. Start de Chromebook en log in (of gebruik de gastmodus).
2. Open Chrome en ga naar `chrome://system`.
3. Zoek met Ctrl+F naar `hwid`.
4. Er moet iets staan als `SNAPPY E2W-B2B-32A-63Y-E3Q-A9P`. Het eerste woord is het board.

Staat er iets anders dan `SNAPPY`, stop dan hier. De aanpak is voor andere boards vergelijkbaar, maar de manier waarop je write-protect uitschakelt verschilt per model. Zoek jouw board op in [MrChromebox' apparatenlijst](https://docs.mrchromebox.tech/docs/supported-devices.html).

### Beheer controleren

Zoek op dezelfde pagina naar `enterprise`. Er moet `Not managed` staan.

Staat er dat het toestel beheerd wordt, dan is het eigendom van een school of bedrijf en is Developer Mode geblokkeerd. Dat kun je niet omzeilen, en het toestel is waarschijnlijk niet legitiem van jou.

### Gezondheid van de opslag controleren

Zoek naar `DEVICE_LIFE_TIME_EST`. Je ziet twee waarden (`_TYP_A` en `_TYP_B`) en meestal ook `PRE_EOL_INFO`.

- `0x01` betekent: nog nagenoeg ongebruikt. Prima.
- `0x02` tot `0x04`: nog steeds bruikbaar.
- `0x08` of hoger: de opslag is aan het einde van zijn leven. Een installatie hierop is zonde van je tijd.

### Waar je je bewust van moet zijn

- **Je verliest alles op het toestel.** Maak eerst een back-up van wat erop staat.
- **Je moet het toestel openschroeven.** Zonder dat lukt het niet.
- **Eén stap is onomkeerbaar.** Zodra de firmware is vervangen kun je alleen terug met een back-upbestand dat je in dezelfde stap maakt. Sla die back-up goed op.
- **Als er iets ernstig misgaat is het toestel onbruikbaar** tot je het met speciale apparatuur herstelt (een programmer van ongeveer €10, of een SuzyQable van €25–40).

Neem er twee tot drie uur voor. Haast is hier de grootste risicofactor.

---

## Hoofdstuk 1 — Voorbereiding

**Doel van dit hoofdstuk:** alles klaarleggen, zonder het toestel aan te raken.

### Wat je nodig hebt

**Hardware:**

- Twee USB-sticks:
  - één van **8 GB of groter** voor de Linux-installatie
  - één **kleintje** (1 GB is ruim voldoende) voor de firmware-back-up
  - Houd ze gescheiden en label ze. Verwisselen kost je de back-up.
- Een kruiskopschroevendraaier **PH1**. Een precisieset uit de bouwmarkt volstaat.
- Een **plastic** openingsgereedschap: een plectrum, een oud bankpasje of een spudger. Géén mes of schroevendraaier — die beschadigen de rand blijvend.
- Een stopcontact waar je een uur ongestoord bij kunt.
- Optioneel: een USB-toetsenbord. Handig, niet noodzakelijk.

**Van je Mac of pc:**

- Internet en ongeveer 3 GB vrije ruimte.

### Stap 1 — Linux Mint downloaden

Linux Mint is een Linux-distributie die bekendstaat als vriendelijk voor overstappers van Windows. **Xfce** is de lichtste variant en de enige die je op 4 GB geheugen wilt.

1. Ga naar [linuxmint.com/download.php](https://linuxmint.com/download.php).
2. Kies de **Xfce**-editie. Niet Cinnamon (te zwaar) en niet MATE.
3. Kies een downloadlocatie (mirror) bij jou in de buurt.
4. Je downloadt een `.iso`-bestand van ongeveer 2,5 GB.

### Stap 2 — De download controleren

Een half binnengehaald ISO-bestand geeft installatiefouten die er als hardwareproblemen uitzien. Vijf minuten controleren bespaart uren zoeken.

Op dezelfde downloadpagina staat een link naar `sha256sum.txt`. Een **checksum** is een soort vingerafdruk van een bestand: dezelfde inhoud geeft altijd hetzelfde getal.

**Op macOS** — open Terminal (Programma's → Hulpprogramma's → Terminal):

```bash
cd ~/Downloads
shasum -a 256 linuxmint-*-xfce-64bit.iso
```

**Op Windows** — open PowerShell (rechtsklik op Start → Terminal):

```powershell
cd $HOME\Downloads
Get-FileHash .\linuxmint-*-xfce-64bit.iso -Algorithm SHA256
```

Vergelijk de lange reeks tekens met die in `sha256sum.txt`. Komen ze niet overeen, download opnieuw.

### Stap 3 — De installatie-USB maken

**Balena Etcher** is een gratis programma dat een ISO-bestand naar een USB-stick schrijft. Gewoon kopiëren werkt niet: de stick moet opstartbaar zijn, en dat vereist dat het bestand op een speciale manier wordt weggeschreven.

1. Download Etcher van [etcher.balena.io](https://etcher.balena.io/). Kies de versie voor jouw systeem.
2. Installeer en start het.
3. **Flash from file** → kies je Mint-ISO.
4. **Select target** → kies je 8 GB-stick. *Controleer dit twee keer.* Etcher wist het gekozen apparaat volledig.
5. **Flash!** en wachten. Vijf tot tien minuten.
6. Waarschuwt je systeem daarna dat de stick "geformatteerd moet worden": negeren en wegklikken. De stick is nu Linux-geformatteerd, en Windows en macOS begrijpen dat niet.

### Stap 4 — De tweede stick voorbereiden

De kleine stick moet **FAT32** zijn — een oud bestandssysteem dat vrijwel alles kan lezen.

- **macOS:** Schijfhulpprogramma → stick selecteren → Wissen → Structuur **MS-DOS (FAT)**.
- **Windows:** rechtsklik op de stick in Verkenner → Formatteren → Bestandssysteem **FAT32**.

### Stap 5 — Optioneel: een ChromeOS-herstelstick

Alleen zinvol als je de mogelijkheid wilt houden om ooit terug te gaan naar ChromeOS. Voor het installeren van Linux heb je dit niet nodig.

Je hebt hiervoor een derde USB-stick nodig. Herstelimages voor board `snappy` staan op [chrome100.dev](https://chrome100.dev/). Maak deze stick nu, vóór hoofdstuk 4.

### Stap 6 — Back-up van het toestel

Alles op de Chromebook wordt gewist, in hoofdstuk 2 al. Zet lokale bestanden veilig (kopieer ze naar een USB-stick of naar Google Drive).

---

## Hoofdstuk 2 — Developer Mode aanzetten

**Doel van dit hoofdstuk:** de beveiligingsstand van ChromeOS uitschakelen, zodat je een opdrachtregel krijgt.

**Vanaf hier worden alle gegevens op het toestel gewist.**

### Uitvoeren

1. Zet de Chromebook uit. Sluit de oplader aan en houd die aangesloten.
2. Houd **Esc** + **Refresh** ingedrukt en druk kort op **Power**.
   - De Refresh-toets is de ronde pijl in de bovenste rij, op de vierde plek. Op deze toetsen staan geen F-nummers.
3. Er verschijnt een herstelscherm.
4. Druk **Ctrl + D**.
5. Bevestig met **Enter**.
6. Het toestel wist zichzelf. **Dit duurt 10 tot 20 minuten.** Laat het deksel open, laat de oplader zitten, en onderbreek het niet.

### Vanaf nu bij elke start

Je krijgt telkens een scherm met "OS-verificatie staat UIT".

- Druk **Ctrl + D** om door te gaan (of wacht dertig seconden).
- **Druk nooit op de spatiebalk.** Dat zet de beveiliging weer aan én wist het toestel opnieuw.

Dit scherm verdwijnt vanzelf zodra we in hoofdstuk 4 de firmware vervangen.

### Naar de opdrachtregel

1. Het toestel start op met de installatiewizard van ChromeOS — de zogeheten **OOBE** (Out Of Box Experience): taal, toetsenbord, netwerk, voorwaarden.
2. **Wifi moet je invullen.** ChromeOS laat je er niet langs, en je hebt internet later nodig om de nieuwe firmware te downloaden.
3. **Inloggen hoeft niet.** Loop de wizard door tot je het inlogscherm ziet en stop daar. Geen Google-account, ook niet als gast.
4. Druk op het inlogscherm **Ctrl + Alt + F2**.
   - F2 is op dit toetsenbord de **vooruit-pijl (→)**, de tweede toets rechts van Esc.
   - Je krijgt een zwart tekstscherm. Dit heet **VT-2** (virtuele terminal 2).
5. Bij `localhost login:` typ je `root` en drukt Enter. Er is geen wachtwoord.

Terug naar het grafische scherm kan altijd met **Ctrl + Alt + F1** (de terug-pijl ←).

> **Let op:** deze tekstconsole gebruikt altijd de Amerikaanse toetsenbordindeling, ongeacht wat je in de wizard koos. Voor de opdrachten hieronder maakt dat niets uit.

### Controleren

```bash
crossystem hwid
crossystem wpsw_cur
```

- `hwid` moet met `SNAPPY` beginnen.
- `wpsw_cur` geeft nu `1`. Dat betekent: write-protect staat nog aan. Dat is correct — dat lossen we in het volgende hoofdstuk op.

---

## Hoofdstuk 3 — Write-protect uitschakelen

**Doel van dit hoofdstuk:** de hardwarematige schrijfbeveiliging opheffen, zodat de firmware overschreven kan worden.

Op oudere Chromebooks zat hiervoor een schroef op het moederbord. **Op dit board niet.** Bij `snappy` is de beveiliging gekoppeld aan de accu: zolang de accu is aangesloten, is de firmware beveiligd. Je koppelt de accu dus los en draait het toestel op netstroom.

### Openmaken

Het toestel gaat **via de bovenkant** open. De bodemplaat komt er niet af — die zit vast. De schroeven aan de onderkant houden het toetsenbord vast.

1. Zet het toestel volledig uit. Haal de oplader eruit en alles wat in de USB-poorten zit.
2. Draai het om en verwijder alle acht schroeven (PH1): zes korte en twee langere. **Houd de langere apart** — die moeten straks terug op hun eigen plek.
3. Controleer of er nog schroeven onder de rubberen voetjes of randen zitten. Til een hoekje op met je nagel.
4. Draai het toestel weer om en klap het deksel open tot ongeveer 90°.
5. Zoek de naad tussen het toetsenbordframe (de zwarte rand rond de toetsen) en de buitenrand van de behuizing.
6. Begin aan de **voorrand**, in het midden onder het touchpad. Steek het plectrum er een paar millimeter in en kantel licht tot je een klem hoort losklikken.
7. Schuif het plectrum daarna **zijwaarts langs de naad** in plaats van omhoog te wrikken. Elke klem die je passeert springt los.
8. Werk van voor naar de zijkanten, en pas als laatste naar de scharnierzijde.

> Zitten de klemmen muurvast, laat het toestel dan op kamertemperatuur komen of leg er kort een warme (niet hete) doek op. Koud plastic breekt eerder dan dat het meegeeft.

### Accu loskoppelen

1. Til het toetsenbord alleen aan de voorzijde op en klap het naar achteren open, als een boek met de scharnieren als rug.
2. Eronder zitten twee platte lintkabels naar het moederbord (toetsenbord en touchpad). Die zijn kort — til hooguit 3 tot 4 centimeter. Je hoeft ze niet los te maken.
3. De accu is het grote platte pakket dat het grootste deel van de bodem vult.
4. Zoek de connector: een klein wit of zwart stekkertje aan twee dikkere draden, aan de kant van het moederbord.
5. Trek dat **recht omhoog aan het stekkerhuisje**, niet aan de draden.

### Opstarten zonder accu

1. Leg het toetsenbord losjes terug (niet vastschroeven — je moet er straks weer bij) of sluit een USB-toetsenbord aan.
2. Sluit de oplader aan. Zonder accu start het toestel alleen op netstroom.
3. Zet het aan, druk **Ctrl + D** bij het waarschuwingsscherm, en ga naar **Ctrl + Alt + F2** → `root`.

```bash
crossystem wpsw_cur
```

Er moet nu **`0`** staan. Zo niet, dan maakt de accuconnector nog contact.

### Als het toestel blijft herstarten

Zonder accu is er geen buffer voor stroompieken. Een te zwakke voeding zorgt voor een eindeloze herstartlus. Er is dan niets kapot.

- Haal de oplader eruit, houd de aan-knop 30 seconden ingedrukt, sluit de oplader weer aan en druk **Refresh + Power** samen.
- Haal alle USB-apparaten eruit.
- Gebruik de **originele adapter**, direct in een wandcontactdoos. Geen verlengsnoer, geen telefoonlader, geen powerbank. Reken op minimaal 45 watt.
- Probeer de andere USB-C-poort en een andere kabel.
- Geef het twee minuten: de eerste start zonder accu doet een geheugentest die enkele pogingen kan kosten.

Blijft het misgaan, sluit dan de accu weer aan om te controleren dat het toestel verder gezond is. Werkt het mét accu normaal, dan is deze methode op jouw exemplaar geen optie en heb je een [SuzyQable](https://docs.mrchromebox.tech/docs/firmware/wp/disabling.html) nodig.

---

## Hoofdstuk 4 — Firmware vervangen

**Doel van dit hoofdstuk:** de Google-firmware vervangen door open UEFI-firmware, met een back-up van het origineel.

**Dit is de onomkeerbare stap.** Lees het hoofdstuk eerst helemaal door.

Je gebruikt het script van MrChromebox, dat al meer dan tien jaar de standaard is in deze wereld. Het is open source en wordt actief onderhouden.

### Het script starten

Je zit als `root` in VT-2 (Ctrl + Alt + F2). Controleer eerst je internetverbinding:

```bash
ping -c3 mrchromebox.tech
```

Daarna:

```bash
cd /tmp
curl -LOf https://mrchromebox.tech/firmware-util.sh
bash firmware-util.sh
```

> **Waarom `/tmp`?** De rest van ChromeOS staat op een alleen-lezen schijf; daar kun je niets neerzetten. `/tmp` is tijdelijke ruimte in het werkgeheugen en altijd beschrijfbaar.
>
> **Waarom `bash script` en niet `./script`?** `/tmp` is ingesteld met de vlag `noexec` — bestanden daar mogen niet direct uitgevoerd worden. Door `bash` er expliciet voor te zetten omzeil je dat.

### Controleren wat er op je scherm staat

Boven het menu verschijnt een kopblok. Controleer drie regels:

```
Device: HP Chromebook 11-ae0/ae1, 11 G6 EE, 14-ca0/ca1
Board Name: SNAPPY
Platform: Intel ApolloLake
Fw WP: Disabled
```

- **Device** — moet jouw model noemen.
- **Platform** — Intel ApolloLake.
- **Fw WP** — moet `Disabled` zijn. Staat er `Enabled`, ga dan terug naar hoofdstuk 3.

Staat er ergens **Unrecognized Device**, stop dan en flash niets. Vraag na op [forum.chrultrabook.com](https://forum.chrultrabook.com/).

### Eerst de back-up, apart

Optie 2 biedt onderweg ook een back-up aan, maar door optie 5 eerst los te draaien kun je het resultaat controleren *voordat* er iets onomkeerbaars gebeurt.

1. Steek de kleine FAT32-stick in.
2. Kies **5) Backup Current Firmware**.
3. Het script toont een lijst met apparaten. Kies je stick — herken hem aan de grootte, niet aan het nummer.
4. Het schrijft een bestand als `stock-firmware-SNAPPY-<datum>.rom`.

### De back-up controleren

Dit is de belangrijkste controle in de hele handleiding.

Verlaat het menu met **Q** en zoek de stick:

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINT
```

De interne opslag heet `mmcblk0` of `mmcblk1` (ongeveer 16 GB). Je stick is `sda` of `sdb`, met een partitie als `sda1`.

Is de stick niet gekoppeld (geen mountpoint), koppel hem dan handmatig:

```bash
mkdir -p /tmp/usb
mount /dev/sda1 /tmp/usb
ls -l /tmp/usb
```

> ChromeOS koppelt USB-sticks normaal automatisch, maar alleen als er iemand is ingelogd. Op het inlogscherm gebeurt dat niet.

**Het bestand moet exact 8388608 of 16777216 bytes groot zijn** (8 of 16 MiB — de grootte van de firmwarechip). Op dit board is het 16777216. Elk ander getal betekent dat het uitlezen is mislukt; draai optie 5 dan opnieuw.

Staat het bestand ergens anders, zoek het dan:

```bash
find /tmp /mnt/stateful_partition /home -maxdepth 4 -name '*.rom' 2>/dev/null
cp <gevonden pad> /tmp/usb/
```

Netjes afkoppelen voordat je de stick eruit trekt:

```bash
sync
umount /tmp/usb
```

> `sync` dwingt af dat alles daadwerkelijk naar de stick is geschreven. Zonder dit kan het bestand nog in het geheugen hangen.

**Kopieer de `.rom` nu naar je computer én naar een cloudopslag.** Controleer daar de grootte nog een keer. Zonder dit bestand kun je nooit meer terug naar ChromeOS.

### Flashen

1. Start het menu opnieuw: `bash firmware-util.sh`.
2. Kies **Install/Update UEFI (Full ROM) Firmware** — kies op de tekst, niet op het nummer. De nummering verschilt per apparaat, en de optie ernaast (RW_LEGACY) doet iets heel anders.
3. Vraagt hij om een back-up: gerust nog een keer ja zeggen.
4. Er komt een waarschuwing dat ChromeOS hierna niet meer start. Bevestigen.
5. Flashen duurt dertig seconden tot enkele minuten. **Raak niets aan.** Er zit geen accu in: een stroomonderbreking nu maakt het toestel onbruikbaar.
6. Klaar? Kies **P** voor poweroff. Niet R.

### Dichtmaken

1. Oplader eruit.
2. Accuconnector terugdrukken tot hij klikt.
3. Toetsenbord erop, let op dat je de lintkabels niet klemt. Aandrukken tot alle klemmen dichtklikken.
4. Alle acht schroeven terug, de twee langere op hun eigen plek.

### Eerste start

De eerste start na het flashen duurt lang: **20 tot 30 seconden zwart scherm** terwijl de firmware het geheugen doormeet. Dat is normaal. Haal de stroom er niet af.

Daarna zie je het coreboot-logo. Met **Esc** kom je in het instellingenmenu.

Zonder installatie-USB kom je in een **UEFI Shell** terecht — een kale opdrachtregel. Dat betekent alleen dat er nog niets te starten valt. Typ `exit` om in het menu te komen.

---

## Hoofdstuk 5 — Linux Mint installeren

**Doel van dit hoofdstuk:** Mint op de interne opslag zetten.

### Opstarten vanaf USB

1. Steek de Mint-stick in een USB-A-poort.
2. Start op en druk **Esc**.
3. Kies **Boot Manager** en daarna je USB-stick (herkenbaar aan `UEFI` en de merknaam).
4. In het Mint-startmenu: **Start Linux Mint**.

Ziet Boot Manager de stick niet: probeer de andere poort, of maak de stick opnieuw met Etcher.

### Eerst uitproberen

Je zit nu in een **live-sessie**: Mint draait volledig vanaf de USB-stick zonder iets te installeren. Test wifi, touchpad, toetsenbord en beeld.

> Geluid werkt hier niet. Dat is normaal — de oplossing daarvoor vereist een echte installatie.

### Installeren

Dubbelklik op **Install Linux Mint** op het bureaublad.

1. Taal en toetsenbordindeling kiezen.
2. **Multimedia codecs installeren:** aanvinken. Nodig voor video en muziek.
3. Bij *Installation type* kies je **Something else** (Iets anders). Niet de automatische optie.

### Partitioneren

Je ziet een lijst met schijven. **Let op:** de SD-kaartlezer kan `mmcblk0` in beslag nemen, waardoor de interne opslag `mmcblk1` heet. Kijk naar de omschrijving — de interne opslag is die van ongeveer 15,8 GB, herkenbaar aan `MMC HAG4a2` of vergelijkbaar.

1. Verwijder alle bestaande partities op die schijf (selecteren, dan **–**).
2. Maak met **+** een partitie van **512 MB**, gebruiken als **EFI System Partition**.
   - Kies dit direct in de keuzelijst; maak hem niet eerst als ext4 aan om hem daarna te wijzigen. Dat gaat vaak mis.
3. Maak met **+** een tweede partitie van **alle resterende ruimte**, als **Ext4** met aankoppelpunt **`/`**.
4. **Geen aparte `/home`** en **geen swappartitie**. Bij 16 GB is elke apart gereserveerde ruimte verspilling; swap regelen we in hoofdstuk 6 slimmer.
5. Bij *Device for boot loader installation*: de **hele schijf** (`/dev/mmcblk1`), niet een partitie.

Kleine blokjes "vrije ruimte" van 1 MB zijn uitlijningsresten. Laat die staan.

### Afronden

1. **Install Now**. Een waarschuwing over ontbrekende swap kun je negeren.
2. Controleer bij de bevestiging dat alleen de interne schijf in de lijst staat en niet je USB-stick.
3. Tijdzone en gebruikersnaam invullen.
4. **"Encrypt my home folder" niet aanvinken.** Deze techniek (eCryptfs) wordt nauwelijks meer onderhouden, houdt bestanden dubbel in het geheugen — pijnlijk bij 4 GB — en beschermt maar een deel van je systeem. Wil je echt versleuteling, dan is volledige schijfversleuteling met LUKS de juiste keuze, maar dat vraagt een andere partitionering.
5. Installeren duurt vijftien tot dertig minuten op eMMC.
6. Herstarten, stick eruit.

### Bij de eerste start

- **Timeshift** biedt aan systeemback-ups te maken. **Weigeren**, of naar een SD-kaart laten wijzen. Snapshots op een 16 GB-schijf vreten je ruimte op.
- Update Manager draaien en alle updates installeren.

---

## Hoofdstuk 6 — Ruimte besparen op 16 GB

**Doel van dit hoofdstuk:** het systeem laten passen en de opslag sparen.

Na installatie heb je ongeveer 7 GB vrij. Dat is werkbaar, maar je moet er iets aan doen. Alle stappen hieronder zijn optioneel maar aanbevolen.

### Swap vervangen door zram

**Swap** is schijfruimte die dienstdoet als extra werkgeheugen. Op eMMC is dat traag en het slijt de chip. **zram** doet hetzelfde, maar gecomprimeerd in het geheugen zelf: sneller, en het kost geen schijfruimte.

```bash
sudo swapoff -a
sudo rm -f /swapfile
sudo sed -i '/swap/d' /etc/fstab
sudo apt install systemd-zram-generator
```

Maak het configuratiebestand:

```bash
sudo nano /etc/systemd/zram-generator.conf
```

Zet erin:

```ini
[zram0]
zram-size = ram
compression-algorithm = zstd
```

Opslaan met **Ctrl+O**, Enter, afsluiten met **Ctrl+X**. Herstart daarna en controleer met `swapon --show`.

### Schrijfacties beperken

Elke schrijfactie kost levensduur op eMMC.

```bash
sudo nano /etc/fstab
```

Zoek de regel voor `/` en voeg `noatime,commit=60` toe aan de opties (kommagescheiden, zonder spaties). `noatime` scheelt een schrijfactie bij elk *gelezen* bestand.

Voeg onderaan toe:

```
tmpfs /tmp tmpfs defaults,noatime,size=512M 0 0
```

Zet systeemlogboeken in het geheugen in plaats van op schijf:

```bash
sudo nano /etc/systemd/journald.conf
```

```ini
[Journal]
Storage=volatile
RuntimeMaxUse=32M
```

Laat de installatiebestanden van software niet bewaren:

```bash
echo 'Binary::apt::APT::Keep-Downloaded-Packages "false";' | sudo tee /etc/apt/apt.conf.d/99no-cache
```

Zet wekelijkse TRIM aan — dat vertelt de opslagchip welke blokken vrij zijn:

```bash
sudo systemctl enable --now fstrim.timer
```

> Gebruik hiervoor **niet** de `discard`-optie in fstab. Die doet hetzelfde continu en maakt eMMC juist trager.

### Software opruimen

Kijk wat de meeste ruimte inneemt:

```bash
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -rn | head -40
```

Kandidaten om te verwijderen als je ze niet gebruikt:

```bash
sudo apt remove --purge libreoffice-* thunderbird hypnotix warpinator celluloid rhythmbox
sudo apt autoremove
```

LibreOffice is alleen al ongeveer 700 MB. Werk je vooral online, dan is dat pure winst.

> **Vermijd Flatpak.** Dat is een alternatief installatiesysteem dat elke app met eigen bibliotheken meelevert — één zo'n gedeelde basis is al 1 tot 2 GB. Gebruik `apt` waar het kan.

### SD-kaart als extra ruimte

Een SD-kaart van 128 GB kost weinig en past permanent in de sleuf.

Formatteer hem als ext4 met **Schijven** (Disks) en voeg toe aan `/etc/fstab`:

```
UUID=<uuid-van-de-kaart> /mnt/sd ext4 defaults,nofail,noatime 0 2
```

De UUID vind je met `lsblk -f`. De optie **`nofail`** is essentieel: zonder die optie weigert het systeem op te starten als de kaart er niet in zit.

Verplaats daarna je grote mappen en zet er verwijzingen (symlinks) neer:

```bash
mkdir -p /mnt/sd/Downloads
mv ~/Downloads/* /mnt/sd/Downloads/ 2>/dev/null
rmdir ~/Downloads
ln -s /mnt/sd/Downloads ~/Downloads
```

---

## Hoofdstuk 7 — Geluid

**Doel van dit hoofdstuk:** eerlijk uitleggen waarom dit lastig is, en welke opties je hebt.

**Dit hoofdstuk lost het probleem niet met zekerheid op.** Wees daarop voorbereid.

### Waarom dit moeilijk is

Chromebooks gebruiken audiohardware die Linux niet automatisch herkent. Op Apollo Lake zijn er twee mogelijke drivers, en beide hebben een gebrek:

| Driver | Interne speakers | Koptelefoon | Stabiliteit |
|---|---|---|---|
| **SOF** | ja | nee | stabiel |
| **AVS** | geblokkeerd | ja | wisselend |

De blokkade op AVS is geen bug maar een veiligheidsmaatregel. Dit toestel heeft een versterkerchip van het type `max98357a`, en bij AVS kan die bij hoog volume de speakers permanent beschadigen. De ontwikkelaar is daar onomwonden over.

> **Gebruik `--force-avs-install` niet.** Dat is de enige manier om op AVS toch speakers te krijgen, en precies het scenario waarvoor de blokkade bestaat.

### Het script draaien

```bash
sudo apt update
sudo apt install git python3
git clone --depth 1 https://github.com/WeirdTreeThing/chromebook-linux-audio
cd chromebook-linux-audio
sudo ./setup-audio
```

Het script kiest op Apollo Lake automatisch AVS en vraagt je om een zin over te typen die bevestigt dat je begrijpt dat de speakers niet werken. **Typ die zin en laat het script aflopen.** Hij zet niets gevaarlijks aan; hij installeert de configuratiebestanden en firmware die je bij *beide* drivers nodig hebt.

Neem de zin letterlijk over van je scherm, in hoofdletters. Loopt hij terug naar dezelfde vraag, vergelijk dan teken voor teken.

### Overschakelen naar SOF (voor interne speakers)

Wil je de interne speakers gebruiken, dan moet je na afloop de driverkeuze omzetten. **Nog niet herstarten.**

```bash
grep -r dsp_driver /etc/modprobe.d/
echo 'options snd_intel_dspcfg dsp_driver=3' | sudo tee /etc/modprobe.d/zz-sof.conf
sudo update-initramfs -u
```

> `snd_intel_dspcfg` is geen programma maar een **kernelmodule**, en `dsp_driver` is een instelling daarvan. Bestanden in `/etc/modprobe.d/` zetten zulke instellingen permanent. De waarden: 1 = oude HDA, 2 = SST, 3 = SOF, 4 = AVS. Het `zz-` in de bestandsnaam zorgt dat deze regel als laatste gelezen wordt en dus wint.

Herstart en controleer:

```bash
cat /sys/module/snd_intel_dspcfg/parameters/dsp_driver   # moet 3 zijn
aplay -l                                                  # moet een geluidskaart tonen
```

### Als er geen geluidskaart gevonden wordt

Bekend probleem op een Ubuntu 24.04-basis, waar Mint op draait. De kernel is nieuw genoeg, maar de omliggende geluidspakketten zijn dat niet. `chromebook-linux-audio` ondersteunt officieel geen oude LTS-uitgaven.

Wat je kunt nakijken:

```bash
dmesg | grep -iE 'sof|snd|avs|tplg' | tail -40
ls /lib/firmware/intel/sof/ | grep -i apl
ls /lib/firmware/intel/sof-tplg/ | grep -i apl
```

- Ontbreekt `sof-apl.ri` of `sof-apl-da7219.tplg`, dan is de firmware er niet. Op Ubuntu-basis zit die in het pakket `linux-firmware`, niet in `firmware-sof-signed` (dat is de Debian-naam en bestaat op Mint niet).
- Blijft het bij "Dummy Output", meld het dan met je board (`snappy`), kernelversie (`uname -r`) en de `dmesg`-uitvoer bij [de issues van het project](https://github.com/WeirdTreeThing/chromebook-linux-audio/issues).

### De praktische uitwegen

Als je hier niet uitkomt, en dat is een reëel scenario:

- **Een USB-geluidskaartje.** Kost een paar euro, werkt met de standaarddrivers, geeft je koptelefoon én lijn-uit. Verreweg de eenvoudigste oplossing.
- **Een bluetooth-speaker of -koptelefoon.** Bluetooth werkt zonder problemen.
- **Debian 13 "Trixie" Xfce in plaats van Mint.** Officieel ondersteund door het audioscript, met nieuwere geluidspakketten. Al het firmwarewerk uit hoofdstukken 1 tot en met 4 blijft gelden — opnieuw installeren kost een half uur en geen risico. De max98357a-blokkade verandert hier niet door, maar de kans dat de rest klopt is groter.

---

## Hoofdstuk 8 — Toetsenbord

**Doel van dit hoofdstuk:** de Chromebook-toetsen bruikbaar maken onder Linux.

Een Chromebook-toetsenbord mist F-toetsen, Caps Lock en Delete. In plaats daarvan zit er een zoektoets waar Caps Lock hoort. Onder Linux werkt dat niet vanzelf.

`keyd` is een klein programma dat toetsen omzet op systeemniveau.

```bash
sudo apt install keyd
```

Configuratie in `/etc/keyd/default.conf`. Een werkende opzet voor Chromebooks staat beschreven bij het [Eupnea-project](https://eupnea-project.github.io/docs/chromebook/keyd), inclusief kant-en-klare bestanden.

Wat je er doorgaans mee regelt:

- De bovenste rij als F1 tot en met F12 wanneer je die nodig hebt
- De zoektoets als Super (Windows-toets) of Caps Lock
- Zoektoets + Backspace als Delete
- De helderheids- en volumetoetsen laten werken

Na wijzigen:

```bash
sudo systemctl restart keyd
```

Een kant-en-klare `keyd`-configuratie voor Linux Mint Xfce op dit toestel, die de bovenste rij als functietoetsen laat werken, staat in [chromebook-mint-xfce-keys-setup](https://github.com/edwinm/chromebook-mint-xfce-keys-setup).

---

## Problemen oplossen

**Het toestel start niet meer na het flashen**

De eerste start duurt 20 tot 30 seconden met een zwart scherm. Wacht dat af. Blijft het daarna zwart, houd de aan-knop 30 seconden ingedrukt en probeer opnieuw. Helpt niets, dan heb je een programmer nodig om je back-up terug te zetten. Vraag hulp op [forum.chrultrabook.com](https://forum.chrultrabook.com/).

**Boot Manager ziet mijn USB-stick niet**

Andere poort proberen. Anders de stick opnieuw maken met Etcher — sommige tools schrijven ISO's op een manier die UEFI niet leest.

**Wifi werkt niet in Mint**

Controleer of het pakket `linux-firmware` geïnstalleerd is. Zo niet, gebruik tijdelijk een USB-ethernetadapter of telefoon-tethering via USB.

**Slaapstand verbruikt veel accu**

Apollo Lake valt onder Linux vaak terug op een lichtere slaapstand (`s2idle`) in plaats van echte slaap (S3). Controleer met `cat /sys/power/mem_sleep`. Staat `s2idle` tussen haakjes, dan is dat actief. Er is niet altijd een oplossing; afsluiten in plaats van dichtklappen is dan het alternatief.

**Ik wil terug naar ChromeOS**

Draai het MrChromebox-script opnieuw en kies de optie om de stock-firmware terug te zetten met je `.rom`-back-up. Daarna heb je een ChromeOS-herstelstick nodig (zie hoofdstuk 1, stap 5).

---

## Bronnen

- [MrChromebox — documentatie](https://docs.mrchromebox.tech/docs/firmware/) — de vervangende firmware
- [MrChromebox — ondersteunde apparaten](https://docs.mrchromebox.tech/docs/supported-devices.html) — zoek hier je eigen board op
- [MrChromebox — write-protect uitschakelen](https://docs.mrchromebox.tech/docs/firmware/wp/disabling.html)
- [Chrultrabook — Linux installeren](https://docs.chrultrabook.com/docs/installing/installing-linux.html)
- [Chrultrabook forum](https://forum.chrultrabook.com/) — de plek om vragen te stellen
- [chromebook-linux-audio](https://github.com/WeirdTreeThing/chromebook-linux-audio) — het audioscript
- [Eupnea — keyd voor Chromebooks](https://eupnea-project.github.io/docs/chromebook/keyd)
- [chromebook-mint-xfce-keys-setup](https://github.com/edwinm/chromebook-mint-xfce-keys-setup) — functietoetsen instellen voor Mint Xfce
- [Linux Mint downloads](https://linuxmint.com/download.php)
- [Balena Etcher](https://etcher.balena.io/)
- [chrome100.dev](https://chrome100.dev/) — ChromeOS-herstelimages per board
- [iFixit — HP Chromebook 11 G6 EE](https://www.ifixit.com/Device/HP_Chromebook_11_G6_EE) — foto's van het openmaken

---

## Bijdragen

Werkt iets bij jou anders, of heb je het geluidsprobleem wél opgelost? Open een issue of een pull request. Vermeld daarbij altijd je board (`chrome://system` → `hwid`), je distributie en je kernelversie (`uname -r`).

## Licentie

CC BY-SA 4.0 — vrij te gebruiken en aan te passen, met bronvermelding.
