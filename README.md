# Mannschaftskasse TVV

Website: https://tvv-mannschaftskasse.netlify.app (Netlify baut bei jeder Änderung an `main` automatisch neu, ca. 1 Minute).

## Neue Buchung eintragen

Nur `buchungen.json` ändern: **eine neue Zeile ans Ende** der Liste hängen. Alles andere (Spielerstände, Kassenbestand, Netto, Fristen, „zuletzt aktualisiert“) rechnet die Seite selbst.

```json
{"nr":45,"datum":"2026-12-05","spieler":"Maurer","buchung":"Dresscode","art":"Strafe","konto":3,"stand":6,"kasse_delta":0,"kasse":362.45}
```

| Feld | Bedeutung |
| --- | --- |
| `nr` | fortlaufend, letzte Nr + 1 |
| `datum` | `JJJJ-MM-TT` |
| `spieler` | Andi, Bengsch, JJ, Jaro, Kilpper, Maurer, Michi, Tim – oder `Mannschaft` für Ausgaben der Kasse |
| `buchung` | kurzer Text |
| `art` | `Strafe`, `Zahlung`, `Ausgabe`, `Auslage`, `Anfangsbestand` (nur Zeile 1, mit `start` = Startstände je Spieler) |
| `konto` | Änderung am Spielerkonto: Strafe positiv, Zahlung/Auslage negativ; bei `Mannschaft` `null` |
| `stand` | Stand des Spielers **nach** der Buchung (+ Schulden, − Guthaben); bei `Mannschaft` `null` |
| `kasse_delta` | was in die Kasse kam (+) oder rausging (−), sonst `0` |
| `kasse` | Kassenbestand (Bargeld) **nach** der Buchung |

Regeln:
- Satzverlust: 0,50 € pro Satz, eine Zeile pro Spieler.
- Zahlung mit einem Schein für mehrere: pro Spieler eine Zahlungszeile, Rest als Guthaben beim Zahlenden.
- Verdopplung (ganzen Monat nie schuldenfrei): eigene Zeile, `art` `Strafe`, `konto` = aktueller Schuldenstand.
- Vor dem Speichern prüfen: gültiges JSON (Komma zwischen den Zeilen, keins nach der letzten).
