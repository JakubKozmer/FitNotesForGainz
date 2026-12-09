# FitNotesForMoreGainz – Špecifikácia požiadaviek

Verzia 1 (MVP). Súvisiace dokumenty: [project.md](project.md), [plan.md](plan.md).

---

## 1. Problém

Ľuďom, ktorí cvičia v posilňovni, chýba jednoduchý spôsob, ako si zaznamenávať tréningy a sledovať svoj silový progres. Keď si nepamätajú použité váhy, série a opakovania, ťažšie nadviažu na predchádzajúci tréning a zistia, či sa zlepšujú.

## 2. Používatelia a roly

Aplikácia je určená najmä pre začiatočníkov a mierne pokročilých ľudí, ktorí pravidelne cvičia v posilňovni a chcú mať tréningy prehľadne zaznamenané v mobile.

V MVP sa počíta s jedným používateľom zariadenia. Používateľské účty a synchronizácia medzi zariadeniami nie sú súčasťou rozsahu.

Typickí používatelia:

- ľudia, ktorí si chcú zapisovať cviky, série, opakovania a váhy,
- cvičenci, ktorí chcú prezerať históriu a sledovať svoj výkon,
- používatelia, ktorí chcú mať pri tréningu poruke vlastný katalóg cvikov.

## 3. Pojmy

| Pojem | Význam |
|---|---|
| **Tréning** | Záznam jednej tréningovej jednotky, ktorý obsahuje dátum a zoznam cvikov. |
| **Cvik** | Cvičenie vybrané z katalógu alebo načítané z Excel súboru. |
| **Séria** | Záznam výkonu pri cviku, napríklad počet opakovaní a použitá váha. |
| **Katalóg cvikov** | Zoznam cvikov dostupných na výber pri vytváraní tréningu. |
| **Zapojený sval** | Svalová partia priradená ku cviku, ktorú aplikácia použije na vizuálnom zobrazení postavy. |
| **Lokálne dáta** | Údaje uložené v zariadení používateľa bez synchronizácie so serverom. |

## 4. Funkcie

Číslovanie zodpovedá user stories v [plan.md](plan.md).

**1. Zaznamenávanie tréningu**

- **1.1** Používateľ vytvorí nový tréning.
- **1.2** Používateľ pridá do tréningu cvik z katalógu.
- **1.3** Používateľ zaznamená pri cviku série, počet opakovaní a použitú váhu.
- **1.4** Používateľ pridá k cviku voliteľnú poznámku.
- **1.5** Používateľ uloží tréning a zobrazí sa mu potvrdenie o uložení.

**2. Knižnica cvikov**

- **2.1** Používateľ zobrazí ponuku dostupných cvikov.
- **2.2** Používateľ vyhľadá cvik podľa názvu.
- **2.3** Používateľ načíta katalóg cvikov z Excel súboru.
- **2.4** Po načítaní súboru aplikácia zobrazí výsledok importu a prípadné chyby.

**3. História tréningov**

- **3.1** Používateľ zobrazí uložené tréningy zoradené podľa dátumu.
- **3.2** Používateľ otvorí detail tréningu a zobrazí jeho cviky, série, opakovania, váhy a poznámky.
- **3.3** Používateľ upraví alebo odstráni uložený tréning.

**4. Sledovanie progresu**

- **4.1** Používateľ zobrazí vývoj použitej váhy pri vybranom cviku.
- **4.2** Používateľ zobrazí vývoj počtu opakovaní pri vybranom cviku.
- **4.3** Používateľ zobrazí základné zhrnutie svojej tréningovej aktivity.

**5. Zobrazenie zapojených svalov**

- **5.1** Používateľ po tréningu zobrazí zapojené svaly na postave spredu a zozadu.
- **5.2** Aplikácia zvýrazní svalové partie podľa cvikov zaznamenaných v tréningu.
- **5.3** Cvik v katalógu obsahuje údaje o zapojených svaloch.

**6. Fotky k tréningu**

- **6.1** Používateľ vyberie fotku z galérie a pripojí ju k tréningu.
- **6.2** Používateľ zobrazí pripojenú fotku v detaile tréningu.
- **6.3** Používateľ odstráni fotku z tréningu.

**7. Lokálne uloženie údajov**

- **7.1** Uložený tréning zostane dostupný po zatvorení a opätovnom otvorení aplikácie.
- **7.2** Načítaný katalóg cvikov zostane dostupný aj po opätovnom otvorení aplikácie.
- **7.3** Aplikácia oznámi, či sa tréning úspešne uložil.

## 5. Rozhodnutia pre MVP

| Otázka | Rozhodnutie |
|---|---|
| **R1** Kde sa ukladajú tréningy? | Lokálne v zariadení. MVP nepoužíva používateľské účty ani cloudovú synchronizáciu. |
| **R2** Odkiaľ používateľ získa cviky? | Z ponuky v aplikácii a z katalógu načítaného z Excel súboru. |
| **R3** Ako sa vyberá fotka? | Používateľ ju vyberie z galérie zariadenia cez systémový výber fotiek. |
| **R4** Ako sa zobrazia zapojené svaly? | Aplikácia použije údaje o svalových partiách priradené ku cvikom v katalógu. |
| **R5** Aké technológie sú navrhnuté? | React Native, Expo, JavaScript, AsyncStorage, Expo Document Picker, Expo FileSystem, SheetJS (`xlsx`), Expo Image Picker a React Native SVG. |
| **R6** Ktoré platformy sú cieľom MVP? | Zatiaľ nie je potvrdené, či MVP bude určené pre iPhone, Android alebo obe platformy. |

## 6. Akceptačné kritériá

**1. Zaznamenávanie tréningu**

- **K1.1-a** Používateľ vie vytvoriť nový tréning a pridať doň aspoň jeden cvik.
- **K1.2-a** Používateľ vie vybrať cvik z dostupného katalógu.
- **K1.3-a** Používateľ vie pri cviku pridať viac sérií s počtom opakovaní a váhou.
- **K1.4-a** Poznámka pri cviku je voliteľná.
- **K1.5-a** Po uložení sa tréning zobrazí v histórii a zostane dostupný po opätovnom spustení aplikácie.

**2. Knižnica cvikov**

- **K2.1-a** Používateľ vidí zoznam dostupných cvikov.
- **K2.2-a** Vyhľadávanie zobrazí cviky zodpovedajúce zadanému názvu.
- **K2.3-a** Používateľ môže vybrať Excel súbor cez systémový výber dokumentov.
- **K2.4-a** Aplikácia oznámi počet úspešne načítaných cvikov a zobrazí chybu, ak súbor nemožno spracovať.
- **K2.4-b** Neplatný alebo nepodporovaný súbor nespôsobí pád aplikácie.

**3. História tréningov**

- **K3.1-a** História zobrazuje uložené tréningy od najnovšieho.
- **K3.2-a** Detail tréningu zobrazuje jeho cviky a zaznamenané série.
- **K3.3-a** Používateľ môže upraviť alebo odstrániť tréning.
- **K3.3-b** Pred odstránením tréningu sa zobrazí potvrdenie.

**4. Sledovanie progresu**

- **K4.1-a** Pri vybranom cviku aplikácia zobrazí dostupné zaznamenané váhy podľa dátumu.
- **K4.2-a** Pri vybranom cviku aplikácia zobrazí dostupné počty opakovaní podľa dátumu.
- **K4.3-a** Ak používateľ ešte nemá dostatok tréningových údajov, aplikácia zobrazí zrozumiteľný prázdny stav.

**5. Zobrazenie zapojených svalov**

- **K5.1-a** Detail tréningu zobrazí postavu spredu a zozadu.
- **K5.2-a** Svaly priradené k cvikom v tréningu sa na postave zvýraznia.
- **K5.3-a** Ak cvik nemá priradený sval, aplikácia ho nezvýrazní a nezobrazí chybu.

**6. Fotky k tréningu**

- **K6.1-a** Používateľ môže vybrať fotku z galérie a pripojiť ju k tréningu.
- **K6.2-a** Pripojená fotka sa zobrazí v detaile správneho tréningu.
- **K6.3-a** Používateľ môže fotku odstrániť bez odstránenia tréningu.
- **K6.3-b** Ak používateľ odmietne prístup k fotkám, aplikácia zostane použiteľná aj bez tejto funkcie.

**7. Lokálne uloženie údajov**

- **K7.1-a** Tréningy zostanú uložené po zatvorení a opätovnom otvorení aplikácie.
- **K7.2-a** Načítaný katalóg cvikov zostane dostupný po opätovnom otvorení aplikácie.
- **K7.3-a** Pri chybe ukladania aplikácia oznámi, že sa zmena neuložila.

## 7. Obmedzenia

- Aplikácia je navrhnutá pre mobilné zariadenia pomocou React Native a Expo.
- Používateľské rozhranie a podporované platformy treba potvrdiť.
- Dáta sa v MVP ukladajú lokálne v zariadení; synchronizácia medzi zariadeniami nie je súčasťou rozsahu.
- Katalóg cvikov sa načítava z Excel súboru pomocou knižnice SheetJS (`xlsx`).
- Fotky sa vyberajú zo zariadenia cez Expo Image Picker.
- Zobrazenie postavy a svalov sa vytvára pomocou React Native SVG.
- Presný formát Excel súboru a jeho povinné stĺpce treba ešte určiť.

## 8. Mimo rozsahu (verzia 1)

| Mimo rozsahu | Prečo |
|---|---|
| Používateľské účty a synchronizácia medzi zariadeniami | MVP overuje základný tréningový denník s lokálnym ukladaním. |
| Apple Health, Health Connect a GPS | Nie sú potrebné na zapisovanie silového tréningu a vyžadujú ďalšie integrácie. |
| Stravovacie plány a počítanie kalórií | Rozširujú aplikáciu mimo hlavného účelu. |
| Sociálne funkcie a súťaže | MVP sa sústreďuje na osobný tréningový denník. |
| Automatické rozpoznávanie cvikov alebo svalov pomocou AI | Svalové partie sa určujú z údajov v katalógu cvikov. |
| Automatické tréningové odporúčania | Prvá verzia sa sústreďuje na zapisovanie a prezeranie údajov. |
| Cloudová záloha | Vyžadovala by server alebo inú synchronizačnú službu. |

## 9. Otvorené otázky

| Otázka | Návrh riešenia |
|---|---|
| **O1** Bude MVP podporovať iPhone, Android alebo obe platformy? | Potvrdiť podľa zadania projektu a konfigurácie Expo. |
| **O2** Aké stĺpce a formát musí mať Excel súbor? | Určiť povinné stĺpce, napríklad názov cviku a zapojené svaly, a pripraviť vzorový súbor. |
| **O3** Ako sa majú ukladať fotky, aby zostali dostupné aj neskôr? | Uložiť fotku do úložiska aplikácie a jej cestu priradiť k tréningu; overiť správanie na cieľových platformách. |
| **O4** Ktoré štatistiky patria do MVP? | Začať počtom tréningov a vývojom váhy a opakovaní pri cviku. |
| **O5** Má používateľ vedieť vytvárať vlastné cviky? | Rozhodnúť, či MVP podporí iba importovaný katalóg, alebo aj ručné pridanie cviku. |
| **O6** Čo sa stane s dátami pri odinštalovaní aplikácie alebo výmene telefónu? | V MVP sa môžu lokálne dáta stratiť; export a záloha môžu byť samostatným rozšírením. |
