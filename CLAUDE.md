# whistlepost-data – Regeln

Öffentliches Begleit-Repository zur App im privaten Repository
`TheGamingGinger/Railroads-Online-Companion` (dort stehen Plan und App-Code).

- `data/gamedata.json` folgt dem Modell `data/GameData.kt` der App. Gleiche Regeln wie dort:
  keine Spieldaten erfinden, Unbekanntes weglassen, Werte mit der Einheit aus dem Spiel.
  Quelle ist die Erfassungstabelle des Inhabers (Link in der `CLAUDE.md` des App-Repositorys).
- `datenschutz.html` / `privacy.html` sind die Datenschutzerklärung, die im Play Store und in
  AdMob eingetragen ist. Bei jeder neuen Funktion, die Daten verarbeitet (z. B. Daten-Updates
  aus diesem Repository ab v1.1, Fahrdienst-Board mit Firebase ab v1.5), beide Fassungen
  anpassen und das Datum „Stand“ ändern.
- `nutzungsbedingungen.html` / `terms.html` sind die Nutzungsbedingungen. Google verlangt den Link pro App,
  weil der Inhaber in der Play Console Händler ist. Bei Änderungen am Kauf (Preis, Umfang, Erstattung)
  beide Fassungen anpassen und das Datum „Stand“ ändern. Die deutsche Fassung ist maßgeblich.
- Die Seiten laufen über GitHub Pages (Branch `main`, Ordner `/`). `.nojekyll` nicht löschen.
- Sprache mit dem Inhaber: Deutsch. Commit-Nachrichten: Englisch.
