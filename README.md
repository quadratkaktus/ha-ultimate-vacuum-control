# 💡 Ultimate Vacuum Control V1.0 (Home Assistant Blueprint)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FDEIN-USERNAME%2FDEIN-REPO%2Fmain%2Fblueprints%2Fautomation%2Fquadratkaktus%2Fultimate_vacuum_control.yaml)

🇬🇧 **English Description** | 🇩🇪 **[Deutsche Beschreibung](#-deutsche-beschreibung)**

---

## 🇬🇧 English Description

A comprehensive, modular Home Assistant automation blueprint for robot vacuums. Designed to adapt to real-world household routines—whether you want a simple scheduled clean or full multi-person presence detection with guest mode, vacation schedules, quiet hours, daily run limits, and filter maintenance alerts.

**All helpers are 100% optional.** You only need to create helpers for the features you actually want to use.

### ✨ Key Features

* **Flexible Scheduling (Standard Mode):** Trigger cleanings via a fixed time, a `schedule` helper, both, or disable standard schedules entirely.
* **Multi-Person Presence & Forced Start:** Select multiple `person` entities or `zone.home`. Cleaning waits until everyone has left home for a configurable delay—with an optional latest forced start time if someone stays home all day.
* **Always Clean on Leave (Optional):** Optionally start a cleaning run whenever everyone leaves the house (even before the scheduled cleaning time), while still respecting daily limits, minimum intervals, and quiet hours.
* **Daily Run Limit & Minimum Interval:** Limit the maximum number of automatic runs per day and enforce a minimum cooldown period between two runs so the vacuum never starts twice back-to-back.
* **Guest Mode:** Pause automatic cleanings while guests are visiting, switch to an alternative guest cleaning time when everyone leaves, or combine it with a guest-specific forced deadline.
* **Vacation Mode:** Override normal routines with dedicated vacation cleaning times or a separate vacation schedule.
* **Quiet Hours (Do Not Disturb):** Block automatic starts during defined quiet hours (supports overnight spans like `21:00` – `07:30`) and optionally send an active vacuum back to its dock when quiet hours begin.
* **Filter Maintenance & Actionable Notifications:** Track total cleaning runs and send actionable push notifications to one or multiple mobile devices with a one-tap **Filter cleared** reset button.
* **Collapsible UI Sections:** Clean, organized blueprint setup with collapsible sections for advanced options.

### 🛠️ Setup & Optional Helpers

Only the **Vacuum Robot (`vacuum.*`)** entity is required. If you want to use optional features, create the corresponding helpers in Home Assistant under **Settings → Devices & Services → Helpers** ([Open Helpers](https://my.home-assistant.io/redirect/helpers/)):

| Feature | Helper Type | Purpose |
| :--- | :--- | :--- |
| **Filter Maintenance** | `Counter` (`counter`) | Counts completed automatic runs and triggers a maintenance notification once the limit is exceeded. |
| **Daily Run Limit** | `Counter` (`counter`) | Counts automatic runs per day (automatically resets to `0` at `00:00:00`). |
| **Guest Mode** | `Toggle` (`input_boolean`) | Switches the automation into Guest Mode when turned `on`. |
| **Vacation Mode** | `Toggle` (`input_boolean`) | Switches the automation into Vacation Mode when turned `on`. |
| **Custom Schedules** | `Schedule` (`schedule`) | Optional weekly schedules for Standard Mode and/or Vacation Mode. |

### 📋 Blueprint Sections Overview

1. **Devices, Counters & Limits:** Select your vacuum, optional filter/daily counters, max runs per day, minimum time between runs, and the *Always Clean When Everyone Leaves* toggle.
2. **Standard Mode:** Choose activation mode (`Fixed time only`, `Schedule helper only`, `Allow both`, `Disabled`), cleaning time, and optional schedule helper.
3. **Quiet Hours (Do Not Disturb):** Enable/disable quiet hours, set start/end times, and choose whether to send the vacuum back to the dock when quiet hours begin.
4. **Guest Mode:** Assign an optional guest `input_boolean` and choose between skipping cleanings, cleaning at an alternative time when everyone leaves, or forcing a start at a guest deadline.
5. **Vacation Mode:** Assign an optional vacation `input_boolean` with its own activation method, time, and schedule helper.
6. **Presence & Forced Start:** Select household `person` or `zone` entities, absence delay, and the latest forced start time.
7. **Notifications:** Select one or more `notify.mobile_app_*` entities to receive filter maintenance alerts.

---

## 🇩🇪 Deutsche Beschreibung

Ein vielseitiger, modular aufgebauter Home-Assistant-Blueprint für Saugroboter. Entwickelt für echte Haushalts-Abläufe – egal, ob du nur eine einfache zeitgesteuerte Reinigung möchtest oder eine vollautomatische Steuerung mit Mehrpersonen-Anwesenheitserkennung, Gastmodus, Urlaubsmodus, Ruhezeiten, Tageslimits und Filter-Wartungserinnerung.

**Alle Helfer sind zu 100 % optional.** Du musst nur für die Funktionen Helfer anlegen, die du auch wirklich nutzen möchtest.

### ✨ Hauptfunktionen

* **Flexible Zeitsteuerung (Standard-Modus):** Starte Reinigungen über eine feste Uhrzeit, einen Zeitplan-Helfer (`schedule`), beides kombiniert oder deaktiviere den Standard-Zeitplan komplett.
* **Mehrpersonen-Anwesenheit & Zwangsstart:** Wähle mehrere `person`-Entitäten oder `zone.home` aus. Die Reinigung wartet, bis alle Personen das Haus für eine einstellbare Verzögerungszeit verlassen haben – inklusive spätestem Zwangsstart, falls den ganzen Tag jemand zu Hause bleibt.
* **Immer reinigen beim Verlassen (Optional):** Auf Wunsch startet der Roboter immer, sobald alle das Haus verlassen haben (auch vor der eigentlichen Standard-Startzeit) – unter Berücksichtigung von Tageslimit, Mindestabstand und Ruhezeiten.
* **Tageslimit & Mindestabstand:** Begrenze die maximale Anzahl automatischer Fahrten pro Tag und lege eine Mindestwartezeit zwischen zwei Reinigungen fest, damit der Sauger nicht kurz hintereinander zweimal losfährt.
* **Gastmodus:** Pausiere automatische Reinigungen, solange Besuch da ist, nutze eine alternative Startzeit (sobald alle das Haus verlassen) oder kombiniere sie mit einer eigenen Gast-Zwangsstartzeit.
* **Urlaubsmodus:** Überschreibe den Alltag mit eigenen Urlaubs-Reinigungszeiten oder einem separaten Urlaubs-Zeitplan.
* **Ruhezeiten (Do Not Disturb):** Verhindert automatische Starts während definierter Ruhezeiten (unterstützt auch Zeiträume über Mitternacht wie `21:00` – `07:30`) und schickt einen aktiven Sauger auf Wunsch bei Beginn der Ruhezeit zurück zur Ladestation.
* **Filter-Wartung & interaktive Push-Nachrichten:** Zählt die gefahrenen Reinigungen und schickt bei Überschreiten des Limits eine interaktive Benachrichtigung an ein oder mehrere Smartphones – inklusive **Filter geleert**-Button zum direkten Zurücksetzen.
* **Einklappbare UI-Bereiche:** Übersichtliche Oberfläche in Home Assistant mit einklappbaren Sektionen für alle erweiterten Einstellungen.

### 🛠️ Einrichtung & optionale Helfer

Lediglich die Entität deines **Saugroboters (`vacuum.*`)** ist zwingend erforderlich. Für alle optionalen Funktionen kannst du unter **Einstellungen → Geräte & Dienste → Helfer** ([Helfer öffnen](https://my.home-assistant.io/redirect/helpers/)) die passenden Helfer anlegen:

| Funktion | Helfer-Typ | Zweck |
| :--- | :--- | :--- |
| **Filter-Wartung** | `Zähler` (`counter`) | Zählt die durchgeführten automatischen Reinigungen und löst ab dem eingestellten Limit eine Wartungs-Benachrichtigung aus. |
| **Tageslimit** | `Zähler` (`counter`) | Zählt die automatischen Reinigungen pro Tag (wird um `00:00:00` automatisch auf `0` zurückgesetzt). |
| **Gastmodus** | `Schalter` (`input_boolean`) | Aktiviert den Gastmodus, sobald der Schalter auf `An` steht. |
| **Urlaubsmodus** | `Schalter` (`input_boolean`) | Aktiviert den Urlaubsmodus, sobald der Schalter auf `An` steht. |
| **Eigene Zeitpläne** | `Zeitplan` (`schedule`) | Optionale Wochenzeitpläne für den Standard- und/oder Urlaubsmodus. |

### 📋 Übersicht der Blueprint-Bereiche

1. **Devices, Counters & Limits:** Auswahl des Saugroboters, optionale Filter-/Tageszähler, max. Reinigungen pro Tag, Mindestabstand zwischen Fahrten sowie die Option *Always Clean When Everyone Leaves*.
2. **Standard Mode:** Wahl der Aktivierungsmethode (`Fixed time only`, `Schedule helper only`, `Allow both`, `Disabled`), Standard-Startzeit und optionaler Zeitplan-Helfer.
3. **Quiet Hours (Do Not Disturb):** Ruhezeiten aktivieren/deaktivieren, Start- und Endzeit festlegen sowie optionales Zurückschicken zur Ladestation bei Beginn der Ruhezeit.
4. **Guest Mode:** Optionaler Gastmodus-Schalter (`input_boolean`) sowie Wahl zwischen Pausieren, alternativer Startzeit bei Abwesenheit oder alternativem Zwangsstart.
5. **Vacation Mode:** Optionaler Urlaubsmodus-Schalter (`input_boolean`) mit eigener Aktivierungsmethode, Startzeit und Zeitplan-Helfer.
6. **Presence & Forced Start:** Auswahl der Haushaltsmitglieder (`person` / `zone`), Abwesenheits-Verzögerung und spätester Zwangsstart im Standard-Modus.
7. **Notifications:** Auswahl eines oder mehrerer `notify.mobile_app_*`-Ziele für Filter-Wartungshinweise.
