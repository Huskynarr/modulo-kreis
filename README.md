# Modulo-Kreis – Mathematik interaktiv

Verbinde k mit m·k mod n und entdecke Kardioide, Nephroide und Co. – mit Animation, Rätseln und kleinen Aufgaben zu ggT, Inversen und Permutationen.

*Modulo circle* – Join k to m·k mod n and discover cardioids, nephroids and more – with animation, puzzles and short exercises on gcd, inverses and permutations.

Lernspiel der Abteilung **Reine Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#modulo-kreis`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- Entdecken: Regler für n und m, Animation, Vorlagen, Live-Anzeige (ggT, Permutation, Fixpunkte, Hüllkurve)
- Rätsel: Muster erkennen, m (und n) finden
- Aufgaben: Permutationen, Inverse, Bildgröße, Fixpunkte, Bahnlänge
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Kongruenzen und Restklassenring ℤ/nℤ
- ggT, Bézout, erweiterter euklidischer Algorithmus, φ-Funktion
- Epizykloiden; Euler/Fermat und RSA

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-modulo-kreis`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/modulo-kreis.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/modulo-kreis und
  https://github.com/Huskynarr/modulo-kreis

## Lizenz
MIT, siehe [LICENSE](LICENSE).
