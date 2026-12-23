# SIX FACTOR 49 – V17-Testzweig

Dieser Branch **v17-test** ist eine getrennte Testumgebung. Der bestehende Branch **main** bleibt unverändert.

## Aktueller Inhalt
- `index.html`: mobile Web-App mit V17-Portfolio, Zufallsgenerator, Tippvergleich und Info-/Rechtsbereich.
- `portfolio-v17.csv`: 48 korrigierte Tippfelder aus V17 Alpha.
- `historical-draws-1955-2026.csv`: 5.074 historische Ziehungen mit sechs Hauptzahlen und Superzahl-Spalte (nur dort befüllt, wo Quelldaten vorhanden sind).
- `historical-draws-metadata.json`: Herkunft, Prüfergebnisse und SHA-256-Prüfsumme der historischen Daten.
- `AGB-ENTWURF.md`: ausdrücklich unverbindlicher AGB-Entwurf zur juristischen Prüfung.
- `RELEASE-CHECKLIST.md`: offene technische und rechtliche Freigabepunkte.
- `manifest.webmanifest`, `sw.js`: PWA-Installation und Offline-Cache.

## Datenstand
Die historische Quelldatei enthält 5.074 Ziehungen vom 09.10.1955 bis 19.12.2026 mit sechs Hauptzahlen. Die bereinigte Datenbank ist in `historical-draws-1955-2026.csv` integriert und wird im Statistikbereich ausgewertet. Die Quelldatei enthält Superzahlwerte ab 07.12.1991; für frühere Ziehungen bleibt das Feld leer. Es wurden keine Superzahlen ergänzt oder rekonstruiert. Die Datenprüfung ergab 0 doppelte Ziehungsdaten, 0 fehlende Werte, Zahlen ausschließlich von 1 bis 49 und sechs unterschiedliche Zahlen je Ziehung. Die App zeigt die Superzahl nur bei Ziehungen an, für die die Quelldatei einen Wert enthält. Derzeit sind 3.188 von 5.074 Datensätzen mit einer Superzahl befüllt.

## Recht und Testgrenzen
Diese Testfassung nimmt keine Einsätze an, vermittelt keine Spielverträge und organisiert keine Tippgemeinschaft, Zahlung oder Gewinnbeteiligung. Der AGB-Text ist ein Arbeitsentwurf, keine Rechtsberatung und keine Veröffentlichungsfreigabe. Vor einem öffentlichen kommerziellen Betrieb sind insbesondere Betreiberangaben, Impressum, Datenschutz, Verbraucherrecht und gegebenenfalls glücksspielrechtliche Erlaubnisse anhand des konkreten Geschäftsmodells zu prüfen.

## Mathematischer Hinweis
Alle gültigen 6er-Kombinationen sind bei einer fairen Ziehung gleich wahrscheinlich. Häufigkeiten, vergangene Ziehungen und Portfolio-Abdeckung liefern keine verlässliche Vorhersage künftiger Ergebnisse.
