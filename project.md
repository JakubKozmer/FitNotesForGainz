# FitNotesForMoreGainz

## Aký problém riešim

Ľuďom, ktorí cvičia v posilňovni, chýba jednoduchý spôsob, ako si zapisovať tréningy a sledovať svoj silový progres. Keď si nepamätajú použité váhy a počet opakovaní, ťažšie nadviažu na predchádzajúci tréning a zistia, či sa zlepšujú.

## Kto sú moji používatelia

- **Začiatočníci v posilňovni:** chcú si jednoducho zaznamenať cviky, série, opakovania a váhy.
- **Mierne pokročilí cvičenci:** chcú si prezerať históriu tréningov a sledovať vývoj svojho výkonu.
- **Ľudia, ktorí chcú mať tréningový denník v mobile:** potrebujú rýchlo pridať tréning bez papierových poznámok alebo samostatných tabuliek.

## Ako chcem problém vyriešiť (MVP)

Používateľ si v mobilnej aplikácii vytvorí tréning, pridá cviky a zaznamená svoj výkon. Tréningy sa ukladajú lokálne v zariadení.

Funkcie MVP:

1. **Vytvorenie tréningu:** používateľ vytvorí tréning a pridá k nemu cviky.
2. **Záznam sérií:** pri cviku zaznamená série, počet opakovaní, použitú váhu a voliteľnú poznámku.
3. **Fotka k tréningu:** používateľ môže k tréningu pripojiť fotku z galérie.
4. **Načítanie katalógu cvikov z Excelu:** používateľ vyberie Excel súbor zo zariadenia a načíta z neho cviky do ponuky.
5. **Výber cvikov:** používateľ vyberie cvik z katalógu pri vytváraní alebo úprave tréningu.
6. **Zobrazenie zapojených svalov:** po tréningu aplikácia zobrazí zapojené svaly na postave spredu a zozadu podľa údajov priradených ku cvikom.
7. **História tréningov:** používateľ si prezrie uložené tréningy a ich podrobnosti.
8. **Základné štatistiky progresu:** používateľ si pozrie základné údaje o vývoji tréningov a výkonu.
9. **Lokálne ukladanie:** tréningy, fotky a načítané cviky sa ukladajú v zariadení bez používateľského účtu a serverovej synchronizácie.

## Čo v MVP nebude (non-goals) a prečo

| Non-goal | Prečo nie |
|---|---|
| **Používateľské účty a synchronizácia medzi zariadeniami** | MVP sa sústredí na osobný tréningový denník ukladaný lokálne. Účty a synchronizácia by vyžadovali server a ďalšiu správu dát. |
| **Apple Health, Health Connect a GPS** | Nie sú potrebné na základné zapisovanie silového tréningu a vyžadujú ďalšie integrácie a povolenia. |
| **Stravovací plán a počítanie kalórií** | Rozšírili by aplikáciu mimo hlavného účelu, ktorým je zaznamenávanie tréningov. |
| **Sociálne funkcie, zdieľanie a súťaže** | MVP sa sústredí na individuálne používanie a osobný progres. |
| **Automatické rozpoznávanie cvikov alebo svalov pomocou AI** | Zapojené svaly sa zobrazia na základe údajov priradených ku cvikom v katalógu. |
| **Komplexné tréningové plány a automatické odporúčania** | V prvej verzii je dôležitejšie spoľahlivo vytvoriť tréning a prezerať jeho históriu. |
| **Cloudová záloha tréningov** | Dáta sa v MVP ukladajú lokálne. Záloha a obnova medzi zariadeniami môžu byť samostatným rozšírením. |

## Aké technológie potrebujem

| Oblasť | Technológia |
|---|---|
| Mobilná aplikácia | React Native a Expo |
| Programovací jazyk | JavaScript |
| Lokálne ukladanie | AsyncStorage |
| Výber dokumentu | Expo Document Picker |
| Prístup k súborom | Expo FileSystem |
| Čítanie Excel súborov | SheetJS (`xlsx`) |
| Výber fotiek | Expo Image Picker |
| Vektorová grafika postavy a svalov | React Native SVG |
| Vývojové prostredie | Node.js, npm a Expo |
| Verziovanie | Git |

### Hardvér a služby telefónu

- **Úložisko zariadenia:** uloženie tréningov, katalógu cvikov a prípadne vybraných fotiek.
- **Galéria alebo výber fotiek:** pripojenie fotky k tréningu.
- **Výber súborov:** načítanie Excel súboru s katalógom cvikov.
- **Internetové pripojenie:** môže byť potrebné pri vývoji alebo inštalácii aplikácie; základné používanie MVP je navrhnuté ako lokálne.

### Potrebné povolenia

- Prístup k fotkám alebo médiám, ak si ho vyžiada použitý spôsob výberu fotky.
- Výber Excel súboru cez systémový výber dokumentov.
- Ďalšie povolenia závisia od cieľových platforiem a konkrétnej konfigurácie Expo.

## Otvorené otázky

- Bude prvá verzia určená pre iPhone, Android alebo obe platformy?
- Má používateľ vyberať Excel súbor pri každom použití, alebo sa katalóg načíta iba raz a uloží sa v aplikácii?
- Aké stĺpce a formát musí Excel súbor obsahovať?
- Majú sa fotky kopírovať do úložiska aplikácie, alebo sa bude ukladať iba odkaz na fotku v zariadení?
- Ktoré štatistiky progresu majú byť súčasťou MVP?
- Má byť možné upravovať alebo mazať už uložené tréningy a cviky?
- Zostanú dáta iba v zariadení, alebo sa neskôr plánuje export či záloha?
