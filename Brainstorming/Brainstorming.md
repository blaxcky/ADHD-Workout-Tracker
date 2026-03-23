# Brainstorming: ADHD Workout Tracker

## Kurzfassung der Idee
Die App ist kein klassischer Trainingsplaner fuer perfekte, lineare Workouts, sondern ein flexibler Trainings-Tracker fuer unregelmaessige, spontane Bewegung im Alltag. Der Fokus liegt darauf, dass Übungen auch dann sinnvoll erfasst werden koennen, wenn sie ueber den Tag verteilt passieren.

Die App soll besonders gut fuer Menschen funktionieren, die nicht immer komplette Sessions durchziehen, sondern eher in kleinen Trainingsfenstern denken: jetzt eine Uebung, spaeter vielleicht noch eine, eventuell mit Unterbrechung. Genau das ist kein Sonderfall, sondern der Normalfall des Produkts.

## Konkretisiertes Wunschbild
Die App soll vor allem dabei helfen, jederzeit die noch offenen Uebungen der aktuellen Woche zu sehen und daraus spontan eine auszuwaehlen. Nicht die App entscheidet starr, was heute dran ist, sondern der Nutzer sieht klar, was noch offen ist, wie gut die Woche bisher laeuft und kann dann im Moment entscheiden, worauf er gerade Lust oder Energie hat.

Wichtig ist dabei:
- offene Uebungen sofort sichtbar
- spontane Auswahl ohne feste Session
- Wochenueberblick: was ist noch offen, was ist fast geschafft, was ist bereits erledigt
- ein gutes Gefuehl dafuer, wie gut man diese Woche im Plan liegt
- am Ende des Tages eine geschaetzte Kaloriensumme
- Kalorien werden direkt beim Abhaken einer Uebung mit eingetragen

## Das eigentliche Problem
Viele Fitness-Apps gehen von einem sauberen Ablauf aus:
- Workout starten
- 5 bis 8 Uebungen nacheinander absolvieren
- Saetze, Wiederholungen und Pausen tracken
- Workout beenden

Das passt hier nicht gut. Die eigentliche Herausforderung ist nicht mangelnder Wille, sondern dass Motivation, Energie, Fokus und Impuls stark schwanken. Die App muss daher nicht Disziplin erzwingen, sondern Reibung reduzieren.

## Produktversprechen
"Hilft dir, deine Kraft- und Physio-Uebungen trotz ADHD alltagstauglich zu erledigen, ohne dass du komplette Workouts planen oder jeden Satz tracken musst."

Ergaenzt um den konkreten Nutzen:
"Zeigt dir jederzeit, was diese Woche noch offen ist, laesst dich spontan die naechste passende Uebung auswaehlen und summiert daraus deinen Tagesfortschritt inklusive geschaetzter Kalorien."

## Technische Leitplanken
Die App soll nicht nur funktional passen, sondern auch technisch sehr bewusst aufgebaut sein.

Wichtige Rahmenbedingungen:
- PWA statt nativer Android-App
- soll auf Android moeglichst nativ und modern wirken
- installierbar auf dem Homescreen
- Datenhaltung komplett lokal im Browser
- kein Zwang zu Backend oder Account
- Hosting ueber GitHub Pages soll moeglich sein
- Deployment soll idealerweise ueber GitHub Actions automatisiert werden

Daraus ergeben sich sinnvolle technische Ziele:
- statische Web-App, damit GitHub Pages einfach funktioniert
- offline-faehig durch Service Worker
- robuste lokale Datenspeicherung ueber IndexedDB oder fuer sehr kleine Settings ueber LocalStorage
- einfache Import- und Exportfunktion fuer Datensicherung und Geraetewechsel
- explizite Reset-Funktion fuer Cache und Service Worker, ohne Nutzerdaten zu loeschen

## Technische Empfehlung fuer die Architektur
Fuer dieses Projekt wirkt ein moderner, wartbarer Stack wie der sinnvollste Weg.

Eine sehr plausible Kombination waere:
- React
- TypeScript
- Vite
- IndexedDB als Hauptspeicher
- Dexie als komfortable IndexedDB-Abstraktion
- Vite PWA Plugin oder Workbox fuer Service Worker und Installierbarkeit

Warum das gut passt:
- React und TypeScript sind sehr weit verbreitet und langfristig gut wartbar
- Vite ist schnell, modern und angenehm fuer kleine bis mittlere Apps
- IndexedDB ist fuer strukturierte lokale Daten deutlich geeigneter als LocalStorage
- Dexie reduziert viel Komplexitaet rund um IndexedDB
- die App bleibt komplett statisch und passt dadurch gut zu GitHub Pages

LocalStorage koennte zusaetzlich genutzt werden fuer sehr kleine Dinge wie:
- UI-Einstellungen
- zuletzt verwendete Filter
- Theme oder Anzeigeoptionen

Die eigentlichen Trainingsdaten sollten eher in IndexedDB liegen.

## Android- und PWA-Ausrichtung
Wenn die App auf Android moeglichst nativ wirken soll, dann ist nicht nur die Technik wichtig, sondern auch das UI-Verhalten.

Wichtige Punkte:
- Material-3-nahe Gestaltung statt generischer Web-Optik
- Bottom Navigation oder klare mobile Hauptnavigation
- grosse Touch-Ziele
- schnelle Animationen und Direktheit beim Abhaken
- App Shell, damit die App auch offline schnell startet
- Install Prompt und saubere App Icons
- korrekte Theme-Farben, Splash Screen und Manifest-Konfiguration

Wichtig ist auch:
- die App soll sich wie eine richtige App anfuehlen, nicht wie eine Website in klein
- Home Screen und Schnellaktionen muessen fuer mobile Nutzung optimiert sein
- der zentrale Log-Flow muss mit wenigen Taps funktionieren

## Lokale Datenstrategie
Da die App lokal und ohne Backend funktionieren soll, ist die Datenstrategie wichtig.

Empfehlung:
- IndexedDB fuer Uebungen, Wochenvorlagen, Tageseintraege, Kalorien, Einstellungen mit etwas Struktur
- LocalStorage nur fuer kleine, unkritische UI-Praeferenzen

Das ist besonders relevant fuer:
- groeßere oder wachsende Datenmengen
- spaeteren Import und Export
- moegliche Datenmigrationen bei neuen App-Versionen

## Import- und Exportfunktion
Import und Export sind fuer diese App fast Pflicht, weil kein Backend vorhanden ist.

Sinnvolle Funktionen:
- kompletter Export aller Daten in eine JSON-Datei
- Import dieser Datei auf demselben oder einem anderen Geraet
- optional zusaetzlich CSV-Export fuer Statistik oder externe Weiterverarbeitung
- Validierung beim Import, damit kaputte Dateien nicht still Daten ueberschreiben
- klarer Hinweis, ob importiert, zusammengefuehrt oder ersetzt wird

Das ist wichtig fuer:
- Backup
- Geraetewechsel
- Sicherheit vor versehentlichem Datenverlust
- spaetere Weiterentwicklung ohne Vendor Lock-in

## Reset von Cache und Service Worker
Diese Funktion ist sehr wichtig, wenn die App auf GitHub Pages als PWA betrieben wird und aggressive Caches Probleme machen.

Die Reset-Funktion sollte:
- alle App-Caches leeren
- bestehende Service Worker deregistrieren
- danach die App sauber neu laden
- aber auf keinen Fall IndexedDB oder LocalStorage mit Nutzerdaten loeschen

Das ist ein bewusstes Produktfeature, nicht nur ein Entwickler-Tool.
Der Nutzer soll im Zweifel selbst sagen koennen:
"Lade die App komplett frisch, aber behalte meine Daten."

## Hosting und Deployment
GitHub Pages passt gut, wenn die App komplett statisch gebaut wird.

Sinnvolles Setup:
- Repository auf GitHub
- Build ueber GitHub Actions
- Deployment des Build-Ordners auf GitHub Pages
- Base-Path und Routing sauber fuer Pages konfigurieren

Wichtig zu beachten:
- SPA-Routing auf GitHub Pages braucht etwas Aufmerksamkeit
- PWA-Caching darf Deployments nicht unsichtbar machen
- deshalb ist die manuelle Reset-Funktion fuer Cache und Service Worker besonders wertvoll

## Kernprinzipien der App
- Extrem schneller Check-off Flow: Uebung erledigt, Gewicht auswaehlen oder bestaetigen, fertig.
- Flexibel statt starr: Uebungen koennen jederzeit einzeln erledigt werden.
- Wochenorientierung statt Perfektion: Es zaehlt, ob die Wochenziele insgesamt geschafft werden.
- Niedrige mentale Last: moeglichst wenig Eingabe, moeglichst viele Vorschlaege.
- Sichtbarer Fortschritt: auch kleine Einheiten sollen sich nach Fortschritt anfuehlen.
- Keine Bestrafungslogik: verpasste Tage sollen nicht wie Scheitern wirken.

## Moegliche Zielgruppe
- Menschen mit ADHD oder stark schwankender Energie
- Leute mit Heimtraining statt Studio-Routine
- Nutzer mit Physio- oder Reha-Uebungen
- Menschen, die Training in kleine Blöcke ueber den Tag verteilen
- Nutzer, die Kalorien grob erfassen wollen, ohne alles manuell zu berechnen

## Abgrenzung zu klassischen Fitness-Apps
Die App ist weniger:
- Gym Logger fuer Bodybuilding
- Satz-fuer-Satz Performance Tracker
- Social Fitness App
- Hardcore Periodisierungs-Tool

Die App ist mehr:
- Alltags-Tracker fuer verteiltes Training
- Motivationsfreundlicher Fortschrittsbegleiter
- Wochenziel-System fuer flexible Umsetzung
- Kombination aus Kraft, Physio und Cardio-Aufwaermen

## Hauptobjekte im Datenmodell
### 1. Uebung
Enthaelt zum Beispiel:
- Name
- Kategorie: Kraft, Physio, Mobility, Cardio, Warm-up
- Koerperbereich
- Default-Kalorien oder Kalorien-Schaetzung
- Standard-Widerstand: Kurzhantelgewicht, Bandstaerke, Koerpergewicht, Maschine, frei
- Notizen: Technik, Schmerzen, Hinweise vom Physio
- Optional: Ein- oder beidseitig

### 2. Wochenvorlage
Definiert, was in einer typischen Woche passieren sollte.
Beispiele:
- Schulterdruecken: 3x pro Woche
- Rudern mit Band: 2x pro Woche
- Physio Schulterblatt-Uebung: 5x pro Woche
- Cardio Warm-up: optional oder frei erfassbar

### 3. Tages- oder Ereigniseintrag
Nicht als grosse Session gedacht, sondern als einzelner Erledigungs-Moment.
Beispiele:
- 10:20 Schulterdruecken erledigt, 12 kg
- 11:40 Cardio Warm-up 60 kcal
- 13:15 Physio-Bandzug erledigt, rotes Band

### 4. Wochenfortschritt
Zeigt nicht nur Ja/Nein, sondern zum Beispiel:
- 2 von 3 Schulterdruecken erledigt
- 4 von 5 Physio-Uebungen erledigt
- 180 kcal zusaetzlich verbrannt

## Zentrale Produktidee: "Sessionloses Training"
Das spannendste Alleinstellungsmerkmal koennte sein, dass die App kein Workout voraussetzt. Stattdessen kann jeder Eintrag fuer sich stehen.

Das heisst:
- keine Pflicht, ein Workout zu starten
- keine Pflicht, alles am Stueck zu machen
- eine Uebung kann isoliert erledigt werden
- mehrere kleine Eintraege ueber den Tag zaehlen gemeinsam auf die Woche ein

Das passt sehr gut zum beschriebenen Verhalten und koennte das eigentliche Kern-Feature sein.

## Moeglicher Hauptflow
### Flow A: Schnell erfassen
- App oeffnen
- Sofort offene Uebungen sehen
- Vorschlaege sehen: "Was willst du gerade machen?"
- Uebung antippen
- Gewicht oder Band bestaetigen oder aendern
- Geschaetzte Kalorien fuer diesen Abschluss eintragen oder bestaetigen
- Als erledigt markieren
- Fertig in wenigen Sekunden

### Flow B: Wochenueberblick
- Nutzer sieht alle geplanten Uebungen der Woche
- Jede Uebung hat einen Fortschrittsbalken
- Priorisierte Ansicht: offen, fast geschafft, schon erledigt
- Zusaetzlich sichtbar: wie gut die Woche insgesamt laeuft
- Optional: "heute gut machbar" statt starrer Tagesplan

### Flow C: Cardio/Warm-up schnell eintragen
- Schnellbutton fuer freie Kalorien-Eingabe
- Optional Dauer plus Intensitaet statt direkter kcal Eingabe
- Wird separat von Uebungen gelistet, aber in Tages- und Wochenkalorien eingerechnet

### Flow D: Tagesabschluss
- Tagesansicht zeigt alle heute abgehakten Uebungen
- Die pro Uebung eingetragenen Kalorien werden aufsummiert
- Ergebnis ist eine einfache Tagesgesamtzahl fuer den Kalorientracker

## Gute UX-Ideen speziell fuer ADHD
- Startscreen mit maximal 3 bis 5 klaren Aktionen
- Startscreen zeigt zuerst "Noch offen diese Woche"
- Sehr grosse Buttons fuer "Uebung abhaken"
- Zuletzt genutzte Uebungen sofort oben
- "Noch 1x diese Woche" statt abstrakter Prozentwerte
- Positive Sprache: "Du bist auf Kurs" statt "Du bist hinterher"
- Optionaler "Low Energy Modus": zeigt nur leichte oder kurze Uebungen
- Optionaler "Ich habe gerade 5 Minuten"-Filter
- Streaks nur sehr vorsichtig einsetzen, damit Aussetzer nicht demotivieren
- Re-entry Design: nach mehreren verpassten Tagen freundlich wieder einsteigen koennen

## Moegliche Differenzierungsfeatures
- Momentum statt Streak: zaehlt, wie aktiv die letzten 7 oder 14 Tage waren, ohne beim Aussetzen alles zu verlieren
- Mindestversion einer Uebung: "kleinster sinnvoller Check-in" fuer sehr niedrige Energie
- Empfehlungen basierend auf Kontext:
  - welche Uebungen sind diese Woche noch offen
  - welche dauern kurz
  - welche brauchen wenig Setup
- Schnellerfassung ueber Widgets oder Shortcuts
- Tageszusammenfassung fuer den Kalorientracker
- Physio-Modus mit Schmerz- oder Belastungsvertraeglichkeit als Zusatzfeld

## Wie Kalorien integriert sein koennen
Kalorien sollten wahrscheinlich unterstuetzend sein, nicht der Hauptfokus.
Moegliche Varianten:
- Pro Uebung wird beim Abhaken ein kcal-Wert eingetragen
- Optional kann pro Uebung ein Richtwert vorgeschlagen werden, den man nur bestaetigt oder anpasst
- Fuer Cardio/Warm-up freie kcal Eingabe
- Tagesansicht mit Summe: "Heute zusaetzlich 220 kcal"
- Export oder Copy-Button fuer Kalorientracker

Wichtig: Kraftuebungen haben oft ungenaue Kalorienwerte. Die App sollte daher lieber mit Schaetzungen und Transparenz arbeiten als so zu tun, als seien die Zahlen exakt.

Das spricht fuer ein Modell wie:
- kcal-Eingabe gehoert zum Abschluss einer Uebung
- die App merkt sich den zuletzt verwendeten Wert als Vorschlag
- am Tagesende wird alles automatisch summiert

## Statistik, die motiviert statt ueberfordert
Sinnvolle Stats:
- erledigte Uebungen pro Woche
- Zielerfuellung pro Kategorie
- Summe geschaetzter Kalorien
- haeufigste Uebungen
- durchschnittlich verwendetes Gewicht oder letzter Widerstand pro Uebung
- Anteil Physio vs Kraft vs Cardio
- beste Wochen nicht nur nach Menge, sondern nach Regelmaessigkeit

Weniger sinnvoll waere wahrscheinlich:
- zu detailreiche Satzanalysen
- zu viele Charts auf einmal
- aggressive Vergleichsmetriken

## Moegliche Screens
- Home: offene Uebungen, Vorschlaege, zuletzt gemacht, Schnellaktionen
- Woche: alle Wochenziele mit Fortschritt
- Uebungen: Bibliothek aller Uebungen
- Eintrag erfassen: ultraschneller Log-Dialog
- Tag: heutige Eintraege plus Tages-Kalorien
- Statistik: einfache motivierende Uebersicht
- Einstellungen: kcal, Erinnerungen, Einheiten, Sprache

## Offene Produktentscheidungen
### 1. Was bedeutet "1x Uebung gemacht" genau?
Moegliche Definitionen:
- einmal bewusst ausgefuehrt, unabhaengig von Satzanzahl
- eine Mindestdauer oder Mindestqualitaet erreicht
- vom Nutzer frei definierbar pro Uebung

Das ist wichtig, weil sonst Daten uneinheitlich werden.

### 2. Sollen Wiederholungen wirklich komplett ignoriert werden?
Vielleicht ja fuer Version 1. Aber eventuell waere ein optionales Notizfeld sinnvoll wie:
- leicht
- normal
- schwer
- viele Wiederholungen

So bleibt es einfach, ohne komplett blind zu sein.

### 3. Sind Tagesplaene ueberhaupt noetig?
Vielleicht ist ein klassischer Tagesplan gar nicht ideal. Besser waere eventuell:
- Wochenziele
- Priorisierung fuer heute
- Vorschlaege je nach Energie und Zeit

### 4. Wie werden Widerstaende dargestellt?
Moeglichkeiten:
- reine Zahl fuer Hanteln
- Bandfarben oder Bandlevel
- freie Texteingabe
- mehrere Widerstandsarten pro Uebung

### 5. Wie genau muessen Kalorien sein?
Wahrscheinlich eher grob. Dann sollte die App das auch offen kommunizieren.

## Gute Version-1-Scope
Eine starke erste Version koennte sehr klein bleiben:
- Uebungen anlegen
- Wochenvorlage definieren
- offene Wochenuebungen uebersichtlich anzeigen
- Uebung mit einem Tap abhaken
- Widerstand speichern
- Kalorien direkt pro abgehakter Uebung eintragen
- Tagessumme der Kalorien anzeigen
- Wochenfortschritt sehen
- einfache Statistik

Das waere wahrscheinlich schon nuetzlich genug, ohne das Produkt zu ueberladen.

## Gute spaetere Erweiterungen
- Erinnerungen nach Kontext statt fester Uhrzeit
- Apple Health / Google Fit Anbindung
- Widget fuer Schnell-Log
- Vorlagen fuer Reha, Schulter, Ruecken, Beine
- Export zu CSV oder Kalorientracker
- Sprachinput: "Schulterdruecken 12 Kilo erledigt"
- Smarte Vorschlaege basierend auf offenem Wochenziel
- Gamification, aber sanft und nicht bestrafend

## Risiken und Stolperfallen
- Zu viel Tracking macht die App wieder anstrengend
- Zu wenige Daten machen die Statistik wertlos
- Kalorien koennten falsche Genauigkeit vortaeuschen
- Wenn Wochenziele zu starr sind, fuehlt es sich wieder wie Scheitern an
- ADHD-spezifische Sprache darf nicht infantil wirken

## Produktpositionierung in einem Satz
"Ein flexibler Trainings- und Physio-Tracker fuer Menschen, die nicht in klassischen Workouts trainieren, sondern in echten Alltagsfenstern."

## Fragen, die fuer die naechste Runde spannend waeren
- Soll die App eher sehr minimalistisch sein oder eher motivierend-verspielt?
- Ist die App nur fuer dich gedacht oder spaeter auch fuer andere Nutzer?
- Soll der Fokus staerker auf Krafttraining oder gleich stark auf Physio liegen?
- Willst du Kalorien nur addieren oder auch exportieren / kopieren koennen?
- Sollen Erinnerungen spaeter wichtig werden oder eher nicht?
- Waere ein Tages-Check-in sinnvoll wie "Heute Energie: niedrig, mittel, hoch"?

## Vorschlag fuer einen klaren App-Kern
Wenn ich die Idee zuspitzen wuerde, dann so:

Die App sollte kein "Workout Logger" sein, sondern ein "Flexible Exercise Completion Tracker". Der Kern ist nicht Training als Session, sondern Training als Sammlung kleiner abgeschlossener Bewegungsmomente, die ueber eine Woche hinweg sichtbar Fortschritt ergeben.
