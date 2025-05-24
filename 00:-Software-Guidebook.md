# 1. Kontext (Context)

**Frontier** ist ein 2D-Tower-Defense-Spiel im Retro-Stil, das klassische Verteidigungsmechaniken mit strategischem Ressourcenmanagement kombiniert. Entwickelt wird es im Rahmen des PM4-Moduls an der ZHAW als spielbarer Prototyp mit vollständiger Gameplay-Loop.

Ziel des Spiels ist es, das eigene Hauptquartier (HQ) gegen zunehmend stärkere Gegnerwellen zu verteidigen. Spieler:innen platzieren Verteidigungstürme und errichten Ressourcengebäude.

**Produziert wird ein Prototyp** in Java mit der libGDX-Engine. Die Umsetzung erfolgt durch ein interdisziplinäres Team von sieben Studierenden mit Fokus auf Spieleentwicklung, UI/UX und Softwarearchitektur. Das Spiel wird als Desktop-Applikation mit Low-Resource-Footprint entwickelt, wodurch es auf verschiedensten Systemen lauffähig bleibt.

**Das Spiel richtet sich an** Fans klassischer Tower-Defense-Spiele, Retro-Gaming-Enthusiasten sowie an Spieler:innen mit Freude an taktischem Denken und Ressourcenmanagement. Die Benutzeroberfläche ist bewusst schlicht und intuitiv gehalten, um den Einstieg zu erleichtern.

---

# 2. Ziele und Hauptfunktionen (Objectives and functional overview)

Ziel von **Frontier** ist die Entwicklung eines funktionalen Prototyps mit einer vollständigen Gameplay-Loop. Das Spiel soll die zentralen Mechaniken eines Tower-Defense-Systems abbilden und um strategisches Ressourcenmanagement erweitern. Dabei stehen Spielbarkeit, technologische Machbarkeit und Erweiterbarkeit im Fokus.

Die wesentlichen Funktionen des Spiels sind:

- **Verteidigung durch Türme:** Spieler:innen platzieren Verteidigungstürme strategisch auf einer Karte, um sich gegen Wellen von Gegnern zu verteidigen.
- **Ressourcenmanagement:** Rohstoffe wie Holz, Stein und Eisen werden durch Gebäude generiert und müssen effizient verwaltet werden, um den Bau weiterer Gebäude zu ermöglichen.
- **Dynamisch steigender Schwierigkeitsgrad:** Gegnerwellen werden progressiv, Welle für Welle, anspruchsvoller, wodurch sich das Spiel stetig weiterentwickelt und die Spieler:innen zu Optimierungen zwingt.
- **Modulare Gebäudestrukturen:** Unterschiedliche Gebäudearten mit individuellen Eigenschaften und Lebenspunkten können errichtet werden.
- **Benutzerfreundliches UI:** Intuitive Steuerung, reduzierte Menüs und klare Rückmeldungen erleichtern den Einstieg und fördern den Spielfluss.
- **Audiovisuelle Atmosphäre:** Hintergrundmusik, Soundeffekte und Ambience-Sounds erzeugen ein stimmiges Spielerlebnis.

Ein erfolgreicher Projektabschluss ist erreicht, wenn:
- Die definierte Gameplay-Loop (Bauen, Ressourcen sammeln, Welle abwehren) vollständig implementiert ist
- Das Spiel fehlerfrei lauffähig ist (inkl. Build)
- Das Spiel mindestens eine manuell erstellte Karte vollständig unterstützt

Zusätzlich sollen im Hintergrund folgende technische und organisatorische Grundlagen umgesetzt werden:
- Automatisiertes Testing: Aufbau einer Teststruktur für Kernmechaniken, z. B. Ressourcenverteilung, Gegnerverhalten und Siegbedingungen
- Codequalität: Einheitliche Codekonventionen, Clean Code Prinzipien und Peer-Reviews zur Sicherstellung der Wartbarkeit
- Versionskontrolle & CI/CD: Kontinuierliche Integration über GitHub inklusive Build-Überprüfung und Deployment-Skripten
- Dokumentation: Laufende Pflege des Software Guidebooks und technischer Doku im GitHub-Wiki zur Nachvollziehbarkeit der Entwicklung

---

# 3. Qualitätsattribute (Quality Attributes / non-functional requirements)

Die folgenden nicht-funktionalen Anforderungen und Qualitätsattribute bilden die Grundlage für die technische Ausgestaltung von *Frontier*. Sie wurden realistisch und projektbezogen formuliert, um die Entwicklungsziele im Rahmen von PM4 zu unterstützen.

- **Performance**: Das Spiel soll mit mindestens 30 FPS flüssig laufen, auch auf ressourcenschwächeren Systemen. Durch den Einsatz von **libGDX**, **Ashley ECS** und **Atlas-Spritesheets** wird eine effiziente Rendering- und Ressourcenverwaltung sichergestellt.

- **Plattformkompatibilität**: Die Anwendung wird als Desktop-Spiel für **Windows** entwickelt und läuft grundsätzlich auf allen Plattformen, die eine aktuelle Java-Umgebung unterstützen.

- **Benutzerfreundlichkeit**: Die Benutzeroberfläche ist minimalistisch und selbsterklärend. Das Spiel soll ohne Anleitung intuitiv spielbar sein. Ein integriertes Tutorial ist nicht vorgesehen; stattdessen wird eine Anleitung mit Tipps, Lore und Spielführung im begleitenden Game-Booklet bereitgestellt.

- **Erweiterbarkeit**: Architektur und Code sind modular aufgebaut. Funktionen wie neue Gebäude, Gegnerarten oder zufällige Kartengenerierung können später ohne Redesign ergänzt werden.

- **Wartbarkeit**: Der Code orientiert sich an den Prinzipien des *Clean Code*. Zur einheitlichen Formatierung wird **Spotless** eingesetzt. Zudem ist **SonarQube** bereits integriert und aktiv im Einsatz. Da wir die kostenlose Lizenz von **SonarCloud** nutzen, kann die Mindestanforderung für die Testabdeckung (80 %) nicht angepasst werden – dieses Kriterium muss daher nicht erfüllt werden. Die Konfiguration von SonarQube wird derzeit weiter verfeinert, um die Codequalität gezielt zu überwachen und konkrete Verbesserungspotenziale zuverlässig aufzuzeigen.

- **Zuverlässigkeit**: Es besteht keine spezielle Fehlerbehandlung oder Failover-Logik. Das Spiel wird als Prototyp mit einfacher Stabilität entwickelt.

- **Internationalisierung**: Die Spielsprache ist **Englisch**. Mehrsprachigkeit ist nicht vorgesehen.

- **Transparenz & Debugging**: Ein einfaches **Logging-System** unterstützt die Fehlersuche während der UI- und Gameplay-Entwicklung. Umfangreiche Logging- oder Analysefunktionen sind nicht Teil des Endprodukts.

Diese Anforderungen sind bewusst schlank und fokussiert formuliert, um dem Charakter eines agilen Spielprototyps gerecht zu werden.

---

# 4. Bekannte Beschränkungen (Constraints)

Die Entwicklung von *Frontier* erfolgt im Rahmen eines akademischen Moduls mit begrenzten Ressourcen. Daraus ergeben sich technische, zeitliche und organisatorische Einschränkungen, die den Projektrahmen klar definieren:

- **Zeitlicher Rahmen**: Das Projekt wird innerhalb eines Semesters (ca. 14 Wochen) realisiert. Es wird in zweiwöchentlichen Sprints entwickelt, wobei jeweils eine Demo beim betreuenden Dozenten gezeigt wird.

- **Teamgrösse und Verfügbarkeit**: Das Entwicklerteam besteht aus sieben Studierenden, entsprechend der vorgegebenen Teamgrösse. Die Kompetenzen orientieren sich am Niveau von Teilzeit-Studierenden im dritten Studienjahr Informatik. Mehrere Mitglieder bringen vertiefte Programmiererfahrung mit. Zwei Teammitglieder haben bereits ein RPG in libGDX umgesetzt, einer davon zusätzlich ein Tower-Defense-Spiel.

- **Technologie-Stack**: Die Wahl der Technologien war frei. Es wurde Java mit dem Framework **libGDX** gewählt. Damit ist die Plattformwahl auf Systeme mit Java-Unterstützung begrenzt. Web-, Mobile- oder Cloud-Plattformen werden nicht berücksichtigt.

- **Fehlende Infrastruktur**: Derzeit steht kein dedizierter Build-Server zur Verfügung. Zudem nutzen wir keine Premium-Variante von **SonarCloud**, weshalb wir bei der Konfiguration der **SonarQube**-Analysen gewissen Einschränkungen unterliegen. Bestimmte Einstellungen können daher nur eingeschränkt angepasst werden.

- **Sicherheitsaspekte**: Aufgrund des rein lokalen Charakters werden keine sicherheitsrelevanten Funktionen implementiert.

- **Fokus auf Prototyp statt Produkt**: Es wird kein voll ausgereiftes Spiel angestrebt, sondern ein funktionaler Prototyp. Savegames sollen lediglich lokal gespeichert werden können. Cloud-Integration oder persistente Spielstände über mehrere Systeme hinweg werden nicht umgesetzt.

- **Kein Multiplayer-Modus**: Der bewusste Verzicht auf einen Mehrspielermodus wurde frühzeitig getroffen. Einerseits passt Multiplayer nicht zu den Kernmechaniken klassischer Tower-Defense-Spiele, andererseits würde dessen technische Umsetzung den Rahmen des Projekts sprengen. Der Fokus liegt auf einer starken Einzelspieler-Gameplay-Loop.

- **Verwendung freier Assets**: Für die grafische Darstellung werden kostenlose, frei verfügbare Pixelart-Sprites verwendet, darunter auch Ressourcen, die standardmässig mit libGDX ausgeliefert werden.

- **Designentscheidungen zugunsten der Umsetzbarkeit**: Pixelart wurde bewusst gewählt, da sich 2D einfacher umsetzen lässt und die grafischen Ressourcen dadurch besser kompatibel und leichter erweiterbar sind.

- **Bewusste Begrenzung der Komplexität**: Features, deren Implementierung den zeitlichen Rahmen überschreiten würde, werden in Sprint-Retrospektiven identifiziert und ggf. verworfen. Der Fokus liegt jederzeit auf der Fertigstellung der Gameplay-Loop.

- **Balancing noch in Planung**: Das Balancing-System ist derzeit noch nicht umgesetzt. Geplant ist eine mathematische Funktion, die den Schwierigkeitsgrad abhängig von der Spielrunde anpasst, um eine dynamische Spielerfahrung zu gewährleisten.

Diese Beschränkungen sind bewusst gesetzt, um den Fokus auf eine stabile, spielbare Kernversion mit vollständiger Gameplay-Loop zu legen.

---


# 5. Verwendete Prinzipien (Principles)

Die Entwicklung von *Frontier* orientiert sich an bewährten Prinzipien aus Softwarearchitektur, Programmierpraxis und agilem Arbeiten. Ziel ist es, ein wartbares, strukturiertes und nachvollziehbar entwickeltes Produkt zu schaffen.

## Architekturprinzipien

- **Entity-Component-System (ECS)**: Das Spiel verwendet das Ashley-Framework, ein leichtgewichtiges ECS-Modell, das Flexibilität und Trennung von Zuständigkeiten in der Spiellogik ermöglicht. Diese Entscheidung basiert auf den Erfahrungen aus dem vorherigen PM3-Projekt, wo eine klassische objektorientierte Architektur zu hoher Komplexität und Unübersichtlichkeit geführt hat. Die Struktur von Ashley wird im gesamten Projekt strikt durchgezogen.
- **Modularisierung**: Spiellogik, UI und Rendering sind klar getrennt, um Erweiterbarkeit und Wiederverwendbarkeit zu fördern.
- **Single Responsibility Principle (SRP)**: Komponenten und Systeme erfüllen jeweils genau eine klar definierte Aufgabe.
- **Event-Driven Architecture**: Zur Entkopplung von Systemen kommt ein Eventsystem zum Einsatz, das Spielereignisse asynchron verarbeitet.
- **Data-Driven Design**: Einheiten, Gebäude und Karten werden aus externen Dateien (z. B. JSON, TMX) geladen, um das Verhalten leicht anpassbar zu machen.
- **Layered Architecture**: UI, Spiellogik (ECS) und Ressourcen sind klar getrennt, um eine strukturierte, wartbare und erweiterbare Spielarchitektur zu gewährleisten.

## Programmierprinzipien

- **Clean Code**: Der Code wird nach sauberen Stilrichtlinien geschrieben, unterstützt durch automatisierte Formatierung und die Analyse durch **SonarQube**.
- **Testgetriebene Entwicklung (TDD-Light)**: Wo sinnvoll, werden Unit-Tests geschrieben, insbesondere bei neuen Features durch die jeweiligen Entwickler. Es kommen **JUnit** für Unit-Tests und **Mockito** für Mocking von Eingaben und Umgebungszuständen zum Einsatz. Für die Ashley engine werden hauptsächlich **Integrationstests** ausgeführt.
- **Dokumentation**: Funktionen und zentrale Mechaniken werden über Kommentare, Markdown-Dateien und ein begleitendes GitHub-Wiki dokumentiert. 
- **Factory Pattern**: Zur Erstellung komplexer Objekte (z. B. Einheiten, Partikel, UI-Elemente) kommen Factory-Klassen zum Einsatz, um die Erzeugung zu kapseln und zu vereinheitlichen.
- **Observer Pattern**: Für lose gekoppelte Kommunikation zwischen Systemen, z. B. bei Zustandsänderungen von Einheiten oder UI-Events, wird das Observer-Pattern eingesetzt, um Ereignisse effizient zu verteilen.

## Entwicklungsprozess

- **Agiles Vorgehen**: Die Entwicklung erfolgt in zweiwöchentlichen Sprints mit regelmässigen Demos. Beim Planen jedes Sprints wird eine kurze Retrospektive zum vorherigen Sprint durchgeführt.
- **GitHub-Workflow**: Entwicklung erfolgt über Feature-Branches mit Pull Requests und Code Reviews. Als unterstützende Tools werden **Desktop-Git-Clients** verwendet, um eine übersichtliche Versionskontrolle zu gewährleisten.
- **Kontinuierliche Integration**: GitHub Actions übernimmt Build-Checks.
- **Aufgabenverwaltung**: Das Team nutzt **GitHub Projects** zur Verwaltung von Tasks, User Stories und Issues. Die Kommunikation erfolgt über **Microsoft Teams**.
- **Rollenverteilung**: Es besteht eine klare interne Rollenverteilung, wie sie in der Projektskizze dokumentiert ist.

---

# 6. Architektur (Architecture)

Die Architektur von *Frontier* basiert auf einem modularen Aufbau unter Verwendung eines Entity-Component-System-Modells (ECS) mit dem Ashley-Framework. Das Design orientiert sich an klaren Trennungen zwischen Spiellogik, Daten und Darstellung und folgt den Prinzipien der Wiederverwendbarkeit und Erweiterbarkeit.

**Technologischer Überblick**
- **Programmiersprache**: Java (OpenJDK 21)
- **Framework**: libGDX
- **ECS-Framework**: Ashley

- **Build- und Deployment**: Gradle, GitHub Actions (CI/CD), Spotless (Code formatting), Construo (Artifact build), Sonarqube (Code scanning)
- **Projektstrukturierung**: Modularisiert in UI, Rendering, Logic, ECS-Komponenten

**C4-Architekturmodell (Ausblick)**

Das Team plant, die Architektur entlang des C4-Modells zu dokumentieren:

- **Context Diagram (Level 1 – System Context):**  
Zeigt, wie das Spielsystem "Frontier" mit externen Akteuren und Services (Spieler:in, GitHub) interagiert.
![C4 - Level 1 drawio](https://github.com/user-attachments/assets/570526aa-9624-4890-a000-57df44a87fb7)

Dieses Diagramm zeigt die übergeordneten Systeme und Akteure, mit denen Frontier interagiert. Der Spieler startet das Spiel über einen separaten Game Launcher, welcher vor Spielbeginn GitHub auf neue Versionen prüft. Das eigentliche Spiel wird dann lokal ausgeführt. Entwickler veröffentlichen neue Builds ebenfalls über GitHub. Das Diagramm grenzt Frontier klar von Update-Mechanismen und externen Diensten ab.

- **Container Diagram (Level 2 – Container View):**  
Zeigt die internen Hauptcontainer von *Frontier* und deren Zusammenspiel.
![C4 - Level 2 drawio](https://github.com/user-attachments/assets/e1511d30-c9b1-41ea-a7c0-15264e8e372f)

Die Container-Ansicht zeigt die interne Struktur des Frontier-Systems. Sie umfasst den Desktop-Client (die Spielanwendung selbst) und das lokale Dateisystem zur Speicherung von Spielständen im JSON-Format. Der Launcher ist als separates System dargestellt. Der Frontier Desktop Client ist modular aufgebaut: Spiellogik und Speichersysteme sind klar getrennt. GitHub dient ausschliesslich als Quelle für Updates. Die Containeransicht bildet damit die grobe technologische Gliederung des Spiels ab.

Die gestrichelte Linie stellt im Diagramm einen Lesezugriff durch das System dar, während die durchgezogene Linie eine aktive Systeminteraktion oder Schreibvorgang beschreibt.

- **Component Diagram (Level 3 – Component View):**  
Zeigt die interne Aufteilung des ECS-Containers aus Level 2 in seine Subsysteme.
![C4 - Level 3 drawio](https://github.com/user-attachments/assets/2073180d-94aa-45e2-9c70-d9d520c4b811)

Das Komponentendiagramm fokussiert sich auf die innere Struktur des Frontier Desktop Clients. Es zeigt, wie Subsysteme wie UI, Eingabe, ECS, Speichermanagement, Audio, Konfiguration, Asset-Verwaltung und Rendering zusammenarbeiten. Dabei folgt das Spiel einem Entity-Component-System-Ansatz (Ashley), bei dem Logik in Systems und Daten in Components gekapselt sind. Die Trennung zwischen Asset Manager (Ressourcen) und Render System (Darstellung) sorgt für klare Verantwortung und gute Erweiterbarkeit. Die Komponenten sind lose gekoppelt und ermöglichen eine modulare Weiterentwicklung des Prototyps.

**Hinweis zu Level 4 (Code/Klassenebene):**  
Das C4-Modell sieht optional ein Level 4 vor, das die Klassenstruktur einzelner Komponenten im Detail zeigt.  
In Frontier wurde auf ein detailliertes Klassendiagramm bewusst verzichtet, da der Prototyp keinen stabilisierten Code-Fokus auf Subsystem-Design hat. 

**Kernkomponenten**
- ECS-Systeme: Gegnerbewegung, Angriff, Ressourcenproduktion, Bauen, Schaden, Sieg/Verlust
- Komponenten: Position, Lebenspunkte, Bewegung, Angriffsverhalten, Typzuordnung, Ressourcenproduktion
- UI: Minimales HUD, Ressourcenanzeige, Build-Menü, Ready-Knopf, basierend auf Scene2D
- Input-System: Verarbeitung von Maus und Tastatur zur Platzierung und Steuerung
- Save-System (lokal): Persistiert Spielfortschritt lokal über JSON-Dateien
- Asset Manager: Lädt und verwaltet Texturen, Fonts und andere Ressourcen beim Spielstart
- Render System: Zeichnet Entities auf dem Bildschirm basierend auf Komponenten und Assets


**Besonderheiten**

- **Balancing-Logik**: Geplant durch mathematische Kurvenfunktion basierend auf Runde/Tag

---

# 7. Externe Schnittstellen (External Interfaces)

*Frontier* ist als vollständig lokales Einzelspieler-Spiel konzipiert. Externe Schnittstellen beschränken sich deshalb auf ein Minimum:

- **Update-Prüfung über GitHub**: Beim Start prüft der *Frontier-Launcher*, ob im GitHub-Repository eine neuere Version verfügbar ist. Dazu wird die aktuell installierte Version aus der lokalen `.version` Datei gelesen und mit der neuesten Version über die GitHub Release-API verglichen. Wenn eine neuere Version verfügbar ist, wird der Launcher diese automatisch herunterladen und entpacken. Die Veröffentlichung und Versionierung der Releases erfolgt über GitHub Actions.

- **Dateibasiertes Speichern und Laden**: Der Spielfortschritt wird lokal auf dem Dateisystem gespeichert. Dies stellt eine einfache externe Schnittstelle zum Betriebssystem dar, der Spielzustand wird in einer JSON Datei gespeichert.

Weitere klassische externe Schnittstellen wie Web-APIs, Multiplayer-Verbindungen, Authentifizierung oder Modding-Interfaces sind bewusst **nicht Teil des Prototyps**. Der Fokus liegt vollständig auf der Spielmechanik und der lokalen Ausführung.

---

# 8. Code

## Aufbau und Grundstruktur
Das Spiel basiert auf einem modularen Entity-Component-System (ECS) mit dem Ashley-Framework. Die Spiellogik ist in Systems und Components aufgeteilt:

| **Element**    | **Beispiele**                                                      | **Beschreibung** |
|:--------------|:--------------------------------------------------------------------|:-----------------|
| Systems       | ResourceSystem, DamageSystem, EnemySystem, BuildSystem             | Verarbeiten die Logik im Spiel. Jedes System reagiert auf bestimmte Komponenten und führt darauf basierende Aktionen aus (z. B. Bewegung, Schaden, Ressourcenverwaltung). |
| Components    | PositionComponent, HPComponent, ResourceComponent, EnemyComponent  | Reine Datencontainer ohne Logik. Sie speichern den Zustand eines Entitätsmerkmals, z. B. Position, Lebenspunkte oder Ressourcen. |

Der Game-Loop wird vom zentralen Controller gesteuert, der die Ereignisse in die jeweiligen Systeme verteilt.

## Save/Load-Mechanik
Speicherungen erfolgen lokal auf dem Dateisystem in JSON-Format. Der Speichervorgang erfasst:

| **Gespeicherte Daten** | **Beschreibung** |
|:--|:--|
| Gebäude-Status | Typ, Position, Lebenspunkte |
| Ressourcen | Holz, Stein, Eisen |
| Tageszyklus | Aktueller Tag|

Der Ladevorgang beinhaltet den Tag und beginnt an diesem neu in der Phase bevor die Gegnerwelle startet.

## Balancing-Mechanik
Das Balancing erfolgt über eine exponentielle Funktion, die die Schwierigkeit progressiv steigert.

**Beispiel:**
Gegneranzahl = a * b^(x * c) + d * sin(x + offset) + base

| **Parameter**                        | **Feldname im Code**             | **Beschreibung**                                                                 |
|-------------------------------------|----------------------------------|----------------------------------------------------------------------------------|
| `a = 25`                            | `exponentialStretcher`           | Bestimmt, wie stark die Anzahl der Gegner exponentiell wächst                   |
| `b = 2.5`                           | `base` (lokal in Methode)        | Basis der Exponentialfunktion                                                   |
| `c = 0.1`                           | `exponentialFlatOut`             | Flacht das exponentielle Wachstum ab                                            |
| `d = 5`                             | `difficultyVarianceDuringRound`  | Amplitude der Sinus-Funktion (Varianz in der Schwierigkeit)                     |
| `offset = 4.55`                     | `offset` (lokal in Methode)      | Verschiebt die Sinuswelle (um glattere Übergänge zu schaffen)                   |
| `base = 40`                         | `enemyStartingAmount`            | Basisanzahl an Gegnern, die in jeder Runde mindestens erscheinen                |

**Beispiel:**
- Runde 1: 5 Gegner
- Runde 5: ca. 11 Gegner
- Runde 10: ca. 30 Gegner

(Muss noch getestet und klar definiert werden)

Dadurch ergibt sich eine stetige, aber kontrollierbare Zunahme der Herausforderung.

## Testing-Strategie
Eine strukturierte Teststrategie wird verwendet, bestehend aus Unit-Tests und Integrationstests.

| **Testtyp** | **Ziel** | **Beispiel** |
|:--|:--|:--|
| Unit-Tests | Testen isolierter Logik (z. B. Schadenberechnung) | Test eines einzelnen Systems |
| Integrationstests | Zusammenspiel mehrerer Module (z. B. UI + Logic) | Game-Loop + Stage |
| Screenshot-Tests | Visuelle Überprüfung von UI/Spielbildschirmen | Nur bei wichtigen UI-Elementen |

Eine detaillierte Test-Decision-Matrix ist im `README.md` des Projekts dokumentiert. 

TODO: Playbook link

## Logging
Für Debugging und Fehleranalyse werden einfache Konsolenlogs genutzt:

**Geloggte Informationen:**
- Statusänderungen bei Ressourcen
- Platzierung und Schaden von Gebäuden
- Fortschritt und Ablauf von Gegnerwellen

Ziel ist es, Entwicklungs- und Spielfehler während der Tests frühzeitig zu erkennen.

# 9. Data

## Datenmodell
Das Spiel *Frontier* nutzt ein einfaches Datenmodell, um den Spielstand per JSON Datei zu speichern. 

## Speicherort
- Alle Spielstände werden **lokal** auf dem Client-Rechner gespeichert.
- Die Speicherung erfolgt im **JSON-Format**.

## Datenverantwortung (Ownership)
- Die vollständige Verantwortung über die gespeicherten Daten liegt beim Spieler.
- Die Anwendung bietet keinen Schutz vor lokalem Datenverlust (z. B. Löschen der Datei).

## Mengengerüst
- Erwartete (grob geschätzte) Grösse eines Savegames: ca. **100–200 KB**.
- Optimierung auf minimale Dateigrösse: Nur notwendige Informationen (keine redundanten Daten).
- Jede Ressource, jedes Gebäude und jede Spielfortschrittsinformation wird effizient serialisiert.

## Archivierungs- und Backup-Strategien
- Standardmässig ist **nur ein aktiver Spielstand** vorgesehen.
- Beim Speichern wird der vorhandene Spielstand **überschrieben**.
- Die Implementierung mehrerer Speicher-Slots oder automatischer Backups könnte in zukünftigen Versionen als Feature ergänzt werden.

## Besonderheiten
- Das Spiel führt beim Start einen **Update-Check über GitHub** durch.
- Der Update-Mechanismus beeinflusst nicht die lokalen Spielstände.
- Spielstände bleiben lokal erhalten, auch wenn eine neue Version installiert wird.

Diese schlanke und robuste Datenhaltung entspricht dem Fokus von *Frontier* auf ein lokal und einfach verwaltetes Spielerlebnis.

# 10. Infrastructure Architecture

## Infrastrukturübersicht
Das Spiel *Frontier* wird vollständig lokal auf Systemen betrieben.

| **Element** | **Beschreibung** |
|:--|:--|
| Zielplattform | Desktop-Computer oder Laptop |
| Betriebssysteme | OS mit Java-Unterstützung |
| Java-Umgebung | Entwickelt unter der Javaversion 21 (OpenJDK oder vergleichbare Distribution) |
| Ausführung | Lokale Installation |

## Hardwareanforderungen
- Jedes Gerät, das Windows 11 oder eine vergleichbare moderne Umgebung flüssig betreiben kann, genügt.
- Empfohlene (geschätzte) Mindestanforderungen:
  - min 4 GB RAM
  - 1 GB freier Speicherplatz

## Besonderheiten
- Keine Server, Cloud-Komponenten oder externe Infrastrukturanforderungen.
- Keine Redundanz-, Failover- oder Disaster-Recovery-Strategien notwendig.
- Keine Skalierungsanforderungen, da Einzelspieler-Offlinebetrieb.
- Alle Ressourcen-Ownerships liegen beim lokalen Nutzer.

---

# 10. Installation (Deployment)

## Für **Spieler**

Die Installation und Ausführung von *Frontier* ist einfach und erfolgt über den mitgelieferten Launcher.

| **Schritt**             | **Beschreibung**                                                                 |
|-------------------------|----------------------------------------------------------------------------------|
| 1. GitHub-Download      | Download des aktuellen Releases als ZIP oder Installer von GitHub               |
| 2. Ausführung des Launchers | Der Launcher prüft automatisch auf neue Versionen bei jedem Start             |
| 3. Start des Spiels     | Der Launcher startet die lokal gespeicherte oder aktualisierte JAR-Datei        |

### Besonderheiten für Spieler

- **Automatische Update-Prüfung** bei jedem Start
- **Lokale Spielstände bleiben erhalten** – kein Datenverlust bei Updates
- **Kein automatisches Rollback** – ältere Versionen müssen manuell installiert werden
- **Keine zusätzliche Konfiguration notwendig** – Spiel startet direkt nach dem Download

### Deployment-Details (Spieler)

| **Funktion**         | **Status**                |
|----------------------|---------------------------|
| Update-Check         | Automatisiert             |
| Update-Download      | Automatisiert             |
| Spielstart           | Automatisiert             |
| Rollback-Option      | Manuell                   |

---

## Für **Entwickler**

Entwickler benötigen Zugriff auf den Quellcode und eine geeignete Entwicklungsumgebung.

| **Schritt**           | **Beschreibung**                                                                 |
|-----------------------|----------------------------------------------------------------------------------|
| 1. Repository klonen  | `git clone https://github.com/…/frontier.git`                                   |
| 2. Projekt starten    | Ausführung über `./gradlew lwjgl3:run` im Projektverzeichnis                   |
| 3. IDE-Konfiguration  | Das Modul `desktop` muss als Startmodul in der IDE (z. B. IntelliJ) ausgewählt werden |

### Voraussetzungen

- **Java-Version**: Es muss **JDK 21** installiert sein
- **Gradle-Wrapper**: Alle Abhängigkeiten werden automatisch über `gradlew` aufgelöst
- **IDE-Kompatibilität**: Unterstützt IntelliJ IDEA und Eclipse
- **Audio unter Linux**: Eventuell zusätzliche Bibliotheken erforderlich

---

## Reflexion zur Aufsetzbarkeit

### Für Spieler

- **Intuitiv und wartungsarm**
- **Keine technischen Vorkenntnisse erforderlich**
- **Launcher übernimmt Updates und Spielstart**

### Für Entwickler

- **Schneller Einstieg dank Gradle und dokumentiertem Setup**
- **Typische Hürden:**
  - JDK-Version muss exakt stimmen
  - IDE muss Arbeitsverzeichnis korrekt setzen
  - Bei falschem Asset-Zugriff: Spiel startet, aber ohne Inhalte


Developer starter guide: [Developer setup](https://github.com/ZHAW-Team-Toxic/PM4-Team-Toxic/wiki/Developer-setup-up)

---

# 11. Operation und Support

## Überwachungs- und Support-Funktionen
Das Spiel *Frontier* setzt einfache Debugging-Mechanismen für den Entwicklungsprozess ein. Diese Funktionen unterstützen die Entwickler, sind aber für Spieler:innen im normalen Betrieb nicht sichtbar.

> **Hinweis:** 
> Die Art und Menge der Debug- und Status-Logs wird von den jeweiligen Entwickler:innen je nach Komplexität und Bedarf des bearbeiteten Issues individuell festgelegt.

## Fehler- und Statuslogging
- Alle Logs sind **volatile**: Sie werden **nicht gespeichert**, sondern existieren nur während der aktuellen Spielsitzung.
- Unterschiedliche Issues führen zu unterschiedlich detaillierten Log-Ausgaben (je nach Problemkomplexität).
- Spieler:innen sehen keine Debug-Ausgaben im Spiel selbst.

## Logauswertung und Aufbewahrung
- Keine strukturierte Speicherung oder Analyse der Logs vorgesehen.
- Logs dienen ausschliesslich der kurzfristigen Fehlererkennung im Entwicklungsprozess.

## Konfigurationsänderungen und Neustart
- Aktuell gibt es keine Grafikeinstellungen im Spiel.
- Sollte in Zukunft eine Konfigurationsänderung für Grafikoptionen implementiert werden, könnte ein Neustart notwendig werden.

## Besonderheiten
- Das Spiel wurde bewusst so gestaltet, dass **Betrieb und Support minimal** sind.
- Ziel ist ein reibungsloses Einzelspieler-Erlebnis ohne technische Barrieren oder Verwaltungsaufwand für Endnutzer:innen.

*Frontier* ist damit auf eine einfache Bedienung und wartungsarme Nutzung optimiert.

# 12. Entscheidungs-Logbuch (Decision Log, ADR/MADR)

---

## 12.1 Entscheidungen im Frühstadium

In dieser Phase wurden grundlegende Weichenstellungen getroffen, die den Projektverlauf stark beeinflusst haben. Die folgenden Entscheidungen wurden vor Beginn der eigentlichen Implementierung getroffen (meist in SW 1–2):

---

### Entscheidung: Verwendung von Ashley ECS statt objektorientierter Architektur

* **Status:** accepted
* **Datum:** Projektstart
* **Entscheidungsträger:** Manuel Strenge, Thomas Hilberink

#### Kontext

Im PM3-Projekt hatte ein Manuel Strenge und Thomas Hilberink bereits ein vergleichbares Spiel mit klassisch objektorientierter Struktur umgesetzt. Dabei führten komplexe Vererbungsstrukturen und enge Kopplung zu schlechter Wartbarkeit, steigendem Aufwand und mangelhafter Erweiterbarkeit.

#### Entscheidung

Frühzeitig wurde beschlossen, das Ashley Entity-Component-System zu verwenden, um Spielzustände flexibel und lose gekoppelt modellieren zu können.

#### Begründung

* Klare Trennung von Daten (Komponenten) und Verhalten (Systeme)
* Vereinfachtes Testen und Debugging
* Bessere Wartbarkeit und Erweiterbarkeit durch Modularisierung
* Erfahrung mit Ashley war im Team bereits vorhanden

#### Konsequenzen

* Sämtliche Spielmechaniken wurden auf Ashley-Komponenten und -Systeme ausgelegt
* Architektur musste initial vollständig auf ECS-Prinzipien abgestimmt werden
* Gute Grundlage für spätere Funktionserweiterungen (z. B. Zeitreise, KI, Ressourcen)

---

### Entscheidung: Spielsprache und Code sind Englisch

* **Status:** accepted  
* **Datum:** Projektstart 
* **Entscheidungsträger:** Projektteam geschlossen  

#### Kontext

Um *Frontier* einer internationalen Zielgruppe zugänglich zu machen und gängigen Standards in der Spieleentwicklung zu folgen, wurde frühzeitig festgelegt, dass die Sprache des Spiels sowie des Quellcodes Englisch ist. Eine einheitliche Sprache erhöht die Verständlichkeit, Wartbarkeit und Wiederverwendbarkeit des Projekts – insbesondere bei späterer Veröffentlichung oder externer Mitarbeit.

#### Entscheidung

Sowohl die Benutzeroberfläche (UI) des Spiels als auch alle Codebestandteile (Klassen-, Methoden- und Variablennamen sowie Kommentare) werden vollständig in englischer Sprache umgesetzt.

#### Konsequenzen

- Internationale Nutzbarkeit ohne Übersetzungsaufwand  
- Einheitliche Benennung und bessere Lesbarkeit im Code  
- Geringe Einstiegshürde für nicht-englischsprachige Teammitglieder, aber langfristig klarer Vorteil

---

### Entscheidung: Continuous Delivery über GitHub und lokalen Launcher

* **Status:** accepted
* **Datum:** frühe Konzeptionsphase (SW 1–2)
* **Entscheidungsträger:** Entwicklerteam, basierend auf Dozentenempfehlung

#### Kontext

Im Rahmen des Moduls wurde empfohlen, das Spiel mit einem Continuous-Delivery-Ansatz auszustatten. Aufgrund des Projektumfangs und der geringen Infrastrukturanforderungen war klar, dass kein externer Buildserver oder CI/CD-System mit eigenem Hosting zum Einsatz kommen sollte.

#### Entscheidung

Stattdessen wurde ein eigener Launcher entwickelt, der beim Spielstart prüft, ob eine neue Version auf GitHub verfügbar ist. Falls vorhanden, wird diese heruntergeladen und lokal ersetzt.

#### Begründung

* Keine Notwendigkeit für zentrale Server oder Datenbanken
* Niedriger Integrationsaufwand
* Nutzung bestehender Tools (GitHub Releases, GitHub Actions)
* Einfaches Handling für Entwickler\:innen und Tester\:innen

#### Konsequenzen

* Nutzer benötigen nur den Launcher – dieser erledigt Update-Check und Start
* Lokale Spielstände bleiben erhalten
* Kein komplexes Deployment oder Rollback notwendig
* Lösung erfüllt die modulare Anforderung nach Continuous Delivery

---

### Entscheidung: Verzicht auf Ingame-Tutorial zugunsten eines Game-Booklets

* **Status:** accepted
* **Datum:** frühe Konzeptionsphase (SW 1–2)
* **Entscheidungsträger:** Manuel Strenge

#### Kontext

Das PM4-Modul schreibt ein separates NoTech-Produkt vor. Im Rahmen der Konzeptentwicklung entstand die Idee, ein Game-Booklet zu gestalten, das sowohl zur Lore als auch zur Einführung ins Spiel dient. Gleichzeitig hätte ein interaktives Tutorial im Spiel Entwicklungsressourcen gebunden, die an anderer Stelle (Gameplay-Loop, UI, Zeitreise) sinnvoller eingesetzt wurden.

#### Entscheidung

Das Ingame-Tutorial wurde komplett weggelassen. Stattdessen wurden Tipps, Einführungen und Lore-Elemente ins Game-Booklet integriert, das dem Spiel beigelegt wird.

#### Begründung

* Vereinbarkeit mit NoTech-Anforderung
* Reduktion des UI- und Implementierungsaufwands
* Spieler\:innen sollen das Spiel auf eigene Weise entdecken können
* Narrative und Einführung lassen sich im Booklet ansprechender und vollständiger abbilden

#### Konsequenzen

* Kein Tutorial im Spiel selbst vorhanden
* Game-Booklet dient als kombinierte Spielanleitung und Lore-Einstieg
* Spieler\:innen erhalten alle relevanten Informationen über das Booklet

---

### Entscheidung: Verzicht auf Multiplayer-Modus

* **Status:** accepted
* **Datum:** frühe Konzeptionsphase (SW 2–3)
* **Entscheidungsträger:** Manuel Strenge

#### Kontext

In der frühen Konzeptionsphase stand die Frage im Raum, ob *Frontier* auch im Multiplayer spielbar sein soll. Verschiedene Tower-Defense-Vorbilder wurden diskutiert. Die meisten erfolgreichen Spiele des Genres setzen konsequent auf Einzelspieler-Erfahrung. Zudem hätte ein Mehrspielermodus erhebliche Auswirkungen auf die Systemarchitektur und die Umsetzbarkeit im Rahmen von PM4 gehabt.

#### Entscheidung

Das Spiel wird ausschliesslich als Einzelspieler-Erlebnis konzipiert. Die gesamte Spielmechanik, Architektur und UI wird auf diese Nutzung ausgelegt.

#### Begründung

* Multiplayer widerspricht dem klassischen Flow von Tower-Defense-Spielen
* Technischer Aufwand für Netzwerk, Synchronisierung und Testing wäre zu hoch
* Fokus auf stabile Gameplay-Loop mit Ressourcen- und Zeitreise-Mechanik
* Einzelspieler erlaubt mehr Kontrolle über Spielfluss und Balancing

#### Konsequenzen

* Keine Netzwerk- oder Serverarchitektur notwendig
* Keine Parallelisierung oder Client-Server-Struktur
* UI und Spiellogik wurden vollständig auf Einzelspielererlebnis abgestimmt
* Entlastung des Teams bei Testing, Architektur und Kommunikation

### Game Engine: LibGDX

* Status: accepted  
* Date: Vor beginn des semseters
* Drivers: Sercan Ay, Kevin Sonnek, Oliver Hearn 

#### Context

Für die Entwicklung unseres Spiels musste eine passende Game Engine gewählt werden. Zur Auswahl standen unter anderem Unity, und LibGDX.

#### Decision

Wir haben uns für **LibGDX** entschieden.

#### Consequences

Die Entscheidung fiel zugunsten von LibGDX, da zwei Teammitglieder bereits fundierte Erfahrungen aus dem Modul **PM3** mitbringen. Dadurch profitieren wir von einer flachen Lernkurve, schnelleren Entwicklungsschritten und weniger Einarbeitungszeit. Zudem ist LibGDX leichtgewichtig, Java-basiert und gut geeignet für 2D-Spiele – passend zu unserem Projektumfang.

---

## 12.2 Entscheidungen vor SW 6

### Entscheidung: Logging via Gdx.app.debug zur Unterstützung der Entwicklung

* **Status:** accepted
* **Datum:** [27-03-2025]
* **Entscheidungsträger:** Kevin Sonnek

#### Kontext

Während der Implementierung komplexerer UI- und Systeminteraktionen zeigte sich, dass eine einfache und direkte Methode zur Laufzeitbeobachtung und Fehlersuche notwendig war.

#### Entscheidung

Es wurde beschlossen, gezielte Konsolen-Ausgaben (`Gdx.app.debug`) zu verwenden, um den Zustand von Systemen, Ressourcen und Interaktionen während der Entwicklung transparent zu machen.

#### Begründung

* Niedriger Implementierungsaufwand
* Plattformunabhängig und direkt sichtbar
* Ermöglicht schnelles Debugging ohne externe Tools
* Entwicklerspezifisch konfigurierbar je nach Komplexität des Features

#### Konsequenzen

* Logging ist rein temporär und wird nicht persistiert
* Unterschiedlicher Detailgrad je nach Feature oder Problemstellung
* Spieler\:innen erhalten keine Debug-Ausgaben
* Unterstützt Fehlersuche im Rahmen lokaler Tests

---

## 12.3 Entscheidungen vor SW 7

### Entscheidung: Assets können unterschiedliche Tile-Grössen haben (z. B. 1 oder 3 Tiles breit)

* Status: accepted  
* Datum: [03-04-2025]  
* Entscheidungsträger: gesamtes Team  
* Technische Story: [Kein Ticket verlinkt]

#### Kontext und Problemstellung  
Bisher unterstützt der Code nur Assets, die genau eine Tile breit sind. Dies limitiert das visuelle und funktionale Design der Spielwelt erheblich. Wir möchten auch grössere Assets ermöglichen, z. B. Gebäude, die drei Kacheln breit sind, um mehr Vielfalt und strategische Tiefe im Gameplay zu schaffen. Daher muss der Code angepasst werden, damit verschiedene Asset-Grössen unterstützt werden.

#### Entscheidungsgründe  
- Flexibleres Game Design  
- Bessere visuelle Vielfalt  
- Vorbereitung auf zukünftige Gebäudetypen mit grösseren Abmessungen  
- Reduktion von Workarounds im Level-Design

#### Betrachtete Optionen  
- Status quo beibehalten (nur 1-Tile-grosse Assets)  
- Unterstützung für mehrere Breiten (z. B. 1 oder 3 Tiles)  
- Dynamische Grössen für Assets vollständig einführen (beliebige Breiten)

#### Ergebnis  
**Ausgewählte Option: Unterstützung für mehrere Breiten (z. B. 1 oder 3 Tiles)**  
- einfache Erweiterung ohne komplettes Rewriting  
- deckt die aktuellen Anforderungen ab  
- kompatibel mit bestehenden Datenstrukturen bei minimalen Änderungen

#### Vor- und Nachteile der Optionen

**Option 1: Nur 1-Tile-Assets**  
+ einfach zu implementieren  
– limitiert Designmöglichkeiten, wirkt eintönig

**Option 2: 1 oder 3 Tiles erlaubt**  
+ gute Balance zwischen Flexibilität und Komplexität  
– Spezialfälle erfordern zusätzliche Logik

---

## 12.4 Entscheidungen vor SW 8

### Entscheidung: Nur wichtige Punkte im Spiel testen

* Status: accepted  
* Datum: [05-05-2025]  
* Entscheidungsträger: Team  

#### Kontext  
Wartbarkeit und spätere Refaktorierbarkeit verbessern.

#### Entscheidung  
Nur zentrale Systeme testen, die direkt mit der Engine oder Helferklassen wie dem BuildingPlacer/Remover interagieren.

#### Konsequenzen  
Einfacheres Debugging und sicherere Änderungen.

---

### Entscheidung: Verwendung einer separaten Test-Map

* Status: accepted  
* Datum: [05-05-2025]  
* Entscheidungsträger: kevin Sonnek 

#### Kontext  
Isolierter Kartenkontext war notwendig für Systemtests.

#### Entscheidung  
Verwendung einer Mock-Map mit Testengine.

#### Konsequenzen  
Schnellere und fokussiertere Tests.

---

### Entscheidung: Stil von 16x16 auch für grössere Gebäude beibehalten

* Status: accepted  
* Datum: [05-05-2025]  
* Entscheidungsträger: Team  

#### Kontext  
Visuelle Konsistenz und technische Einfachheit.

#### Entscheidung  
Keine detaillierteren Tiles (z. B. 32x32). Falls nötig, grössere Strukturen durch Upscaling von 16x16 mit Nearest-Neighbor erzeugen.

#### Konsequenzen  
Weniger Sprite-Aufwand, konsistentes visuelles Erscheinungsbild.

---

### Entscheidung: Mehrkachelige Ressourcen zulassen

* Status: accepted  
* Datum: [05-05-2025]  
* Entscheidungsträger: Team  

#### Kontext  
Wird bereits durch Gebäudelogik unterstützt.

#### Entscheidung  
Ressourcen dürfen auch mehr als eine Kachel belegen (z. B. grosse Steine).

#### Konsequenzen  
Mehr Designmöglichkeiten mit minimalem Mehraufwand.

---

## 12.5 Entscheidungen vor SW 9

### Entscheidung: Trennung von kontinuierlichen und einmaligen Animationen

* Status: accepted  
* Datum: [05-05-2025]  
* Entscheidungsträger: Kevin Sonnek

#### Kontext  
Bessere Steuerung z. B. von Angriffen vs. Idle/Weglauf-Animationen.

#### Entscheidung  
Getrennte Systeme mit gemeinsamer Animations-Queue verwenden.

#### Konsequenzen  
Animationen einfacher steuer- und kombinierbar.

---

## 12.6 Entscheidungen vor SW 10

### Entscheidung: Wände nur noch 1x1 statt 2x2 oder 3x3

* Status: accepted  
* Datum: [05-05-2025]  
* Entscheidungsträger: Kevin Sonnek 

#### Kontext  
Mehrkachelige Wände erhöhen Komplexität und Sprite-Aufwand.

#### Entscheidung  
Nur 1x1-Wand-Tiles zulassen.

#### Konsequenzen  
Vereinfachte Implementierung, Verzicht auf Festungs-Optik.

### Entscheidung: Verzicht auf Zeitreise-Funktion

* Status: accepted  
* Datum: [24-05-2025]  
* Entscheidungsträger: Manuel Strenge

#### Kontext  
Die geplante Zeitreise-Mechanik hätte Entwicklungsaufwand erfordert, insbesondere in den Bereichen Spielzustandsverwaltung, Benutzeroberfläche und Balancing. Aufgrund des aktuellen Projektzeitrahmens ist eine saubere und fehlerfreie Umsetzung nicht realistisch.

#### Entscheidung  
Die Zeitreise-Funktion wird nicht weiterverfolgt und aus dem Scope von SW 10 gestrichen.

#### Konsequenzen  
- Fokus auf stabile Kernmechaniken (Kampf, Bau, Verteidigung)  
- Reduzierung von Komplexität und Entwicklungsrisiko  
- Potenzial für Wiedereinführung in späterer Version erhalten

---
### Entscheidung: Git-Tagging-Strategie für Releases

* **Status:** accepted  
* **Datum:** [05-05-2025]  
* **Entscheidungsträger:** Thomas Hilberink

#### Kontext

Da *Frontier* und der dazugehörige Launcher getrennt versioniert und entwickelt werden, wird eine eindeutige und konsistente Tagging-Strategie benötigt. Diese soll auf einen Blick erkennbar machen, welche Komponente betroffen ist, und eine saubere Trennung der Release-Historie ermöglichen – insbesondere für automatisierte Prozesse wie Update-Prüfungen und Changelogs.

#### Entscheidung

Die folgende Git-Tagging-Strategie wird verbindlich verwendet:

- **Spiel (Frontier):** `frontier-v<game_version>`  
- **Launcher:** `frontier-launcher-v<launcher_version>`

Beispiele:
- `frontier-v1.3.0` – Release der Spielversion 1.3.0  
- `frontier-launcher-v0.9.2` – Release der Launcher-Version 0.9.2

#### Konsequenzen

- Klare Trennung zwischen Spiel- und Launcher-Releases  
- Einfaches automatisiertes Parsen und Filtern in CI/CD-Pipelines  
- Verbesserte Übersichtlichkeit in Git-Tags und GitHub-Release-Übersichten  
- Einheitliches Namensschema für künftige Tools oder Versionierungsprozesse

---

## 12.7 Entscheidungen vor SW 11

### Entscheidung: Verzicht auf Progress-Phase im Rundenverlauf

* Status: draft  
* Datum: [05-05-2025]  
* Entscheidungsträger: Team  

#### Kontext  
Progress-Phase brachte kaum spielerischen Mehrwert.

#### Entscheidung  
Nur noch Collection- und Angriffsphase, Progress wird vorerst übersprungen.

#### Konsequenzen  
Vereinfachter Turnablauf, Test der Spieltiefe ohne diese Phase.

---

## 12.8 Entscheidungen vor SW 12

### Entscheidung: Drei standardisierte Gegnertypen

* Status: accepted  
* Datum: [2025-05-04]  
* Entscheidungsträger: Thomas Hilberink

#### Kontext  
Klare, einfache Gegnertypen erleichtern Balancing und Gameplay-Logik.

#### Entscheidung  
Einführung von drei Grundtypen:
- **Orc**: Standardgegner  
- **Goblin**: schneller, schwacher Gegner  
- **Dämon**: langsamer, starker Tank-Gegner

#### Konsequenzen  
- Einfacheres Balancing  
- Klare visuelle Unterscheidbarkeit  
- Grundlage für spätere Spezialeinheiten

---

### Entscheidung: Gegneranzahl und Typenverteilung per Funktion bestimmen

* Status: accepted  
* Datum: [2025-05-04]  
* Entscheidungsträger: Kevin Sonnek

#### Kontext  
Starre oder lineare Modelle boten zu wenig Skalierbarkeit und Herausforderung.

#### Entscheidung  
Gegneranzahl wird pro Runde durch Funktion berechnet:  
`f(x) = a * b^(x * c) + d * sin(x + offset) + base 
Die Gegnertypverteilung erfolgt prozentual anhand definierter Schwellenwerte (z. B. Runde 5, 8, 12).

#### Konsequenzen  
- Schwierigkeit skaliert automatisch  
- Mehr Abwechslung mit Fortschritt  
- Balancing über Funktion und Prozente leicht anpassbar


