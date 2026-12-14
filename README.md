# 💡 Ultimate Vacuum Control

Automate your robot vacuum in Home Assistant with fixed times, optional `schedule` helpers, multi-person presence detection (`person.*`, `zone.home`, or both), quiet hours (Do Not Disturb), guest mode, vacation mode, daily run limits, minimum run intervals, and dock-triggered filter maintenance alerts.

All helpers (`counter`, `input_boolean`, `schedule`) are optional.

[🇩🇪 Deutsche Version](#deutsche-version)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fquadratkaktus%2Fha-ultimate-vacuum-control%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fautomation%2Fquadratkaktus%2Fultimate_vacuum_control.yaml)

## ✨ Features

* **Standard Mode:** Fixed start time, optional `schedule` helper, both, or disabled.
* **Presence & Forced Start:** Wait for everyone to leave (with configurable delay) or enforce a latest forced start time. Supports `person.*`, `zone.home`, or mixed setups.
* **Leave-Home Option:** Optionally start when the last person leaves (respecting quiet hours, intervals, daily limits, modes, and cutoffs).
* **Limits & Cooldown:** Daily run cap (reset at `00:00:00`) and minimum interval between automatic runs.
* **Quiet Hours (Do Not Disturb):** Block starts during quiet hours and optionally return an active vacuum to the dock.
* **Guest Mode:** Skip runs, use an alternative start time when away, or enforce a guest deadline.
* **Vacation Mode:** Dedicated start time and/or optional `schedule` helper.
* **Smart Filter Notifications:**
  * Sent after returning to the dock (`cleaning` / `returning` → `docked`) once the filter counter exceeds the limit.
  * Delivery timing: **Immediately when vacuum returns to dock** (`docked_immediate`) or **When someone is back home** (`docked_when_home`).
  * Language selector (**English** / **Deutsch**) with the vacuum's friendly name in the title.
  * Actionable **Filter cleared / Filter geleert** button to reset the counter and clear the tag.
  * Automatic `notify.mobile_app_*` action resolution for selected notification targets (fixed in **v1.2**).
  * Safe handling when optional helpers are left empty.

## 🧩 Optional Helpers

Create only what you need under **Settings → Devices & Services → Helpers** ([Helpers redirect](https://my.home-assistant.io/redirect/helpers/)):

* **Counter (`counter`):** Filter counter and/or daily runs counter.
* **Toggle (`input_boolean`):** Guest mode and/or vacation mode.
* **Schedule (`schedule`):** Standard and/or vacation schedule.

## 📦 Installation & Updates

1. Click the **Import Blueprint** badge above or copy `blueprints/automation/quadratkaktus/ultimate_vacuum_control.yaml`.
2. Create an automation from the blueprint and set your vacuum entity.
3. To update, re-import under **Settings → Automations & Scenes → Blueprints**.

## 📋 Changelog

* **v1.3:** Dock-triggered filter alerts (`docked`), delivery timing selector (`docked_immediate` / `docked_when_home`), and unified arrival detection for `person.*` and `zone.home`.
* **v1.2:** Fixed `notify.mobile_app_*` action resolution for notification targets.
* **v1.1:** Added notification language selector (**English** / **Deutsch**), vacuum friendly name in titles, and safer empty-helper handling.
* **v1.0:** Initial release.
*
## Deutsche Version

# 💡 Ultimate Vacuum Control

Automatisiert deinen Saugroboter in Home Assistant mit festen Zeiten, optionalen `schedule`-Helfern, Anwesenheitserkennung (`person.*`, `zone.home` oder beides gemischt), Ruhezeiten (Bitte nicht stören), Gästermodus, Urlaubsmodus, Tageslimit, Mindestabstand zwischen Fahrten und Filterwartungs-Benachrichtigungen nach Rückkehr zur Station.

Alle Helfer (`counter`, `input_boolean`, `schedule`) sind optional.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fquadratkaktus%2Fha-ultimate-vacuum-control%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fautomation%2Fquadratkaktus%2Fultimate_vacuum_control.yaml)

## ✨ Funktionen

* **Standardmodus:** Feste Startzeit, optionaler `schedule`-Helfer, beides oder deaktiviert.
* **Anwesenheit & Zwangsstart:** Wartet auf Abwesenheit (mit Verzögerung) oder erzwingt einen spätesten Start. Unterstützt `person.*`, `zone.home` und Mischformen.
* **Start beim Verlassen:** Startet optional, wenn die letzte Person geht (unter Beachtung von Ruhezeiten, Intervallen, Limits, Modi und Zeitfenstern).
* **Limits & Mindestabstand:** Tageslimit (Reset um `00:00:00`) und Mindestzeit zwischen automatischen Fahrten.
* **Ruhezeiten:** Blockiert Starts und schickt einen aktiven Roboter bei Beginn optional zur Station zurück.
* **Gästermodus:** Fahrten überspringen, alternative Startzeit bei Abwesenheit nutzen oder Frist erzwingen.
* **Urlaubsmodus:** Eigene Startzeit und/oder optionaler `schedule`-Helfer.
* **Smarte Filter-Benachrichtigungen:**
  * Auslösung erst nach Rückkehr zur Station (`cleaning` / `returning` → `docked`), wenn das Filterlimit überschritten ist.
  * Versandzeitpunkt: **Sofort bei Rückkehr zur Station** (`docked_immediate`) oder **Wenn jemand wieder zu Hause ist** (`docked_when_home`).
  * Sprachwahl (**English** / **Deutsch**) inklusive Saugroboter-Name im Titel.
  * Interaktiver **Filter geleert / Filter cleared**-Button zum Zurücksetzen des Zählers und Löschen der Meldung.
  * Automatische Auflösung auf `notify.mobile_app_*`-Aktionen für ausgewählte Ziele (behoben in **v1.2**).
  * Fehlerfreie Verarbeitung leer gelassener optionaler Helfer.

## 🧩 Optionale Helfer

Lege nur an, was du brauchst unter **Einstellungen → Geräte & Dienste → Helfer** ([Helfer-Direktlink](https://my.home-assistant.io/redirect/helpers/)):

* **Zähler (`counter`):** Filterzähler und/oder Tageszähler.
* **Schalter (`input_boolean`):** Gästermodus und/oder Urlaubsmodus.
* **Zeitplan (`schedule`):** Standard- und/oder Urlaubszeitplan.

## 📦 Installation & Updates

1. Klicke oben auf den **Import Blueprint**-Button oder kopiere `blueprints/automation/quadratkaktus/ultimate_vacuum_control.yaml`.
2. Erstelle eine Automation aus dem Blueprint und wähle deinen Saugroboter aus.
3. Für Updates den Blueprint unter **Einstellungen → Automationen & Szenen → Blueprints** neu importieren.

## 📋 Changelog

* **v1.3:** Filterwarnungen bei Rückkehr zur Station (`docked`), Versandzeitpunkt (`docked_immediate` / `docked_when_home`) und einheitliche Heimkehr-Erkennung für `person.*` sowie `zone.home`.
* **v1.2:** Auflösung der `notify.mobile_app_*`-Aktionen für Benachrichtigungsziele korrigiert.
* **v1.1:** Sprachwahl (**English** / **Deutsch**), Saugroboter-Name im Titel und sicherer Umgang mit leeren Helfern.
* **v1.0:** Erste Version.
