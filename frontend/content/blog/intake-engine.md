---
created_date: 2025-07-10
last_modified_date: 2026-12-28
last_modified_summary: 'Rewritten to say only what the code does: the stream layer, the Kafka bus, the lakehouse, the 37 % figure and the prompt layer described here were never built and are gone. The roadmap table became a table of what is built.'
title: 'Vom Rohdatenfluss zur smarten Entscheidung – unsere Data-Intake-Journey'
date: '2025-07-10'
summary: 'Warum Datenaufnahme der Grundstein jeder Analyse ist – und was DataCat dafür heute kann.'
tags: ['data-ingestion', 'form-builder', 'llm']
---

## Einleitung

Daten sind das Öl des 21. Jahrhunderts – ein abgedroschener Satz.
Rohdaten _alleine_ bringen jedoch keinen Motor zum Laufen. Erst wenn Informationen **bequem erfasst** und **sauber strukturiert** sind, lässt sich mit ihnen arbeiten.

## Unser Intake-Stack auf einen Blick

1. **Formulare** – per Drag-and-Drop gebaut, für menschlichen Input.
2. **Dateien und Webseiten** – Bilder, Dokumente, Audio, Video und Webseiten werden von einem KI-Modell gelesen und strukturiert.
3. **Eigene Prompts** – eine Bild- oder Audioquelle lässt sich mit einer eigenen Frage erneut auswerten.

---

## Warum ist Datenerfassung so wichtig?

### 1. Qualität schlägt Quantität

Ein kleiner, sauberer Datensatz bringt mehr als eine Big-Data-Müllhalde. Durch Validierung _am_ Intake-Punkt verhindern wir Fehler, bevor sie teuer werden.

### 2. Kontext macht Daten wertvoll

Ohne Metadaten weiss auch das beste Modell nichts anzufangen. Deshalb speichern wir zu jeder Quelle, wer sie hochgeladen hat, von welcher Art sie ist und wie weit die Auswertung ist.

---

## Technischer Deep-Dive

### Formular-Ingestion

- **Schema-First**: Jedes Feld besitzt Typ, Constraints und Hilfetext.
- **Edge-Validation**: Client- & Server-Checks verhindern Inkonsistenzen.
- **Zustand Store**: Ein zentrales `useFormBuilderStore` hält Felder & Steps synchron (Drag-and-Drop inklusive!).

### Datei-Ingestion

- Bilder, Dokumente, Videobilder und Webseitentext gehen zur Auswertung an OpenAI.
- Audio wird mit Whisper transkribiert, ebenfalls bei OpenAI.
- Das Ergebnis wird als strukturierter Datensatz zur Quelle gespeichert.

---

## Stand

| Phase        | Ziel                                         | Status          |
| ------------ | -------------------------------------------- | --------------- |
| **MVP**      | Formular-Builder mit statischem Intake       | ✅ gebaut       |
| **Dateien**  | Bilder, Audio, Video und Webseiten auswerten | ✅ gebaut       |
| **Sensoren** | Sensor-Streams                               | ❌ nicht gebaut |

---

## Neugierig geworden?

Am Ende dieser Seite erwartet dich ein Call-to-Action – teste den **Universal Form Builder** noch heute und bring deine eigene Data-Intake-Journey ins Rollen! 🚀
