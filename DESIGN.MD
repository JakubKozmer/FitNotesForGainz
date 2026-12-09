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

Aplikácia bude rozdelená na používateľské rozhranie, aplikačnú logiku a lokálnu dátovú vrstvu.

```mermaid
flowchart TB
    subgraph UI["Používateľské rozhranie"]
        SC["Obrazovky React Native"] --> VM["Stav obrazoviek"]
        VM --> NAV["Navigácia"]
    end

    subgraph APP["Aplikačná logika"]
        WS["WorkoutService"]
        ES["ExerciseCatalogService"]
        PS["ProgressService"]
        VS["Validation"]
    end

    subgraph DATA["Lokálna dátová vrstva"]
        WR["WorkoutRepository"]
        ER["ExerciseRepository"]
        PR["PhotoRepository"]
        AS["AsyncStorage"]
        FS["Expo FileSystem"]
    end

    subgraph DEVICE["Systém zariadenia"]
        DP["Expo Document Picker"]
        IP["Expo Image Picker"]
    end

    VM --> WS & ES & PS
    WS --> VS & WR & PR
    ES --> ER
    PS --> WR
    WR --> AS
    ER --> AS
    PR --> FS
    DP --> ES
    IP --> PR
