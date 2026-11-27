# FINANCE CONTROL · Version 1.0

Eine private, responsive Progressive Web App (PWA) ohne Framework, externe Bibliotheken, Tracking oder Bankanbindung. Alle Finanzdaten werden lokal im Browser bzw. in der installierten Web-App gespeichert. Keine persönlichen Beträge sind im veröffentlichbaren App-Code enthalten.

## Auf dem iPhone installieren (ohne App Store)

1. Entpacke `Finance_Control_App.zip` auf einem Computer oder in der Dateien-App. Die Dateien `index.html`, `manifest.webmanifest`, `sw.js` und die drei PNG-Icons müssen im selben Verzeichnis liegen.
2. Erstelle auf https://github.com/new ein **öffentliches** Repository, z. B. `finance-control`. Lade die entpackten App-Dateien direkt in dessen Hauptverzeichnis hoch (nicht den ZIP-Ordner selbst). `README.md` darf ebenfalls hochgeladen werden.
3. Öffne im Repository **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Wähle `main` und `/ (root)`, dann Save. Warte, bis GitHub Pages die HTTPS-Adresse anzeigt. Alternativ ist jeder statische HTTPS-Webhost geeignet.
4. Öffne diese Adresse in Safari auf dem iPhone. Tippe auf Teilen → Zum Home-Bildschirm → ggf. Als Web-App öffnen → Hinzufügen.
5. Starte die App über das neue Icon. Wähle „Vorhandenes Backup importieren“ und die separat bereitgestellte Datei `Finance_Control_Startprofil.json`, die du vorher in der Dateien-App gespeichert hast. **Lade dieses private Startprofil nicht auf GitHub hoch.** Alternativ kannst du die Beträge manuell einrichten.
6. Nach erfolgreichem Erstaufruf und Cache-Installation ist die App auch offline verwendbar. Prüfe dies einmal im Flugmodus. Auf iOS können Safari und die installierte Web-App getrennte Datenspeicher verwenden; importiere dein Profil direkt in der installierten App.

GitHub Pages kann bei öffentlichen Repositories kostenlos verwendet werden. Die App wurde nicht bereits veröffentlicht; die Repository-Erstellung und Pages-Aktivierung erfolgen durch dich. Du brauchst weder Xcode noch einen Apple-Developer-Account.

## Bedienung

- **Übersicht:** prognostizierter Giro- und Sparkontostand, erfasste Ist-Bestände, Wochenbudget, Geldverteilung und Gehalts-Check.
- **Ausgaben:** einzelne Buchungen mit Datum, Kategorie und Betrag; alternativ Wochenbeträge als „Weitere Ausgaben“ eintragen. Diese werden zu den Einzelbuchungen addiert. Nichts doppelt erfassen. Woche abschließen, wenn alle Ausgaben erfasst sind.
- **Statistik:** Entwicklung über alle erfassten Zeiträume, Einnahmen, Ausgaben, Spartransfers und Hochrechnung der Sparrate.
- **Finanzen:** Gehalt, Bonus, Fixkosten (einzeln, mit Bezahlstatus), Sparbetrag, Alltagsbudget und Startbestände. Neue Gehaltszeiträume übernehmen die letzten regulären Werte, aber keinen Bonus oder Buchungsstatus.
- **Backup:** JSON exportieren und sicher aufbewahren. Beim Import wird der bisherige Datenbestand nach Bestätigung ersetzt. CSV exportiert eine tabellarische Zusammenfassung.

## Berechnungslogik

Alle Beträge werden in ganzzahligen Cent gespeichert. Gehaltszeiträume beginnen am gewählten Gehaltstag (bei kürzeren Monaten am letzten Kalendertag) und enden einen Tag vor dem nächsten Gehaltstag. Wochenlimits werden proportional zur Anzahl der Tage verteilt und summieren sich exakt zum Monatsbudget. Offene Wochen werden mit dem höheren Betrag aus Ist-Ausgaben und Wochenlimit prognostiziert. Geschlossene Wochen zählen nur mit Ist-Ausgaben. Spartransfers reduzieren den Girobestand, erhöhen aber das Sparkonto und sind keine Konsumausgaben. Ist-Bestände berücksichtigen ausschließlich erfasste Ausgaben und als erhalten, bezahlt oder überwiesen markierte Beträge. Die Prognose nimmt an, dass alle geplanten Einnahmen und Zahlungen eintreten. Sie prüft keine konkreten Fälligkeitstage innerhalb eines Gehaltszeitraums.

## Datenschutz und Grenzen

Die App hat keine Server-Datenbank. Lokale Daten sind nicht zusätzlich verschlüsselt und können beim Löschen von Website-Daten, Entfernen der Web-App oder durch das Betriebssystem verloren gehen. Exportiere regelmäßig ein JSON-Backup; behandle es wie einen privaten Kontoauszug. Kein automatischer Abgleich mit Bankkonten oder anderen Geräten. Das Startprofil ist separat und enthält persönliche Finanzwerte. Die App ist keine Banking-App und führt keine Überweisungen aus. Der Gehaltstag wird bei der Ersteinrichtung festgelegt; die Änderung eines bestehenden Rhythmus erfordert ein neues Profil, da sich sonst historische Wochen verschieben würden.

## Lokal testen

`python -m http.server 8000` im App-Ordner starten und `http://localhost:8000` im Browser öffnen. Service Worker sind auf localhost erlaubt. Ein direkt geöffnetes HTML-Dokument ist nur eine Vorschau; die Installations- und Offline-Funktionen setzen die gehostete PWA voraus.
