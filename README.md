# Bob Run – Eiskanal

Bob-Rennen für das Handy im Hochformat. Vogelperspektive auf den Eiskanal, vier Helme im Bob, zwei Läufe pro Spieler, die Zeiten werden addiert.

**Spielen:** https://24times26.github.io/bob-run-game/ (sobald GitHub Pages aktiv ist) oder `index.html` im Handy-Browser öffnen.

## So geht's

1. **Spieler erfassen:** Name und Helm wählen. 12 Motive (Schweizerkreuz, Jamaica, Stern, Sichel & Hammer, Totenkopf, Pferdemähne, Flammen, Tiger, Blitz, Schachbrett, Rennstreifen, Uni), Grund- und Motivfarbe frei wählbar.
2. **Anlauf:** Abwechselnd links und rechts tippen (oder Pfeiltasten). Schnell und gleichmässig gibt das beste Tempo, zweimal dieselbe Seite heisst Stolpern.
3. **Einsteigen:** In der blauen Zone vor der Startlinie EINSTEIGEN drücken (Leertaste/Enter). Zu früh oder zu spät kostet Tempo.
4. **Steuern:** Links/rechts gedrückt halten. Jede Bandenberührung bremst, wer zu langsam wird, bleibt liegen und muss anschieben.

## Funktionen

- [x] Eiskanal von oben, Kamera folgt dem Bob, Strecke vor dem Bob sichtbar
- [x] Streckenübersicht oben rechts mit eigener Position
- [x] Laufzeit, Startzeit, Tempo und Bestzeit
- [x] Mehrere Spieler an einem Handy, 2 Läufe kumuliert, 2. Lauf in umgekehrter Reihenfolge
- [x] Rangliste nach jedem Lauf, Siegerehrung mit Podest
- [x] Drei Bahnen: Kristall (kurz), Gletscher (mittel), Eisdrache (lang)
- [x] Bahnrekorde und Spieler lokal gespeichert (localStorage)

## Ideen

- [ ] Schwierigkeitsregler (leicht, mittel, schwer)
- [ ] Geist-Bob der Bestzeit
- [ ] Sound (Kufen, Bande, Zieleinlauf)

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal, kein Login, kein Server
