# WinAlgo – Algorithmen Rettungsdienst Winterthur

**App:** https://rdw8400.github.io/winalgo/

**Nur für den internen Gebrauch im Rettungsdienst Winterthur.**

WinAlgo ist ein Hilfsmittel für die Mitarbeitenden des Rettungsdienstes Winterthur. Die Inhalte sind auf die Abläufe, Kompetenzen und das Material des RDW abgestimmt und ohne diese Voraussetzungen nicht übertragbar. Eine Verwendung durch Dritte ist nicht vorgesehen; der RDW übernimmt dafür keine Verantwortung. Die Anwendung ersetzt nicht die fachliche Beurteilung im Einzelfall.

Verantwortlich für den Inhalt: ärztliche Leitung Rettungsdienst Winterthur.

## Aufbau
Alle Dateien liegen bewusst auf einer Ebene (keine Unterordner), damit der Upload über den Browser funktioniert.

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App (Inhalte, Logik, Design) |
| `sw.js` | Offline-Speicher; bei jeder neuen Version mit hochladen |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | Name und Icon auf dem Home-Bildschirm |
| `*.woff2` | Schrift (Barlow), lokal für den Offline-Betrieb |

## Neue Version veröffentlichen
Neues Paket erstellen lassen → «Add file → Upload files» → alle Dateien hineinziehen → «Commit changes». Nach ca. 1–2 Minuten online.
