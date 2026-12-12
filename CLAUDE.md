# Übergabe für Claude Code – Glaubenswissen

Diese Datei fasst zusammen, was bisher im Claude-Chat mit Dion besprochen und gebaut wurde. Lies sie vor jeder Änderung.

## Wer und wofür
- Besitzer: Dion Joschua Weiß (signiert „— J K Weiß“), Gemeinde „Hütte Geborgenheit“, Hamburg. Evangelisch, liest Luther21.
- Die Seite ist privat gedacht (mit Freunden geteilt), läuft aber öffentlich über GitHub Pages aus diesem Repo (`main`).
- Dion arbeitet fast nur am Handy (Edge). Antworten auf Deutsch, kurz, mit klarer Empfehlung.
- Ziel der Suche: **Jede Glaubensfrage** soll mit passenden Bibelversen, Stellen und Geschichten beantwortet werden.

## Aufbau
- `src/data.js`: Lektionen und Geschichten (`ST`). Neue Geschichten bekommen eine feste id im 7. Feld (`"x1"`, `"x2"` …), damit alte ids (`s0`, `s1` …) stabil bleiben.
- `src/topics.js`: Themen (`TOPICS`) mit Stichworten, Versen und Geschichten. Geschichten-Einträge können `["Titel","Begründung"]` sein, dann wird die Begründung angezeigt.
- `src/app.js`: Suche. Wichtig: `lustFix()` unterscheidet „Lust“ (keine Lust zu beten) von sexueller Lust (Token `sexlust`). STOP-Wörter enthalten „bedeutet/heißt/meint“. Namenssuche wertet Titel > Zusammenfassung > Stelle. Die Ein-Wort-Kurzsuche greift nicht, wenn Ziffern in der Anfrage sind (sonst bricht „Johannes 3,16“).
- `python3 src/build.py` baut `index.html` (Schriften eingebettet), `sw.js` usw. Danach committen und pushen.
- Stand: 78 Themen, 139 Geschichten.

## Feste Regeln (von Dion ausdrücklich verlangt)
1. **Geschichten enden dort, wo die Szene wirklich endet.** Nie mitten in der Szene abschneiden (Beispiel Emmaus: bis Lk 24,49, nicht 24,35). Bei jeder neuen Geschichte den Bibeltext prüfen. „Sowas darf nicht mehr vorkommen.“
2. **Sexualität-Themen nie vorschlagen.** Kategorie `c:"sex"` erscheint nur bei direkter Suche danach, nicht in Listen oder Vorschlägen.
3. Geschichten zu einem Thema müssen **wirklich passen**, nicht nur ein Stichwort teilen. Dazu immer eine kurze Begründung.
4. **Keine urheberrechtlich geschützten Bibeltexte** (HfA, Luther 2017, Luther21, Schlachter 2000 usw.) in die Seite kopieren. Zitate nur aus Luther 1912 oder Elberfelder 1905 (gemeinfrei). Links auf Bibelserver sind ok.
5. Kein PMK-Design (Grün #6FAF2D, Barlow/Work Sans) für Glaubensmaterial. Themen strikt trennen.
6. Einleitungen für die Jugendstunde sollen der Predigt nicht die Show stehlen (nur anreißen, nicht auflösen).

## Prüfen vor jedem Push
- Alle Bibelstellen-Links gegen die deutsche Verszählung prüfen (bisher 721 Links, 0 Fehler). Quelle für Verszahlen und Text: Luther 1912 OSIS aus github.com/seven1m/open-bibles (`deu-luther1912.osis.xml`).
- Alle Seiten und internen Links mit Playwright durchklicken (bisher 263 Seiten, 389 Links, 0 Fehler).
- Realistische Suchanfragen testen (bisher 90), z. B. „keine Lust zu beten“, „ich kämpfe mit sexueller Lust“, „ich habe gelogen“, „gestohlen“, „gemobbt“, „ist Jesus Gott“, „Johannes 3,16“. Nach jeder Stichwort-Änderung auf Rückschritte achten.

## Offene Ideen (noch nicht beauftragt)
- Lesebereich mit Luther 1912 (gemeinfrei) plus Links zu anderen Übersetzungen auf Bibelserver.

## Anderes Material aus dem Chat (nicht in diesem Repo)
- Weihnachts-Ziehkarten (60 Stück, Bordeaux/Gold, „Hütte Geborgenheit“, Vers + Frage, ohne Schwangerschafts-Wortwahl), A4 mit 8 Karten pro Seite.
- Einleitungen „Er ist schon drin“ (Jesaja 43) und „Bei Jesus sitzen ist wichtiger, als für Jesus zu rennen“ (Lk 10,41–42).
