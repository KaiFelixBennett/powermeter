---
name: anti-over-engineering
description: >-
  YAGNI-Pruefung in der Planphase: jede geplante Funktion braucht einen benannten Nutzer und einen
  echten Fall, sonst wird sie nicht gebaut. Nutze ihn beim Planen (waehrend plan-vor-code), bei
  "baue mir / erganze / unterstuetze / mach das flexibler", bei Abstraktionen, Basisklassen, Config,
  Schaltern, Plugins, "fuer spaeter", "vorsorglich", "flexibel halten", und bevor eine zweite
  Abstraktionsebene, ein dritter Modus oder eine weitere Datei entstehen soll. Er verlangt die kuerzeste
  Loesung, die den nachweisbaren Fall heute deckt.
---

# Nur bauen, was jemand benutzt

Überarbeitetes Geld kostet dasselbe wie fehlendes: ein Feature, das niemand braucht, wartet, zieht
Fehler an und verbirgt, was das Tool eigentlich kann. Maßstab ist nicht "geht es", sondern
**"wer benutzt es morgen, und was passiert, wenn es fehlt?"**

## 1. Die Mehrwertprüfung - jede Funktion einzeln

Für jede geplante Funktion drei Sätze, bevor Code entsteht:

1. **Nutzer:** Wer ruft das auf - der Mensch, ein anderer Teil des Codes, ein Timer? Name oder Stelle.
2. **Fall:** Welche konkrete, heute vorhandene Situation braucht das? Beleg: Wunsch des Menschen,
   Logzeile, Fehler, bestehender Aufrufer, Ticket.
3. **Folge ohne:** Was ist anders, wenn es fehlt? "Nichts spürbares" - nicht bauen.

Fehlt Punkt 2 als **Vermutung** ("könnte man brauchen", "ist ja praktisch"), ist die Antwort
**weglassen** und in `NICHT:` des Plans schreiben. Eine Vermutung, die doch gebraucht wird, ist in
zehn Zeilen nachholbar; toter Code ist es selten.

## 2. Harte Regeln

- **Regel der drei:** abstrahieren, verallgemeinern oder parametrisieren erst ab dem **dritten**
  echten, gleichen Fall. Zwei Fälle dürfen wiederholt sein; Wiederholung von acht Zeilen ist billiger
  als eine falsche Abstraktion.
- **Kein Schalter ohne zweiten Wert.** Eine Option, ein Modus, eine Config-Zeile, die immer denselben
  Wert hat, ist ein Fehler mit Umweg. Schreib den Wert hin.
- **Kein Feld, keine Spalte, kein Parameter ohne Leser.** Jede Schnittstelle braucht auf beiden Seiten
  jemanden, der sie benutzt.
- **Kein "für später".** Kein Platzhalter, kein TODO, kein "Rest analog", keine leere Basisklasse.
  Später ist ein eigener Auftrag.
- **Kürzeste rückgängig machbare Lösung zuerst:** Skript statt Dienst, Datei statt Paket, Argument statt Config,
  Fehlermeldung auf stderr statt Log-Infrastruktur, fester Pfad statt Suchmaschine. Eine Stufe höher
  erst, wenn die untere nachweislich stört.
- **Kein Schutz ohne Bedrohung.** Kein Retry, kein Fallback, kein Cache, keine Validierung, kein Lock,
  solange der Fall nicht aufgetreten ist, durch den es nötig wird.
- **Refactoring braucht denselben Nachweis** wie ein Feature: welcher Fehler oder welcher doppelte
  Arbeitsschritt verschwindet? "Ist unübersichtlich" ohne Stelle ist kein Grund.

## 3. Alarmwörter

Fällt einer dieser Sätze beim Planen oder im Code-Kommentar, ist der Umfang zu prüfen, nicht zu feiern:

*vorsorglich · für später · falls ... mal · flexibel halten · aufsetzen für · skalierbar ·
wir könnten noch · nur noch schnell · der Vollständigkeit halber · damit man es später erweitern kann ·
generisch / universell / allgemein*

Frage dann: **welcher Fall heute?** Keine Antwort - raus aus dem Plan, in `NICHT:`.

Das läuft als eigene Entscheidung in der Planphase ab, nicht als Gespräch: keine Rückfrage an den
Menschen, nur das Ergebnis in `NICHT:`. Er will es trotzdem, baut er es - ohne Debatte.

## 4. Billige Beweise nach der Umsetzung

Vor der Abgabe, eine Handvoll Befehle, keine Testläufe:

```bash
rg -n --hidden -S '<neuer Name>' -g '!*test*' . | wc -l      # 1 Treffer = nur die Definition = tot
rg -n '<neuer Config-Schluessel|neuer Parametername>' .       # wird der Wert je anders gesetzt?
git diff --stat | tail -1                                     # Zeilenzahl zum Umfang des Plans
```

1 Treffer bei einer neuen Funktion/Klasse/Datei heißt: niemand nutzt sie. Streichen oder begründen,
warum sie von außen aufgerufen wird (CLI, HTTP, Timer - dann die Stelle nennen).

Zeigt `git diff --name-only` Dateien, die nicht in `Umfang:` des Plans standen, wurde still erweitert:
Plan nachziehen oder die Dateien zurücknehmen (`plan-vor-code` Schritt 3).

## 5. Erlaubte Ausnahmen - ausdrücklich benennen

Breiter Bau ist richtig, wenn der Mensch es will oder die Stelle es verlangt. Dann diesen Grund in den
Plan schreiben, damit er prüfbar ist:

- Öffentliche Bibliothek/Werkzeug für andere: API-Oberfläche und Kompatibilität sind der Auftrag.
- Zwei oder drei vorhandene Fälle, die nachweislich derselben Form folgen.
- Harte Randbedingungen (Datenverlust, Rechte, Geld, gleichzeitige Nutzung) - Schutz ist dort Pflicht.
- Der Mensch hat den breiteren Weg nach einer Gegenfrage ausdrücklich gewählt.

Wer ohne diese Begründung baut, entscheidet an der Planphase vorbei.
