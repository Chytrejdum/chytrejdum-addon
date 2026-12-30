# Chytrej dům

**Česky** · [English below](#english)

## Co to je

Tvůj parťák pro chytrou domácnost. Napíšeš mu obyčejnou češtinou, co chceš – třeba
„rozsviť v noci tlumeně chodbu, když se otevřou dveře“ – a on to v domácím systému nastaví: automatizace,
místnosti, ovládací panely, kamery, Zigbee i doplňky. Nemusíš znát YAML ani názvy entit.

K tomu dostaneš aplikaci v postranním panelu, kde je celý dům přehledně na pár stránkách – a změny jsou zapsané
v Historii změn, kde jdou vrátit.

Parťák je umělá inteligence, ne člověk, a může se splést – důležité informace si ověř.

## Co najdeš v panelu Chytrej dům

- **Parťák** (první položka, nese jeho jméno) – rozhovor přes celé okno s návrhy otázek (stav, zálohy, aktualizace, tipy) a co tě čeká.
- **Zařízení** – místnosti jako dlaždice, přidání zařízení krok za krokem (Zigbee, Wi-Fi, Matter, ESP),
  hromadné přesuny, **Hlídač baterií**, **Hlídač odpojených zařízení** a **Úklid** (co v domě už nežije).
- **Kamery** – hledání kamer v síti, silná hesla místo výchozích, záznam a rozpoznávání osob, aut a zvířat ve
  Frigate, zóny a masky kreslené myší, rozpoznávání obličejů.
- **Automatizace** – seznam s vysvětlením, co která dělá, průvodce a úpravy slovy přes parťáka.
- **Ovládací panely** – nový panel s parťákem, kdo má který panel výchozí, a **centrální tablet** na zdi
  (Fully Kiosk): co ukazuje, jas, zhasínání, probuzení pohybem, hlasitost.
- **Správce domu** – **Doklady** a **Smlouvy a revize**: vyfotíš účtenku, smlouvu nebo revizní zprávu, parťák
  z ní vyčte cenu, datum a záruku a **Hlídač** termín sám připomene. **Nákup a zásoby**: položky z účtenek
  z obchodu se přičtou do zásob a co dochází, jde na nákupní seznam. **Svoz odpadu**: nejbližší svozy po dnech
  s připomínkou večer předem. Filtry a poplatky.
- **Uživatelé** – **Osoby v domácnosti** (správce nebo uživatel, telefon s polohou a upozorněními, výchozí panel,
  fotka i pro rozpoznávání obličejů) a **účty pro zařízení** (tablet, telefon, auto – kde a kdy se používají).
  Samotnou aplikaci Chytrej dům otevře jen **správce** domácího systému; doplněk si to ověřuje sám (od 0.9.105),
  takže ji neotevře běžný uživatel ani účet pro zařízení, ani na starší verzi Supervisoru.
- **Upozornění** – jak a kam upozorňovat (problémy domu, kamery, výpadek internetu) a historie posledních
  upozornění s možností je blokovat.
- **Historie změn** – jeden řádek za každou změnu, barevně podle toho, kdo ji udělal (parťák, ty, systém),
  s filtrem nahoře a se štítky u aktualizací a restartů; tlačítko **Vrátit** nebo **Obnovit ze zálohy**.
- **Hesla a soukromí** – šifrovaný **Trezor hesel** (kamery, zařízení, router, účty; klíč je jen v domě),
  přehled **Kam odcházejí tvá data** a posuvníky **Co smí parťák**.
- **Síť** – Správce sítě pro router MikroTik (Wi-Fi, zařízení v síti, doporučený firewall; změny jdou
  vrátit) a průvodce nastavením pro routery jiných značek.
- **Systém** – počítač a virtuální stroje, aktualizace, zálohy se šifrováním a obnovou, externí úložiště
  (USB, NAS, Google Drive, OneDrive), údržba, Zigbee a UPS.
- **Účet a doplňky** – spárování s účtem, balíček a AI kredity, přístup na dálku, dvoufázové ověření, hlasové
  ovládání, vzhled a jazyk.

Aplikace mluví česky nebo anglicky podle prohlížeče.

## Základní parťák a placená AI

- **Zdarma:** odpovídá vestavěný parťák domácího systému. Zvládne jednoduché ovládání („zhasni v kuchyni“),
  ale ne složitější nastavení a úlohy. Všechny stránky aplikace fungují bez placení.
- **Placená AI:** na každý úkol si vybere vhodný model, nastaví automatizace i ovládací panely, čte fotky
  a doklady a pamatuje si, co máš rád. Platí se AI kredity – 1 000 měsíčně v balíčku PRO, nebo jednorázově
  (nepropadají) – na [moje.chytrejdum.cz](https://moje.chytrejdum.cz) v sekci Balíčky.

Kolik kreditů zbývá, vidíš pořád dole v menu.

## Co parťák umí (placená AI)

- **Ovládá dům hned:** „rozsviť v obýváku na 30 %“, „nastav topení na 21“, „zamkni“, „pusť scénu Večer“,
  „zavři žaluzie“ – udělá to rovnou a jde to vrátit v Historii změn.
- **Ví, co se dělo:** „kdy se naposledy otevřely dveře?“, „kdo rozsvítil v garáži?“, „jak bylo v noci v ložnici?“
  – z deníku a historie domácího systému. „Kolik jsme spotřebovali minulý měsíc?“ – z dlouhodobých statistik.
- **Zkontroluje celý systém:** „je všechno v pořádku?“ – aktualizace, nedostupná zařízení, slabé baterie,
  nefunkční integrace, chyby v protokolu, zálohy a místo na disku; k nalezeným potížím nabídne opravu.
- **Automatizace a scény:** vytvoří i upraví („přidej podmínku, že světla jsou 15 minut zhasnutá“), víc situací
  zapíše jako jednu automatizaci s větvením. „Ulož obývák, jak je teď, jako scénu Večer.“
- **Ovládací panely:** úpravu popíšeš slovy a parťák ji udělá přímo v panelu – nevytváří kopii. Umí i ručně
  dělané karty a karty doplňků (button-card, Bubble Card, Mushroom): změní jméno, ikonu, akci nebo vzhled, přidá
  další tlačítko ve stejném stylu. Kartu s vlastním kódem vždy potvrzuješ. Nastaví i **pozadí záložky** – barvu
  nebo obrázek, který pošleš do chatu, a z jedné fotky připraví pozadí, které se samo mění podle denní doby
  a počasí (úpravy téže fotky přímo v domě, bez kreditů).
- **Kamery:** „kdo byl dnes u branky?“ ukáže snímek z události. „Je otevřená brána?“ – vezme si aktuální snímek
  kamery a odpoví podle něj.
- **Doklady a Správce domu:** z fotky nebo PDF vyčte údaje dokladu, smlouvy či revize; „připomeň mi za rok revizi
  kotle“, „přidej na nákupní seznam mléko“, „co máme v zásobách?“.
- **Energie a fotovoltaika:** poradí s připojením střídače (Fronius, GoodWe, SMA, SolaX, Growatt, Huawei,
  Victron, Deye, Solinteg), nastaví spotřebič na přebytek, v levných hodinách podle spotu (OTE) nebo v nízkém
  tarifu (HDO), nastaví panel Energie a spočítá úsporu.
- **Větrání a rekuperace:** výkon, režimy, klapky zón, větrání podle CO₂ nebo vlhkosti.
- **Vrata a brána na jedno relé:** z relé, které střídá otevřít–stop–zavřít, udělá pořádná vrata se stavem.
- **Vlastní zařízení na ESP32:** meteostanice, CO₂, hlídač vody, relé, teploměr, čtečka elektroměru a vodoměru…
  – hotové nastavení v ESPHome, obrázek zapojení a návod (**Přidat zařízení → Vlastní zařízení ESP**).
  Zavlažování: řídicí jednotka ventilů a rozvrh, který počká, když má pršet.
- **Výběr zařízení:** „chci hlídat vodu v kotelně, co koupit?“ – druh zařízení, kolik kusů, kam je dát
  a dnešní ceny v českých obchodech.
- **Virtuální stroje (Proxmox):** „restartuj Frigate“, „zazálohuj domácí systém“, „přidej mu paměť“.
- **Denní hlášení a tipy:** každé ráno sám řekne, co dům potřebuje; o tip na vylepšení si řekneš v návrzích pod
  rozhovorem („Máš pro mě tip?“).
- **Fotky a diktování:** tlačítkem **+** nebo přetažením do rozhovoru přiložíš až 50 fotek najednou – jednotlivě,
  celou složku nebo ZIP (štítek, zapojení, chybová hláška, snímek obrazovky). Ostatní soubory ze složky nebo ZIPu se
  uloží do sdílené složky pro parťáka. Fotky se před odesláním zmenší; každá stojí AI kredity, padesát fotek zhruba
  10 až 25 kreditů podle náročnosti úkolu. Tlačítkem **Mluvit** zprávu nadiktuješ – řeč na text převádí tvůj prohlížeč nebo telefon.
  Tlačítkem s reproduktorem zapneš **čtení nahlas** – parťák říká, co právě dělá, a přečte odpověď. S balíčkem PRO přirozeným hlasem, jinak nejlepším českým hlasem, který tvůj telefon nebo dům má. Průběh i odpověď čte stejný hlas; z průběhu říká jen to poslední. Když začneš psát, mluvit nebo něco potvrdíš, zmlkne; pod čtenou odpovědí je tlačítko **Zastavit čtení**. V aplikaci domácího systému v telefonu (místní adresa) otevře tlačítko mikrofonu hlasové okno aplikace – mluvíš s hlasovou linkou domu.
  Před prvním zapnutím hlasu ti aplikace ukáže, kam data jdou (viz **Hlas a jiná AI – kam jdou data** níže).
  Mikrofon pustí prohlížeč jen na adrese s https; na místní adrese diktuj mikrofonem na klávesnici telefonu.
- **Průběh a navržené odpovědi:** u delší práce vidíš, co parťák právě dělá, a postup zůstane sbalený nad
  odpovědí. Umí i počkat, až něco doběhne (aktualizace, záloha), a pak shrne výsledek. Nad polem pro psaní nabízí
  tlačítka s odpověďmi a s tím, co by se ti k hotové věci mohlo hodit dál – ťuknutím je rovnou odešleš.
- **Celé okno:** v panelu domácího systému běží aplikace bez jeho hlavičky a boční lišty. Zpět se dostaneš
  položkou **Domácí systém** v našem menu.
- **Stop, fronta a kopírování:** rozdělanou práci zastavíš tlačítkem **Stop** v bublině (co už je hotové, zůstane
  a jde vrátit). Když napíšeš další zprávu, než parťák odpoví, počká ve frontě a pošle se sama. Odpověď zkopíruješ
  tlačítkem **Kopírovat** pod ní.
- **Soubory pro parťáka:** návod, ceník, poznámky, PDF nebo fotku přetáhni do rozhovoru (nebo „+“ → Soubor pro
  parťáka). Uloží se do sdílené složky `share/chytrejdum`, kam můžeš kopírovat i ze sítě, a parťák si je přečte, když
  mu o nich napíšeš. Umí text, PDF a obrázky do 25 MB; Word a Excel ulož jako PDF nebo CSV. Soubor zůstává doma, do
  cloudu jde jen obsah toho, který parťák právě čte. Vypneš to v Hesla a soukromí → Co smí parťák → Sdílené soubory.
- **Povely hlasem:** jednoduchý povel („zhasni v kuchyni“) vyřídí domácí systém sám – hned, bez internetu
  a bez kreditů. Aby rozuměl i skloňovaným názvům („zapni lampu“), řekni parťákovi „přidej přezdívky pro hlas“:
  doplní k zařízením a místnostem české tvary a nabídne zařízení, která hlasu zatím vystavená nejsou. Jde vrátit.
- **Odemykání hlasem:** zámky a vrata jde otevřít hlasem jen po tvém povolení, každé zvlášť – **Hesla a soukromí → Co
  smí parťák → Odemykání hlasem**. Na začátku není povolené nic: hlasové zařízení nepozná, kdo mluví (dítě, návštěva,
  někdo za otevřeným oknem). Zamknout a zavřít jde vždycky, alarm hlasem vypnout nejde.
- **Vlastní AI místo kreditů:** doplněk funguje i bez AI kreditů a bez účtu – odpovídá základní parťák, nebo AI,
  kterou sis přidal(a) do domácího systému (Ollama na výkonnějším počítači zdarma a bez internetu; OpenAI, Google
  Gemini, Anthropic nebo OpenRouter s vlastním klíčem). Vybereš ji v **Účet a doplňky → Vlastní AI**. Ovládá zařízení
  vystavená hlasu a odpovídá na otázky; automatizace, panely, fotky a řešení potíží dělá náš parťák s kredity. Neplatí
  pro ni Historie změn, proto neodpovídá, dokud jsou hlasu vystavené zámky nebo vrata, které nemáš povolené otevírat
  hlasem (aplikace je nabídne skrýt).
- **Hlas doma (od 0.9.137):** řekni parťákovi „zapni hlas doma“. Nainstaluje dva oficiální doplňky domácího
  systému – Whisper (rozpozná řeč) a Piper (mluví) –, nastaví je na češtinu a zapojí do hlasové linky. Pak můžeš
  s domem i s parťákem mluvit z aplikace domácího systému v telefonu, z tabletu na zdi nebo z hlasových zařízení;
  funguje to i na místní adrese a zdarma, zvuk dům neopustí (složitější přání jde parťákovi jako text). Stahuje se model řeči (pár minut); na slabším počítači
  trvá rozpoznání věty několik vteřin – parťák nabídne rychlejší model. Vrácení změny obnoví původní nastavení
  a odinstaluje, co přidal.
- **Jméno, rod a povaha:** parťáka si pojmenuješ jako člena rodiny (ona, on, ono) a vybereš povahu.
- **Paměť:** v jednom rozhovoru ví všechno, co jste si napsali; **Nový rozhovor** začneš tlačítkem v hlavičce
  (sám začne i po 6 hodinách bez zprávy a po restartu doplňku). Trvalá paměť jsou krátké poznámky o tom, co máš
  rád – až 40, dokud je nesmažeš („zapamatuj si…“ / „zapomeň…“; vidíš a mažeš je na portálu v Nastavení →
  Paměť parťáka). V cloudu se podrobnosti o krocích parťáka drží 30 dní, celý rozhovor 90 dní od poslední zprávy.

### Ruční režim (PRO)

Když na něco nestačí běžné nástroje – zařízení, které se nastavuje jen ve vlastní webové stránce (rozdělovač
vzduchu, koordinátor Zigbee), nebo doladění vzhledu panelu – parťák požádá o **ruční režim**: prohlížeč, který běží
v doplňku a který parťák ovládá jako člověk. Vstup potvrzuješ jednou tlačítkem v chatu – povolení platí 30 minut
pro celou domácí síť, jde prodloužit a parťák po něm pokračuje sám. Pod rozhovorem vidíš malý živý náhled (kliknutím
se zvětší), zbývající čas a tlačítka **Prodloužit** a **Zastavit**. Prohlížeč se dostane jen na domácí systém a do domácí sítě,
na internet ne. Změny udělané přímo ve stránce zařízení nejdou automaticky vrátit. Do domácího systému se
přihlašuje vlastním místním účtem „Parťák – ruční režim“.

## Co smí parťák a soukromí

- **Co smí parťák:** v **Hesla a soukromí** si pro každou oblast (ovládání zařízení, zámky/alarm/vrata, automatizace,
  panely, zařízení, kamery, nastavení kamerového záznamu, síť, energie, systém, Proxmox, Správce domu) vybereš
  **Smí sám** / **Jen s potvrzením** / **Nesmí**. Hlídá to doplněk sám, parťák to obejít nemůže.
  Od verze 0.9.104 mají **zámky, alarm, vrata a brány** a **nastavení kamerového záznamu** vlastní přepínač s výchozí
  volbou Jen s potvrzením; vrácení změny se řídí oblastí, do které původní změna patří.
  - *Smí sám* = změnu udělá bez ptaní, i riskantní (třeba odemknout nebo otevřít vrata), a zapíše ji do
    Historie změn.
  - Ve výchozím nastavení mají síť, systém, Proxmox, zámky/alarm/vrata a kamerový záznam *Jen s potvrzením*,
    ostatní *Smí sám*.
  - Změnu připojení k internetu, názvu nebo hesla Wi-Fi, návrat ke starší záloze, odebrání integrace a vypnutí
    nebo restart virtuálního stroje potvrzuješ **vždy**.
  - **Vrátit** v Historii změn jdou změny udělané běžnými nástroji, i bez internetu. Automaticky vrátit nejde to, co
    parťák udělá v ručním režimu na cizí stránce, příkazem v konzoli Proxmoxu, ani to, co už proběhlo (odeslaná
    zpráva, otevřená vrata).
- **Potvrzení v rozhovoru:** co čeká na tvůj souhlas, potvrdíš tlačítkem přímo pod odpovědí (nebo v Historii
  změn v části Čeká na tebe). Návrh platí 30 minut.
- **Co jde do cloudu:** tvoje zpráva a to, co parťák k úkolu potřebuje (názvy zařízení, stavy). Fotky v chatu,
  fotky dokladů a aktuální snímek kamery, na který se zeptáš, se v cloudu jen přečtou pro tu odpověď a do
  rozhovoru se neukládají. Odpověď tvoří umělá inteligence Claude od společnosti Anthropic (USA) – dostane, co si
  parťák přečte, podle svých podmínek na tom netrénuje a data maže do 30 dnů, při podezření na zneužití je může držet
  až 2 roky. Soubory dokladů, smlouvy a zásoby jsou uložené jen
  v domě; když se na ně parťáka zeptáš, přečte si jejich údaje (název, obchod, cena, termíny). Mapu domu (místnosti
  a zařízení) dostává s každou zprávou a podle dotazu si přečte i historii, seznam událostí z kamer (čas, co bylo
  rozpoznáno), polohu osob nebo zařízení v síti. Videozáznamy z kamer zůstávají doma; hesla z Trezoru parťák
  nevidí a v nastavení a protokolech je skrýváme. Bez účtu se dům cloudu jen ohlásí (identita, verze, stav).
- **Přístup na dálku (PRO)** jde přes Cloudflare. Spojení je šifrované z telefonu do Cloudflare a z Cloudflare domů,
  Cloudflare ho ale po cestě technicky dešifruje – procházejí přes něj i obrazy z kamer a přihlášení. Kdo to nechce,
  nechá přístup na dálku vypnutý.
- **Lidé u tebe doma:** parťák může podle otázky číst polohu telefonů a osob, události z kamer a jména rozpoznaných
  obličejů. Řekni o tom všem, kdo u tebe žijí. Kamera má zabírat jen tvůj pozemek a rozpoznávání obličejů zapínej jen
  pro lidi, kteří s tím souhlasí (u dítěte rodič).
- Podrobně: [zásady zpracování osobních údajů](https://www.chytrejdum.cz/soukromi/).

## Hlas a jiná AI – kam jdou data

| Co | Kam to jde | Proč |
|---|---|---|
| **Mluvení na parťáka** (mikrofon) | Řeč na text převádí tvůj prohlížeč. Chrome a většina telefonů k tomu posílá zvuk svému výrobci (Google, Apple). K nám zvuk nejde. | Velké modely výrobců rozumí česky rychleji a přesněji než domácí počítač. |
| **Čtení nahlas přirozeným hlasem** (PRO) | Větu k přečtení posílá dům **přímo** službě Google Cloud Text-to-Speech v EU. Náš cloud vydá jen propustku na čtvrt hodiny a dozví se počet přečtených znaků, větu mu znovu neposíláme. Google při tom vidí i internetovou adresu (IP) domácnosti, jméno ani účet ne; text ani zvuk si podle své dokumentace neukládá. Čtení stojí AI kredity, asi 1 kredit za 330 znaků. | Zní přirozeněji než hlasy, které utáhne domácí počítač. |
| **Čtení nahlas bez PRO nebo bez internetu** | Hlas telefonu, nebo převod textu na řeč v domě. | Funguje vždy, zní strojověji. |
| **Hlas doma** („zapni hlas doma“) | Zvuk neodchází – řeč pro Assist zpracuje dům (Whisper a Piper). Jednoduchý povel vyřídí sám, složitější přání jde parťákovi do cloudu jako text. | Pro ty, kdo chtějí všechno doma; hlas je méně přirozený. |
| **Napojení jiné AI** (PRO, konektor MCP) | Tvoje AI se připojí z internetu přes adresu na dálku (tunel Cloudflare). Vidí to, co jí dům vrátí; data pak zpracovává její poskytovatel. Náš cloud v cestě není. | Zapínáš to sám, když chceš dům ovládat z AI, kterou už používáš. |

### Napojení jiné AI (konektor MCP)

**V doplňku zatím není** – adresa na dálku tu vede celá do domácího systému, takže se cizí AI k aplikaci nedostane; konektor funguje na naší řídicí jednotce. Tam platí: jen s balíčkem **PRO** a běžící **adresou na dálku**. V **Účet a doplňky → Napojení jiné AI** si přečti rozpis,
zaškrtni souhlas a zapni konektor. Dostaneš odkaz, který vložíš do své AI jako vlastní konektor (vzdálený server
MCP); přihlášení se nevyplňuje.

- **Co AI smí:** číst stav domu (místnosti, zařízení, historie, automatizace, úkoly, nákupní seznam), ovládat
  zařízení, spouštět a upravovat automatizace a scény, spravovat úkoly a nákup. Každá změna je v Historii změn
  a jde vrátit.
- **Co jen připraví:** mazání a zásahy do zámků, alarmu a vrat. Potvrzuješ je ty v aplikaci (Historie změn →
  Čeká na tebe).
- **Kam se nedostane:** hesla a trezor, kamery a záznamy, doklady a soubory, síť a router, správa systému,
  Proxmox, instalace a aktualizace.
- **Co smí parťák** platí i pro jinou AI – co máš vypnuté, je vypnuté i pro ni.
- **Rizika:** odkaz funguje jako klíč k domu – kdo ho získá, může dům ovládat ve stejném rozsahu. Nikomu ho
  neposílej; když si nejsi jistý, dej **Vyměnit odkaz za nový** nebo konektor vypni. Jiná AI se může splést nebo
  ji může zmást text, který někde přečte. Co jí dům vrátí, zůstává u jejího poskytovatele podle jeho podmínek.

## Přístup na dálku (PRO)

S balíčkem **PRO** (nebo když ti adresu přidělíme ručně) dostane dům adresu `<název>.chytrej-dum.cz`. Název si
vybereš v portálu; tunel běží přímo v doplňku (Cloudflare), na routeru nic neotevíráš.

- Adresa vede do tvého **domácího systému**: přihlásíš se jako doma a aplikaci Chytrej dům najdeš v jeho panelu.
- Přihlašovací stránka je tím vidět z internetu. Tunel se proto spustí až po dvou krocích, které ukáže
  **Účet a doplňky → Přístup na dálku**:
  1. **Domácí systém musí tunelu věřit** – na kliknutí doplníme do `configuration.yaml` oddíl `http`
     (`use_x_forwarded_for` a `trusted_proxies` pro 127.0.0.1) a restartujeme ho. Původní soubor zůstane vedle
     jako `configuration.yaml.chytrejdum-zaloha`. Máš-li už vlastní oddíl `http`, neměníme ho – ukážeme řádky
     k doplnění.
  2. **Každý, kdo se přihlašuje heslem, má dvoufázové ověření** (profil uživatele → Zabezpečení). Dokud ho
     někdo nemá, tunel stojí; když ho někdo vypne, tunel se do pár minut zastaví.
- Bez PRO adresa zůstává tvoje, jen nevede nikam. Dům doma funguje dál.

## První spuštění

1. U doplňku zapni **Zobrazit na postranním panelu** (nebo klikni na **Otevřít webové rozhraní**).
2. V panelu **Chytrej dům → Účet a doplňky** spáruj dům se svým účtem na
   [moje.chytrejdum.cz](https://moje.chytrejdum.cz).
3. Pro plnou funkčnost aktivuj na portálu placenou AI.

Při prvním otevření se aplikace zeptá, **pro koho dům nastavuješ** – pro sebe, nebo někomu jinému jako technik –
a ukáže rozdíl mezi oběma účty. Technik pak rovnou připojí svůj dočasný účet (níže) a osobní věci – jméno a povahu
parťáka a uživatele – nenastavuje; zůstanou na majiteli. Dál si zaškrtneš, které části chceš používat (zařízení, ovládací panely, kamery, síť,
automatizace, správce domu). Ostatní nebudou v hlavním menu; kdykoli je zapneš v **Účet a doplňky → Nastavení →
Co používám**. Vypnutá část jen zmizí z menu – doma dál všechno funguje.

### Dočasný účet technika

Nastavuje ti dům technik? Nemusí čerpat tvoje AI kredity. V **Účet a doplňky → Dočasný účet technika** zvol, na
jak dlouho (2 hodiny až týden), a vytvoř kód. Technik ho zadá ve svém účtu na
[moje.chytrejdum.cz](https://moje.chytrejdum.cz) v části **Dočasné připojení**.

- Parťák pak běží na účet technika: čerpají se jeho kredity a platí jeho balíček. Aplikace to ukazuje v menu
  i na stránce Účet.
- Dům zůstává tvůj. Technik ho ve svém účtu nevidí mezi svými domy a přes účet se do něj nedostane; přístup
  na dálku a adresa zůstávají podle tvého balíčku.
- Skončí to samo po zvolené době. Dřív to ukončíš ty (v aplikaci nebo ve svém účtu na webu) i technik –
  na dálku z webu, kdyby na to u tebe zapomněl.
- Funguje to i u domu, který ještě k žádnému účtu nepatří. Svůj účet připojíš kdykoli potom.
- Po skončení parťák běží zase na tvůj účet. Rozhovory vedené technikem zůstávají u jeho účtu; paměť účtu
  technika se v cizím domě nepoužívá ani nedoplňuje. Jméno parťáka a uživatele si pak nastavíš sám.
- Funguje to v doplňku i na naší řídicí jednotce.

## Co doplněk smí

- číst a měnit nastavení domácího systému (automatizace, místnosti, ovládací panely, zálohy, aktualizace),
- spravovat doplňky, zálohy, aktualizace, počítač a jeho síť přes Supervisor (role admin),
- číst a měnit soubory domácího systému a ostatních doplňků (konfigurace, sdílené soubory, média, zálohy);
  ze souborů s účty čte jen popisné údaje (které zařízení se kdy přihlásilo), nikdy přihlašovací klíče,
- používat USB a sériová zařízení (Zigbee a Thread adaptéry),
- hledat kamery a zařízení v domácí síti; kamery přidá do doplňku Frigate a napojí ho na MQTT broker domu
  (čidla „osoba“).

**Proxmox:** běží-li domácí systém na Proxmoxu, propoj ho v **Systém → Počítač a stroje** (adresa + API token;
jen pro čtení stačí role PVEAuditor). Doplněk pak ukáže vytížení počítače, všechny stroje a kontejnery a jejich
zálohy, nehlásí „zálohy vypnuté“, když zálohuje Proxmox, doporučí kopii mimo počítač a najde Frigate
v kontejneru. S rolemi PVEVMAdmin a PVEDatastoreUser tam stroje zapneš, vypneš, restartuješ, zazálohuješ,
uděláš snapshot nebo změníš procesory a paměť (Historie změn, vrácení). Pro pokročilé je tam i odkaz na terminál
a web Proxmoxu.

**Aktualizace Proxmoxu a kontejnerů (od 0.9.106):** v **Systém → Aktualizace** klikni na **Zapnout aktualizace
z aplikace**, vlož zobrazený příkaz do konzole Proxmoxu a potvrď **Ověřit spojení**. Příkaz nainstaluje malého
pomocníka (jen aktualizace – zjistit a nainstalovat). Pak nainstaluješ aktualizace počítače i každého kontejneru
(Debian, Ubuntu, Alpine) přímo z aplikace, s ukazatelem průběhu; před aktualizací kontejneru se udělá snapshot.
Dům nové aktualizace hlídá dvakrát denně a ohlásí je v Upozorněních. Odinstalace pomocníka: příkaz je tamtéž
pod **Vypnout aktualizace z aplikace**.

Od 0.9.107 navíc: **Restartovat počítač** (když po aktualizaci jádra čeká na restart – celý dům je pár minut mimo
provoz, aplikace předem řekne, které stroje se samy nezapnou), volba **Aktualizovat Proxmox a kontejnery samy
v noci** (výchozí vypnuto; mezi 2. a 5. hodinou, kontejnery se snapshotem, bez restartu počítače) a **hlídání
verzí aplikací v kontejnerech** (Docker, např. Frigate – dům řekne, že vyšla nová verze; neinstaluje ji).
Aktualizace i restart umí na požádání i parťák (restart vždy s potvrzením). Kdo má pomocníka z 0.9.106, spustí
jednou příkaz, který aplikace ukáže – neobsahuje žádný klíč.

**Pomocník jen z domácí sítě (od 0.9.125):** instalační skript i pomocník jsou součástí doplňku. Počítač
s Proxmoxem si je stáhne přímo z něj v domácí síti (doplněk je na 20 minut nabídne, když ukazuje příkaz) a příkaz
nese jejich otisky – co neodpovídá, se nespustí. Z internetu se při tom nestahuje nic a klíč nikam neodchází.
Pomocník pak odpovídá jen adrese tvého domácího systému; když se ta adresa v síti změní, aplikace ukáže příkaz,
kterým mu řekneš novou (doporučujeme dát domácímu systému v routeru pevnou adresu).

**Rekuperace (Luftator) – volitelná část (od 0.9.127):** zapneš ji v **Účet a doplňky → Nastavení → Co používám**.
Nahraješ projekt multizónové regulace od projektanta (tabulka .xlsx) a aplikace z něj vezme klapky a scény.
U každé scény nastaví klapky (LUFTaTOR Control přes MQTT), ty změříš průtok na vyústkách – **hlasem** (aplikace
řekne vyústku, ty řekneš číslo) nebo na velké klávesnici v telefonu – a aplikace spočítá úpravu klapek a případně
výkonu jednotky. Následuje kontrolní měření, dokud není scéna v toleranci. Žádná klapka se nezavře víc než na 85°
(hranici i přípustnou odchylku nastavíš). Hodnoty projektu jde upravit a celý sešit i s naměřenými hodnotami
v předávacím protokolu stáhnout. Výpočet běží v domě, bez parťáka a bez kreditů; projekt je uložený zašifrovaně.
Hlasové rozpoznání potřebuje internet v telefonu, klávesnice ne. Na místní adrese bez https prohlížeč mikrofon
nepustí: aplikace pak vyústky a cílové průtoky jen říká a čísla ťukáš. V Chrome na Androidu jde mikrofon pro
místní adresu povolit (chrome://flags → „Insecure origins treated as secure“) – návod s adresou je přímo v měření. **Výkon jednotky** nastaví aplikace sama, když
v nastavení měření vybereš zařízení, kterým ho aplikace LUFTaTOR dává domácímu systému. Když takové není, jedním
tlačítkem ho předáš parťákovi: ten ho nastaví v aplikaci LUFTaTOR ručním režimem. Při zaregulování ho potvrdíš
jednou a platí, **dokud ho sám neukončíš** (stránka Rekuperace to celou dobu připomíná a má tlačítko Ukončit).
Pojistka pro případ, že na něj zapomeneš: po dvou hodinách, kdy parťák nic nedělá a nikdo neměří, skončí sám
(dobu změníš v Nastavení měření, 15 až 480 minut).
Zápis hotových scén do aplikace LUFTaTOR dělá parťák stejně – stačí mu napsat. Karta **Připojení** ukazuje, jestli
jsou připojené řídicí moduly z projektu (kolik klapek hlásí a jejich adresu, pokud ji domácí systém zná), MQTT,
rekuperační jednotka s adresou z aplikace LUFTaTOR a čidla CO₂ s aktuální hodnotou. Karta je vidět hned po zapnutí části,
ještě před nahráním projektu – tehdy ukáže MQTT s adresou, řídicí moduly, které domácí systém zná, a jednotku.

**Příkazy v konzoli Proxmoxu (od 0.9.126):** *prohlížet* umí parťák sám – nastavení strojů, disky, protokoly,
stav služeb (jen příkazy z pevného seznamu, které nic nemění, bez přístupu k heslům a klíčům). *Jiný příkaz*
(třeba spuštění kontejneru s podrobným výpisem nebo opravu) smí spustit, jen když to povolíš **na Proxmoxu
samotném**: v **Systém → Aktualizace → Příkazy v konzoli Proxmoxu pro parťáka** si necháš ukázat příkaz a vložíš
ho do konzole Proxmoxu. Ani potom nic neproběhne samo: parťák ti pokaždé ukáže přesné znění příkazu s vysvětlením
a čeká na tvoje potvrzení – i když má u Proxmoxu *Smí sám*. Zakážeš to stejnou cestou.

**Potíže na Proxmoxu řeší parťák (od 0.9.124):** když přestanou nahrávat kamery, nenaběhne aplikace nebo selže
záloha, napiš to parťákovi. S novou verzí pomocníka (aplikace ukáže jeden příkaz, bez klíče) umí zjistit, **kde
došlo místo** (počítač, úložiště, každý kontejner), najít **největší složky**, přečíst **protokoly** počítače,
kontejneru i aplikace v něm (např. Frigate) a poslední úlohy Proxmoxu. Napravit to umí **úklidem** (stažené balíčky,
staré protokoly, nepoužívané obrazy aplikací, staré balíčky – nikdy záznamy, data ani zálohy), **zvětšením disku**
kontejneru nebo virtuálního stroje (jen když je na úložišti dost místa; zmenšit zpět nejde) a **restartem aplikace**
v kontejneru. Pomocník pořád není příkazový řádek – umí jen tyhle pevně dané kroky. Ve výchozím nastavení se parťák
na každý zásah zeptá; když mu v **Hesla a soukromí → Co smí parťák** dáš u Proxmoxu *Smí sám*, vyřeší to bez
ptaní (vypnutí stroje, návrat ke snapshotu a restart počítače potvrzuješ vždy).

**Aktualizace domácího systému:** nastavení (samy v noci / jen na kliknutí) je nahoře, seznam je rozdělený na
Systém, Aplikace a Zařízení a po kliknutí na Nainstalovat běží ukazatel průběhu (záloha → instalace → dokončení).

**Síťové disky pro zálohy:** **Systém → Úložiště → Síťový disk (NAS) → Najít síťové disky v domácí síti** vypíše
disky, které se v síti samy hlásí (Bonjour), ukáže jejich sdílené složky a vybranou připojí jedním klikem.

Kamery z jakékoli integrace domácího systému (ONVIF, Reolink, UniFi Protect…) doplněk vidí na stránce Kamery
i bez Frigate. Když Frigate běží jinde než jako doplněk (vlastní kontejner, jiný počítač), zadej jeho adresu na
stránce Kamery (nebo v nastavení doplňku `frigate_url`, třeba `http://192.168.1.50:5000`) – pak jde přes doplněk
nastavovat i záznam a hlídání osob.

Sám od sebe doplněk nastavení systému nemění – jen na tvůj pokyn nebo pokyn parťáka v mezích, které mu nastavíš.

## Nastavení

- **Adresa cloudu** – měň jen na pokyn podpory.
- **Adresa Frigate** a **RTSP adresa Frigate** – jen když Frigate neběží jako doplněk.

Návody: [chytrejdum.cz/napoveda](https://www.chytrejdum.cz/napoveda/) · Podpora: info@chytrejdum.cz

---

## English

### What it is

Your smart home buddy. Tell it in plain words what you want – for example
"dim the hallway lights at night when the door opens" – and it sets it up in your home system: automations,
rooms, dashboards, cameras, Zigbee and add-ons. No YAML or entity names needed.

You also get an app in the sidebar that shows the whole home on a few clear pages – and changes are recorded in
Change history, where they can be undone.

The buddy is an artificial intelligence, not a person, and can make mistakes – check anything important.

### What's in the Chytrej dům panel

- **Buddy** (the first item, under its name) – the chat, home status, what's coming up and daily tips.
- **Devices** – rooms as tiles, step-by-step adding (Zigbee, Wi-Fi, Matter, ESP), bulk moves, the **Battery
  watch**, the **Disconnected devices watch** and **Clean-up** (what no longer lives in the home).
- **Cameras** – finding cameras on the network, strong passwords instead of defaults, recording and detection
  of people, cars and animals in Frigate, zones and masks drawn with the mouse, face recognition.
- **Automations** – a list explaining what each one does, a wizard, and edits in plain words via the buddy.
- **Dashboards** – a new dashboard with the buddy, who has which default, and the **central wall tablet**
  (Fully Kiosk): what it shows, brightness, screen-off, wake on motion, volume.
- **House manager** – **Documents** and **Contracts and inspections**: take a photo of a receipt, contract or
  inspection report, the buddy reads the price, date and warranty and the **Watcher** reminds you in time.
  **Shopping and pantry**: items from shop receipts go into the pantry and what runs low goes on the shopping
  list. **Bin collection**: the next collections day by day with a reminder the evening before. Filters and fees.
- **Users** – **People in the household** (admin or user, phone with location and notifications, default
  dashboard, a photo also used for face recognition) and **accounts for devices** (tablet, phone, car – where and
  when they are used). Only an **administrator** of the home system can open the Chytrej dům app itself; the
  add-on verifies this on its own (since 0.9.105), so a regular user or a device account cannot open it, not even
  on an older Supervisor.
- **Alerts** – how and where to notify (home problems, cameras, internet outage) and a history of recent alerts
  with a block button.
- **Change history** – one line per change, coloured by who made it (buddy, you, system), with a filter on top
  and labels on updates and restarts; **Revert** or **Restore from backup**.
- **Passwords and privacy** – the encrypted **Password vault** (cameras, devices, router, accounts; the key stays
  at home), the **Where your data goes** overview and the **What the buddy may do** sliders.
- **Network** – the network manager for a MikroTik router (Wi-Fi, devices on the network, recommended firewall;
  changes can be undone) and a setup guide for routers of other brands.
- **System** – the computer and virtual machines, updates, backups with encryption and restore, external storage
  (USB, NAS, Google Drive, OneDrive), maintenance, Zigbee and UPS.
- **Account and add-ons** – linking to your account, plan and AI credits, remote access, two-factor
  verification, voice control, appearance and language.

The app follows your browser language (Czech or English).

### Basic buddy and paid AI

- **Free:** the built-in buddy of your home system answers. It handles simple control ("turn off the kitchen
  lights"), but not more complex setup and tasks. All pages of the app work without paying.
- **Paid AI:** picks the right model for each task, sets up automations and dashboards, reads photos and
  documents and remembers what you like. It's paid with AI credits – 1,000 a month with the PRO plan, or one-off
  credits that don't expire – at [moje.chytrejdum.cz](https://moje.chytrejdum.cz) under Plans.

The credits you have left are always shown at the bottom of the menu.

### What the buddy can do (paid AI)

- **Controls the home right away:** "turn the living room lights on at 30 %", "set the heating to 21", "lock up",
  "run the Evening scene", "close the blinds" – done at once and revertible in Change history.
- **Knows what happened:** "when did the door last open?", "who turned the garage light on?", "how warm was the
  bedroom at night?" – from the home system's logbook and history. "How much did we use last month?" – from
  long-term statistics.
- **Checks the whole system:** "is everything OK?" – updates, unavailable devices, low batteries, failing
  integrations, errors in the log, backups and disk space; it offers to fix what it finds.
- **Automations and scenes:** creates and edits them ("add a condition that the lights have been off for 15
  minutes"), writes several situations as one branching automation. "Save the living room as it is now as scene
  Evening."
- **Dashboards:** describe a change in words and the buddy makes it in place – no copies. It also edits
  hand-made and add-on cards (button-card, Bubble Card, Mushroom): name, icon, action or look, and adds another
  button in the same style. A card with its own code always needs your OK.
- **Cameras:** "who was at the gate today?" shows the event snapshot. "Is the gate open?" – it takes the current
  camera picture and answers from it.
- **Documents and House manager:** reads a receipt, contract or inspection report from a photo or PDF; "remind me
  of the boiler inspection in a year", "add milk to the shopping list", "what do we have in the pantry?".
- **Energy and photovoltaics:** helps connect the inverter (Fronius, GoodWe, SMA, SolaX, Growatt, Huawei,
  Victron, Deye, Solinteg), runs appliances on solar surplus, in cheap spot-price hours or in the low tariff,
  sets up the Energy panel and calculates savings.
- **Ventilation and recuperation:** power, modes, zone dampers, ventilation by CO₂ or humidity.
- **Garage door or gate on one relay:** turns a relay that cycles open–stop–close into a proper cover with a state.
- **DIY ESP32 devices:** weather station, CO₂, water leak, relay, thermometer, electricity and water meter
  reader… – ready ESPHome configuration, a wiring picture and a guide (**Add device → DIY ESP devices**).
  Garden watering: a valve controller and a schedule that waits when rain is expected.
- **Choosing devices:** "I want to watch for water in the boiler room, what should I buy?" – the kind of device,
  how many, where to put them and today's prices in Czech shops.
- **Virtual machines (Proxmox):** "restart Frigate", "back up the home system", "give it more memory".
- **Daily report and tips:** every morning it tells you on its own what the home needs; once a day it suggests an
  improvement based on your devices (the **Do it** button).
- **Photos and dictation:** with the **+** button or by dragging into the chat you attach up to 50 photos at once –
  one by one, a whole folder or a ZIP (a label, wiring, an error message, a screenshot). Other files from the folder or
  ZIP go to the buddy's shared folder. Photos are shrunk before sending; each costs AI credits, fifty photos roughly
  10 to 25 credits depending on the task. The **Speak** button dictates a message – your browser or phone turns speech into text.
  The speaker button turns on **reading aloud** – the buddy says what it is doing and reads the reply. With PRO in a natural voice, otherwise with the best voice your phone or home has. Progress and the reply use the same voice; of the progress it only says the latest line. It goes quiet when you start typing, speaking or confirm something; a **Stop reading** button sits under the reply being read. In the home system's phone app (local address) the microphone button opens the app's own voice window – you talk to the home's voice pipeline.
  Before you turn voice on for the first time the app shows where the data goes (see **Voice and another AI – where the data goes** below).
  The browser only allows the microphone on an https address; on a local address dictate with the microphone on
  your phone keyboard.
- **Your own AI instead of credits:** the add-on works without AI credits and without an account – the basic buddy
  answers, or an AI you added to the home system (Ollama on a stronger computer, free and offline; OpenAI, Google Gemini,
  Anthropic or OpenRouter with your own key). Pick it in **Account and add-ons → Your own AI**. It controls devices
  exposed to voice and answers questions; automations, dashboards, photos and troubleshooting stay with our buddy and
  credits. Change history does not cover it, so it does not answer while locks or gates you have not allowed to be opened
  by voice are exposed to it (the app offers to hide them).
- **Unlocking by voice:** locks and gates open by voice only after you allow it, one by one – **Passwords and privacy →
  What the buddy may do → Unlocking by voice**. Nothing is allowed at first: a voice device cannot tell who is speaking.
  Locking and closing always works; the alarm cannot be switched off by voice.
- **Speech at home (since 0.9.137):** tell the buddy “turn on speech at home”. It installs two official add-ons of
  the home system – Whisper (speech-to-text) and Piper (text-to-speech) –, sets them to your language and puts them
  into the voice pipeline. Then you can talk to the home and to the buddy from the home system's phone app, a wall
  tablet or voice devices; it works on a local address too and is free, the audio never leaves the home (a more
  complex wish goes to the buddy as text). A speech model is downloaded
  (a few minutes); on a weak machine recognising a sentence takes several seconds – the buddy offers a faster model.
  Reverting restores the previous settings and uninstalls what it added.
- **Name, gender and character:** name the buddy like a family member (she, he, it) and pick its character.
- **Memory:** within one conversation it knows everything you wrote; start a **New conversation** with the button
  in the header (one also starts after 6 hours without a message and after an add-on restart). Long-term memory
  is short notes about what you like – up to 40, until you delete them ("remember…" / "forget…"; see and delete
  them in the portal under Settings → Buddy memory). In the cloud the details of the buddy's steps are kept for
  30 days, a whole conversation for 90 days after the last message.

#### Manual mode (PRO)

When the normal tools cannot reach something – a device configured only in its own web page (an air distribution
box, a Zigbee coordinator) or fine-tuning how a dashboard looks – the buddy asks for **manual mode**: a browser
running inside the add-on that it drives like a person. You always confirm it with the button in the chat (valid
for 30 minutes), a live preview with a **Stop** button is shown under the conversation. The browser reaches only
the home system and the home network, never the internet. Changes made in a device's own page cannot be undone
automatically. It signs in to the home system with its own local account “Parťák – ruční režim”.

### What the buddy may do, and privacy

- **What the buddy may do:** in **Passwords and privacy** you choose per area (device control, locks/alarm/gates,
  automations, dashboards, devices, cameras, camera recording, network, energy, system, Proxmox, House manager) **On its own** / **Only with my
  OK** / **Not allowed**. The add-on enforces it – the buddy can't get around it.
  - *On its own* = it makes the change without asking, even a risky one (such as unlocking or opening a garage
    door), and records it in Change history.
  - By default network, system, Proxmox, locks/alarm/gates and camera recording are *Only with my OK*, the rest
    *On its own*.
  - Changing the internet connection, a Wi-Fi name or password, going back to an older backup, removing an
    integration and stopping or restarting a virtual machine **always** need your OK.
  - Changes made with the standard tools can be **undone** in Change history, even offline. What cannot be undone
    automatically: manual mode on another device's page, Proxmox console commands and things that already happened
    (a sent message, an opened gate).
- **Confirm in the chat:** whatever waits for your OK is confirmed with a button right under the reply (or in
  Change history under Waiting for you). A proposal is valid for 30 minutes.
- **What goes to the cloud:** your message and what the buddy needs for the task (device names, states). Photos
  in the chat, photos of documents and the current camera picture you ask about are only read in the cloud for
  that answer and are not kept in the conversation. The replies come from the Claude AI by Anthropic (USA) – it receives
  whatever the buddy reads, does not train on it under its terms and deletes it within 30 days; suspected abuse may be
  kept for up to 2 years. The files of documents, contracts and the pantry are stored at home
  only; when you ask the buddy about them it reads their data (title, shop, price, dates). It gets the home map (rooms
  and devices) with every message and, depending on the question, also reads history, the list of camera events (time,
  what was recognised), the location of people or devices on the network. Camera video recordings stay at home; the
  buddy does not see Vault passwords and we mask passwords in settings and logs. Without an account the home only
  announces itself to the cloud (identity, version, status).
- **Remote access (PRO)** runs through Cloudflare. The connection is encrypted from your phone to Cloudflare and from
  Cloudflare to your home, but Cloudflare technically decrypts it on the way – including camera images and sign-in. If
  you don't want that, leave remote access off.
- **People in your home:** depending on your question, the buddy can read the location of phones and people, camera
  events and the names of recognised faces. Tell everyone who lives with you. A camera should only cover your own
  property; turn on face recognition only for people who agree to it (for a child, the parent).
- Details: [privacy policy](https://www.chytrejdum.cz/en/privacy/).

### Voice and another AI – where the data goes

| What | Where it goes | Why |
|---|---|---|
| **Talking to the buddy** (microphone) | Your browser turns speech into text. Chrome and most phones send the audio to their maker (Google, Apple). No audio comes to us. | The makers' large models understand speech faster and more accurately than a home computer. |
| **Reading aloud in a natural voice** (PRO) | Your home sends the sentence **directly** to Google Cloud Text-to-Speech in the EU. Our cloud only issues a temporary pass (valid for a quarter of an hour) and learns the number of characters read; the sentence is not sent to it again. Google also sees the home's internet (IP) address, but not your name or account; according to its documentation it does not store the text or the audio. Reading costs AI credits, about 1 credit per 330 characters. | Sounds more natural than the voices a home computer can run. |
| **Reading aloud without PRO or internet** | The phone's own voice, or text-to-speech at home. | Always works, sounds more robotic. |
| **Voice at home** ("zapni hlas doma") | The audio stays – speech for Assist is processed at home (Whisper and Piper). The home handles simple commands itself; a more complex wish goes to the buddy in the cloud as text. | For those who want everything at home; the voice is less natural. |
| **Connecting another AI** (PRO, MCP connector) | Your AI connects from the internet through the remote address (a Cloudflare tunnel). It sees what the home returns to it; its provider then processes that data. Our cloud is not in the path. | You turn it on yourself when you want to control the home from an AI you already use. |

#### Connecting another AI (MCP connector)

**Not in the add-on yet** – here the remote address leads entirely to the home system, so another AI cannot reach the app; the connector works on our control unit. There: only with **PRO** and a running **remote address**. In **Account and add-ons → Connect another AI** read the
breakdown, tick the consent and turn the connector on. You get a link to paste into your AI as a custom connector
(remote MCP server); leave sign-in empty.

- **What the AI may do:** read the state of the home (rooms, devices, history, automations, tasks, shopping
  list), control devices, run and edit automations and scenes, manage tasks and shopping. Every change is in
  Change history and can be reverted.
- **What it only prepares:** deleting, and anything touching locks, the alarm and gates. You confirm those in the
  app (Change history → Waiting for you).
- **What it cannot reach:** passwords and the vault, cameras and recordings, documents and files, the network and
  router, system administration, Proxmox, installs and updates.
- **What the buddy may do** applies to another AI too – what you turned off is off for it as well.
- **Risks:** the link works like a key to the home – whoever gets it can control the home to the same extent. Do
  not send it to anyone; if unsure, use **Replace the link with a new one** or turn the connector off. Another AI
  can make mistakes or be misled by text it reads somewhere. What the home returns to it stays with its provider
  under that provider's terms.

### Remote access (PRO)

With **PRO** (or when we assign an address to you by hand) the home gets the address `<name>.chytrej-dum.cz`.
You pick the name in the portal; the tunnel runs inside the add-on (Cloudflare), nothing is opened on the router.

- The address leads to your **home system**: you sign in as at home and find the Chytrej dům app in its panel.
- The sign-in page thus becomes visible from the internet, so the tunnel starts only after two steps shown in
  **Account and add-ons → Remote access**:
  1. **The home system must trust the tunnel** – on a click we add an `http` section to `configuration.yaml`
     (`use_x_forwarded_for` and `trusted_proxies` for 127.0.0.1) and restart it. The original file stays next to it
     as `configuration.yaml.chytrejdum-zaloha`. If you already have an `http` section we do not change it – we show
     the lines to add.
  2. **Everyone who signs in with a password has two-factor authentication** (user profile → Security). Until
     then the tunnel stays off; if someone turns it off, the tunnel stops within minutes.
- Without PRO the address stays yours but leads nowhere. The home keeps working locally.
- Connecting another AI (the MCP connector) is not available in the add-on yet.

### First start

1. Turn on **Show in sidebar** for the add-on (or click **Open web UI**).
2. In **Chytrej dům → Account and add-ons**, link your home to your account at
   [moje.chytrejdum.cz](https://moje.chytrejdum.cz).
3. For full functionality, activate paid AI in the portal.

On the first start you tick the parts you want to use (devices, dashboards, cameras, network, automations, house
manager). The rest stays out of the main menu; turn it on any time in **Account and add-ons → Settings → What I
use**. A part you turn off only leaves the menu – everything at home keeps working.

#### Temporary technician account

Is a technician setting up your home? They don't have to use your AI credits. In **Account and add-ons →
Temporary technician account**, choose the duration (2 hours up to a week) and create a code. The technician
enters it in their account at [moje.chytrejdum.cz](https://moje.chytrejdum.cz) under **Temporary connection**.

- The buddy then runs on the technician's account: their credits are used and their plan applies. The app shows
  this in the menu and on the Account page.
- The home stays yours. The technician does not see it among their homes and gets no access to it through the
  account; remote access and your address follow your own plan.
- It ends on its own after the chosen time. You can end it earlier (in the app or in your account on the web),
  and so can the technician – remotely from the web, in case they forgot while at your place.
- It also works for a home that does not belong to any account yet. You can link your own account any time later.
- Afterwards the buddy runs on your account again. Conversations led by the technician stay with their account;
  the technician's account memory is neither used nor extended in someone else's home. You then set the buddy's
  name and the users yourself.
- It works in the add-on and on our control unit. On first open the app asks **who you are setting the home up
  for** – yourself, or someone else as a technician – and shows the difference between the two accounts.

### What the add-on can access

- read and change your home system's configuration (automations, rooms, dashboards, backups, updates),
- manage add-ons, backups, updates, the host and its network through the Supervisor (admin role),
- read and change files of the home system and other add-ons (configuration, share, media, backups); from the
  account files it reads only descriptive data (which device signed in and when), never sign-in keys,
- use USB and serial devices (Zigbee and Thread adapters),
- discover cameras and devices on your home network; it adds cameras to the Frigate add-on and connects it to
  the home MQTT broker ("person" sensors).

**Proxmox:** if your home system runs on Proxmox, link it in **System → Computer and machines** (address + API
token; the PVEAuditor role is enough for read-only). The add-on then shows the host load, all machines and
containers and their backups, stops reporting "backups off" when Proxmox backs up, recommends a copy off the
machine and finds Frigate in a container. With the PVEVMAdmin and PVEDatastoreUser roles you can start, stop,
restart and back up machines, take snapshots or change CPUs and memory there (Change history, revert). For
advanced users there is also a link to the Proxmox terminal and web.

**Proxmox and container updates (since 0.9.106):** in **System → Updates** click **Turn on updates from the
app**, paste the shown command into the Proxmox console and confirm with **Check the connection**. The command
installs a small helper (updates only – check and install). After that you install updates of the computer and
of every container (Debian, Ubuntu, Alpine) right from the app, with a progress bar; a snapshot is taken before
a container is updated. The house checks for new updates twice a day and reports them in Alerts. To uninstall
the helper use the command shown under **Turn off updates from the app**.

Since 0.9.107 also: **Restart the computer** (when it waits for a restart after a kernel update – the whole home
is down for a few minutes; the app tells you beforehand which machines will not start by themselves), the option
**Update Proxmox and containers automatically at night** (off by default; between 2 and 5 a.m., containers with
a snapshot, never a restart of the computer) and **watching versions of apps in containers** (Docker, e.g.
Frigate – the house tells you a new version is out; it does not install it). Your buddy can install updates and
restart on request too (a restart is always confirmed). If you have the helper from 0.9.106, run once the
command the app shows – it contains no key.

**The helper only from your home network (since 0.9.125):** the install script and the helper are part of the
add-on. The Proxmox computer downloads them straight from it on your home network (the add-on offers them for 20
minutes while it shows the command) and the command carries their fingerprints – anything that does not match is
not run. Nothing is downloaded from the internet and the key goes nowhere. The helper then answers only to the
address of your home system; if that address changes, the app shows a command that tells it the new one (we
recommend a fixed address for the home system in your router).

**Ventilation (Luftator) – an optional part (since 0.9.127):** turn it on in **Account and add-ons → Settings →
What I use**. Upload the designer's multi-zone control design (.xlsx) and the app takes the dampers and scenes
from it. For each scene it sets the dampers (LUFTaTOR Control over MQTT), you measure the airflow at the outlets –
**by voice** (the app says the outlet, you say the number) or on a big keypad on the phone – and the app works
out the adjustment of the dampers and, if needed, of the unit power. A check measurement follows until the scene
is within tolerance. No damper closes past 85° (the limit and the allowed deviation are settings). The design
values can be edited and the whole workbook downloaded with the measured values in the handover protocol. The
computation runs at home, without the buddy and without credits; the design is stored encrypted. Voice
recognition needs internet on the phone, the keypad does not. On a local address without https the browser
blocks the microphone: the app then only says the outlets and targets and you type the numbers. Chrome on Android
can allow the microphone for a local address (chrome://flags → “Insecure origins treated as secure”) – the
measuring page shows how, with the address. The app sets the **unit power** by itself when you
pick, in the measuring settings, the device through which the LUFTaTOR app gives it to the home system. If there
is none, one button hands it to your buddy, who sets it in the LUFTaTOR app in manual mode. During balancing you
confirm it once and it lasts **until you end it yourself** (the Ventilation page keeps reminding you and has an
End button). As a safeguard it ends by itself after two hours with no buddy activity and no measuring (change the time in the measuring settings, 15 to 480 minutes). Writing the finished scenes into the LUFTaTOR app is done by your buddy the same way – just ask.
The **Connections** card shows whether the controllers from the design are connected (how many dampers they
report and their address, if the home system knows it), MQTT, the ventilation unit with the address from the
LUFTaTOR app and the CO₂ sensors with their current value. The card is there as soon as the part is turned
on, before a design is uploaded – then it shows MQTT with its address, the controllers the home system knows and
the unit.

**Commands in the Proxmox shell (since 0.9.126):** your buddy can *look* by itself – machine settings, disks, logs,
service state (only commands from a fixed list that change nothing, with no access to passwords and keys).
*Another command* (such as starting a container with a detailed output, or a repair) may run only if you allow
it **on Proxmox itself**: in **System → Updates → Proxmox shell commands for your buddy** have the command shown
and paste it into the Proxmox shell. Even then nothing runs by itself: every time your buddy shows you the exact
command with an explanation and waits for your OK – even if Proxmox is set to *On its own*. You turn it off the
same way.

**Your buddy fixes trouble on Proxmox (since 0.9.124):** when cameras stop recording, an app does not start or a
backup fails, tell your buddy. With the new version of the helper (the app shows one command, no key) it can find
**where space ran out** (the computer, storages, every container), find the **biggest folders**, read the **logs**
of the computer, a container and an app in it (e.g. Frigate) and the latest Proxmox tasks. It can fix things by
**cleaning up** (downloaded packages, old logs, unused app images, old packages – never recordings, data or
backups), **growing the disk** of a container or a virtual machine (only when the storage has enough room; it
cannot be shrunk back) and **restarting an app** in a container. The helper is still not a command line – it only
knows these fixed steps. By default your buddy asks before every fix; if you set Proxmox to *On its own* in
**Passwords and privacy → What your buddy may do**, it fixes things without asking (stopping a machine, going back
to a snapshot and restarting the computer are always confirmed).

**Home system updates:** the setting (nightly / only on my click) is at the top, the list is split into System,
Apps and Devices, and after clicking Install a progress bar runs (backup → install → finishing).

**Network disks for backups:** **System → Storage → Network disk (NAS) → Find network disks in the home
network** lists disks that announce themselves (Bonjour), shows their shared folders and connects the chosen
one with one click.

Cameras from any integration of the home system (ONVIF, Reolink, UniFi Protect…) show up on the Cameras page even
without Frigate. When Frigate runs somewhere else than as an add-on (own container, another machine), enter its
address on the Cameras page (or in the add-on settings, `frigate_url`, e.g. `http://192.168.1.50:5000`) –
recording and person detection can then be set up through the add-on too.

The add-on never changes your system on its own – only when you or the buddy ask, within the limits you set.

### Options

- **Cloud address** – change only when support tells you to.
- **Frigate address** and **Frigate RTSP address** – only when Frigate doesn't run as an add-on.

Guides: [chytrejdum.cz/en/help](https://www.chytrejdum.cz/en/help/) · Support: info@chytrejdum.cz
