# Chytrej dům

**Česky** · [English below](#english)

**AI osobní parťák do Home Assistantu.** Jednoduchá správa a ovládání chytré domácnosti s důrazem na soukromí dat a vlastní kontrolu. Přehledné a užitečné funkce pro celou domácnost na jednom místě.

Napíšeš mu obyčejnou češtinou, co chceš, třeba „rozsviť v noci tlumeně chodbu, když se otevřou dveře“, a on to
v domácím systému nastaví. Pohlídá zálohy, baterie a aktualizace, najde, proč něco nejde, a pomůže ti s čímkoli kolem
domu. Nemusíš znát YAML ani názvy entit.

U každé oblasti si určíš, jestli to smí udělat sám, jestli se má nejdřív zeptat, nebo jestli na ni nemá sahat. A co
změnil, najdeš v Historii změn.

Parťák je umělá inteligence, ne člověk, a může se splést. Důležité informace si ověř.

**Co tu najdeš:** [Začínáme](#začínáme) · [Co mu napsat](#co-mu-napsat) · [S čím ti pomůže](#s-čím-ti-pomůže) ·
[Kolik mu toho dovolíš](#kolik-mu-toho-dovolíš) · [Kde co je](#kde-co-je) · [Zdarma, kredity a PRO](#zdarma-kredity-a-pro) ·
[Hlas](#hlas) · [Co odchází z domu](#co-odchází-z-domu) · [Přístup na dálku](#přístup-na-dálku) ·
[Proxmox](#proxmox) · [Pro pokročilé](#pro-pokročilé) · [Co doplněk smí](#co-doplněk-smí) · [Když něco nejde](#když-něco-nejde)

## Začínáme

Potřebuješ Home Assistant OS (nebo starší instalaci Supervised s aplikacemi) a účet správce.

1. U doplňku zapni **Zobrazit v postranním panelu** a otevři **Chytrej dům**.
2. Řekni aplikaci, pro koho dům nastavuješ: pro sebe, nebo jako technik pro někoho jiného.
3. Zaškrtni části, které chceš používat (zařízení, panely, kamery, síť, automatizace, správce domu). Ostatní v menu
   nebudou, ale kdykoli je přidáš v **Účet a doplňky → Nastavení → Co používám**.
4. Pojmenuj si parťáka a vyber mu povahu.
5. V **Účet a doplňky** připoj dům ke svému účtu na [moje.chytrejdum.cz](https://moje.chytrejdum.cz). Klikneš na
   **Připojit k účtu**, přihlásíš se e-mailem a potvrdíš, žádný kód neopisuješ. Bez účtu všechny stránky fungují taky, jen odpovídá základní parťák.
6. Napiš parťákovi první větu. Třeba: „Projdi mi dům a řekni, co je potřeba.“

Tvoje zařízení, automatizace a panely uvidíš hned. Nastavení doplněk mění, jen když o to požádáš.

### Nastavuje ti dům technik?

Nemusí při tom čerpat tvoje kredity. V **Účet a doplňky → Dočasný účet technika** zvol, na jak dlouho (2 hodiny až týden),
a vytvoř mu kód. Technik ho zadá ve svém účtu na moje.chytrejdum.cz v části **Dočasné připojení**.

- Parťák pak běží na jeho účet: čerpají se jeho kredity a platí jeho balíček. Vidíš to v menu i na stránce Účet.
- Dům zůstává tvůj. Technik ho mezi svými domy nevidí a přes účet se do něj nedostane. Přístup na dálku se řídí tvým
  balíčkem.
- Skončí to samo po zvolené době. Dřív to můžeš ukončit ty i technik, on i na dálku z webu.
- Jméno parťáka a uživatele si pak nastavíš po svém. Rozhovory, které vedl technik, zůstanou u jeho účtu a jeho paměť se
  v tvém domě nepoužije. Zápisky o tom, co v domě řešil, zůstanou v domě a uvidíš je; on tvoje nevidí.

Funguje to i u domu, který ještě k žádnému účtu nepatří.

**Až technik skončí,** otevři **Účet a doplňky → Převzít dům po technikovi**. Zadáš heslo, které máš od něj, a zvolíš si vlastní. Všechna
zařízení přihlášená pod starým se odhlásí. Pokud ještě dolaďuje, nech ho připojeného a na stejné stránce mu vytvoř vlastní přihlášení na
1 den až měsíc: funguje jen u tebe doma a samo skončí.

### Návštěva a hosté v apartmánu

V **Uživatelé → Pozvat návštěvu** vybereš jméno, dobu a pár věcí, třeba světla v obýváku a topení v pokoji. Host naskenuje QR kód a uvidí jen
tahle tlačítka. Nic neinstaluje a nepřihlašuje se.

- Funguje to jen na místní síti, nejdéle měsíc. Pozvánku zrušíš kdykoli.
- **Pobyt od příjezdu do odjezdu:** zvol **od příjezdu do odjezdu** a zadej datum a čas. Kód můžeš poslat nebo vytisknout i půl roku dopředu,
  začne fungovat až s příjezdem. Dej domu v routeru pevnou adresu, jinak kód po její změně přestane platit.
- **Vybrat totéž co minule** předvyplní stejná tlačítka i hodiny pro dalšího hosta.
- Stránka je česky nebo anglicky podle telefonu hosta.
- Zámky, vrata a brány povolíš po jednom a jen v hodinách, které určíš. Při každém otevření ti přijde zpráva do telefonu.
- Kamery a alarm povolit nejde. Co návštěva udělala, je v Historii změn.
- Ze samostatné Wi-Fi pro hosty stránka funguje, jen když máš router MikroTik připojený v aplikaci a při vytváření pozvánky to povolíš.

## Co mu napsat

| Když chceš… | Napiš třeba |
|---|---|
| ovládat dům | „Rozsviť v obýváku na 30 %.“ · „Nastav topení na 21.“ · „Pusť scénu Večer.“ |
| vědět, co se dělo | „Kdy se naposledy otevřely dveře?“ · „Kdo rozsvítil v garáži?“ · „Kolik jsme spotřebovali minulý měsíc?“ |
| něco zautomatizovat | „Když všichni odejdou, zhasni a stáhni topení.“ · „Přidej tam podmínku, že je tma.“ |
| panel na míru | „Udělej panel na tablet do předsíně.“ · „Přidej sem ještě tlačítko na vrata, stejné jako ostatní.“ |
| najít závadu | „Je všechno v pořádku?“ · „Proč nefunguje čidlo v koupelně?“ |
| zkontrolovat, co je venku | „Kdo byl dnes u branky?“ · „Je otevřená brána?“ |
| nezapomenout | „Připomeň mi za rok revizi kotle.“ · „Přidej na nákup mléko.“ |
| poradit s nákupem | „Chci hlídat vodu v kotelně, co koupit?“ |
| něco hlídat delší dobu | „Sleduj 14 dní spotřebu a dej vědět, když začne růst.“ · „Hlídej, jestli se koupelna stihne vyvětrat.“ |
| nápad | „Máš pro mě tip?“ |

Můžeš mu poslat i **fotky** (tlačítkem **+** nebo přetažením, až 50 najednou, i celou složku nebo ZIP): štítek zařízení,
zapojení, chybovou hlášku. A **soubory** jako návod, ceník nebo PDF do 25 MB; uloží se doma do složky `share/chytrejdum`
a parťák si je přečte, když o nich napíšeš. Word a Excel ulož předtím jako PDF nebo CSV.

U delší práce vidíš, co zrovna dělá. Zastavíš ho tlačítkem **Stop** a co už je hotové, zůstane. Další zprávu můžeš napsat hned,
počká ve frontě. Nemusíš u toho sedět: když odpověď nikdo nevidí, přijde jako oznámení na telefon toho, kdo se ptal, a klepnutím se
vrátíš do domu. Vypnout to jde v **Upozornění → Zprávy od parťáka**.

**Heslo nikdy nepiš do zprávy.** Když ho parťák potřebuje (kamera, integrace, stránka zařízení), ukáže v rozhovoru kartu **Bezpečné zadání
hesla**. Co do ní napíšeš, jde rovnou do domu a použije se jen k tomu, co je na kartě. Parťák ani cloud ho neuvidí.

Navrženou odpověď vložíš do pole kliknutím, na počítači i šipkou doprava, a před odesláním k ní můžeš něco dopsat.

**Dlouhodobé sledování.** Parťák navrhne, co, jak často a do kdy bude hlídat, a na kartě uvidíš odhad kreditů. Začne až po potvrzení. Čísla
počítá dům sám, jedna kontrola stojí obvykle asi desetinu kreditu. Ozve se, když má co říct, a na konci to shrne. Bez kreditů kontrola
neproběhne a přijde jen krátké upozornění. Úkoly upravíš, pozastavíš a smažeš na stránce **Sledování**.

## S čím ti pomůže

- **Automatizace a scény.** Vytvoří je z tvé věty, upraví a vysvětlí i ty staré. Víc situací zapíše do jedné automatizace, ať
  v tom máš pořádek. „Ulož obývák, jak je teď, jako scénu Večer.“
- **Ovládací panely.** Úpravu popíšeš slovy a udělá ji přímo v panelu. Poradí si i s ručně dělanými kartami a kartami doplňků
  (button-card, Bubble Card, Mushroom). Nastaví pozadí z tvé fotky, které se umí měnit podle denní doby a počasí.
- **Zařízení.** Provede tě přidáním krok za krokem (Zigbee, Wi-Fi, Matter, ESP), pojmenuje je a zařadí do místností. Hlídá
  baterie a odpojená zařízení a najde ta, která už v domě nežijí.
- **Kamery.** Najde je v síti, nahradí výchozí hesla silnými, nastaví záznam a rozpoznávání osob, aut a zvířat, zóny i obličeje.
- **Když něco nejde.** Projde aktualizace, nedostupná zařízení, baterie, integrace, chyby v protokolu, zálohy i místo na disku.
  Řekne ti, kde je potíž, a nabídne opravu.
- **Zálohy a aktualizace.** V aplikaci pár kliknutími zapneš noční zálohy, šifrování a kopii mimo počítač (USB, síťový disk, osobní
  OneDrive; Google Drive zatím jen pro pokročilé). Parťák pohlídá, že zálohy běží. Aktualizace domácího systému a doplňků nainstaluješ
  jedním kliknutím, záloha se udělá předem. Samy v noci se můžou instalovat jen aktualizace Proxmoxu a kontejnerů, když to zapneš.
- **Starosti kolem domu.** Z fotky účtenky, smlouvy nebo revize vyčte cenu, datum a záruku a termín ti připomene. Položky
  z nákupu přičte do zásob a co dochází, dá na nákupní seznam. Večer před svozem připomene popelnice.
- **Energie.** Poradí s připojením střídače (Fronius, GoodWe, SMA, SolaX, Growatt, Huawei, Victron, Deye, Solinteg), pustí
  spotřebič na přebytky, v levných hodinách podle spotu nebo v nízkém tarifu a spočítá úsporu.
- **Větrání, vrata a zavlažování.** Výkon a režimy rekuperace, větrání podle CO₂ nebo vlhkosti. Z jednoho relé udělá pořádná
  vrata se stavem. Zavlažování podle rozvrhu, vlhkosti půdy a čidla deště.
- **Vlastní zařízení na ESP32.** Meteostanice, CO₂, hlídač vody, čtečka elektroměru a další: připraví nastavení, obrázek
  zapojení i návod (**Přidat zařízení → Vlastní zařízení ESP**).
- **Výběr zařízení.** Poradí, co koupit a kam to dát, a najde dnešní ceny v českých obchodech.
- **Hlídání domu.** Nový problém ti hned napíše na telefon, v pondělí pošle souhrn týdne. Kdy a komu, si nastavíš v Upozorněních.

Něco neumí? Řekne to a poradí ti, jak na to.

## Kolik mu toho dovolíš

Parťák se umí postarat o hodně. Kam až smí, rozhoduješ ty.

V **Hesla a soukromí → Co smí parťák** nastavíš u každé oblasti jednu ze tří poloh (u zámků, alarmu a vrat jen poslední dvě). Platí hned a hlídá to doplněk, takže to
parťák obejít nemůže.

- **Smí sám:** udělá to rovnou, i riskantnější změnu, a zapíše ji do Historie změn.
- **Jen s potvrzením:** nejdřív ukáže, co chce udělat, a počká na tvoje tlačítko. Potvrdíš přímo v rozhovoru, návrh platí 30 minut.
- **Nesmí:** nástroje pro tuhle oblast vůbec nedostane.

| Oblast | Co tam dělá | Na začátku |
|---|---|---|
| Ovládání zařízení | světla, topení, žaluzie, zamykání, scény, hudba | Smí sám |
| Zámky, alarm, vrata a brány | odemknutí, vypnutí alarmu, otevření vrat, i přes automatizaci | **Jen s potvrzením** |
| Automatizace a scény | vytváření, úpravy, vypínání, mazání; nové dlouhodobé sledování vždy potvrzuješ | Smí sám |
| Ovládací panely | panely a centrální tablet | Smí sám |
| Zařízení, místnosti a integrace | přidávání, názvy, místnosti, Zigbee, ESP | Smí sám |
| Kamery | hledání, přidání, obraz, hesla, zóny, obličeje | Smí sám |
| Nastavení kamerového záznamu | co a jak dlouho se nahrává, detekce, upozornění | **Jen s potvrzením** |
| Síť a router | Wi-Fi, internet, zařízení v síti, firewall | **Jen s potvrzením** |
| Energie | panel Energie, výpočet úspor | Smí sám |
| Systém a doplňky | doplňky, aktualizace, zálohy a obnova | **Jen s potvrzením** |
| Proxmox | virtuální stroje, kontejnery, jejich zálohy a disky | **Jen s potvrzením** |
| Ruční režim (prohlížeč) | nastavení v cizí webové stránce, jen PRO | **Jen s potvrzením**, vždy |
| Sdílené soubory | čtení souborů, které mu dáš | Smí sám |
| Správce domu | připomínky, doklady, smlouvy, zásoby, nákup | Smí sám |

**Na tohle se zeptá vždycky**, i když má jinak volnou ruku: odemknutí zámku, vypnutí alarmu a otevření vrat nebo brány (u téhle oblasti „smí sám“
ani nejde zvolit), změna připojení k internetu, názvu nebo hesla Wi-Fi, návrat ke starší
záloze nebo snapshotu, odebrání zařízení nebo integrace, smazání skupiny zařízení, vypnutí nebo restart virtuálního stroje a počítače, ruční
režim, příkaz v konzoli Proxmoxu, karta panelu s vlastním kódem a vrácení změny, které by oslabilo ochranu.

**Vrátit změnu.** V **Historii změn** je na jednom řádku kdo, kdy a co změnil. Tlačítko **Vrátit** funguje i bez internetu. Vrátit nejde
to, co parťák udělá v ručním režimu nebo příkazem v konzoli Proxmoxu, ani to, co už proběhlo (odeslaná zpráva,
otevřená vrata, spuštěná scéna), a odebrání zařízení nebo integrace.

**Odemykání hlasem.** Zámky a vrata jde otevřít hlasem až po tvém povolení, každé zvlášť, na stejné stránce v části **Odemykání
hlasem**. Hlasové zařízení nepozná, kdo mluví, tak si to rozmysli. Zamknout a zavřít jde hlasem vždycky (jen zařízení, kterému
povolení zase zrušíš, se hlasu schová úplně). Alarm hlasem vypnout nejde.

**Paměť.** V jednom rozhovoru navazuje na to, co jste si napsali. Nový začneš tlačítkem **Nový rozhovor**; sám začne po 6 hodinách
ticha. S placenou AI si ke každé věci, kterou řešíte, píše zápisek: kde jste skončili, co zbývá, u poruchy příčinu a opravu. Druhý den
stačí napsat „pojďme pokračovat v měření“. Zápisky drží měsíc a jsou uložené u tebe doma, zašifrované; do cloudu odejdou jen s tvojí
zprávou. Uvidíš a smažeš je v rozhovoru pod **+ → Co si parťák pamatuje**, kde jde paměť i vypnout.

Trvalá přání („v ložnici 19 °C“) si zapíše sám, nejvýš 40, nebo mu řekni „zapamatuj si…“. Ta jsou u tvého účtu v cloudu, dokud je
nesmažeš větou „zapomeň…“ nebo na portálu v **Nastavení → Paměť parťáka**.

## Kde co je

| Stránka | Co na ní vyřídíš |
|---|---|
| **Parťák** (nese jeho jméno) | rozhovor, návrhy otázek a co na tebe čeká |
| **Zařízení a místnosti** | místnosti, přidání zařízení, hlídač baterií a odpojených zařízení, úklid |
| **Kamery** | obraz, hesla, záznam, zóny a masky, obličeje |
| **Automatizace** | seznam s vysvětlením, co která dělá, průvodce |
| **Sledování** | co parťák dlouhodobě hlídá, výsledky, úprava, pozastavení, smazání |
| **Ovládací panely** | nové panely, kdo má který výchozí, tablet na zdi (Fully Kiosk) |
| **Správce domu** | doklady, smlouvy a revize, nákup a zásoby, svoz odpadu, termíny |
| **Uživatelé** | lidé v domácnosti, jejich telefony a panely, účty pro tablet nebo auto |
| **Upozornění** | co, kdy a kam chodí, historie posledních upozornění |
| **Historie změn** | kdo co změnil, tlačítko Vrátit |
| **Hesla a soukromí** | trezor hesel, kam odcházejí data, co smí parťák |
| **Síť** | router MikroTik, u jiných značek průvodce nastavením |
| **Systém** | počítač a virtuální stroje, aktualizace, zálohy, úložiště, údržba |
| **Účet a doplňky** | účet, kredity, vlastní AI, přístup na dálku, vzhled a jazyk |

Aplikaci otevře jen **správce** domácího systému, doplněk si to ověřuje sám. Ostatní ovládají dům ze svých panelů. V panelu
domácího systému běží přes celé okno, do něj tě přepne tlačítko **Home Assistant** nahoře v rozhovoru nebo v menu, zpátky se dostaneš tlačítkem Zpět. Mluví česky nebo anglicky podle prohlížeče.

## Zdarma, kredity a PRO

| | Co dostaneš |
|---|---|
| **Zdarma** | všechny stránky aplikace (i bez internetu) a základní parťák na jednoduché povely („zhasni v kuchyni“), i bez účtu |
| **AI kredity** | parťák, který nastavuje, hledá závady, čte fotky a doklady a pamatuje si, co máš rád. Dokoupíš je jednorázově a nepropadají. |
| **PRO** | 1 000 kreditů každý měsíc, přístup na dálku na vlastní adrese a ruční režim |

Kolik kreditů zbývá, vidíš pořád dole v menu a pod odpovědí i to, kolik stála. Balíčky a dokoupení jsou na
[moje.chytrejdum.cz](https://moje.chytrejdum.cz), ceny na [chytrejdum.cz](https://www.chytrejdum.cz/balicky/). Fotky stojí kredity
taky, padesát zhruba 10 až 25 podle úkolu.

### Vlastní AI místo kreditů

Máš v domácím systému vlastní AI? Vyber ji v **Účet a doplňky → Vlastní AI místo kreditů** a bude odpovídat, když kredity nemáš nebo
dům není připojený k účtu. Umí to **Ollama** na výkonnějším počítači (zdarma, z domu nic neodchází) nebo **OpenAI, Google Gemini,
Anthropic a OpenRouter** s tvým klíčem.

Ovládá zařízení vystavená hlasu a odpovídá na otázky. Automatizace, panely, fotky a řešení potíží zůstávají na parťákovi
s kredity. „Co smí parťák“ ani Historie změn pro ni neplatí, proto neodpovídá, dokud jsou jí dostupné zámky nebo vrata, které nemáš
povolené otevírat hlasem. Aplikace ti je nabídne skrýt. Malé modely mluví česky špatně.

## Hlas

- **Psaní hlasem:** tlačítkem **Mluvit** zprávu nadiktuješ (s PRO nebo s kredity). V aplikaci Home Assistant převádí řeč tvůj dům (připravíš ho
  větou „zapni hlas doma“) a text ti nechá v poli ke kontrole. Mikrofon jde jen na adrese s https; na místní adrese tlačítko otevře klávesnici
  a diktuješ mikrofonem na ní.
- **Povídání nahlas:** klepni na vlnky v prázdném poli zprávy a mluv. Parťák po každé odpovědi zase poslouchá. Klepnutím na lištu mu skočíš do řeči,
  slovem „konec“ skončíš. Mikrofon se sám vypne po půl minutě ticha, po zhasnutí telefonu a u karty s heslem nebo potvrzením neposlouchá. Funguje
  v Chrome, Edge a Safari na adrese s https, v aplikaci Home Assistant se zapnutým hlasem doma. Každá věta je jedna zpráva.
- **Čtení nahlas:** tlačítkem s reproduktorem ti parťák říká, co dělá, a přečte odpověď. S AI kredity přirozeným hlasem (asi 1 kredit za 330
  znaků), jinak hlasem domu nebo telefonu. Hlas vybereš tužkou u jména parťáka a mluví vždycky jen jím; když zrovna nejde, mlčí a napíše proč.
  Když začneš psát nebo mluvit, zmlkne.
- **Povely hlasem:** jednoduchý povel vyřídí dům sám, hned a bez internetu. Nerozumí skloňovaným názvům? Napiš „přidej přezdívky pro hlas“.
- **Hlas doma:** napiš „zapni hlas doma“ a jednou potvrď. Dům sám přidá dva oficiální doplňky (Whisper rozumí řeči, Piper mluví), nastaví češtinu,
  dá do hlasového okna parťáka a vyzkouší, že převod řeči funguje. Domácí systém se přitom může jednou restartovat. Stáhne se asi 1 GB
  a převod řeči potřebuje asi 1 GB paměti. Zvuk pak dům neopustí. Mluvit můžeš z aplikace v telefonu, z tabletu nebo z hlasového zařízení,
  i na místní adrese. Vrácením změny se všechno odinstaluje.
- **Rozhovor v hlasovém okně:** okno v aplikaci po každé odpovědi zase poslouchá. Skončíš slovem „konec“ nebo tichem. Nechceš to? Napiš „vypni rozhovor
  v hlasovém okně“. Hlasová zařízení v pokoji poslouchají znovu jen po otázce, aby parťákovi neodpovídala televize.
- **Když telefon hlásí „speech-to-text failed“:** nefunguje převod řeči na text. Napiš „oprav hlas doma“, parťák zjistí proč. Častá příčina je virtuální
  počítač se starým typem procesoru; v Proxmoxu mu nastav typ „host“.

## Co odchází z domu

Bez účtu se dům našemu cloudu jen ohlásí: identita, verze, stav připojení, výsledek aktualizace a počet hlášených problémů podle druhu.
Žádné názvy zařízení ani nic z obsahu domu. Jinak platí:

| Co | Kam to jde |
|---|---|
| **Zpráva parťákovi** | Do našeho cloudu a k umělé inteligenci Claude od společnosti Anthropic (USA). S ní mapa domu (místnosti a zařízení) a to, co si k odpovědi přečte: stavy, historie, podle dotazu události z kamer, údaje z dokladů, kdo je doma (bez souřadnic), zařízení v síti, protokoly systému nebo soubor ze sdílené složky. Anthropic na tom podle svých podmínek netrénuje a maže to do 30 dnů, při podezření na zneužití nejpozději do 2 let. |
| **Kontrola sledování** | Zadání, poznámky z minula, názvy sledovaných zařízení a souhrn jejich hodnot. V cloudu se obsah neukládá, úkoly a výsledky jsou doma, zašifrované. |
| **Oznámení do telefonu** | Posílá je domácí systém přes službu své aplikace a servery Applu nebo Googlu. U zprávy od parťáka je v nich i začátek odpovědi, jde to vypnout. |
| **Fotky, doklady, snímek kamery** | Přečtou se jen pro tu odpověď a do rozhovoru se neukládají. |
| **Mluvení do mikrofonu** | Řeč převádí tvůj prohlížeč; Chrome a většina telefonů k tomu posílá zvuk svému výrobci (Google, Apple). V aplikaci Home Assistant ji převádí tvůj dům službou, kterou v něm máš nastavenou (Whisper zůstává doma, Home Assistant Cloud zvuk zpracuje u sebe). K nám zvuk nejde. |
| **Čtení přirozeným hlasem** | Větu posílá dům přímo službě Google Cloud Text-to-Speech v EU. Google vidí i internetovou adresu (IP) domácnosti, jméno ani účet ne, a podle své dokumentace nic neukládá. My se dozvíme jen počet znaků. |
| **Hlas doma** | Zvuk zůstane doma. Složitější přání jde parťákovi jako text. |
| **Přístup na dálku (PRO)** | Přes Cloudflare. Spojení je šifrované, Cloudflare ho ale po cestě technicky dešifruje, i s obrazem z kamer a přihlášením. Kdo to nechce, nechá ho vypnutý. |
| **Vlastní AI** | K jejímu poskytovateli. U Ollamy nikam. |
| **Aktualizace a přesný čas** | Dům se ptá veřejných serverů (GitHub, Docker Hub, ghcr.io, quay.io, Proxmox, Debian, pool.ntp.org). Vidí jeho IP adresu, nic dalšího. |

**Doma zůstávají** videozáznamy z kamer, hesla z trezoru (v nastavení a protokolech je navíc skrýváme) a soubory dokladů.
Podrobnosti o krocích parťáka držíme v cloudu 30 dní, celý rozhovor 90 dní od poslední zprávy.

**Mysli i na lidi kolem.** Parťák může podle tvé otázky zjistit, kdo je doma, a číst události z kamer a jména rozpoznaných obličejů. Řekni
o tom všem, kdo u tebe žijí. Kamera má zabírat jen tvůj pozemek a rozpoznávání obličejů zapínej jen pro lidi, kteří souhlasí (u dítěte
rodič).

Celé znění: [zásady zpracování osobních údajů](https://www.chytrejdum.cz/soukromi/).

## Přístup na dálku

S balíčkem **PRO** (nebo když ti ji přidělíme ručně) dostane dům adresu `<název>.chytrej-dum.cz`. Název si vybereš na portálu a na
routeru nic neotevíráš, tunel běží přímo v doplňku. Adresa vede do tvého domácího systému: přihlásíš se jako doma a Chytrej dům
najdeš v jeho panelu.

Přihlašovací stránka je tím vidět z internetu. Tunel se proto spustí až po dvou krocích, které ti ukáže
**Účet a doplňky → Přístup na dálku**:

1. **Domácí systém musí tunelu věřit.** Na kliknutí doplníme do `configuration.yaml` oddíl `http` (`use_x_forwarded_for`
   a `trusted_proxies` pro 127.0.0.1) a restartujeme ho. Zároveň zapneme ochranu proti hádání hesla: po pěti
   špatných pokusech domácí systém adresu zablokuje. Původní soubor zůstane vedle jako `configuration.yaml.chytrejdum-zaloha`.
   Vlastní oddíl `http` neměníme, jen ti ukážeme, co do něj doplnit.
2. **Každý, kdo se přihlašuje heslem, má dvoufázové ověření** (profil uživatele → Zabezpečení). Dokud ho někdo nemá, tunel stojí; účtů „jen doma“ se to netýká. Když
   ho někdo vypne, tunel se do pár minut zastaví.

Bez PRO ti adresa zůstane, jen nikam nevede. Doma všechno funguje dál.

**Zabezpečená adresa doma** (ve všech balíčcích): mikrofon v aplikaci jde jen na https. V **Účet a doplňky → Zabezpečená adresa doma** klikni na
**Zapnout**, nebo v chatu klepni na mikrofon či napiš „připrav mi zabezpečenou adresu“. Adresu zkopíruj a v aplikaci Home Assistant ji vlož jako
interní adresu místo té s http. Vede přímo na dům v domácí síti, provoz nejde
přes internet a původní adresa funguje dál. Když se na ni telefon nedostane, povol v routeru doménu chytrej-dum.cz (ochrana „DNS rebinding“).

## Internet přes telefon

Nastavuješ dům, kde ještě není internet? V **Účet a doplňky → Nastavení → Internet přes telefon** (nebo v průvodci prvním nastavením) napiš název a heslo
hotspotu a klepni na **Připojit**. Pak v telefonu hotspot zapni. Dům se připojí sám, domácí síť po kabelu zůstane. Telefon při tom obvykle opustí domácí
Wi-Fi; stránka si dům na hotspotu najde a nabídne **Otevřít dům**. Počítač s Home Assistantem musí mít Wi-Fi, jinak použij LTE router a kabel. Převod řeči
(asi 1 GB) radši nech na pevný internet.

## Proxmox

Běží ti domácí systém na Proxmoxu? Propoj ho v **Systém → Počítač a stroje** (adresa a API token). Pro čtení stačí role PVEAuditor:
uvidíš vytížení, všechny stroje a kontejnery i jejich zálohy a doplněk najde Frigate v kontejneru. S rolemi PVEVMAdmin
a PVEDatastoreUser je zapneš, vypneš, restartuješ, zazálohuješ, uděláš snapshot nebo změníš procesory a paměť.

**Aktualizace počítače a kontejnerů.** V **Systém → Aktualizace** klikni na **Zapnout aktualizace z aplikace**, vlož zobrazený příkaz do
konzole Proxmoxu a potvrď **Ověřit spojení**. Nainstaluje se malý pomocník, který umí jen pevně dané kroky. Pak aktualizuješ
počítač i kontejnery (Debian, Ubuntu, Alpine) přímo z aplikace. Před kontejnerem udělá snapshot; když se nepovede,
aktualizuje bez něj. Můžeš zapnout i noční aktualizace
(mezi 2. a 5. hodinou, bez restartu počítače). Restart počítače nabídne aplikace zvlášť a předem řekne, které stroje se samy
nezapnou. Nové verze aplikací v Dockeru jen ohlásí. Pomocníka odebereš příkazem pod **Vypnout aktualizace z aplikace**.

**Kde se pomocník bere.** Proxmox si ho stáhne přímo z doplňku v domácí síti (20 minut poté, co se příkaz ukáže) a ověří otisky. Když to
nejde, stáhne ho z našeho webu; otisky se ověří stejně. Klíč nikam neodchází. Pomocník pak odpovídá jen adrese tvého domácího systému,
tak ji v routeru nastav jako pevnou.
Kdyby se změnila, aplikace ukáže příkaz, kterým mu řekneš novou.

**Když dojde místo nebo selže záloha,** napiš parťákovi. Zjistí, kde místo zmizelo, najde největší složky a přečte protokoly počítače,
kontejneru i aplikace v něm. Napravit to umí úklidem (stažené balíčky, staré protokoly, nepoužívané obrazy; nikdy záznamy, data ani
zálohy), zvětšením disku (zmenšit zpátky nejde) nebo restartem aplikace.

**Příkazy v konzoli.** Prohlížet nastavení, disky a protokoly umí parťák sám, z pevného seznamu příkazů, které nic nemění a nevidí hesla
ani klíče. Jiný příkaz smí spustit, jen když to povolíš přímo na Proxmoxu (**Systém → Aktualizace → Příkazy v konzoli Proxmoxu pro
parťáka**). I potom ti pokaždé ukáže přesné znění a počká na potvrzení. Zakážeš to stejnou cestou.

## Pro pokročilé

**Ruční režim (PRO).** Některá zařízení jdou nastavit jen ve vlastní webové stránce. Parťák tě pak požádá o ruční režim: prohlížeč, který
běží v doplňku a který ovládá jako člověk. Vstup potvrdíš tlačítkem v rozhovoru, platí 30 minut a jde prodloužit nebo zastavit. Celou
dobu vidíš živý náhled. Dostane se jen na domácí systém a do domácí sítě, na internet ne. Do domácího systému se přihlašuje vlastním
účtem „Parťák – ruční režim“. Změny ve stránce zařízení nejdou automaticky vrátit.

**Frigate jinde než jako doplněk.** Zadej jeho adresu na stránce Kamery (nebo v nastavení doplňku `frigate_url`, třeba
`http://192.168.1.50:5000`). Pak přes aplikaci nastavíš i záznam a hlídání osob. Kamery z integrací domácího systému (ONVIF, Reolink,
UniFi Protect…) uvidíš i bez Frigate.

**Síťové disky pro zálohy.** **Systém → Úložiště → Síťový disk (NAS) → Najít síťové disky v domácí síti** vypíše disky, které se samy
hlásí, ukáže jejich sdílené složky a vybranou připojí jedním klikem.

**Napojení jiné AI (konektor MCP).** V doplňku zatím není, protože adresa na dálku vede do domácího systému, ne do naší aplikace. Funguje
na naší řídicí jednotce s balíčkem PRO. Popis je v [nápovědě](https://www.chytrejdum.cz/napoveda/pristup-na-dalku/).

**Rekuperace (Luftator).** Volitelná část, zapneš ji v **Účet a doplňky → Nastavení → Co používám**.

- Nahraješ projekt multizónové regulace od projektanta (.xlsx) a aplikace z něj vezme klapky a scény.
- U každé scény nastaví klapky (LUFTaTOR Control přes MQTT), ty změříš průtok na vyústkách a výsledek řekneš nebo naťukáš. Aplikace spočítá
  úpravu klapek a výkonu a měření zopakuje, dokud není scéna v toleranci. Žádná klapka se nezavře víc než na 85°; hranici
  i odchylku změníš v nastavení.
- Hodnoty jdou upravit a sešit s předávacím protokolem stáhnout. Všechno se počítá doma, bez parťáka a kreditů, a projekt je uložený
  zašifrovaně.
- Měřit hlasem jde v prohlížeči i v aplikaci Home Assistant. Řeč převádí prohlížeč (přes internet), a kde to neumí nebo internet není, tak dům
  se zapnutým hlasem doma. Mikrofon potřebuje adresu s https, zabezpečenou adresu doma připravíš přímo z měření.
- Řekneš číslo nebo jméno vyústky s číslem. Nejasné číslo aplikace nezapíše a zeptá se znovu. „Špatně, dvacet tři“ opraví poslední zápis.
- Stačí AI kredity, PRO ne. S hlasem z domu nebo zařízení měření kredity nestojí. Hlas vybereš dole v měření.
- Výkon jednotky nastaví aplikace sama, když vybereš zařízení, kterým ho LUFTaTOR předává. Jinak ho nastaví parťák ručním režimem:
  potvrdíš ho jednou a platí, dokud ho neukončíš. Kdybys zapomněl, skončí sám po dvou hodinách klidu (15 až 480 minut). Stejně zapíše
  i hotové scény.
- Karta **Připojení** ukazuje řídicí moduly, MQTT, rekuperační jednotku a čidla CO₂.

## Co doplněk smí

Aby se mohl postarat o celý dům, potřebuje široká oprávnění. Co z nich smí využít parťák, určuješ ty výše. Doplněk může:

- číst a měnit nastavení domácího systému (automatizace, místnosti, ovládací panely, zálohy, aktualizace),
- spravovat doplňky, zálohy, aktualizace, počítač a jeho síť přes Supervisor (role admin),
- číst a měnit soubory domácího systému a ostatních doplňků (konfigurace, sdílené soubory, média, zálohy); ze souborů s účty čte
  jen to, které zařízení se kdy přihlásilo, co smí aplikace v telefonu a kdo má dvoufázové ověření; přihlašovací klíče nepoužívá ani
  nikam neposílá,
- používat USB a sériová zařízení (Zigbee a Thread adaptéry),
- hledat kamery a zařízení v domácí síti; kamery přidá do doplňku Frigate a napojí ho na MQTT (čidla „osoba“),
- otevřít v domácí síti stránku pro návštěvu (port 8797). Běží, jen dokud je někdo pozvaný, a z internetu na ni nejde.

Nastavení systému mění jen na tvůj pokyn, nebo na pokyn parťáka v mezích, které mu nastavíš. Sám udělá jen dvě drobnosti: při startu uloží
do složky `custom_components` soubory své hlasové linky (zapneš si ji až ty) a integraci, která přestane fungovat, zkusí znovu načíst.
To vypneš v **Systém → Údržba → Kontrola problémů**.

## Když něco nejde

- **Aplikace se neotevře.** Otevře ji jen správce domácího systému. Zkontroluj roli svého účtu.
- **Parťák odpovídá jen na jednoduché věci.** Došly kredity, nebo dům není připojený k účtu. Podívej se do **Účet a doplňky**.
- **Mikrofon nejde zapnout.** Prohlížeč ho pustí jen na adrese s https. Doma diktuj mikrofonem na klávesnici telefonu.
- **Hlas nerozumí názvům.** Napiš parťákovi „přidej přezdívky pro hlas“.
- **Přístup na dálku se vypnul.** Někdo s heslem nejspíš nemá dvoufázové ověření. Kdo, ukáže **Účet a doplňky → Přístup na dálku**.
- **Změna se nepovedla.** V **Historii změn** klikni na **Vrátit**.
- **Nevíš si rady.** Zeptej se parťáka, nebo nám napiš: vlevo dole **Nápověda a podpora**.

**Nastavení doplňku:** *Adresu cloudu* měň jen na pokyn podpory. *Adresu Frigate* a *RTSP adresu Frigate* vyplň, jen když neběží jako
doplněk.

**Odinstalace:** jako u každého doplňku. Automatizace, panely a zařízení, které s parťákem vznikly, ti v domácím systému zůstanou.

Návody: [chytrejdum.cz/napoveda](https://www.chytrejdum.cz/napoveda/) · Podpora: info@chytrejdum.cz

Chytrej dům je nezávislý projekt, není spojen s projektem Home Assistant ani s Nabu Casa.

---

## English

**A personal AI buddy for Home Assistant.** Simple management and control of your smart home, with an emphasis on data privacy and staying in control. Clear, useful features for the whole household in one place.

Tell it in plain words what you want, such as “dim the hallway light at night when the door opens”, and it sets it up in
your home system. It watches over backups, batteries and updates, finds out why something isn't working and helps with
anything around your home. You don't need to know YAML or entity names.

For each area you decide whether it may act on its own, has to ask first, or shouldn't touch it at all. Everything it
changed is in Change history.

The buddy is an AI, not a human, and it can make mistakes. Double-check anything important.

**On this page:** [Getting started](#getting-started) · [What to say](#what-to-say) · [How it helps](#how-it-helps) ·
[How much you let it do](#how-much-you-let-it-do) · [Where to find things](#where-to-find-things) ·
[Free, credits and PRO](#free-credits-and-pro) · [Voice](#voice) · [What leaves your home](#what-leaves-your-home) ·
[Remote access](#remote-access) · [Running on Proxmox](#running-on-proxmox) · [Advanced](#advanced) ·
[What the add-on can access](#what-the-add-on-can-access) · [When something isn't working](#when-something-isnt-working)

### Getting started

You need Home Assistant OS (or an older Supervised installation with apps) and an administrator account.

1. Turn on **Show in sidebar** for the add-on and open **Chytrej dům**.
2. Tell the app who you're setting the home up for: yourself, or someone else as their technician.
3. Tick the parts you want to use (devices, dashboards, cameras, network, automations, house manager). The rest stays out
   of the menu, but you can add it any time in **Account and add-ons → Settings → What I use**.
4. Name your buddy and pick its personality.
5. In **Account and add-ons**, link your home to your account at [moje.chytrejdum.cz](https://moje.chytrejdum.cz). Click
   **Connect to the account**, sign in by e-mail and confirm; there's no code to copy. Every page works without an account too, only then the basic buddy answers.
6. Send the buddy your first sentence. Try: “Go through my home and tell me what needs attention.”

You'll see your devices, automations and dashboards right away. The add-on changes settings only when you ask.

#### Is a technician setting up your home?

They don't have to use up your credits. In **Account and add-ons → Temporary technician account** choose for how long (2 hours
up to a week) and create a code for them. They enter it in their account at moje.chytrejdum.cz under **Dočasné připojení**
(temporary connection; the portal is in Czech).

- The buddy then runs on their account: their credits are used and their plan applies. You can see this in the menu and on
  the Account page.
- The home stays yours. The technician doesn't see it among their homes and can't get into it through the account. Remote
  access follows your plan.
- It ends by itself when the time is up. You or the technician can end it earlier; they can do so remotely from the web.
- You then set the buddy's name and the users your own way. The technician's conversations stay with their account, and
  their memory isn't used in your home. Notes on what they worked on stay in your home and you can see them; they can't see yours.

This also works for a home that doesn't belong to any account yet.

**When the technician is done,** open **Account and add-ons → Take over the home from the technician**. Enter the password you got from them and
choose your own. Every device signed in with the old one is signed out. If they're still fine-tuning, leave them connected and create their own
sign-in on the same page for 1 day up to a month: it works only at your home and ends by itself.

### Visitors and apartment guests

Under **Users → Invite a visitor** choose a name, a time and a few things, such as the living room lights and the heating in one room. Your guest
scans a QR code and sees only those buttons. There's nothing to install and no sign-in.

- It works only on the local network, for a month at most. You can cancel an invitation at any time.
- **A stay from arrival to departure:** choose **from arrival to departure** and enter the dates and times. You can send or print the code up to
  half a year ahead; it starts working on arrival. Give your home a fixed address in the router, otherwise the code stops working when it changes.
- **Choose the same as last time** fills in the same buttons and hours for the next guest.
- The page is in Czech or English depending on the guest's phone.
- You allow locks, gates and garage doors one by one and only in the hours you set. You get a message on your phone each time one is opened.
- Cameras and the alarm can't be allowed. What a visitor did is in Change history.
- From a separate guest Wi-Fi the page works only if your MikroTik router is connected in the app and you allow it when creating the invitation.

### What to say

| When you want to… | Try |
|---|---|
| control your home | “Living room lights to 30%.” · “Set the heating to 21.” · “Run the Evening scene.” |
| know what happened | “When was the door last opened?” · “Who turned on the garage light?” · “How much did we use last month?” |
| automate something | “When everyone leaves, turn off the lights and lower the heating.” · “Add a condition that it's dark.” |
| have your own dashboard | “Make a panel for the hallway tablet.” · “Add a gate button here, same as the others.” |
| track down a fault | “Is everything OK?” · “Why isn't the bathroom sensor working?” |
| check what's outside | “Who was at the gate today?” · “Is the gate open?” |
| not forget | “Remind me about the boiler inspection in a year.” · “Add milk to the shopping list.” |
| get buying advice | “I want to watch for leaks in the boiler room, what should I buy?” |
| watch something over time | “Watch my electricity use for 14 days and tell me if it grows.” · “Does the bathroom air out in time?” |
| get an idea | “Got a tip for me?” |

You can also send **photos** (with the **+** button or by dragging them in, up to 50 at once, even a whole folder or a ZIP): a
device label, wiring, an error message. And **files** such as a manual, price list or PDF up to 25 MB; they're stored at home in
the `share/chytrejdum` folder and the buddy reads them when you mention them. Save Word and Excel files as PDF or CSV first.

With longer jobs you see what it's working on. Stop it with **Stop**; whatever is already done stays. You can write the next message
right away, it waits in the queue. You don't have to sit there: when nobody sees the reply, it arrives as a notification on the phone of
whoever asked, and a tap takes you back. Turn it off under **Alerts → Messages from the buddy**.

**Never write a password into a message.** When the buddy needs one (a camera, an integration, a device's page), it shows a **Secure password
entry** card in the chat. What you type goes straight to your home and is used only for what the card says. Neither the buddy nor the cloud sees it.

Click a suggested reply to put it into the text field (on a computer the right arrow works too) and add to it before you send it.

**Long-term watching.** The buddy suggests what to watch, how often and until when, and the card shows the estimated credits. It starts only
after you confirm. Your home does the maths itself; one check usually costs about a tenth of a credit. It gets back to you when there's
something to say and sums it up at the end. Without credits the check doesn't run and you only get a short notice. Edit, pause and delete
tasks on the **Watching** page.

### How it helps

- **Automations and scenes.** It builds them from your sentence, edits them and explains the old ones. Several situations go into
  one automation so things stay tidy. “Save the living room as it is now as the Evening scene.”
- **Dashboards.** Describe the change and it makes it right in the dashboard. It can handle hand-made cards and cards from
  add-ons (button-card, Bubble Card, Mushroom), and it can set a background from your photo that changes with the time of day and
  the weather.
- **Devices.** It walks you through adding them step by step (Zigbee, Wi-Fi, Matter, ESP), names them and puts them in rooms. It
  watches batteries and disconnected devices and finds the ones that are long gone.
- **Cameras.** It finds them on your network, replaces default passwords with strong ones and sets up recording, detection of people,
  cars and animals, zones and faces.
- **When something isn't working.** It checks updates, unavailable devices, batteries, integrations, log errors, backups and disk
  space. It tells you where the trouble is and offers a fix.
- **Backups and updates.** In the app you turn on nightly backups, encryption and a copy off the machine with a few clicks (USB, network
  drive, personal OneDrive; Google Drive for advanced users only for now). The buddy watches that backups keep running. Home system and
  add-on updates install with one click, after a backup. Only Proxmox and container updates can install by themselves at night, if you
  turn that on.
- **Household chores.** From a photo of a receipt, contract or inspection report it reads the price, date and warranty and reminds you of
  the deadline. Groceries go into the pantry and whatever runs low goes on the shopping list. It reminds you of the bins the
  evening before.
- **Energy.** It helps you connect your inverter (Fronius, GoodWe, SMA, SolaX, Growatt, Huawei, Victron, Deye, Solinteg), runs an
  appliance on surplus, in cheap spot-price hours or on the low tariff, and works out what you save.
- **Ventilation, gates and irrigation.** Ventilation power and modes, airing by CO₂ or humidity. It turns a single relay into a
  proper gate with a state. Irrigation by schedule,
  soil moisture and a rain sensor.
- **Your own ESP32 devices.** A weather station, CO₂, water leak sensor, electricity meter reader and more: it prepares the
  configuration, a wiring picture and a guide (**Add a device → DIY ESP devices**).
- **Choosing devices.** It suggests what to buy and where to put it, and finds today's prices in Czech shops.
- **Keeping watch.** It messages your phone about a new problem right away and sends a weekly summary on Mondays. When and to whom is set in Alerts.

Is there something it can't do? It says so and tells you how to go about it.

### How much you let it do

The buddy can take care of a lot. How far it may go is your decision.

In **Passwords and privacy → What the buddy may do** you set each area to one of three positions (locks, the alarm and gates have only the last two). It applies right away and the
add-on enforces it, so the buddy can't get around it.

- **On its own:** it does it right away, even riskier changes, and writes it to Change history.
- **Only with my OK:** it first shows what it wants to do and waits for your button. You confirm right in the conversation; a proposal is
  valid for 30 minutes.
- **Not allowed:** it doesn't get the tools for this area at all.

| Area | What it does there | At the start |
|---|---|---|
| Device control | lights, heating, blinds, locking, scenes, music | On its own |
| Locks, alarm, garage doors and gates | unlocking, disarming, opening gates, even through an automation | **Only with my OK** |
| Automations and scenes | creating, editing, turning off, deleting; you always confirm a new long-term watch | On its own |
| Dashboards | dashboards and the central tablet | On its own |
| Devices, rooms and integrations | adding, names, rooms, Zigbee, ESP | On its own |
| Cameras | finding, adding, picture, passwords, zones, faces | On its own |
| Camera recording settings | what is recorded and for how long, detection, notifications | **Only with my OK** |
| Network and router | Wi-Fi, internet, devices on the network, firewall | **Only with my OK** |
| Energy | Energy dashboard, savings estimates | On its own |
| System and add-ons | add-ons, updates, backups and restore | **Only with my OK** |
| Proxmox | virtual machines, containers, their backups and disks | **Only with my OK** |
| Manual mode (browser) | settings in another device's web page, PRO only | **Only with my OK**, always |
| Shared files | reading the files you give it | On its own |
| House manager | reminders, documents, contracts, pantry, shopping | On its own |

**It always asks about these**, even when it otherwise has a free hand: unlocking a lock, disarming the alarm and opening a garage door or gate (“on
its own” isn't available for this area at all), changing the internet connection or the Wi-Fi name or password,
going back to an older backup or snapshot, removing a device or an integration, deleting a device group, shutting down or restarting a virtual machine
or the computer, manual mode, a command in the Proxmox console, a dashboard card with custom code, and undoing a change when that would
weaken your protection.

**Undoing a change.** **Change history** shows who changed what and when, one line each. The **Revert** button works even offline. What can't be
undone: anything the buddy does in manual mode or with a command in the Proxmox console, things that already happened (a sent
message, an opened gate, a scene that has run), and removing a device or an integration.

**Unlocking by voice.** Locks and gates open by voice only after you allow it, one by one, on the same page under **Unlocking by voice**. A
voice device can't tell who's speaking, so think it over. Locking and closing by voice always works (only a device whose permission you
take back is hidden from voice completely). The alarm can't be disarmed by voice.

**Memory.** Within one conversation it follows what you've written to each other. Start a new one with **New conversation**; one also starts after
6 hours of silence. With paid AI it keeps a note on each thing you work on: where you left off, what remains and, for a fault, its cause
and fix. The next day just write “let's continue with the measuring”. The notes are kept for a month and stored in your home, encrypted;
they go to the cloud only with your message. See and delete them in the chat under **+ → What the buddy remembers**, where you can also
turn the memory off.

It notes lasting wishes (“19 °C in the bedroom”) by itself, up to 40, or tell it “remember…”. Those stay with your account in the cloud
until you say “forget…” or delete them in the portal under **Nastavení → Paměť parťáka** (Settings → Buddy memory).

### Where to find things

| Page | What you do there |
|---|---|
| **Buddy** (it carries its name) | conversation, suggested questions and what's waiting for you |
| **Devices and rooms** | rooms, adding devices, battery and disconnection watch, clean-up |
| **Cameras** | picture, passwords, recording, zones and masks, faces |
| **Automations** | a list that explains what each one does, a guide |
| **Watching** | what the buddy watches over time, results, editing, pausing, deleting |
| **Dashboards** | new dashboards, who has which one by default, the wall tablet (Fully Kiosk) |
| **House manager** | documents, contracts and inspections, shopping and pantry, bin days, deadlines |
| **Users** | people in the household, their phones and dashboards, accounts for a tablet or car |
| **Alerts** | what gets sent, when and where, recent notifications |
| **Change history** | who changed what, the Revert button |
| **Passwords and privacy** | password vault, where your data goes, what the buddy may do |
| **Network** | MikroTik router, a setup guide for other brands |
| **System** | computer and virtual machines, updates, backups, storage, maintenance |
| **Account and add-ons** | account, credits, your own AI, remote access, appearance and language |

Only an **administrator** of the home system can open the app; the add-on checks this itself. Everyone else controls the home from
their dashboards. Inside the home system the app runs full screen; the **Home Assistant** button at the top of the chat or in the menu takes you there, and Back brings you here again. It speaks Czech or English,
depending on your browser.

### Free, credits and PRO

| | What you get |
|---|---|
| **Free** | every page of the app (even offline) and a basic buddy for simple commands (“turn off the kitchen lights”), even without an account |
| **AI credits** | the buddy that sets things up, tracks down faults, reads photos and documents and remembers what you like. A one-off top-up that never expires. |
| **PRO** | 1,000 credits every month, remote access at your own address and manual mode |

Your remaining credits are always at the bottom of the menu, and each answer shows what it cost. Plans and top-ups are at
[moje.chytrejdum.cz](https://moje.chytrejdum.cz), prices at [chytrejdum.cz](https://www.chytrejdum.cz/en/plans/). Photos cost credits too,
fifty of them roughly 10 to 25 depending on the task.

#### Your own AI instead of credits

Do you have your own AI in the home system? Pick it in **Account and add-ons → Your own AI instead of credits** and it answers when you have no
credits or the home isn't linked to an account. It can be **Ollama** on a more powerful computer (free, nothing leaves your home) or
**OpenAI, Google Gemini, Anthropic and OpenRouter** with your own key.

It controls devices exposed to voice and answers questions. Automations, dashboards, photos and troubleshooting stay with the buddy on
credits. “What the buddy may do” and Change history don't apply to it, so it doesn't answer while it can reach locks or gates you haven't
allowed to be opened by voice. The app offers to hide them. Small models speak poor Czech.

### Voice

- **Dictating:** the **Speak** button turns your speech into a message (with PRO or credits). In the Home Assistant app your home does it (get it
  ready with “turn on voice at home”) and leaves the text in the field for you to check. The microphone only works on an https address; on a local
  address the button opens your keyboard and you dictate with the microphone on it.
- **Talking out loud:** tap the waves in the empty message field and speak. After each answer the buddy listens again. Tap the bar to interrupt it, say
  “goodbye” to end. The microphone turns off after half a minute of silence and when the phone locks, and it doesn't listen while a password or
  confirmation card is waiting. It works in Chrome, Edge and Safari on an https address, and in the Home Assistant app with voice at home turned on.
  Each thing you say is one message.
- **Reading aloud:** with the speaker button the buddy tells you what it's doing and reads the answer. With AI credits in a natural voice (about 1 credit per
  330 characters), otherwise in your home's or phone's voice.
  Pick the voice with the pencil next to the buddy's name; it only ever speaks with that one, and if it isn't available it stays silent and writes why. It goes quiet when you start writing or speaking.
- **Voice commands:** your home handles a simple command by itself, instantly and offline. Doesn't it understand Czech inflected names? Write “add
  nicknames for voice”.
- **Voice at home:** write “turn on voice at home” and confirm once. Your home adds two official add-ons (Whisper understands speech, Piper speaks),
  sets your language, puts the buddy into the voice window and checks that speech recognition works. The home system may restart once. It downloads
  about 1 GB, and speech recognition needs about 1 GB of memory. The audio then never leaves your home. Talk to it from the app on your phone,
  a tablet or a voice device, even on a local address. Reverting the change uninstalls everything.
- **Conversation in the voice window:** the window in the app listens again after every answer. Say “goodbye” or stay silent to end. Don't want it? Write
  “turn off the conversation in the voice window”. Voice devices in rooms listen again only after a question, so the TV doesn't talk to the buddy.
- **When the phone says “speech-to-text failed”:** speech recognition isn't working. Write “repair voice at home” and the buddy finds out why. A common
  cause is a virtual machine with an old CPU type; in Proxmox set its type to “host”.

### What leaves your home

Without an account, your home only reports in to our cloud: identity, version, connection state, the result of an update and the number of reported
problems by type. No device names and nothing from inside your home. Otherwise:

| What | Where it goes |
|---|---|
| **A message to the buddy** | To our cloud and to Claude, an AI by Anthropic (USA). Along with it goes a map of your home (rooms and devices) and what the buddy reads to answer: states, history and, depending on your question, camera events, details from documents, who is at home (without coordinates), devices on your network, system logs or a file from the shared folder. Under its terms Anthropic doesn't train on this and deletes it within 30 days, or within 2 years at the latest if misuse is suspected. |
| **A watching check** | The task, notes from last time, the names of the watched devices and a summary of their values. The content isn't stored in the cloud; tasks and results stay at home, encrypted. |
| **Phone notifications** | Sent by the home system through its app's service and Apple's or Google's servers. A message from the buddy includes the start of the reply; you can turn that off. |
| **Photos, documents, a camera still** | Read only for that one answer and not saved in the conversation. |
| **Speaking into the microphone** | Your browser turns speech into text; Chrome and most phones send the audio to their maker (Google, Apple) for that. In the Home Assistant app your home does it with the service you have set up (Whisper stays at home, Home Assistant Cloud processes the audio on its side). No audio reaches us. |
| **Reading in a natural voice** | Your home sends the sentence directly to Google Cloud Text-to-Speech in the EU. Google also sees your home's internet (IP) address, but not your name or account, and according to its documentation stores nothing. We only learn the number of characters. |
| **Voice at home** | The audio stays at home. More complex wishes go to the buddy as text. |
| **Remote access (PRO)** | Through Cloudflare. The connection is encrypted, but Cloudflare technically decrypts it on the way, including camera pictures and sign-ins. If you don't want that, leave it off. |
| **Your own AI** | To its provider. With Ollama, nowhere. |
| **Updates and exact time** | Your home contacts public servers (GitHub, Docker Hub, ghcr.io, quay.io, Proxmox, Debian, pool.ntp.org). They see its IP address and nothing else. |

**What stays at home:** camera recordings, passwords from the vault (we also hide them in settings and logs) and document files. Details
of the buddy's steps are kept in the cloud for 30 days, the whole conversation for 90 days after the last message.

**Think of the people around you, too.** Depending on your question, the buddy may check who is at home and read camera events and the names of
recognised faces. Tell everyone who lives with you. A camera should only cover your own property, and turn on face recognition only for people
who agree (for a child, a parent).

Full text: [privacy policy](https://www.chytrejdum.cz/en/privacy/).

### Remote access

With **PRO** (or when we assign it to you) your home gets the address `<name>.chytrej-dum.cz`. You choose the name in the portal and open
nothing on your router; the tunnel runs right in the add-on. The address leads to your home system: you sign in as you do at home and find
Chytrej dům in its sidebar.

This makes the sign-in page visible from the internet. That's why the tunnel starts only after two steps, shown in
**Account and add-ons → Remote access**:

1. **The home system has to trust the tunnel.** With one click we add an `http` section to `configuration.yaml` (`use_x_forwarded_for` and
   `trusted_proxies` for 127.0.0.1) and restart it. We also turn on protection against password guessing: after five wrong attempts
   the home system blocks the address. The original file stays next to it as `configuration.yaml.chytrejdum-zaloha`. If you already
   have your own `http` section we don't change it, we only show you what to add.
2. **Everyone who signs in with a password uses two-factor authentication** (user profile → Security). The tunnel waits until everyone has it; accounts limited to home don't count. If
   someone turns it off, the tunnel stops within a few minutes.

Without PRO the address stays yours, it just leads nowhere. Everything at home keeps working.

**Secure address at home** (every plan): the microphone in the app only works over https. In **Account and add-ons → Secure address at home** click
**Turn on**, or tap the microphone in the chat or write “prepare a secure address for me”. Copy the address and paste it into the Home Assistant app as
the internal address instead of the http one. It leads straight to your home
in the home network, the traffic doesn't go through the internet, and the original address keeps working. If your phone can't reach it, allow the domain
chytrej-dum.cz in your router (“DNS rebinding” protection).

### Internet through your phone

Setting up a home that has no internet yet? In **Account and add-ons → Settings → Internet through your phone** (or in the first-run guide) type your
hotspot's name and password and tap **Connect**. Then turn the hotspot on. Your home joins it by itself and the wired home network stays. Your phone usually
leaves the home Wi-Fi meanwhile; the page finds your home on the hotspot and offers **Open your home**. The computer with Home Assistant needs Wi-Fi;
otherwise use an LTE router and a cable. Leave speech recognition (about 1 GB) for a fixed connection.

### Running on Proxmox

Is your home system running on Proxmox? Link it in **System → Computer and machines** (address and API token). The PVEAuditor role is enough for
reading: you'll see the load, all machines and containers and their backups, and the add-on finds Frigate in a container. With the PVEVMAdmin and
PVEDatastoreUser roles you can start, stop, restart and back them up, take a snapshot or change CPUs and memory.

**Updating the computer and containers.** In **System → Updates** click **Turn on updates from the app**, paste the shown command into the Proxmox
console and confirm with **Check the connection**. This installs a small helper that only knows fixed steps. You then update the computer and
containers (Debian, Ubuntu, Alpine) right from the app. It takes a snapshot before each container; if that
fails, it updates without one. You can also turn on nightly updates (between 2
and 5 a.m., without restarting the computer). The app offers a restart separately and tells you beforehand which machines won't start by
themselves. New versions of Docker apps are only reported. Remove the helper with the command under **Turn off updates from the app**.

**Where the helper comes from.** Proxmox downloads it straight from the add-on on your home network (for 20 minutes after the command is shown) and
checks its fingerprints. If that isn't possible, it comes from our website and the fingerprints are checked just the same. The key goes nowhere. The helper then answers only to the address of your home system,
so give it a fixed address in your router. If it changes, the app shows a command that tells the helper the new one.

**When space runs out or a backup fails,** tell the buddy. It finds out where the space went, looks up the biggest folders and reads the logs of the
computer, a container and the app inside it. It can fix things by cleaning up (downloaded packages, old logs, unused images; never recordings, data
or backups), growing a disk (it can't be shrunk back) or restarting an app.

**Console commands.** The buddy can look at settings, disks and logs by itself, using a fixed list of commands that change nothing and can't see
passwords or keys. Any other command may run only if you allow it on Proxmox itself (**System → Updates → Proxmox shell commands for your buddy**). Even
then it shows you the exact command every time and waits for your OK. You turn it off the same way.

### Advanced

**Manual mode (PRO).** Some devices can only be set up in their own web page. The buddy then asks for manual mode: a browser that runs in the add-on
and that it operates like a person would. You confirm it with a button in the conversation; it lasts 30 minutes and can be extended or stopped. You see
a live preview the whole time. It can only reach the home system and your home network, not the internet. It signs in to the home system with its own
account, “Parťák – ruční režim”. Changes made in a device's page can't be undone automatically.

**Frigate running elsewhere than as an add-on.** Enter its address on the Cameras page (or in the add-on option `frigate_url`, such as
`http://192.168.1.50:5000`). You can then set up recording and person detection through the app, too. Cameras from home system integrations (ONVIF,
Reolink, UniFi Protect…) show up even without Frigate.

**Network drives for backups.** **System → Storage → Network drive (NAS) → Find network disks in the home network** lists drives that announce
themselves, shows their shared folders and connects the one you pick with one click.

**Connecting another AI (MCP connector).** Not in the add-on yet, because the remote address leads to the home system, not to our app. It works on our
control unit with PRO. It's described in [Help](https://www.chytrejdum.cz/en/help/remote-access/).

**Ventilation (Luftator).** An optional part, turn it on in **Account and add-ons → Settings → What I use**.

- Upload the designer's multi-zone control design (.xlsx) and the app takes the dampers and scenes from it.
- For each scene it sets the dampers (LUFTaTOR Control over MQTT), you measure the airflow at the outlets and say or type the result. The app works out
  the adjustment of dampers and power, and measuring repeats until the scene is within tolerance. No damper closes past 85°; you can change
  the limit and the tolerance in the settings.
- You can edit the values and download the workbook with the handover protocol. Everything is calculated at home, without the buddy and without credits, and
  the design is stored encrypted.
- Measuring by voice works in the browser and in the Home Assistant app. The browser turns speech into text over the internet; where it can't, or there
  is no internet, your home does it with voice at home turned on. The microphone needs an https address; you can set up a secure home address right from the measuring page.
- Say a number, or an outlet's name with a number. An unclear number isn't saved and the app asks again. “Wrong, twenty-three” fixes the last entry.
- AI credits are enough, PRO isn't needed. With a voice from your home or device, measuring costs no credits. Pick the voice at the bottom of the measuring page.
- The app sets the unit's power by itself when you pick the device LUFTaTOR uses to pass it on. Otherwise the buddy sets it in manual mode: you
  confirm once and it lasts until you end it. In case you forget, it ends by itself after two quiet hours (15 to 480 minutes). It writes the
  finished scenes the same way.
- The **Connections** card shows the controllers, MQTT, the ventilation unit and CO₂ sensors.

### What the add-on can access

To look after the whole home it needs broad permissions. What the buddy may use of them is up to you, see above. The add-on can:

- read and change your home system's settings (automations, rooms, dashboards, backups, updates),
- manage add-ons, backups, updates, the computer and its network through the Supervisor (admin role),
- read and change files of the home system and other add-ons (configuration, shared files, media, backups); from the account files it reads only
  which device signed in and when, what the phone app may do and who has two-factor authentication; it never uses or sends sign-in keys,
- use USB and serial devices (Zigbee and Thread adapters),
- look for cameras and devices on your home network; it adds cameras to the Frigate add-on and connects it to MQTT (“person” sensors),
- open a visitor page on your home network (port 8797). It runs only while someone is invited and can't be reached from the internet.

It changes your system's settings only when you ask, or when the buddy does within the limits you set. By itself it only does two small things: at start
it stores the files for its voice line in the `custom_components` folder (you turn the voice line on yourself), and it tries to reload an integration
that stops working. Turn that off in **System → Maintenance → Problem check**.

### When something isn't working

- **The app won't open.** Only an administrator of the home system can open it. Check your account's role.
- **The buddy only answers simple things.** You've run out of credits or the home isn't linked to an account. Look in **Account and add-ons**.
- **The microphone won't turn on.** Browsers allow it only on an https address. At home, dictate with the microphone on your phone's keyboard.
- **Voice doesn't understand names.** Tell the buddy to “add nicknames for voice”.
- **Remote access turned off.** Someone with a password probably doesn't have two-factor authentication. **Account and add-ons → Remote access** shows who.
- **A change went wrong.** Click **Revert** in **Change history**.
- **You're stuck.** Ask the buddy, or write to us: **Help and support** in the bottom left.

**Add-on options:** change the *Cloud address* only when support tells you to. Fill in the *Frigate address* and *Frigate RTSP address* only when Frigate
doesn't run as an add-on.

**Uninstalling:** like any other add-on. The automations, dashboards and devices you made with the buddy stay in your home system.

Guides: [chytrejdum.cz/en/help](https://www.chytrejdum.cz/en/help/) · Support: info@chytrejdum.cz

Chytrej dům is an independent project. It is not affiliated with the Home Assistant project or Nabu Casa.
