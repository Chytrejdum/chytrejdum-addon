# AI osobní parťák do Home Assistantu

**Česky** · [English](#a-personal-ai-buddy-for-home-assistant)

Jednoduchá správa a ovládání chytré domácnosti s důrazem na soukromí dat a vlastní kontrolu. Přehledné a užitečné funkce pro celou
domácnost na jednom místě.

![Rozhovor s parťákem](https://raw.githubusercontent.com/chytrejdum/chytrejdum-addon/HEAD/images/chat-cs.png)

V postranním panelu ti přibude aplikace s chatem. Napíšeš, co chceš nebo co nefunguje, a parťák to nastaví, nebo najde příčinu. Vidí
tvoje zařízení a automatizace, takže nemusíš znát YAML ani názvy entit.

## Co všechno umí

**Přístup pro hosty bez aplikace**

![Pozvánka s QR kódem a stránka v telefonu hosta](https://raw.githubusercontent.com/chytrejdum/chytrejdum-addon/HEAD/images/hoste-cs.png)

Návštěva doma nebo host v apartmánu naskenuje QR kód a v telefonu má jen tlačítka, která mu vybereš: světla, topení, žaluzie, třeba i
vchod. Nic neinstaluje a nepřihlašuje se. Kód připravíš dopředu, platí **od příjezdu do odjezdu** a pak sám skončí. Funguje na místní
Wi-Fi, stránka je česky nebo anglicky podle telefonu.

**Nastavení a ovládání**

- **Automatizace a scény** z obyčejné věty. Vysvětlí a upraví i ty staré.
- **Ovládací panely** na telefon, tablet i na zeď.
- **Přidání zařízení** krok za krokem (Zigbee, Wi-Fi, Matter, ESP), rozdělení do místností a rada, co koupit.
- **Vlastní čidla na ESP32** i s obrázkem zapojení.
- **Hlas:** jednoduché povely vyřídí dům sám, i bez internetu.

**Hlídání a opravy**

- **Baterie a odpojená zařízení**, zpráva na telefon při novém problému a souhrn za týden.
- **Hledání závad:** projde zařízení, integrace i protokoly a nabídne opravu.
- **Dlouhodobé sledování**, třeba „hlídej 14 dní spotřebu a ozvi se, když začne růst“.
- **Zálohy a aktualizace:** noční zálohy, šifrování, kopie mimo počítač, obnova jedním tlačítkem.

**Síť, kamery a bezpečnost**

- **Správa sítě** s podporovaným routerem (MikroTik): Wi-Fi i síť pro hosty, připojená zařízení, blokování, firewall. U jiných značek poradí.
- **Kamery:** najde je, dá jim silná hesla a nastaví záznam s rozpoznáváním osob, aut a zvířat.
- **Trezor hesel** k zařízením, zašifrovaný u tebe doma.
- **Proxmox:** virtuální stroje, jejich zálohy, aktualizace a místo na disku.

**Lidé v domě**

- **Přístup pro technika:** dočasný kód na 2 hodiny až týden, dům zůstává tvůj.
- **Uživatelé** domácnosti a kdo má který panel.

**Domácnost**

- **Doklady, smlouvy a revize** z fotky, s připomenutím termínu. Nákup, zásoby i svoz odpadu.
- **Energie:** přehled spotřeby, spotřebiče na přebytky ze solárů nebo v levných hodinách.
- **Větrání, rekuperace, vrata a zavlažování.**

**Na cestách:** přístup na dálku na vlastní adrese (balíček PRO).

## Kontrolu máš ty

- U každé oblasti určíš, jestli ji parťák **smí měnit sám**, **jen s potvrzením**, nebo **vůbec**. Zámky, alarm a vrata bez tebe neotevře nikdy.
- Co se změnilo, vidíš v historii, a běžné změny vrátíš jedním tlačítkem.
- Zálohy, hesla, doklady a zápisky parťáka zůstávají u tebe doma. Do cloudu odchází zpráva parťákovi a to, co si k odpovědi přečte.
  Přehled máš přímo v aplikaci.
- Zařízení, automatizace a panely, které už máš, zůstanou.

## Kolik to stojí

Doplněk a všechny jeho stránky jsou zdarma. Parťák, který nastavuje a hledá závady, jede na AI kredity (od 500 Kč, nepropadají), nebo si
připojíš vlastní AI. Bez nich zvládne jen jednoduché povely. Ceny a balíček PRO: [chytrejdum.cz](https://www.chytrejdum.cz/balicky/).

Parťák je umělá inteligence a může se splést. Důležité věci si ověř.

---

# A personal AI buddy for Home Assistant

Simple management and control of your smart home, with an emphasis on data privacy and staying in control. Clear, useful features for the
whole household in one place.

![A conversation with the buddy](https://raw.githubusercontent.com/chytrejdum/chytrejdum-addon/HEAD/images/chat-en.png)

You get an app with a chat in the sidebar. Write what you want or what isn't working, and the buddy sets it up or finds the cause. It sees
your devices and automations, so you don't need to know YAML or entity names.

## What it can do

**Guest access without an app**

![An invitation with a QR code and the page on the guest's phone](https://raw.githubusercontent.com/chytrejdum/chytrejdum-addon/HEAD/images/hoste-en.png)

A visitor at home or a guest in your apartment scans a QR code and gets only the buttons you choose on their phone: lights, heating, blinds,
even the front door. Nothing to install, no sign-in. You prepare the code in advance, it works **from arrival to departure** and then ends by
itself. It works on the local Wi-Fi, and the page is in Czech or English depending on the phone.

**Setup and control**

- **Automations and scenes** from a plain sentence. It explains and edits the old ones, too.
- **Dashboards** for your phone, tablet or wall.
- **Adding devices** step by step (Zigbee, Wi-Fi, Matter, ESP), sorting them into rooms and advice on what to buy.
- **Your own ESP32 sensors**, wiring picture included.
- **Voice:** your home handles simple commands itself, even offline.

**Watching and fixing**

- **Batteries and disconnected devices**, a phone message about a new problem and a weekly summary.
- **Troubleshooting:** it goes through devices, integrations and logs and offers a fix.
- **Long-term watching**, such as “watch my electricity use for 14 days and tell me if it grows”.
- **Backups and updates:** nightly backups, encryption, a copy off the machine, one-button restore.

**Network, cameras and security**

- **Network management** with a supported router (MikroTik): Wi-Fi including a guest network, connected devices, blocking, firewall. For other
  brands it gives advice.
- **Cameras:** finds them, gives them strong passwords and sets up recording with person, car and animal detection.
- **Password vault** for your devices, encrypted in your home.
- **Proxmox:** virtual machines, their backups, updates and disk space.

**People**

- **Technician access:** a temporary code for 2 hours to a week; the home stays yours.
- **Household members** and who has which dashboard.

**Household**

- **Documents, contracts and inspections** from a photo, with a reminder in time. Shopping, pantry and bin days.
- **Energy:** a consumption overview, appliances running on solar surplus or in cheap hours.
- **Ventilation, heat recovery, gates and irrigation.**

**On the go:** remote access at your own address (PRO plan).

## You stay in control

- For each area you decide whether the buddy **may change it on its own**, **only after you confirm**, or **not at all**. It never opens locks, the
  alarm or gates without you.
- The history shows what changed, and one button reverts ordinary changes.
- Backups, passwords, documents and the buddy's notes stay in your home. Your message to the buddy and what it reads to answer go to the cloud.
  The app shows you an overview.
- The devices, automations and dashboards you already have stay as they are.

## What it costs

The add-on and all its pages are free. The buddy that sets things up and finds faults runs on AI credits (from CZK 500, they never expire), or
you connect your own AI. Without either it handles only simple commands. Prices and the PRO plan: [chytrejdum.cz](https://www.chytrejdum.cz/en/plans/).

The buddy is an artificial intelligence and can make mistakes. Check anything important.
