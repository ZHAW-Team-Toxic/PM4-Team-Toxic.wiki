# 1. Kontext (Context)

**Frontier** ist ein 2D-Tower-Defense-Spiel im Retro-Stil, das klassische Verteidigungsmechaniken mit strategischem Ressourcenmanagement und einer einzigartigen Zeitreise-Funktion kombiniert. Entwickelt wird es im Rahmen des PM4-Moduls an der ZHAW als spielbarer Prototyp mit vollständiger Gameplay-Loop.

Ziel des Spiels ist es, das eigene Hauptquartier (HQ) gegen zunehmend stärkere Gegnerwellen zu verteidigen. Spieler:innen platzieren Verteidigungstürme, errichten Ressourcen- und Produktionsgebäude und nutzen das taktische "Tages-Wiederholen"-Feature, um durch Zeitreise strategisch aus Fehlern zu lernen.

**Produziert wird ein Prototyp** in Java mit der libGDX-Engine. Die Umsetzung erfolgt durch ein interdisziplinäres Team von sieben Studierenden mit Fokus auf Spieleentwicklung, UI/UX und Softwarearchitektur. Das Spiel wird als Desktop-Applikation mit Low-Resource-Footprint entwickelt, wodurch es auf verschiedensten Systemen lauffähig bleibt.

**Das Spiel richtet sich an** Fans klassischer Tower-Defense-Spiele, Retro-Gaming-Enthusiasten sowie an Spieler:innen mit Freude an taktischem Denken und Ressourcenmanagement. Die Benutzeroberfläche ist bewusst schlicht und intuitiv gehalten, um den Einstieg zu erleichtern.

---

# 2. Ziele und Hauptfunktionen (Objectives and functional overview)

Ziel von **Frontier** ist die Entwicklung eines funktionalen Prototyps mit einer vollständigen Gameplay-Loop. Das Spiel soll die zentralen Mechaniken eines Tower-Defense-Systems abbilden und um strategisches Ressourcenmanagement sowie eine innovative Zeitreise-Funktion erweitern. Dabei stehen Spielbarkeit, technologische Machbarkeit und Erweiterbarkeit im Fokus.

Die wesentlichen Funktionen des Spiels sind:

- **Verteidigung durch Türme und Strukturen:** Spieler:innen platzieren Verteidigungstürme und andere Strukturen strategisch auf einer Karte, um sich gegen Wellen von Gegnern zu verteidigen.
- **Ressourcenmanagement:** Rohstoffe wie Holz, Stein, Eisen und Gold werden durch Gebäude generiert und müssen effizient verwaltet werden, um Bau, Upgrades und Reparaturen zu ermöglichen.
- **Zeitreise-Mechanik:** Das Hauptquartier (HQ) kann nach einer bestimmten Anzahl an Spieltagen einen "Rewind" auslösen, um den letzten Tag zu wiederholen. Diese Funktion erlaubt taktisches Experimentieren und Lernen aus Fehlern.
- **Dynamisch steigender Schwierigkeitsgrad:** Gegnerwellen werden progressiv, Welle für Welle, anspruchsvoller, wodurch sich das Spiel stetig weiterentwickelt und die Spieler:innen zu Optimierungen zwingt.
- **Modulare Gebäudestrukturen:** Unterschiedliche Gebäudearten mit individuellen Eigenschaften und Lebenspunkten können errichtet und verbessert werden.
- **Benutzerfreundliches UI:** Intuitive Steuerung, reduzierte Menüs und klare Rückmeldungen erleichtern den Einstieg und fördern den Spielfluss.
- **Audiovisuelle Atmosphäre:** Hintergrundmusik, Soundeffekte und Ambience-Sounds erzeugen ein stimmiges Spielerlebnis.

Ein erfolgreicher Projektabschluss ist erreicht, wenn:
- Die definierte Gameplay-Loop (Bauen, Ressourcen sammeln, Welle abwehren, Zeitreise) vollständig implementiert ist
- Das Spiel fehlerfrei lauffähig ist (inkl. Build)
- Die Zeitreise-Funktion spielentscheidend nutzbar ist
- und das Spiel mindestens eine manuell erstellte Karte vollständig unterstützt

Zusätzlich sollen im Hintergrund folgende technische und organisatorische Grundlagen umgesetzt werden:
- Automatisiertes Testing: Aufbau einer Teststruktur für Kernmechaniken, z. B. Ressourcenverteilung, Gegnerverhalten und Siegbedingungen
- Codequalität: Einheitliche Codekonventionen, Clean Code Prinzipien und Peer-Reviews zur Sicherstellung der Wartbarkeit
- Versionskontrolle & CI/CD: Kontinuierliche Integration über GitHub inklusive Build-Überprüfung und Deployment-Skripten
- Dokumentation: Laufende Pflege des Software Guidebooks und technischer Doku im GitHub-Wiki zur Nachvollziehbarkeit der Entwicklung

---

# 3. Qualitätsattribute (Quality Attributes / non-functional requirements)

Die folgenden nicht-funktionalen Anforderungen und Qualitätsattribute bilden die Grundlage für die technische Ausgestaltung von *Frontier*. Sie wurden realistisch und projektbezogen formuliert, um die Entwicklungsziele im Rahmen von PM4 zu unterstützen.

- **Performance**: Das Spiel soll mit mindestens 30 FPS flüssig laufen, auch auf ressourcenschwächeren Systemen. Durch den Einsatz von **libGDX**, **Ashley ECS** und **Atlas-Spritesheets** wird eine effiziente Rendering- und Ressourcenverwaltung sichergestellt.

- **Plattformkompatibilität**: Die Anwendung wird als Desktop-Spiel für **Windows** und **macOS** entwickelt und läuft grundsätzlich auf allen Plattformen, die eine aktuelle Java-Umgebung unterstützen.&#x20;

- **Benutzerfreundlichkeit**: Die Benutzeroberfläche ist minimalistisch und selbsterklärend. Das Spiel soll ohne Anleitung intuitiv spielbar sein. Ein integriertes Tutorial ist nicht vorgesehen; stattdessen wird eine Anleitung mit Tipps, Lore und Spielführung im begleitenden Game-Booklet bereitgestellt.

- **Erweiterbarkeit**: Architektur und Code sind modular aufgebaut. Funktionen wie neue Gebäude, Gegnerarten oder zufällige Kartengenerierung können später ohne Redesign ergänzt werden.

- **Wartbarkeit**: Der Code folgt Clean-Code-Prinzipien. Ein **Code Formatter** wird verwendet. **SonarQube** ist bereits integriert und aktiv im Einsatz; die Konfiguration wird derzeit noch feinjustiert, um die Codequalität gezielt zu überwachen und Verbesserungspotenziale zuverlässig aufzuzeigen.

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

- **Fehlende Infrastruktur**: Es gibt keinen dedizierten Build-Server. Allerdings ist geplant, mithilfe von **GitHub Actions** eine automatisierte Prüfung beim Spielstart zu implementieren, die erkennt, ob eine neue Version verfügbar ist. Falls ein Update erkannt wird, kann dieses direkt aus dem Git-Repository heruntergeladen werden. Die Builds erfolgen weiterhin lokal, das Deployment wird dadurch jedoch teilautomatisiert.

- **Sicherheitsaspekte**: Aufgrund des rein lokalen Charakters werden keine sicherheitsrelevanten Funktionen implementiert. Highscores, Modding oder Account-Systeme sind nicht vorgesehen.

- **Fokus auf Prototyp statt Produkt**: Es wird kein voll ausgereiftes Spiel angestrebt, sondern ein funktionaler Prototyp. Savegames sollen lediglich lokal gespeichert werden können. Cloud-Integration oder persistente Spielstände über mehrere Systeme hinweg werden nicht umgesetzt.

- **Kein Multiplayer-Modus**: Der bewusste Verzicht auf einen Mehrspielermodus wurde frühzeitig getroffen. Einerseits passt Multiplayer nicht zu den Kernmechaniken klassischer Tower-Defense-Spiele, andererseits würde dessen technische Umsetzung den Rahmen des Projekts sprengen. Der Fokus liegt auf einer starken Einzelspieler-Gameplay-Loop.

- **Verwendung freier Assets**: Für die grafische Darstellung werden kostenlose, frei verfügbare Pixelart-Sprites verwendet, darunter auch Ressourcen, die standardmässig mit libGDX ausgeliefert werden.

- **Designentscheidungen zugunsten der Umsetzbarkeit**: Pixelart wurde bewusst gewählt, da sich 2D einfacher umsetzen lässt und die grafischen Ressourcen dadurch besser kompatibel und leichter erweiterbar sind.

- **Bewusste Begrenzung der Komplexität**: Features, deren Implementierung den zeitlichen Rahmen überschreiten würde, werden in Sprint-Retrospektiven identifiziert und ggf. verworfen. Der Fokus liegt jederzeit auf der Fertigstellung der Gameplay-Loop.

- **Balancing noch in Planung**: Das Balancing-System ist derzeit noch nicht umgesetzt. Geplant ist eine mathematische Funktion, die den Schwierigkeitsgrad abhängig von der Spielrunde anpasst, um eine dynamische Spielerfahrung zu gewährleisten.

Diese Beschränkungen sind bewusst gesetzt, um den Fokus auf eine stabile, spielbare Kernversion mit vollständiger Gameplay-Loop zu legen.

---

# 5. Verwendete Prinzipien (Principles)

---

# 6. Architektur (Architecture)

---

# 7. Externe Schnittstellen (External Interfaces)
# 8. Code
# 9. Data
# 10. Infrastructure Architecture
# 10. Installation (Deployment)
# 11. Operation und Support
# 12. Entscheidungs-Logbuch (Decision Log, ADR/MADR)