# Chytrej dům – doplněk pro Home Assistant

**Česky** · [English](#english)

Parťák, který ti chytrou domácnost nastaví podle toho, co mu napíšeš. Místo YAML a hledání entit stačí věta:

> „Rozsviť v noci tlumeně chodbu, když se otevřou dveře.“

Parťák najde správná zařízení, udělá zálohu, vytvoří automatizaci a ukáže ti, co změnil. Vrátit to jde v Historii změn.

K tomu přidá do postranního panelu aplikaci, kde máš celý dům na pár přehledných stránkách.

[![Přidat repozitář do Home Assistantu](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fchytrejdum%2Fchytrejdum-addon)

## Co dostaneš

| Část | Co umí |
|---|---|
| **Parťák** | Nastavení větou: automatizace, místnosti, ovládací panely, kamery, Zigbee, doplňky. Hledání a oprava závad. |
| **Zařízení** | Přidání krok za krokem (Zigbee, Wi-Fi, Matter, ESP), hlídač baterií a odpojených zařízení, úklid. |
| **Kamery** | Hledání kamer v síti, silná hesla místo výchozích, záznam a rozpoznávání osob, aut a zvířat (Frigate). |
| **Automatizace** | Seznam s vysvětlením, co která dělá; úpravy slovy. |
| **Ovládací panely** | Panel na telefon, tablet nebo na zeď; centrální tablet. |
| **Správce domu** | Vyfoť účtenku, smlouvu nebo revizi – údaje se vyčtou samy a termín ti dům připomene. Nákup a zásoby. |
| **Hesla a soukromí** | Šifrovaný trezor hesel, přehled, kam odcházejí tvá data, a co smí parťák udělat sám. |
| **Síť** | Správa routeru MikroTik (Wi-Fi, zařízení, doporučený firewall); u jiných routerů průvodce. |
| **Systém** | Zálohy se šifrováním a obnovou, aktualizace, úložiště, virtuální stroje na Proxmoxu. |
| **Historie změn** | Jeden řádek za každou změnu a tlačítko Vrátit. |

Které části chceš v menu, si vybereš při prvním spuštění a kdykoli to změníš.

## Co potřebuješ

- Home Assistant OS nebo Supervised (instalace s doplňky), počítač **amd64** nebo **aarch64**.
- Správcovský účet v Home Assistantu – aplikaci otevře jen správce.
- Pro parťáka a přístup na dálku účet na [moje.chytrejdum.cz](https://moje.chytrejdum.cz). Doma všechno funguje i bez něj.

## Instalace

1. Klikni na tlačítko výše, nebo otevři **Nastavení → Doplňky → Obchod s doplňky → ⋮ → Repozitáře** a přidej
   `https://github.com/chytrejdum/chytrejdum-addon`.
2. Najdi **Chytrej dům**, nainstaluj a spusť.
3. Zapni **Zobrazit na postranním panelu**.

## První kroky

1. Otevři **Chytrej dům** v postranním panelu a zaškrtni části, které chceš používat.
2. Pojmenuj si parťáka.
3. V **Účet a doplňky** připoj dům ke svému účtu – jedním kliknutím, bez opisování kódu.
4. Napiš parťákovi, co chceš nastavit.

Tvoje stávající zařízení, automatizace a panely uvidíš hned. Doplněk sám od sebe nic nemění – jen na tvůj pokyn.

**Nastavuje ti to technik?** V **Účet a doplňky → Dočasný účet technika** mu vytvoříš kód na pár hodin až týden.
Parťák pak běží na jeho účet a jeho kredity, ne na tvoje. Dům zůstává tvůj, technik se k němu přes účet
nedostane a připojení skončí samo – nebo ho kdokoli z vás ukončí, technik i na dálku z webu.

## Kolik to stojí

- **Zdarma:** všechny stránky aplikace a základní parťák pro jednoduché ovládání („zhasni v kuchyni“).
- **Placená AI:** složitější nastavení, čtení fotek a dokladů, paměť. Platí se AI kredity – jsou v balíčku PRO,
  nebo se dají dokoupit jednorázově a nepropadají.
- **PRO:** navíc přístup na dálku na vlastní adrese, hlasové ovládání a napojení jiné AI.

Aktuální ceny jsou na [chytrejdum.cz](https://www.chytrejdum.cz).

## Bezpečí a soukromí

- **Změny jdou vrátit.** Co parťák udělá běžnými nástroji, vrátíš v Historii změn, i bez internetu. Výjimka je ruční režim
  na cizí stránce, příkaz v konzoli Proxmoxu a to, co už proběhlo (odeslaná zpráva, otevřená vrata).
- **Zámky, alarm, vrata, síť a systém čekají na tvoje potvrzení.** Co smí parťák sám, si nastavíš po oblastech.
- **Parťák je umělá inteligence** a může se splést – důležité informace si ověř.
- **Dům funguje bez cloudu.** Zálohy, obnova i vrácení změn běží lokálně.
- **Víš, co odchází ven.** Stránka Hesla a soukromí ukazuje, kam jdou zálohy, snímky z kamer a rozhovory s parťákem.
  Podrobně v [zásadách zpracování osobních údajů](https://www.chytrejdum.cz/soukromi/).
- Doplněk potřebuje rozsáhlá oprávnění (správa doplňků, záloh a nastavení). Přesný seznam a důvody jsou
  v [dokumentaci](chytrejdum/DOCS.md#co-doplněk-smí).

## Nápověda a podpora

- Dokumentace doplňku: [chytrejdum/DOCS.md](chytrejdum/DOCS.md)
- Návody: [chytrejdum.cz/napoveda](https://www.chytrejdum.cz/napoveda/)
- Dotazy a chyby: přímo z aplikace (**Účet a doplňky → Napsat nám**) nebo na info@chytrejdum.cz

Chytrej dům je nezávislý projekt. Není spojen s projektem Home Assistant ani s Nabu Casa.

---

## English

A buddy that sets up your smart home from what you tell it. No YAML, no hunting for entities – just a sentence:

> "Dim the hallway light at night when the door opens."

The buddy finds the right devices, makes a backup, creates the automation and shows you what it changed.
You can revert it in Change history.

It also adds an app to the sidebar with your whole home on a few clear pages.

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fchytrejdum%2Fchytrejdum-addon)

### What you get

| Part | What it does |
|---|---|
| **Buddy** | Setup in plain words: automations, rooms, dashboards, cameras, Zigbee, add-ons. Finds and fixes faults. |
| **Devices** | Step-by-step adding (Zigbee, Wi-Fi, Matter, ESP), battery and offline-device watch, clean-up. |
| **Cameras** | Camera discovery, strong passwords instead of defaults, recording and person, car and animal detection (Frigate). |
| **Automations** | A list that explains what each one does; edits in plain words. |
| **Dashboards** | A dashboard for a phone, a tablet or the wall; central tablet. |
| **House manager** | Take a photo of a receipt, contract or inspection report – the data is read for you and your home reminds you of the deadline. Shopping and pantry. |
| **Passwords and privacy** | An encrypted password vault, an overview of where your data goes, and what the buddy may do on its own. |
| **Network** | MikroTik router management (Wi-Fi, devices, recommended firewall); a guide for other routers. |
| **System** | Backups with encryption and restore, updates, storage, virtual machines on Proxmox. |
| **Change history** | One line per change and a Revert button. |

You choose which parts appear in the menu on first start and can change it any time.

### What you need

- Home Assistant OS or Supervised (an installation with add-ons), an **amd64** or **aarch64** machine.
- An administrator account in Home Assistant – only an administrator can open the app.
- For the buddy and remote access, an account at [moje.chytrejdum.cz](https://moje.chytrejdum.cz).
  Everything at home works without it.

### Installation

1. Click the button above, or open **Settings → Add-ons → Add-on store → ⋮ → Repositories** and add
   `https://github.com/chytrejdum/chytrejdum-addon`.
2. Find **Chytrej dům**, install and start it.
3. Turn on **Show in sidebar**.

### First steps

1. Open **Chytrej dům** in the sidebar and tick the parts you want to use.
2. Name your buddy.
3. In **Account and add-ons**, link the home to your account – one click, no code to copy.
4. Tell the buddy what you want to set up.

Your existing devices, automations and dashboards show up right away. The add-on changes nothing on its own –
only when you ask.

**Is a technician setting it up?** In **Account and add-ons → Temporary technician account** you create a code
valid from a few hours up to a week. The buddy then runs on the technician's account and credits, not yours.
The home stays yours, the technician gets no access to it through the account, and the connection ends on its
own – or either of you ends it, the technician also remotely from the web.

### Pricing

- **Free:** all pages of the app and a basic buddy for simple control ("turn off the kitchen light").
- **Paid AI:** more complex setup, reading photos and documents, memory. Paid with AI credits – included in PRO,
  or bought once and never expiring.
- **PRO:** adds remote access on your own address, voice control and connecting another AI.

Current prices are at [chytrejdum.cz/en](https://www.chytrejdum.cz/en/).

### Safety and privacy

- **Changes can be reverted.** What the buddy does with the standard tools can be undone in Change history, even offline.
  The exceptions are manual mode on another device's page, a Proxmox console command and things that already happened
  (a sent message, an opened gate).
- **Locks, alarm, gates, network and system wait for your confirmation.** You set what the buddy may do on its own, area
  by area.
- **The buddy is an artificial intelligence** and can make mistakes – check anything important.
- **Your home works without the cloud.** Backups, restore and reverting run locally.
- **You know what leaves your home.** The Passwords and privacy page shows where backups, camera stills and
  conversations with the buddy go. Details are in the [privacy policy](https://www.chytrejdum.cz/en/privacy/).
- The add-on needs broad permissions (managing add-ons, backups and settings). The exact list and the reasons
  are in the [documentation](chytrejdum/DOCS.md#what-the-add-on-can-access).

### Help and support

- Add-on documentation: [chytrejdum/DOCS.md](chytrejdum/DOCS.md)
- Guides: [chytrejdum.cz/napoveda](https://www.chytrejdum.cz/napoveda/)
- Questions and bugs: from the app (**Account and add-ons → Write to us**) or info@chytrejdum.cz

Chytrej dům is an independent project. It is not affiliated with the Home Assistant project or Nabu Casa.
