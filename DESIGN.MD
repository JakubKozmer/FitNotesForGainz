# FitNotesForMoreGainz – Návrh riešenia

Vychádza z [SPEC.md](SPEC.md) a [plan.md](plan.md). Odkazy v tvare **1.1** označujú funkcie zo špecifikácie a odkazy **K1.1-a** akceptačné kritériá.

**Stav:** návrh na kontrolu. Technológie vychádzajú z aktuálneho `project.md`; pred implementáciou ich treba porovnať s existujúcim projektom.

---

## 1. Cieľ a rozsah

**Cieľ:** Mobilná aplikácia na zaznamenávanie silových tréningov, správu katalógu cvikov a sledovanie základného progresu.

**V rozsahu MVP:**

- vytvorenie tréningu a pridanie cvikov,
- zaznamenanie sérií, opakovaní, váhy a poznámky,
- výber cvikov z katalógu a import katalógu z Excel súboru,
- pripojenie fotky k tréningu,
- história a detail uložených tréningov,
- základné štatistiky progresu,
- vizuálne zobrazenie zapojených svalov spredu a zozadu,
- lokálne ukladanie údajov v zariadení.

**Mimo rozsahu:** používateľské účty, cloudová synchronizácia, sociálne funkcie, GPS, výživa a automatické odporúčania.

Rozsah funkcií a číslovanie sa riadia aktuálnou verziou `SPEC.md`. Ak sa požiadavka zmení, najprv sa upraví `SPEC.md`, potom tento dokument a nakoniec implementácia.

---

## 2. Architektúra

Aplikácia bude rozdelená na tri časti:

- **Používateľské rozhranie:** React Native obrazovky a spoločné komponenty. Obrazovky zobrazujú stav aplikácie a odovzdávajú používateľské akcie aplikačnej logike.
- **Aplikačná logika:** služby pre tréningy, katalóg cvikov, import, progres a validáciu.
- **Lokálna dátová vrstva:** repozitáre na čítanie a zápis tréningov, cvikov a fotiek. Štruktúrované údaje sa ukladajú do AsyncStorage a fotky do úložiska aplikácie cez Expo FileSystem.

Tok údajov:

1. Používateľ vykoná akciu na obrazovke.
2. Obrazovka zavolá príslušnú aplikačnú službu.
3. Služba overí a spracuje údaje.
4. Repozitár uloží alebo načíta dáta.
5. Obrazovka zobrazí aktualizovaný stav alebo zrozumiteľnú chybu.

### Rozhodnutia

- **Bez backendu:** MVP nevyžaduje server ani používateľské účty.
- **Lokálne dáta:** záznamy tréningov a katalóg cvikov sa ukladajú v zariadení.
- **Oddelenie úložiska od obrazoviek:** obrazovky nesiahajú priamo do AsyncStorage. Používajú repozitáre, aby sa neskôr dalo úložisko zmeniť bez prepisovania celej aplikácie.
- **Fotky sa ukladajú ako súbory:** do uloženého tréningu sa zapisuje cesta k lokálnej kópii fotky, nie jej obrazové dáta.
- **Import Excelu neprepisuje katalóg potichu:** aplikácia najprv súbor načíta a zobrazí výsledok; až potom používateľ potvrdí import.
- **Metrické jednotky:** ako predvolená váhová jednotka sa navrhuje kilogram.
- **Bez priebežného GPS:** aplikácia nepoužíva polohu telefónu.

---

## 3. Štruktúra projektu

Odporúčaná štruktúra pre React Native a Expo:

```text
src/
├── app/                       navigácia a vstupné body obrazoviek
├── components/                spoločné komponenty a formulárové prvky
├── features/
│   ├── workouts/
│   │   ├── screens/           zoznam, detail, vytvorenie/upravenie tréningu
│   │   ├── components/        karta tréningu, cvik v tréningu, riadok série
│   │   ├── workoutService.js
│   │   └── workoutValidation.js
│   ├── exercises/
│   │   ├── screens/           katalóg a import
│   │   ├── exerciseImport.js
│   │   ├── exerciseService.js
│   │   └── exerciseValidation.js
│   ├── progress/
│   │   ├── screens/           prehľad štatistík a progresu cviku
│   │   └── progressService.js
│   └── muscles/
│       ├── MuscleMap.js       SVG postava spredu a zozadu
│       └── muscleMapping.js   mapovanie cvikov na svalové partie
├── data/
│   ├── repositories/
│   │   ├── workoutRepository.js
│   │   ├── exerciseRepository.js
│   │   └── photoRepository.js
│   ├── storage/
│   │   ├── storageAdapter.js
│   │   └── storageMigrations.js
│   └── models/
├── theme/                     farby, typografia, rozostupy
└── utils/                     dátumy, jednotky a formátovanie

assets/
├── muscles/
│   ├── front.svg
│   └── back.svg
└── app-icon/

app.json
package.json
```

Názvy adresárov sa môžu prispôsobiť existujúcemu repozitáru. Podstatné je oddeliť obrazovky, aplikačné pravidlá a prístup k lokálnym dátam.

---

## 4. Dátový model

### 4.1 Prehľad vzťahov

- Jeden tréning obsahuje nula alebo viac cvikov.
- Každý cvik v tréningu obsahuje jednu alebo viac sérií.
- Cvik môže byť použitý vo viacerých tréningoch.
- Tréning môže mať jednu alebo viac fotiek.
- Cvik môže byť priradený k jednej alebo viacerým svalovým partiám.

### 4.2 Modely

#### `Workout`

- `id` — jedinečný identifikátor.
- `name` — voliteľný názov tréningu.
- `startedAt` — dátum a čas začiatku.
- `endedAt` — dátum a čas ukončenia, ak sa začiatok a koniec evidujú samostatne.
- `notes` — voliteľná poznámka k celému tréningu.
- `status` — napríklad `completed`; stav `in_progress` sa použije iba vtedy, ak aplikácia podporí rozpracované tréningy.
- `createdAt`, `updatedAt` — čas vytvorenia a poslednej zmeny.

#### `Exercise`

- `id`
- `name`
- `source` — napríklad `built_in` alebo `imported`.
- `equipment` — voliteľné vybavenie.
- `muscles` — identifikátory svalových partií, ktoré cvik zapája.
- `createdAt`

#### `WorkoutExercise`

- `id`
- `workoutId`
- `exerciseId`
- `position` — poradie cviku v tréningu.
- `notes` — voliteľná poznámka k cviku.

#### `WorkoutSet`

- `id`
- `workoutExerciseId`
- `setNumber`
- `weight` — váha; význam a povinnosť hodnoty treba potvrdiť v otvorených otázkach.
- `repetitions`
- `notes` — voliteľná poznámka k sérii.
- `completedAt` — voliteľný čas dokončenia série.

#### `WorkoutPhoto`

- `id`
- `workoutId`
- `localUri` — cesta ku kópii fotky v úložisku aplikácie.
- `createdAt`

#### `Muscle`

- `id` — stabilný identifikátor, napríklad `chest` alebo `quadriceps`.
- `name` — slovenský názov zobrazovaný používateľovi.
- `view` — `front`, `back` alebo `both`.

### 4.3 Formát uložených dát

AsyncStorage ukladá textové hodnoty. Každý repozitár preto serializuje a deserializuje svoje dáta ako JSON.

Navrhované kľúče:

| Kľúč | Obsah |
|---|---|
| `fitnotes:storageVersion` | Verzia formátu lokálnych dát. |
| `fitnotes:workouts` | Zoznam tréningov vrátane cvikov a sérií. |
| `fitnotes:exercises` | Katalóg vstavaných a importovaných cvikov. |
| `fitnotes:settings` | Jednotky a používateľské nastavenia. |

Fotky sa neukladajú do AsyncStorage. Uložia sa ako súbory a v `WorkoutPhoto` sa uchová ich lokálna cesta.

### 4.4 Ukladanie a migrácie

- Zápis do úložiska prebieha cez repozitáre.
- Zápis sa serializuje tak, aby sa dve súbežné zmeny navzájom neprepísali.
- Pri čítaní sa dáta overia. Poškodené dáta sa nesmú zobraziť ako platné záznamy bez upozornenia.
- `storageVersion` umožní v budúcnosti upraviť formát dát.
- Pri zmene formátu sa vytvorí migrácia a zachová sa možnosť načítať existujúce záznamy.

**Poznámka:** AsyncStorage je vhodný pre menšie množstvo štruktúrovaných dát. Ak katalóg alebo história výrazne narastú, odporúča sa prechod na SQLite cez repozitáre bez zmeny používateľského rozhrania.

---

## 5. Rozhrania modulov

Návrhové signatúry v JavaScripte. Možno ich upraviť podľa existujúcej štruktúry projektu.

### 5.1 WorkoutRepository

```js
export const workoutRepository = {
  async getAll() {},
  async getById(workoutId) {},
  async save(workout) {},
  async delete(workoutId) {},
  async addPhoto(workoutId, photoUri) {},
  async removePhoto(workoutId, photoId) {},
};
```

### 5.2 ExerciseRepository

```js
export const exerciseRepository = {
  async getAll() {},
  async search(query) {},
  async importMany(exercises, options) {},
  async getById(exerciseId) {},
};
```

`importMany` musí vedieť spracovať duplicity. Predvolený návrh je rozpoznať duplicitu podľa normalizovaného názvu a umožniť používateľovi potvrdiť, či sa existujúci katalóg nahradí alebo doplní.

### 5.3 WorkoutService

```js
export const workoutService = {
  createWorkout(input) {},
  addExercise(workout, exercise) {},
  addSet(workoutExercise, setInput) {},
  updateSet(workoutExercise, setId, changes) {},
  removeSet(workoutExercise, setId) {},
  validateWorkout(workout) {},
  calculateWorkoutSummary(workout) {},
};
```

### 5.4 ExerciseImport

```js
export const exerciseImport = {
  async pickFile() {},
  async parseFile(fileUri) {},
  validateRows(rows) {},
  normalizeExercise(row) {},
};
```

Import načíta iba očakávané údaje; nepoužíva vzorce ani makrá zo súboru. Podporovaný formát a stĺpce sa určia podľa otvorenej otázky O2.

### 5.5 ProgressService

```js
export const progressService = {
  getWorkoutCount(workouts, range) {},
  getExerciseHistory(workouts, exerciseId) {},
  getWeightProgress(workouts, exerciseId) {},
  getRepetitionProgress(workouts, exerciseId) {},
  getMuscleSummary(workout) {},
};
```

---

## 6. Spracovanie hlavných tokov

### 6.1 Vytvorenie a uloženie tréningu

1. Používateľ otvorí možnosť **Nový tréning**.
2. Aplikácia vytvorí lokálny koncept tréningu.
3. Používateľ pridá cvik z katalógu.
4. Pri cviku pridá jednu alebo viac sérií.
5. Aplikácia validuje vstupy a uloží zmeny cez `WorkoutRepository`.
6. Po úspešnom uložení zobrazí potvrdenie a tréning sa objaví v histórii.

Ak sa uloženie nepodarí, aplikácia zachová rozpracovaný obsah v pamäti obrazovky a zobrazí chybu s možnosťou skúsiť uloženie znova.

### 6.2 Import cvikov z Excelu

1. Používateľ otvorí **Cviky → Importovať z Excelu**.
2. `DocumentPicker` zobrazí systémový výber súboru.
3. Aplikácia načíta obsah súboru pomocou `FileSystem`.
4. `SheetJS` parsuje podporovaný hárok.
5. Aplikácia skontroluje hlavičky, názvy cvikov a svalové partie.
6. Zobrazí náhľad: počet platných riadkov, chyby a duplicity.
7. Používateľ import potvrdí.
8. `ExerciseRepository` uloží cviky lokálne a aplikácia oznámi výsledok.

Pri chybe formátu sa import zastaví bez čiastočného alebo tichého prepísania katalógu.

### 6.3 Pripojenie fotky

1. Používateľ v detaile alebo editore tréningu vyberie **Pridať fotku**.
2. `ImagePicker` otvorí galériu alebo systémový výber médií.
3. Aplikácia skopíruje vybranú fotku do úložiska aplikácie.
4. `PhotoRepository` uloží cestu k fotke a prepojenie s tréningom.
5. Ak kopírovanie zlyhá, aplikácia oznámi chybu a tréning ponechá bez fotky.

Odstránenie fotky z tréningu odstráni aj jej lokálnu kópiu, ak ju už nepoužíva iný záznam.

### 6.4 Zobrazenie svalov

1. Aplikácia načíta cviky v tréningu a ich priradené svalové partie.
2. `ProgressService` alebo samostatný `MuscleMappingService` vytvorí množinu svalov, ktoré treba zvýrazniť.
3. `MuscleMap` zobrazí postavu spredu a zozadu.
4. Svaly bez priradeného identifikátora sa nezvýraznia.
5. Rozhranie poskytne aj textový zoznam svalových partií, aby informácia nebola dostupná iba farbou.

### 6.5 Výpočet progresu

- História konkrétneho cviku sa zostaví z dokončených tréningov zoradených podľa dátumu.
- Pri každom tréningu sa zobrazia zaznamenané série a ich hodnoty.
- Graf váhy a graf opakovaní používajú rovnaký identifikátor cviku.
- Ak používateľ nemá dostatok záznamov, aplikácia zobrazí prázdny stav namiesto prázdneho grafu.
- Konkrétne definície štatistík, napríklad objem tréningu alebo osobný rekord, treba potvrdiť pred implementáciou.

---

## 7. Validácia a chybové stavy

### 7.1 Validácia údajov

- Názov cviku nesmie byť prázdny.
- Opakovania musia byť celé nezáporné číslo.
- Váha musí byť nezáporné číslo, ak je pri danom cviku povinná.
- Poznámka je voliteľná a má mať praktický limit dĺžky.
- Tréning musí obsahovať aspoň jeden cvik, aby sa dal dokončiť.
- Čísla sa pri zobrazení formátujú podľa miestnych nastavení zariadenia; v úložisku sa uchovávajú ako číselné hodnoty.

### 7.2 Chybové stavy

| Situácia | Správanie |
|---|---|
| AsyncStorage nie je dostupný alebo zápis zlyhá | Zobraziť chybu, neoznačiť záznam ako uložený a umožniť opakovanie. |
| Excel súbor nemá očakávané stĺpce | Zobraziť požadovaný formát a nevykonať import. |
| Excel obsahuje neplatné riadky | Ukázať počet a dôvod chybných riadkov; používateľ rozhodne, či importovať platné riadky. |
| Excel obsahuje duplicity | Ukázať duplicity a použiť zvolenú politiku importu. |
| Používateľ odmietne prístup k fotkám | Umožniť pokračovať bez fotky. |
| Fotka už nie je dostupná | Zobraziť náhradný stav a ponúknuť odstránenie neplatného odkazu. |
| Cvik nemá svalové mapovanie | Zobraziť cvik bez zvýraznených svalov a bez chyby aplikácie. |
| História cviku je prázdna | Zobraziť informáciu, že zatiaľ nie sú dostupné údaje o progrese. |

---

## 8. Obrazovky a navigácia

Navigačná knižnica sa prispôsobí tomu, čo už používa projekt. Ak ešte nebola zvolená, odporúča sa konzistentná navigácia určená pre Expo a React Native.

| Obrazovka | Obsah |
|---|---|
| **Prehľad** | Akcia na začatie tréningu, posledné tréningy a stručné zhrnutie aktivity. |
| **Tréningy** | História tréningov zoradená od najnovšieho. |
| **Nový/upraviť tréning** | Názov, dátum, pridávanie cvikov, sérií, váhy, opakovaní a poznámok. |
| **Detail tréningu** | Zoznam cvikov a sérií, fotky, svalová mapa a akcie na úpravu alebo odstránenie. |
| **Cviky** | Katalóg, vyhľadávanie a akcia na import z Excelu. |
| **Náhľad importu** | Súbor, počet platných cvikov, duplicity, chyby a potvrdenie importu. |
| **Progres cviku** | História výkonu pri vybranom cviku a dostupné grafy. |
| **Profil/nastavenia** | Jednotky a prípadné nastavenia aplikácie; bez účtov v MVP. |

### Navigačné zásady

- Hlavná akcia na začatie tréningu má byť ľahko dostupná.
- Pri návrate z výberu cviku sa zachová rozpracovaný tréning.
- Odstránenie tréningu alebo fotky vyžaduje potvrdenie.
- Obrazovky podporujú menšie mobilné displeje a ovládanie jednou rukou.
- Svalová mapa má mať aj textový ekvivalent a nesmie sa spoliehať iba na farbu.

---

## 9. Prístup k súborom a povolenia

| Funkcia | Návrh správania |
|---|---|
| Výber Excel súboru | Použiť `Expo Document Picker` a systémový výber súborov. |
| Čítanie Excel súboru | Použiť `Expo FileSystem` a `xlsx`; obmedziť načítanie na podporované formáty. |
| Výber fotky | Použiť `Expo Image Picker` alebo systémový výber médií. |
| Uloženie fotky | Skopírovať vybraný súbor do priečinka aplikácie a uložiť jeho URI. |
| Poloha/GPS | Aplikácia ich v MVP nevyžaduje. |

Oprávnenia sa žiadajú až v okamihu, keď používateľ použije danú funkciu. Ak platforma používa systémový výber dokumentov alebo fotiek, využíva sa jeho prístup namiesto požiadavky na široký prístup ku všetkým súborom alebo médiám.

---

## 10. Hraničné prípady a ochrana dát

| Situácia | Správanie |
|---|---|
| Používateľ aplikáciu zatvorí počas úprav | Uložené zmeny zostanú zachované. Správanie konceptu tréningu treba potvrdiť. |
| Používateľ odinštaluje aplikáciu | Lokálne dáta sa môžu stratiť; MVP nezahŕňa zálohu do cloudu. |
| Importovaný cvik sa použije v staršom tréningu | Odstránenie cviku z katalógu nesmie zneplatniť historický tréning; názov a potrebné údaje cviku sa zachovajú v zázname alebo ako historická snímka. |
| Používateľ odstráni tréning | Zobrazí sa potvrdenie; po potvrdení sa odstránia aj fotky, ktoré používa iba tento tréning. |
| Excel obsahuje rovnaký cvik viackrát | Aplikácia zobrazí duplicity a uplatní potvrdenú politiku importu. |
| Nedostatok voľného miesta pre fotku | Fotka sa nepripojí, používateľ dostane vysvetlenie a tréning zostane uložený. |
| Zmena formátu uložených dát | Použije sa migrácia podľa `storageVersion`; pri nepodporovanej verzii sa dáta nesmú potichu prepísať. |

---

## 11. Riziká

| Riziko | Dopad | Zmiernenie |
|---|---|---|
| AsyncStorage nie je vhodný pre veľmi veľké katalógy alebo históriu | Pomalé načítanie a ukladanie | Udržať úložisko za repozitármi a podľa potreby prejsť na SQLite. |
| Excel súbory majú rôzne hlavičky a formáty | Import nemusí fungovať pri všetkých súboroch | Definovať vzorový súbor a validovať hlavičky pred importom. |
| URI fotky prestane po čase fungovať | Fotka sa nezobrazí v tréningu | Skopírovať fotku do úložiska aplikácie a uložiť lokálnu cestu. |
| Cviky nemajú jednotné identifikátory svalov | Nesprávne alebo chýbajúce svalové mapy | Používať stabilné identifikátory svalov a validovať mapovanie pri importe. |
| Zmena alebo odstránenie cviku poškodí históriu | Staršie tréningy stratia názvy alebo svalové údaje | Uchovať historický názov a potrebné údaje cviku priamo pri použití v tréningu. |
| Používateľ príde o zariadenie alebo odinštaluje aplikáciu | Strata lokálnych dát | Jasne uviesť lokálny charakter MVP; export a zálohu zvážiť ako budúce rozšírenie. |

---

## 12. Konfigurácia a závislosti

Technologické rozhodnutia podľa aktuálneho `project.md`:

| Oblasť | Technológia |
|---|---|
| Mobilná aplikácia | React Native + Expo |
| Jazyk | JavaScript |
| Lokálne dáta | AsyncStorage |
| Výber dokumentov | Expo Document Picker |
| Práca so súbormi | Expo FileSystem |
| Čítanie Excelu | SheetJS (`xlsx`) |
| Výber fotiek | Expo Image Picker |
| Vektorová svalová mapa | React Native SVG |
| Vývoj | Node.js, npm a Expo |

Verzie balíkov majú zodpovedať použitému Expo SDK. Nainštalované verzie sa majú overiť v existujúcom `package.json`; tento návrh ich zámerne nezamyká.

---

## 13. Overenie požiadaviek

Overenie sa má riadiť akceptačnými kritériami v `SPEC.md`. Odporúčané skupiny kontrol:

| Oblasť | Čo overiť |
|---|---|
| Tréningy | Vytvorenie, pridanie cvikov a sérií, uloženie, úprava a odstránenie. |
| Lokálne dáta | Záznamy zostanú po zatvorení a opätovnom otvorení aplikácie. |
| Import | Platný súbor, chýbajúce stĺpce, prázdne riadky, duplicity a poškodený súbor. |
| Fotky | Výber, uloženie lokálnej kópie, zobrazenie a odstránenie. |
| Progres | Správne zoradenie podľa dátumu a zobrazenie prázdneho stavu. |
| Svaly | Správne mapovanie cvikov na prednú a zadnú stranu postavy. |
| Rozhranie | Použiteľnosť na úzkom displeji, čitateľnosť a textové alternatívy svalovej mapy. |

Automatizované testy majú pokrývať validáciu, import a výpočty progresu. Manuálne overenie má pokrývať výber súborov, výber fotiek a správanie na podporovaných zariadeniach.

---

## 14. Poradie implementácie

### Krok 1 – Preskúmanie projektu a základná štruktúra

- Overiť aktuálny Expo projekt, navigáciu a nainštalované balíky.
- Doplniť oddelenie obrazoviek, služieb a repozitárov.
- Vytvoriť základné navigačné obrazovky.

**Hotovo, keď:** aplikácia sa spustí a používateľ sa vie dostať medzi hlavnými sekciami.

### Krok 2 – Lokálne úložisko a dátové modely

- Zaviesť modely tréningu, cviku, série a fotky.
- Implementovať repozitáre nad AsyncStorage.
- Pridať verziu lokálneho formátu dát a základné validácie.

**Hotovo, keď:** testovací tréning sa uloží, načíta a zostane po reštarte aplikácie.

### Krok 3 – Katalóg cvikov a import Excelu

- Zobraziť katalóg a pridať vyhľadávanie.
- Definovať podporované hlavičky Excelu.
- Implementovať výber súboru, parsovanie, validáciu, náhľad a potvrdenie importu.

**Hotovo, keď:** platný súbor sa importuje a neplatný súbor zobrazí zrozumiteľnú chybu bez poškodenia katalógu.

### Krok 4 – Zaznamenávanie tréningu

- Implementovať vytvorenie a úpravu tréningu.
- Pridávať cviky a série s váhou, opakovaniami a poznámkami.
- Ukladať zmeny a zobrazovať potvrdenie.

**Hotovo, keď:** používateľ vytvorí tréning s viacerými cvikmi a sériami a po opätovnom otvorení ho nájde.

### Krok 5 – História a detail tréningu

- Zobraziť tréningy od najnovšieho.
- Implementovať detail, úpravu a odstránenie tréningu.
- Zabezpečiť, aby zmena katalógu nepoškodila historické záznamy.

**Hotovo, keď:** používateľ vie otvoriť a upraviť uložený tréning a odstránenie vyžaduje potvrdenie.

### Krok 6 – Fotky k tréningu

- Implementovať výber fotky.
- Kopírovať fotku do úložiska aplikácie.
- Zobrazovať a odstraňovať fotku v detaile tréningu.

**Hotovo, keď:** fotka zostane dostupná po zatvorení aplikácie a možno ju odstrániť samostatne od tréningu.

### Krok 7 – Progres a svalové mapy

- Implementovať históriu výkonu podľa cviku.
- Zobraziť základné grafy alebo prehľady.
- Pripraviť SVG postavu spredu a zozadu.
- Priradiť cviky k svalovým identifikátorom a pridať textový zoznam svalov.

**Hotovo, keď:** používateľ vidí dostupný progres a svaly zodpovedajú cvikom v tréningu.

### Krok 8 – Záverečné zosúladenie so špecifikáciou

- Prejsť každé akceptačné kritérium v `SPEC.md`.
- Overiť import, fotky, lokálne ukladanie a zobrazenie na cieľových platformách.
- Aktualizovať `SPEC.md` a tento dokument, ak sa počas implementácie schválili zmeny.

---

## 15. Otvorené otázky

| Otázka | Návrh riešenia |
|---|---|
| **O1** Ktoré platformy sú cieľom MVP? | Potvrdiť iPhone, Android alebo obe platformy a podľa toho overiť Expo moduly. |
| **O2** Aké stĺpce obsahuje Excel katalóg? | Určiť povinný názov cviku a formát svalových partií; pripraviť vzorový súbor. |
| **O3** Má import katalóg nahradiť alebo doplniť? | Predvolene katalóg doplniť a duplicity zobraziť pred potvrdením. |
| **O4** Je váha povinná pri každej sérii? | Povoliť prázdnu váhu pre cviky s vlastnou hmotnosťou; potvrdiť v špecifikácii. |
| **O5** Ako definovať základné štatistiky progresu? | Začať počtom tréningov a vývojom váhy a opakovaní pri cviku. |
| **O6** Môže mať tréning viac fotiek? | Navrhovaný dátový model ich podporuje; potvrdiť, či to patrí do MVP. |
| **O7** Má sa rozpracovaný tréning automaticky ukladať? | Odporúčané je ukladať priebežne ako koncept, aby používateľ nestratil tréning po zatvorení aplikácie. |
| **O8** Má aplikácia umožniť vlastné cviky? | Rozhodnúť, či MVP podporí ručné pridanie okrem vstavaných a importovaných cvikov. |
| **O9** Ktoré svalové partie budú v prvej verzii? | Pripraviť pevný zoznam ID a slovenských názvov pre obe strany postavy. |
| **O10** Má byť súčasťou MVP export alebo záloha? | Aktuálny rozsah ich neobsahuje; lokálne dáta sa môžu pri odinštalovaní stratiť. |
``` ``
