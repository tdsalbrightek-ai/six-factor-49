# SIX FACTOR 49 – V18-Testzweig

Dieser Branch **v17-test** ist eine getrennte Testumgebung. Der bestehende Branch **main** bleibt unverändert.

## Aktueller Inhalt
- `index.html`: mobile Web-App mit V17-Portfolio, Zufallsgenerator, Tippvergleich, Ziehungsarchiv, Statistikfiltern nach Jahr und Ziehungstag, Zahlenhäufigkeit, häufigsten Zahlenpaaren, Ziehungsstruktur, historischem Kombinationscheck und rückblickendem V17-Portfoliovergleich.
- `portfolio-v17.csv`: 48 korrigierte Tippfelder aus V17 Alpha.
- `historical-draws-1955-2026.csv`: 5.074 historische Ziehungen mit sechs Hauptzahlen und Superzahl-Spalte (nur dort befüllt, wo Quelldaten vorhanden sind).
- `historical-draws-metadata.json`: Herkunft, Prüfergebnisse und SHA-256-Prüfsumme der historischen Daten.
- `historical-prizes.csv`: CSV-Schema für künftig importierte, einzeln verifizierte historische Gewinnquoten; aktuell noch ohne Datensätze.
- `AGB-ENTWURF.md`: ausdrücklich unverbindlicher AGB-Entwurf zur juristischen Prüfung.
- `RELEASE-CHECKLIST.md`: offene technische und rechtliche Freigabepunkte.
- `manifest.webmanifest`, `sw.js`: PWA-Installation und Offline-Cache.

## Datenstand
Die historische Quelldatei enthält 5.074 Ziehungen vom 09.10.1955 bis 19.12.2026 mit sechs Hauptzahlen. Die bereinigte Datenbank ist in `historical-draws-1955-2026.csv` integriert und wird im Statistikbereich ausgewertet. Die Quelldatei enthält Superzahlwerte ab 07.12.1991; für frühere Ziehungen bleibt das Feld leer. Es wurden keine Superzahlen ergänzt oder rekonstruiert. Die Datenprüfung ergab 0 doppelte Ziehungsdaten, 0 fehlende Werte, Zahlen ausschließlich von 1 bis 49 und sechs unterschiedliche Zahlen je Ziehung. Die App zeigt die Superzahl nur bei Ziehungen an, für die die Quelldatei einen Wert enthält. Derzeit sind 3.188 von 5.074 Datensätzen mit einer Superzahl befüllt.

## Historische Gewinnquoten
Die App enthält einen eigenen Bereich „Gewinne“ und ein CSV-Schema (`historical-prizes.csv`) für die Anzahl der Gewinner und die Quote je Gewinnklasse und Ziehung. Derzeit ist die offizielle Ziehung vom 12.12.2026 mit allen neun Gewinnklassen als erste geprüfte Stichprobe importiert. Das Archiv ist noch nicht vollständig; Gesamtsummen über alle Jahre werden erst nach dem weiteren Datenimport ausgewiesen. Der Statistikbereich enthält zusätzlich einen historischen Rückblick auf das 48er-V17-Portfolio: pro Ziehung wird nur der beste Treffer eines Tippfeldes gezählt. Der rückblickende Test über 5.074 Ziehungen ergibt 3.481 Ziehungen mit mindestens 3 Treffern, 220 mit mindestens 4 Treffern, 5 mit mindestens 5 Treffern, keine mit 6 Treffern und durchschnittlich 2,730 beste Treffer je Ziehung. Das ist keine Prognose und kein Nachweis einer erhöhten Gewinnwahrscheinlichkeit. Der Datenbestand enthält aktuell nur diese eine Ziehung; es werden keine Gesamtsummen für alle Jahre behauptet. Als offizielle Referenz dienen das Quotenarchiv von LOTTO Rheinland-Pfalz (historische Quoten laut Anbieter bis 1955) und die Downloadseite von WestLotto. Gewinnzahlen-Archive sind nicht mit Gewinnquoten-Archiven gleichzusetzen. Der spätere Import muss Ziehungsdatum, Gewinnklasse, Gewinnerzahl, Quote und Quellenbeleg enthalten; historische Regeländerungen sind zu berücksichtigen.

## Recht und Testgrenzen
Diese Testfassung nimmt keine Einsätze an, vermittelt keine Spielverträge und organisiert keine Tippgemeinschaft, Zahlung oder Gewinnbeteiligung. Der AGB-Text ist ein Arbeitsentwurf, keine Rechtsberatung und keine Veröffentlichungsfreigabe. Vor einem öffentlichen kommerziellen Betrieb sind insbesondere Betreiberangaben, Impressum, Datenschutz, Verbraucherrecht und gegebenenfalls glücksspielrechtliche Erlaubnisse anhand des konkreten Geschäftsmodells zu prüfen.

## Mathematischer Hinweis
Alle gültigen 6er-Kombinationen sind bei einer fairen Ziehung gleich wahrscheinlich. Häufigkeiten, vergangene Ziehungen und Portfolio-Abdeckung liefern keine verlässliche Vorhersage künftiger Ergebnisse.


## V18 – Erweiterte Analysefunktionen
- Statistikfilter nach Kalenderjahr und Ziehungstag (Mittwoch, Samstag, historischer Sonntag oder alle Ziehungen).
- Dynamische Zahlenhäufigkeit auf Basis der gefilterten Ziehungen.
- Top-15 der gemeinsam gezogenen Zahlenpaare.
- Strukturübersicht: gerade/ungerade und Zahlen 1–24/25–49.
- Historischer Kombinationscheck: exakte frühere Vorkommen und Verteilung von 0 bis 6 gemeinsamen Treffern.
- Im Bereich „Prüfen“ kann eine historische Ziehung über ihr Datum direkt in die sechs Auswahlfelder übernommen werden.

Alle neuen Kennzahlen werden lokal aus der vorhandenen Ziehungs-CSV berechnet. Sie beschreiben ausschließlich historische Daten und stellen keine Vorhersage oder höhere Gewinnwahrscheinlichkeit dar. Die V18-Änderungen liegen ausschließlich im Branch `v17-test`; der Branch `main` wurde nicht verändert.
