# Task Worklist fuer Coding Agent

## Ziel
Baue eine installierbare Android-orientierte PWA fuer einen ADHD-freundlichen Workout- und Physio-Tracker. Die App soll lokal ohne Backend funktionieren, modern und nativ wirken, auf GitHub Pages deploybar sein und Trainingsdaten dauerhaft lokal speichern.

## Produktkern
Die App ist kein klassischer Workout-Logger mit kompletten Sessions und Satz-Tracking. Stattdessen zeigt sie offene Wochenuebungen an, laesst den Nutzer spontan eine Uebung auswaehlen, beim Abhaken Gewicht oder Widerstand sowie geschaetzte Kalorien eintragen und summiert daraus den Tages- und Wochenfortschritt.

## Verbindliche Anforderungen
- PWA, installierbar auf Android
- modernes, nativ wirkendes Android-/Material-3-nahes UI
- Hosting auf GitHub Pages
- Deployment ueber GitHub Actions
- lokale Datenspeicherung ohne Backend
- IndexedDB fuer Hauptdaten
- optional LocalStorage fuer kleine UI-Praeferenzen
- Import- und Exportfunktion
- Reset-Funktion fuer Cache und Service Worker
- Reset darf Nutzerdaten nicht loeschen
- Fokus auf spontane Einzelerfassung statt Session-Tracking

## Empfohlener Stack
- React
- TypeScript
- Vite
- Dexie fuer IndexedDB
- vite-plugin-pwa oder Workbox
- CSS Loesung nach Repo-Praferenz, aber wartbar und mobil optimiert

## Nicht-Ziele fuer V1
- kein Benutzerkonto
- kein Cloud-Sync
- kein Satz-fuer-Satz Tracking
- keine Social Features
- keine komplizierte Periodisierung
- keine exakten medizinischen oder sportwissenschaftlichen Kalorienmodelle

## Arbeitsweise fuer den Agenten
- Arbeite inkrementell in kleinen, testbaren Schritten.
- Halte die App von Anfang an mobil-first.
- Bevorzuge einfache, robuste Loesungen vor Overengineering.
- Beruecksichtige GitHub Pages und PWA-Caching bei Architekturentscheidungen.
- Schuetze Nutzerdaten bei allen Reset-, Update- und Migrationspfaden.

## Phase 1: Projektgrundlage und Architektur

### Task 1.1: Projekt-Setup pruefen oder erstellen
- Pruefe, ob bereits ein Frontend-Setup existiert.
- Falls nicht vorhanden, initialisiere eine App mit React, TypeScript und Vite.
- Stelle sicher, dass das Projekt als statische App gebaut werden kann.

Akzeptanzkriterien:
- lokales Starten und Build funktionieren
- Projektstruktur ist sauber und wartbar
- TypeScript ist aktiviert

### Task 1.2: Basis-Ordnerstruktur definieren
- Lege eine klare Struktur fuer `app`, `components`, `features`, `db`, `hooks`, `lib`, `styles`, `types` und `pages` oder aequivalente Module fest.
- Trenne Domain-Logik, UI und Persistenz fruehzeitig.

Akzeptanzkriterien:
- Komponenten, Datenlogik und Seitendefinitionen sind klar getrennt
- die Struktur ist fuer spaetere Erweiterungen geeignet

### Task 1.3: Designsystem-Grundlage anlegen
- Definiere ein visuelles Grundsystem mit Android-/Material-3-naher Anmutung.
- Lege Farben, Radius, Shadow-Level, Spacing und Typografie als wiederverwendbare Tokens an.
- Optimiere das Layout fuer Android-Mobilgeraete.

Akzeptanzkriterien:
- UI wirkt mobil und app-artig statt wie eine Desktop-Website
- Hauptabstaende, Farben und Komponenten sind zentral steuerbar

## Phase 2: PWA und Android-Installierbarkeit

### Task 2.1: PWA-Basis einrichten
- Konfiguriere Web App Manifest.
- Erstelle Icons fuer relevante Groessen.
- Setze Theme Color, App Name, Short Name und Display Mode korrekt.

Akzeptanzkriterien:
- App ist installierbar
- App startet im Standalone-Modus
- Manifest ist valide eingebunden

### Task 2.2: Service Worker und Offline-Verhalten konfigurieren
- Richte einen Service Worker fuer App Shell und statische Assets ein.
- Waehle eine sichere, nachvollziehbare Caching-Strategie.
- Vermeide, dass alte Deployments dauerhaft kleben bleiben.

Akzeptanzkriterien:
- App startet nach erstem Laden auch offline
- statische Assets werden korrekt gecacht
- Update-Verhalten ist kontrollierbar

### Task 2.3: GitHub Pages-Kompatibilitaet sicherstellen
- Konfiguriere Base Path, Asset-Pfade und Routing fuer GitHub Pages.
- Vermeide Routing-Fehler bei direktem Laden oder Refresh.

Akzeptanzkriterien:
- Build laeuft auf GitHub Pages korrekt
- keine kaputten Asset-Links oder Routing-Fehler

## Phase 3: Datenmodell und Persistenz

### Task 3.1: Datenmodell definieren
- Entwerfe TypeScript-Typen fuer mindestens:
- Exercise
- WeeklyTemplateEntry
- ExerciseLogEntry
- CardioEntry oder allgemeiner ActivityEntry
- AppSettings
- optional ImportExportPayload

Felder sollen unter anderem abdecken:
- Name und Kategorie
- Koerperbereich
- Widerstandsart und letzter Widerstand
- vorgeschlagene Kalorien pro Abschluss
- Wochenziel-Frequenz
- Datum und Uhrzeit von Abschluessen
- Tages- und Wochenbezug

Akzeptanzkriterien:
- Typen decken V1 sinnvoll ab
- Typen sind einfach erweiterbar

### Task 3.2: IndexedDB mit Dexie anlegen
- Erstelle die Datenbankstruktur.
- Definiere Tabellen und Indizes fuer schnelle Abfragen.
- Beruecksichtige moegliche spaetere Migrationen.

Akzeptanzkriterien:
- Trainingsdaten werden in IndexedDB gespeichert
- Daten bleiben nach Reload erhalten
- Grundstruktur ist migrationsfaehig

### Task 3.3: Datenzugriffsschicht bauen
- Implementiere zentrale Funktionen fuer Lesen, Schreiben, Updaten und Loeschen.
- Baue keine Datenbankzugriffe direkt in UI-Komponenten ein.

Akzeptanzkriterien:
- persistente Logik ist gekapselt
- Komponenten greifen ueber klar benannte Funktionen oder Hooks auf Daten zu

### Task 3.4: Seed- und Fallback-Strategie
- Entscheide, ob die App beim ersten Start mit Beispieluebungen startet oder leer bleibt.
- Falls Seed-Daten genutzt werden, muessen sie klar als Demo erkennbar sein oder leicht entfernbar sein.

Akzeptanzkriterien:
- First-Run-Verhalten ist bewusst gestaltet
- Nutzer wird nicht verwirrt

## Phase 4: Kernlogik der App

### Task 4.1: Wochenlogik definieren
- Implementiere das Modell fuer Wochenvorlagen und aktuellen Wochenfortschritt.
- Bestimme klar, wie die aktuelle Woche berechnet wird.
- Lege fest, wie offene, teilweise erledigte und erledigte Ziele ermittelt werden.

Akzeptanzkriterien:
- Wochenfortschritt ist nachvollziehbar
- offene Uebungen koennen sauber berechnet werden

### Task 4.2: Abschluss einer Uebung modellieren
- Beim Abhaken einer Uebung sollen mindestens folgende Daten gespeichert werden:
- Zeitstempel
- Uebungsreferenz
- verwendeter Widerstand oder Gewicht
- geschaetzte Kalorien
- optionale Notiz

Akzeptanzkriterien:
- jeder Abschluss ist als einzelner Eintrag vorhanden
- Kalorien und Widerstand werden mit dem Abschluss verknuepft

### Task 4.3: Tageskalorien berechnen
- Summiere alle heute erfassten kcal-Werte.
- Trenne bei Bedarf Uebungen und Cardio, aber berechne eine gemeinsame Tagesgesamtsumme.

Akzeptanzkriterien:
- Tagesgesamtwert ist korrekt
- Wert reagiert sofort auf neue Eintraege

### Task 4.4: Vorschlagslogik fuer den Homescreen
- Zeige bevorzugt offene Wochenuebungen.
- Sortiere sinnvoll, zum Beispiel nach offenem Bedarf, zuletzt genutzt oder einfacher Machbarkeit.
- Vermeide Ueberladung des Screens.

Akzeptanzkriterien:
- Home zeigt sofort relevante offene Aufgaben
- Nutzer kann spontan schnell entscheiden

## Phase 5: Kernscreens fuer V1

### Task 5.1: Home-Screen
- Zeige:
- offene Uebungen der Woche
- Fortschrittsstatus
- Schnellzugriff auf letzte oder haeufige Uebungen
- Call-to-Action zum direkten Abhaken

Akzeptanzkriterien:
- Home ist der zentrale Startpunkt fuer spontane Nutzung
- wichtigste Information ist ohne Scrollen sichtbar

### Task 5.2: Wochenueberblick
- Liste alle Wochenziele mit Fortschritt.
- Visualisiere klar:
- offen
- fast geschafft
- erledigt

Akzeptanzkriterien:
- Nutzer versteht auf einen Blick, wie die Woche laeuft
- Status ist visuell gut unterscheidbar

### Task 5.3: Schnell-Log-Flow fuer Uebungen
- Implementiere einen ultraschnellen Eingabedialog oder Bottom Sheet.
- Nutzer soll eine Uebung auswaehlen oder oeffnen koennen, Gewicht/Widerstand eintragen, Kalorien bestaetigen oder aendern und sofort speichern.

Akzeptanzkriterien:
- Flow ist mit sehr wenigen Taps moeglich
- Speichern fuehlt sich direkt und schnell an

### Task 5.4: Tagesansicht
- Zeige alle heutigen Eintraege in chronologischer Reihenfolge.
- Zeige die Tages-Kaloriensumme gut sichtbar.

Akzeptanzkriterien:
- Tagesverlauf ist nachvollziehbar
- Tagessumme ist prominent sichtbar

### Task 5.5: Uebungsverwaltung
- Ermoegliche Anlegen, Bearbeiten und Archivieren von Uebungen.
- Felder mindestens:
- Name
- Kategorie
- Widerstandsart
- Standardwert oder letzter Wert
- vorgeschlagene Kalorien
- optionale Notizen

Akzeptanzkriterien:
- neue Uebungen lassen sich ohne technische Huerden anlegen
- bestehende Uebungen koennen bearbeitet werden

### Task 5.6: Wochenvorlagen-Verwaltung
- Nutzer muss pro Uebung definieren koennen, wie oft sie pro Woche erledigt werden soll.
- Optional Kategorien fuer Kraft, Physio, Mobility und Cardio sauber trennen.

Akzeptanzkriterien:
- Wochenziele koennen erstellt und angepasst werden
- die Home- und Wochenansichten nutzen diese Daten korrekt

## Phase 6: Import, Export und Datensicherheit

### Task 6.1: JSON-Export aller App-Daten
- Implementiere einen kompletten Export aller relevanten Daten in eine JSON-Datei.
- Export soll mindestens Uebungen, Wochenvorlagen, Logs und Einstellungen enthalten.

Akzeptanzkriterien:
- Exportdatei ist vollstaendig und lesbar
- Datei kann heruntergeladen werden

### Task 6.2: JSON-Import
- Implementiere Import aus einer zuvor exportierten Datei.
- Validiere Struktur und Version.
- Definiere Verhalten bei Konflikten.

Akzeptanzkriterien:
- gueltige Exportdatei kann importiert werden
- fehlerhafte Dateien werden sauber abgefangen
- Nutzer bekommt klares Feedback

### Task 6.3: Datenformat versionieren
- Fuege dem Exportformat eine Versionsnummer hinzu.
- Ermoegliche spaetere Migrationslogik.

Akzeptanzkriterien:
- Importformat ist zukunftsfaehig
- Version ist Teil des Payloads

## Phase 7: Reset-Funktion fuer Cache und Service Worker

### Task 7.1: Sicheren Reset implementieren
- Implementiere eine Funktion in den Einstellungen:
- Service Worker deregistrieren
- Cache Storage leeren
- Seite hart neu laden

Wichtig:
- IndexedDB und LocalStorage mit Nutzerdaten duerfen nicht geloescht werden
- falls UI-Einstellungen in LocalStorage liegen, entscheide bewusst, ob diese erhalten bleiben sollen

Akzeptanzkriterien:
- App laedt danach frisch
- Nutzerdaten bleiben vorhanden
- Funktion ist fuer Nutzer verstaendlich beschriftet

### Task 7.2: Update-Hinweis oder Wartungstext
- Erklaere in der UI kurz, wofuer der Reset gedacht ist.
- Formuliere klar, dass App-Dateien erneuert werden, aber Trainingsdaten erhalten bleiben.

Akzeptanzkriterien:
- Nutzer versteht die Wirkung der Funktion
- die Funktion wirkt nicht bedrohlich oder verwirrend

## Phase 8: UX-Verfeinerung fuer ADHD und Mobile

### Task 8.1: Reibung im Hauptflow minimieren
- Entferne unnoetige Felder und Zwischenschritte.
- Verringere kognitive Last im Schnell-Log-Flow.

Akzeptanzkriterien:
- Hauptflow ist in wenigen Sekunden machbar
- UI ist nicht ueberladen

### Task 8.2: Positive Fortschrittsdarstellung
- Nutze freundliche, motivierende Sprache.
- Vermeide strafende oder defizitorientierte Formulierungen.

Akzeptanzkriterien:
- Statusmeldungen motivieren statt zu frustrieren

### Task 8.3: Android-nahe Interaktionen
- Nutze Bottom Sheets, Floating Actions, Chips oder Segmented Controls nur dort, wo sie den Flow verbessern.
- Stelle sicher, dass Touch-Ziele gross genug sind.

Akzeptanzkriterien:
- Bedienung fuehlt sich mobil und natuerlich an
- keine fummeligen Controls

## Phase 9: Qualitaet, Tests und Robustheit

### Task 9.1: Basis-Tests fuer Kernlogik
- Teste Wochenfortschritt
- Teste Tageskalorien-Berechnung
- Teste Import/Export
- Teste Reset-Schutz fuer Nutzerdaten soweit technisch moeglich

Akzeptanzkriterien:
- zentrale Logik ist durch Tests abgesichert

### Task 9.2: Manuelle PWA-Checks
- Installation auf Android testen
- Offline-Start testen
- App-Update-Verhalten testen
- Reset-Funktion testen

Akzeptanzkriterien:
- PWA verhält sich auf Android wie erwartet

### Task 9.3: Fehlerbehandlung
- Saubere Fehlermeldungen fuer Import, DB-Fehler und PWA-Probleme anzeigen.
- App soll auch bei Teilfehlern benutzbar bleiben.

Akzeptanzkriterien:
- Fehler werden nicht still verschluckt
- Nutzer bekommt klare Rueckmeldung

## Phase 10: Deployment und Projekt-Automatisierung

### Task 10.1: Build- und Deploy-Workflow ueber GitHub Actions
- Erstelle einen Workflow, der die App baut und auf GitHub Pages deployt.
- Stelle sicher, dass nur der Build-Output deployt wird.

Akzeptanzkriterien:
- Push auf den relevanten Branch triggert Build und Deployment
- GitHub Pages liefert die aktuelle App aus

### Task 10.2: Dokumentation
- Erstelle eine klare README mit:
- Projektziel
- lokalem Start
- Build
- Deploy
- PWA-Hinweisen
- Datenhaltung
- Import/Export
- Reset-Funktion

Akzeptanzkriterien:
- Projekt ist fuer spaetere Wartung gut erklaert

## Empfohlene Reihenfolge
1. Projekt-Setup und Struktur
2. PWA-Basis und GitHub Pages
3. IndexedDB und Datenmodell
4. Wochenlogik und Abschlusslogik
5. Home, Wochenansicht, Schnell-Log
6. Tagesansicht und Uebungsverwaltung
7. Import/Export
8. Reset-Funktion
9. UX-Polish
10. Tests, README und Deployment-Finish

## Definition of Done fuer V1
Die V1 ist fertig, wenn folgende Punkte funktionieren:
- App ist als PWA installierbar
- App laeuft auf Android mobil gut nutzbar
- offene Wochenuebungen sind sichtbar
- Uebungen koennen spontan abgehakt werden
- Gewicht oder Widerstand kann gespeichert werden
- Kalorien koennen pro Abschluss eingetragen werden
- Tageskalorien werden korrekt summiert
- Wochenfortschritt ist sichtbar
- Daten bleiben lokal gespeichert
- JSON-Import und JSON-Export funktionieren
- Cache- und Service-Worker-Reset funktioniert ohne Datenverlust
- App kann ueber GitHub Pages deployed werden

## Optionale Stretch Goals nach V1
- CSV-Export
- Low-Energy-Modus
- Vorschlaege nach Zeit oder Aufwand
- Widget oder Shortcut fuer Schnell-Log
- Sprachinput
- Health-Integrationen
