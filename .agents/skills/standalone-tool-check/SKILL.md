---
name: standalone-tool-check
description: >-
  Prueft in der Planphase, ob eine neue Funktion ein eigenes kleines Werkzeug braucht oder in das
  bestehende gehoert. Nutze ihn, sobald eine neue Funktion in ein bestehendes Tool soll: Anzeige,
  Strom-/Messwerte, Dashboard, Export, Aufraeumen, Setup, Scheduler, "integriere", "binde an",
  "ergaenze ein Panel", "mach dafuer einen Schalter im Tool"; ebenso bei Plugin-/Hook-Systemen,
  neuen Subcommands und wenn ein Tool schon mehrere Aufgaben hat, die nichts mit seiner Kernidee zu
  tun haben. Ziel: viele kleine Werkzeuge, eines pro Aufgabe.
---

# Ein Werkzeug, eine Aufgabe

Ein Coding-Agent soll **eine** Aufgabe gut können, nicht tausend Dinge halb. Ein Werkzeug, das alles
kann, wird von nichts zuverlässig benutzt: es muss komplett laufen, damit eine winzige Funktion
funktioniert, und ein Fehler in der Anzeige legt die Kernarbeit lahm.

## 1. Der Ein-Satz-Test

Jedes Werkzeug hat eine Aufgabe in einem Satz: das ist seine Daseinsberechtigung. Vor jeder neuen Funktion:

> **Kernsatz:** "<Werkzeug> macht <eine Sache> für <wen>."

Neue Funktion passt nur hinein, wenn sie **im Satz vorkommt** - dann hier weitermachen und der Check
ist fertig. Sie braucht einen neuen Satz? Dann ist sie ein neues Werkzeug.

- tokdeck: Token-/Kostenlauf eines Modells beobachten. -> Stromverbrauch messen gehört nicht hinein.
- powermeter: Messreihen mehrerer Rechner sammeln und zusammenführen. -> Chat-Oberfläche gehört nicht hinein.
- hubctl: einen AncientVoid-Hub über die Shell steuern. -> Aussehen/Dashboard gehört nicht hinein.

## 2. Sieben Fragen - ein Ja genügt für ein eigenes Tool

| Frage | Ja heißt |
|---|---|
| Andere Auslösung (Timer, CLI, Browser, anderes Konto) | eigenes Tool |
| Anderer Nutzer (andere Person, andere Maschine, anderer Agent) | eigenes Tool |
| Andere Daten (eigene Datei, eigener Dienst, eigenes Format) | eigenes Tool |
| Anderes Leben (muss weiterlaufen, wenn das Haupttool neu startet/umfällt) | eigenes Tool |
| Anderes Risiko (darf den Kernprozess nicht zum Stillstand bringen) | eigenes Tool |
| Nur selten benutzt (einmal im Monat, aber der Kern jede Stunde) | eigenes Tool |
| Braucht andere Rechte (sudo, SSH, Fremdrechner, Schlüssel) | eigenes Tool |

Ein Ja genügt für die Trennung; ab zwei Ja wird nicht mehr diskutiert.

## 3. Muster, die den Monolithen bauen (unterlassen)

- **Schalter im Kern** für eine Fremdfunktion ("einfach aktivieren, dann zeigt es auch ...").
- **Plugin-/Hook-/Modul-System** "weil später" - gebaut für null Plugins, Wartung ab Tag eins.
- **Subcommand-Wildwuchs**: ein CLI, dessen Unterbefehle nichts miteinander zu tun haben.
- **Anzeige im Kernprozess**: Messen, Rendern und Senden im selben Prozess wie die Hauptarbeit.
- **Eine Konfiguration für alle Tools**: eine Datei, ein Format, jeder Fehler betrifft alles.
- **Integration durch Import**: Tool B importiert Tool A, damit A "mitläuft" - A kann nie mehr allein
  neu starten, und B erbt A's Abstürze.

## 4. Wie kleine Werkzeuge trotzdem zusammenarbeiten

Geteilt wird **über Schnittstellen, nicht über Code-Identität** - das ist die ganze Anbindung:

- Dateien in einem abgemachten Ort (CSV/JSON), Read-only für den Leser.
- JSON auf stdout plus Exit-Code 0/1: der eine schreibt, der andere liest (`tool-a | tool-b`).
- HTTP-Endpunkt auf Port X: ein Knopf in Oberfläche A fragt Werkzeug B.
- systemd-Timer oder cron für "regelmässig", ohne dass ein Dauerprozess dafür entsteht.
- Ein gemeinsamer kleiner Helfer, wenn er **dreimal** gleich gebraucht wird (Regel der drei aus
  `anti-over-engineering`); bis dahin dürfen zwanzig Zeilen doppelt stehen.

Ein neues Werkzeug kostet: ein Ordner oder Repo unter `~/repos/<name>`, ein Startbefehl, eine Seite
README (was, wie starten, welche Datei es schreibt), ein Name, der die Aufgabe nennt. Kein Framework,
kein Build-System, keine Konfigurationsdatei jenseits der Argumente; "regelmässig" läuft über einen
systemd-user-Timer, nicht über einen zusätzlichen Dauerprozess.

**Gegenprüfung - Zerlegen ist auch ein Fehler:** Zwei Werkzeuge, die dieselbe Aufgabe, dieselbe
Auslösung und dieselben Dateien haben, sind eines. Eine Trennung kostet einen Startbefehl, eine
Schnittstelle und zwei Stellen, die zusammenpassen müssen. Trennen heißt die Aufgabe wechseln, nicht
eine Funktion auslagern.

## 5. Checkliste vor der Umsetzung

1. Kernsatz des bestehenden Tools aufgeschrieben - kommt die neue Funktion darin vor? Ja: hier bauen,
   Check beendet.
2. Sieben Fragen beantwortet (Schritt 2), Ergebnis im Plan unter `Entscheid:`.
3. Neues Werkzeug: eigener Ordner, eigener Startbefehl, eigene Daten - nichts importiert den Kern.
4. Anbindung steht im Plan: welche Datei, welcher Port, welcher Befehl verbindet die beiden?
5. `standalone-tool-check`-Ergebnis und Begründung bleiben im PLAN-Block sichtbar.

Wird die Trennung abgelehnt (der Mensch will es im bestehenden Tool), im Plan notieren und bauen -
die Entscheidung ist seine, der Hinweis war Pflicht.
