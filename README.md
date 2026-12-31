# Chytrej dům – doplněk pro Home Assistant

**Česky** · [English](#english)

**AI osobní parťák do Home Assistantu.** Jednoduchá správa a ovládání chytré domácnosti s důrazem na soukromí dat a vlastní kontrolu. Přehledné a užitečné funkce pro celou domácnost na jednom místě.

V postranním panelu ti přibude aplikace s chatem. Napíšeš, co chceš nebo co nefunguje, a parťák to nastaví, nebo najde příčinu. Bez YAML
a hledání entit:

> „Rozsviť v noci tlumeně chodbu, když se otevřou dveře.“
>
> „Proč nefunguje čidlo v koupelně?“
>
> „Připomeň mi za rok revizi kotle.“

![Rozhovor s parťákem](images/chat-cs.png)

[![Přidat repozitář do Home Assistantu](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fchytrejdum%2Fchytrejdum-addon)

Víc obrázků a cen je na [chytrejdum.cz/doplnek](https://www.chytrejdum.cz/doplnek/).

## S čím ti pomůže

| | |
|---|---|
| **Automatizace a scény** | Vytvoří je z tvé věty, upraví a vysvětlí i ty staré, ve kterých už se nevyznáš. |
| **Ovládací panely** | Panel na telefon, tablet nebo na zeď. Upraví i karty, které máš hotové. |
| **Hosté a apartmány** | Host naskenuje QR kód a v telefonu má jen tlačítka, která mu vybereš. Bez aplikace a účtu, na místní Wi-Fi, od příjezdu do odjezdu. |
| **Zařízení** | Provede tě přidáním (Zigbee, Wi-Fi, Matter, ESP), pohlídá baterie a najde, co už v domě nežije. |
| **Když něco nejde** | Projde zařízení, integrace i protokoly, řekne ti, kde je chyba, a nabídne opravu. |
| **Kamery** | Najde je, dá jim silné heslo a nastaví záznam s rozpoznáváním osob, aut a zvířat (Frigate). |
| **Zálohy a aktualizace** | Noční zálohy, šifrování i kopii mimo počítač zapneš pár kliknutími. Aktualizuje až po záloze. |
| **Starosti kolem domu** | Vyfotíš účtenku, smlouvu nebo revizi a termín ti připomene. Pohlídá nákup, zásoby i svoz odpadu. |
| **Energie** | Přehled spotřeby, spotřebiče na přebytky ze solárů nebo v levných hodinách. |
| **Dlouhodobé sledování** | „Hlídej 14 dní spotřebu a ozvi se, když začne růst.“ Výsledek přijde na telefon. |
| **Hesla** | Trezor hesel k zařízením, zašifrovaný u tebe doma. |
| **Technik** | Dočasný kód na 2 hodiny až týden. Dům zůstává tvůj. |
| **Síť** | Správa podporovaného routeru (MikroTik): Wi-Fi i síť pro hosty, zařízení, blokování, firewall. U jiných značek ti poradí, co kde nastavit. |
| **Proxmox** | Virtuální stroje, jejich zálohy, aktualizace a místo na disku. |

Co nejde zařídit na dálku, s tím tě provede krok za krokem. A když něco neumí, řekne to.

## Kolik mu toho dovolíš

U každé oblasti nastavíš jednu ze tří poloh: **smí sám**, **jen s potvrzením**, nebo **nesmí** (u zámků, alarmu a vrat jen poslední dvě). Hlídá to doplněk, takže to parťák obejít nemůže.
Na začátku je to takhle:

| Udělá sám | Nejdřív se zeptá |
|---|---|
| světla, topení, žaluzie, scény | zámky, alarm, vrata a brány |
| automatizace a ovládací panely | nastavení kamerového záznamu |
| zařízení, místnosti a kamery | síť a router |
| energie, připomínky, doklady, nákup | systém, doplňky, aktualizace a obnova |
| | Proxmox |

- **Na velké věci se zeptá vždycky:** odemknutí, vypnutí alarmu, otevření vrat, změna internetu nebo Wi-Fi, návrat ke starší záloze, odebrání zařízení nebo integrace, vypnutí virtuálního stroje.
- **Vidíš, co udělal.** Historie změn ukazuje kdo, kdy a co změnil. Běžné změny vrátíš jedním tlačítkem, i bez internetu. Vrátit nejde ruční režim
  na cizí stránce, příkaz v konzoli Proxmoxu a to, co už proběhlo (odeslaná zpráva, otevřená vrata).
- **Víš, co odchází z domu.** Stránka Hesla a soukromí ukazuje, kam jdou zálohy, snímky z kamer a zprávy parťákovi. Podrobně
  v [zásadách zpracování osobních údajů](https://www.chytrejdum.cz/soukromi/).
- **Dům běží i bez cloudu.** Aplikace, zálohy, obnova i vrácení změn fungují doma.
- **Je to umělá inteligence** a může se splést. Důležité informace si ověř.

## Instalace

Potřebuješ Home Assistant OS (nebo starší instalaci Supervised s aplikacemi), počítač **amd64** nebo **aarch64** a účet správce.

1. Klikni na tlačítko výše, nebo otevři **Nastavení → Aplikace → Nainstalovat aplikaci → ⋮ → Úložiště** a přidej
   `https://github.com/chytrejdum/chytrejdum-addon`. (Ve verzi starší než 2026.2: Doplňky → Obchod s doplňky.)
2. Najdi **Chytrej dům**, nainstaluj ho, spusť a zapni **Zobrazit v postranním panelu**.
3. Otevři ho, zaškrtni části, které chceš používat, a pojmenuj si parťáka.
4. V **Účet a doplňky** připoj dům k účtu na [moje.chytrejdum.cz](https://moje.chytrejdum.cz). Klikneš na **Připojit k účtu**, přihlásíš se e-mailem a potvrdíš. Žádný kód neopisuješ.
5. Napiš třeba: „Projdi mi dům a řekni, co je potřeba.“

Tvoje zařízení, automatizace a panely zůstanou, jak jsou. Nastavení doplněk mění, jen když o to požádáš. Sám udělá jen dvě drobnosti:
uloží do domácího systému soubory své hlasové linky (zapneš si ji až ty) a integraci, která přestane fungovat, zkusí znovu načíst (vypneš
to v **Systém → Údržba → Kontrola problémů**).

**Nastavuje ti dům technik?** V **Účet a doplňky → Dočasný účet technika** mu vytvoříš kód na 2 hodiny až týden. Parťák pak čerpá jeho
kredity, ne tvoje, a dům zůstává tvůj.

## Kolik to stojí

- **Zdarma:** všechny stránky aplikace a základní parťák na jednoduché povely, i bez účtu.
- **AI kredity:** parťák, který nastavuje, hledá závady, čte fotky a doklady a pamatuje si, co máš rád. Dokoupíš je jednorázově a nepropadají.
- **PRO:** 1 000 kreditů každý měsíc, přístup na dálku na vlastní adrese, přirozený hlas a ruční režim.
- **Vlastní AI:** Ollama doma nebo klíč k OpenAI, Googlu, Anthropic či OpenRouteru. Bez kreditů ovládá zařízení a odpovídá na otázky.

Ceny jsou na [chytrejdum.cz](https://www.chytrejdum.cz/balicky/).

## Dokumentace a podpora

- [Dokumentace doplňku](chytrejdum/DOCS.md), včetně [seznamu oprávnění](chytrejdum/DOCS.md#co-doplněk-smí) a proč je potřebuje
- [Návody krok za krokem](https://www.chytrejdum.cz/napoveda/)
- Dotazy a chyby: v aplikaci **Nápověda a podpora**, nebo info@chytrejdum.cz

Chytrej dům je nezávislý projekt. Není spojen s projektem Home Assistant ani s Nabu Casa.

---

## English

**A personal AI buddy for Home Assistant.** Simple management and control of your smart home, with an emphasis on data privacy and staying in control. Clear, useful features for the whole household in one place.

You get an app with a chat in the sidebar. Write what you want or what isn't working, and the buddy sets it up or finds the cause. No YAML,
no hunting for entities:

> “Dim the hallway light at night when the door opens.”
>
> “Why isn't the bathroom sensor working?”
>
> “Remind me about the boiler inspection in a year.”

![A conversation with the buddy](images/chat-en.png)

[![Add the repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fchytrejdum%2Fchytrejdum-addon)

There's more at [chytrejdum.cz/en/add-on](https://www.chytrejdum.cz/en/add-on/).

### How it helps

| | |
|---|---|
| **Automations and scenes** | Builds them from your sentence, edits them and explains the old ones you've lost track of. |
| **Dashboards** | A panel for your phone, tablet or wall. It can edit the cards you already have, too. |
| **Guests and apartments** | A guest scans a QR code and gets only the buttons you choose. No app or account, on the local Wi-Fi, from arrival to departure. |
| **Devices** | Walks you through adding them (Zigbee, Wi-Fi, Matter, ESP), watches batteries and finds the ones that are long gone. |
| **When something isn't working** | Goes through devices, integrations and logs, tells you what's wrong and offers a fix. |
| **Cameras** | Finds them, gives them strong passwords and sets up recording with person, car and animal detection (Frigate). |
| **Backups and updates** | Nightly backups, encryption and a copy off the machine take a few clicks. Updates only after a backup. |
| **Household chores** | Take a photo of a receipt, contract or inspection report and it reminds you in time. Tracks shopping, pantry and bin days. |
| **Energy** | A consumption overview, appliances running on solar surplus or in cheap hours. |
| **Long-term watching** | “Watch my electricity use for 14 days and tell me if it grows.” The result comes to your phone. |
| **Passwords** | A vault for device passwords, encrypted in your home. |
| **Technician** | A temporary code for 2 hours to a week. The home stays yours. |
| **Network** | Manages a supported router (MikroTik): Wi-Fi and a guest network, devices, blocking, firewall. For other brands it tells you what to set and where. |
| **Proxmox** | Virtual machines, their backups, updates and disk space. |

If something has to be done by hand, it walks you through it. And if it can't do something, it says so.

### How much you let it do

You set each area to one of three positions: **on its own**, **only with my OK** or **not allowed** (locks, the alarm and gates have only the last two). The add-on enforces it, so the buddy can't get
around it. This is how it starts:

| Does it on its own | Asks first |
|---|---|
| lights, heating, blinds, scenes | locks, alarm, garage doors and gates |
| automations and dashboards | camera recording settings |
| devices, rooms and cameras | network and router |
| energy, reminders, documents, shopping | system, add-ons, updates and restore |
| | Proxmox |

- **It always asks about the big things:** unlocking, disarming the alarm, opening a gate, changing the internet or Wi-Fi, going back to an older backup, removing a device or an integration, shutting down a virtual
  machine.
- **You see what it did.** Change history shows who changed what and when. Everyday changes are undone with one button, even offline. What can't be undone:
  manual mode on another device's page, a command in the Proxmox console and things that already happened (a sent message, an opened gate).
- **You know what leaves your home.** The Passwords and privacy page shows where your backups, camera stills and messages to the buddy go. Details are in the
  [privacy policy](https://www.chytrejdum.cz/en/privacy/).
- **Your home runs without the cloud.** The app, backups, restoring and undoing changes all work at home.
- **It's an AI** and it can make mistakes. Double-check anything important.

### Installation

You need Home Assistant OS (or an older Supervised installation with apps), an **amd64** or **aarch64** machine and an administrator account.

1. Click the button above, or open **Settings → Apps → Install app → ⋮ → Repositories** and add
   `https://github.com/chytrejdum/chytrejdum-addon`. (Before version 2026.2: Add-ons → Add-on store.)
2. Find **Chytrej dům**, install it, start it and turn on **Show in sidebar**.
3. Open it, tick the parts you want to use and name your buddy.
4. In **Account and add-ons**, link your home to your account at [moje.chytrejdum.cz](https://moje.chytrejdum.cz). Click **Connect to the account**, sign in by e-mail and confirm. There's no code to copy.
5. Try writing: “Go through my home and tell me what needs attention.”

Your devices, automations and dashboards stay as they are. The add-on changes settings only when you ask. By itself it only does two small things: it
stores the files for its voice line in the home system (you turn the voice line on yourself), and it tries to reload an integration that stops working
(turn this off in **System → Maintenance → Problem check**).

**Is a technician setting up your home?** In **Account and add-ons → Temporary technician account** you create a code for them, valid for 2 hours up to a week. The
buddy then uses their credits, not yours, and the home stays yours.

### What it costs

- **Free:** every page of the app and a basic buddy for simple commands, even without an account.
- **AI credits:** the buddy that sets things up, tracks down faults, reads photos and documents and remembers what you like. A one-off top-up that never expires.
- **PRO:** 1,000 credits every month, remote access at your own address, a natural voice and manual mode.
- **Your own AI:** Ollama at home or a key for OpenAI, Google, Anthropic or OpenRouter. Without credits it controls devices and answers questions.

Prices are at [chytrejdum.cz](https://www.chytrejdum.cz/en/plans/).

### Documentation and support

- [Add-on documentation](chytrejdum/DOCS.md#english), including the [list of permissions](chytrejdum/DOCS.md#what-the-add-on-can-access) and why it needs them
- [Step-by-step guides](https://www.chytrejdum.cz/en/help/)
- Questions and bugs: **Help and support** in the app, or info@chytrejdum.cz

Chytrej dům is an independent project. It is not affiliated with the Home Assistant project or Nabu Casa.
