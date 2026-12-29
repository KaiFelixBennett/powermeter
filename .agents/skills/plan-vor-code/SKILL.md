---
name: plan-vor-code
description: >-
  Erzwungener Plan vor jeder Code-Änderung: sechs Zeilen Ziel, Umfang, NICHT gebaut, Schritte,
  Nachweis, Entscheidungen. Nutze ihn als ersten Schritt bei jeder Programmieraufgabe - neue Datei,
  neue Abhaengigkeit, neue Funktion, API-/Verhaltens-/Schema-Aenderung, Refactoring, Losloeschen,
  "baue mir", "implementiere", "fixe", "richte ein" - und bevor du in einem Auftrag mit mehreren
  Schritten die erste Datei anfasst. Er haelt den Umfang klein (verweist auf anti-over-engineering
  und standalone-tool-check). Nicht fuer reine Fragen, Suchen oder eine einzelne Tippfehlerzeile.
---

# Ohne Plan kein Code

Der Plan ist keine Formalie, sondern die Stelle, an der der Umfang entschieden wird, bevor 300 Zeilen
geschrieben sind. **Die erste Datei-Änderung darf erst nach dem sichtbaren Plan passieren.** Ein im
Kopf geplanter Plan zählt nicht: was nicht dasteht, kann der Mensch nicht korrigieren und die nächste
Sitzung nicht fortsetzen.

## 1. Planpflicht - wann dieser Skill läuft

| Planpflichtig | Kein Plan nötig |
|---|---|
| neue Datei, neues Tool, neues Paket | Frage, Erklärung, Suche, Lesen im Code |
| neue Abhängigkeit, neues Setup, neuer Dienst | einzelne Tippfehler-/Kommentarzeile |
| neue Funktion, neuer Pfad, neue Spalte, neuer Parameter | rein lesbare Korrektur ohne Verhaltensänderung |
| Änderungsreihe über mehr als zwei Dateien | |
| Löschen, Umbau, Refactoring, Migration | |
| unklarer Auftrag ("mach das besser") | |

Zweifel? Plan. Die Kosten sind sechs Zeilen; die Kosten eines falschen Umfangs sind ein Tag.

## 2. Der Plan - dieses Format, keine Prosa

Direkt in der Antwort, vor dem ersten Edit. Nicht länger als nötig; leere Punkte bleiben leer.

```text
PLAN
Ziel:      <ein Satz, aus Sicht des Menschen: was kann er danach, was er vorher nicht konnte>
Umfang:    <Dateien/Orte, die dafür angefasst werden>
NICHT:     <was explizit nicht gebaut wird>
Schritte:  1. ... 2. ... 3. ...   (max. 5, jeder prüfbar)
Nachweis:  <welcher Befehl oder welcher Ablauf zeigt am Ende, dass es funktioniert>
Entscheid: <Annahmen, wo zwei Wege möglich waren>
```

**`NICHT:` ist Pflicht.** Wer nicht aufschreibt, was er weg lässt, baut es trotzdem. Genau hier greifen
`anti-over-engineering` (Umfang: lohnt sich das überhaupt?) und `standalone-tool-check` (Ort: gehört das
in dieses Tool?). Beide in der Planphase lesen, wenn auch nur eine Frage offen ist.

## 3. Nach dem Plan - abarbeiten und beweisen

1. Schritt für Schritt, **eine Datei pro Schritt**, jeder Schritt einzeln geprüft.
2. Nach jedem Schritt der Nachweis zu dem Schritt: Befehl + beobachtete Ausgabe. Sieht gut aus ist kein
   Nachweis.
3. Wird der Plan beim Coden falsch (Annahme stimmt nicht, Weg geht nicht): **halten, Plan nachziehen,
   weiterbauen** - nicht still woanders hin bauen. Eine neue Annahme trägt `Entscheid:`. Nur eine
   echte Entscheidung, die ausschließlich der Mensch treffen kann (Designrichtung, etwas Verwerfen),
   unterbricht und wird gefragt.
4. **Der Plan ist kein Halt und keine Rückfrage.** Er wird geschrieben und abgearbeitet, nicht
   vorgelegt und abgewartet; er kostet 30 Sekunden und ersetzt keine der Prüfungen danach. Sagt der
   Mensch "fang einfach an": Kurzfassung aus drei Zeilen (`Ziel:`, `Schritte:`, `Nachweis:`), dann los -
   an `Nachweis:` führt kein Weg vorbei.
5. Am Ende: Ist jeder Punkt der Zielzeile erfüllt und nachgewiesen? Nicht erfülltes offen benennen.

## 4. Wo der Plan steht, damit er überlebt

Der Plan gehört in eine Datei, nicht nur in den Chat - Absturz, Sitzungswechsel und Kontextverdichtung
sonst kosten ihn.

**Stand-Datei** heißt hier: die Datei, die die Learning-Loop des Projekts als Stand nennt (der Hub nennt
sie zu Beginn der Sitzung; sie kann außerhalb des Repos liegen). Nennt niemand eine, ist es `PROGRESS.md`.

- AncientVoid-Sitzung: die `hubctl ... plan`-Liste **und** der PLAN-Block unten in der Stand-Datei.
- Harness mit Aufgaben-Werkzeug (`todowrite`, `TaskCreate`): Liste dort **und** PLAN-Block in der Stand-Datei.
- Sonst: PLAN-Block in der Stand-Datei; bei verzweigter Suche zusätzlich eine Akte im `sim/`, den die Loop nennt.
- Schreibt das Projekt Pläne woanders hin (z. B. Epic, Bug-Akte), gilt dessen Regel; der Plan steht dann dort.

Lange Aufgabe, neue Sitzung: die Stand-Datei zuerst lesen, der PLAN-Block sagt, was noch offen ist.

## 5. Woran man einen schlechten Plan erkennt

- `Nachweis:` fehlt oder lautet "funktioniert dann" - damit ist die Aufgabe nicht beweisbar.
- Mehr als fünf Schritte - es war kein Plan, sondern eine Ausrede zum Anfangen.
- `NICHT:` fehlt, oder enthält nur Selbstverständliches.
- Der Plan beschreibt den Lösungsweg in Syntax, nicht den Nutzen.
- Beim Abarbeiten tauchen Dateien außerhalb von `Umfang:` auf, ohne dass der Plan nachgezogen wurde.
- Der Plan endet beim Bauen, ohne `Nachweis:`-Befehl dalangt zu haben - dann ist die Aufgabe offen.

## 6. Drei Fragen vor dem ersten Edit

1. Steht der PLAN-Block sichtbar da, inklusive `NICHT:` und `Nachweis:`?
2. Sind `anti-over-engineering` (lohnt das?) und `standalone-tool-check` (gehört das hierhin?) geprüft,
   und steht ihr Ergebnis im Plan?
3. Steht der Plan an einem Ort, den eine neue Sitzung findet?

Eine Antwort nein - zurück zu Schritt 2.
