# Frontier – Manuelles Test-Playbook (SOLL-Version)

> Dieses Dokument beschreibt die erwarteten Funktionen und zugehörigen manuellen Tests für das Spiel *Frontier* in seiner spielbaren Alpha-Version. Es dient als Qualitätssicherungstool für Entwickler und als Nachweis für funktionale Fortschritte.

---

## Allgemeine Hinweise
**Ein Release ist nur erlaubt, wenn alle Tests in diesem Dokument in einem kompletten Playthrough bestanden wurden.**

- Spiel starten mit:
  - `./gradlew lwjgl3:run` (Linux/macOS)
  - `gradlew.bat lwjgl3:run` (Windows)
- Standard-Map verwenden
- Teststatus markieren:  
  - [ ] funktioniert  
  - [ ] teilweise  
  - [ ] fehlt/fehlerhaft

---

## Testkategorien & Testfälle

### 1. Spielstart & Hauptmenü

**T-00**: *Spiel wird korrekt initialisiert*

* Ziel: Alle assets wurde korrekt geladen
* Erwartet:
  1. HQist vorhanden
  2. Startressource sind vorhanden
    1. Holz: 15 + 2
    2. Stein: 15 + 2
    3. Eisen: 15 + 2
  3. Terrain ist geladen
    1. Grass
    2. Wasser
    3. Wald
    4. Stein
    5. Eisen
    6. Gelbes Grass
  4. UI ist korrekt dargestellt
    1. Rechts oben: Ressourcen
    2. Rechts unten: Knöpfe
       1. Zahnrad -> Pausenmenü
       2. Feuer -> Nächste Runde
       3. Spitzhacke -> Baumenü
       4. Kaputte Spitzhacke -> Abbrissmenü

* Status: \[  ]

**T-11**: *Spiel startet korrekt*

* Ziel: Keine Fehler beim Start
* Schritte:

  1. Starte Spiel
  2. Beobachte Ladebalken und Übergang zum Hauptmenü
  3. Hauptmenü mit Hintergrundbild und Animationen ist vorhanden
* Erwartet: Keine Exceptions, Hauptmenü wird geladen, Optionen werden angezeigt
* Status: \[  ]

**T-12**: *Menübuttons reagieren korrekt*

* Ziel: UI ist funktionsfähig/Speicher- und Ladefunktion
* Schritte:

  1. Klicke auf "Start"
  2. Baue einen Turm
  3. Speichere den Spielstand
  4. Klicke auf "Exit"
  5. Starte das Spiel erneut
  6. Klicke auf "Load"

* Erwartet: "Start"/"Load" öffnet Map und lädt gesamtes Terrain korrekt, "Speichern" erstellt einen Spielzustand, "Exit" beendet Spiel
* Status: \[  ]

---

### 2. Gegnerverhalten & Kampf

**T-20**: *Start einer Gegnerwelle per Knopf*

* Erwartet: Gegner erscheinen auf gelben Feldern
* Status: \[  ]

**T-21**: *Gegner laufen auf HQ zu und greifen an*

* Ziel: Pfadfindung aktiv, HQ verliert HP
* Status: \[  ]

**T-22**: *Türme greifen automatisch Gegner an*

* Erwartet: Gegner verlieren HP und sterben
* Status: \[  ]

**T-23 (negativ)**: *Gegner spawn in zu hoher Anzahl führt zu FPS-Einbruch*

* Ziel: Bug dokumentieren
* Alternatives Ziel: Mathematische Formel anpassen
* Status: \[  ]

**T-24 (negativ)**: *Erste Welle ist nicht zu gross*

* Ziel: Ein Turm kann erste Welle (wenn sinnvoll platziert) abwehren
* Status: \[  ]

---

Zwischenschritt: Spiel springt kann tot des letzten Gegners automatisch zum nächsten Tag
* Status: \[  ]

---

### 3. Karte & Baugrenzen

**T-30**: *Baugrenzen werden angezeigt*

* Ziel: Kein Bau auf Wald, Stein, Eisen, Wasser
* Schritte:

  1. Öffne Baumenü
  2. Bewege Maus über verbotene Tiles und versuche zu bauen
* Erwartet: Popup Benachrichtigung / nicht platzierbar
* Status: \[  ]

---

### 4. Ressourcenmanagement

**T-40**: *Gebäude produzieren Ressourcen nach Überleben des Tages*

* Schritte:

  1. Baue 1x Ressourcengebäude an Ressourcenrand
  2. Ressource wird rechts oben angezeigt

* Erwartet: Holz: 3 + *3-7*
* Wiederhole für Stein
* Erwartet: Stein 13 + *3-7
* Wiederhole für Eisen
* Erwartet Eisen 13 + *3-7*
* Status: \[  ]

* Gehe in die nächste Kampfphase -> Alle Additionen der Ressourcen sollten korrekt ausgerechnet worden sein
* Status: \[  ]

---

### 5. Bau & Abbau

**T-50**: *Gebäude lassen sich abreissen (mit UI-Klick)*

* Schritte:
  1. Lösche Eisen Gebäude

* Erwartet: Gebäude verschwindet, Feld wird wieder frei, Ressourcen werden korrekt angezeigt -> Eisen wieder nur bei *x + 2*
* Status: \[  ]

---

### 6. Tagesverlauf & Fortschritt

**T-60**: *Gegnerzahl steigt mit Formel (siehe Entschluss vom 04.05., siehe Ergebnis T-53)*

* Schritte:
  1. Lösche alle Gebäude, ausser HQ
  2. Starte nächste Tag

* Erwartet: Spürbar mehr Gegner in dieser Runde
* Status: \[  ]

**T-62**: *Spiel endet bei HQ-Zerstörung (Game Over)*

* Erwartet: "Deafeat" Bildschirm wird angezeigt, Spiel kehrt zum Titelbildschirm zurück
* Status: \[  ]

---

### 7. Feedback & UI

**T-70**: *HP-Balken auf Gebäuden sichtbar*

* Erwartet: Balken erscheint bei Schaden
* Status: \[  ]

**T-71**: *Visualisierung von Bauverbot sichtbar (Rot-Färbung)*

* Status: \[  ]

**T-72 (negativ)**: *Feedback bei fehlenden Ressourcen für Bau*

* Ziel: Später visuelles Signal einbauen, siehe T-42
* Status: \[  ]

---

### 8. Offene Punkte / Bugs

**B-01**: Gegner manuell spawnbar – führt zu FPS-Einbruch
**B-02**: Kein Sound trotz Implementierungsmöglichkeit
**B-03**: Kein Feedback bei Platzierungsfehlern (nur rot)
**B-04**: Speicherfunktion nicht fertiggestellt
**B-05**: Zeitreise verworfen, aber UI-Reste vorhanden?

---

## Abschluss

* Jeder Test soll vor einem Release durchgeführt werden
* Ein komplett erfolgreich durchgeführter Testlauf, erlaubt den nächsten Release
* Testergebnis mit Datum, Name und Änderungsstatus im Log protokollieren
* Bei neuen Features: Neue Test-ID erstellen und an diese Struktur anlehnen



## LOG:
Date: 23.05.25
Erstellte Fehlerliste aufgrund ausgeführter Tests:
![grafik](https://github.com/user-attachments/assets/e9d7efd7-e1b2-4d04-85cb-8505fd0d1440)


