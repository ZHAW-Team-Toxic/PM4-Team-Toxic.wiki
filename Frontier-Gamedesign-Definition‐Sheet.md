# 🧩 Projekt Frontier – Definitions-Sheet (Tower Defense)

---

## 📏 1. Technische Raster & Maße

- **Tile-Größe**: 16x16 px – Basiseinheit für alle Strukturen
- **Enemy-Größe**: Maximal 16x16 px, kleinere Varianten möglich
- **Gebäudegröße**: Mindestens 2x2 Tiles (32x32 px), bis 6x6 Tiles möglich, aufgebaut aus 16x16 Tiles
- **Turmgröße (optisch)**: z. B. 20x20 px Sprite auf 2x2, oder 2x1 hoch (z. B. 16x32 px)
- **Projectile**: ca. 6x6 px
- **Map-Raster**: variabel (z. B. 64x64 Tiles - 256x256)

---

## 🧍‍♂️ 2. Gegner-Design

**Verhalten & Bewegung**
- Freie Bewegung (kein Pfadsystem)
- Zielwahl dynamisch nach Priorität:

**Zielpriorität**
1. HQ  
2. Tower  
3. ResourceBuilding  
4. Mauer

**Beispiele für Gegnertypen**

| Typ        | HP         | Speed      | Besonderheit         | Größe   |
|------------|------------|------------|----------------------|---------|
| Standard   | Mittel     | Mittel     | Allrounder           | 16x16   |
| Fast       | Niedrig    | Hoch       | Schnell, schwach     | 16x16   |
| Tank       | Hoch       | Langsam    | Viel HP              | 16x16   |

**Animationen**: WALK_UP, WALK_DOWN, WALK_LEFT, WALK_RIGHT, IDLE, ATTACK, GETTING_HIT, DEATH

---

## 🛡️ 3. Tower-Design

**Geplante Türme (MVP)**

| Name         | Typ        | Schaden | Reichweite | Feuerrate | Spezialeffekt       |
|--------------|------------|---------|------------|-----------|----------------------|
| Arrow Tower  | Standard   | Mittel  | Mittel     | Hoch      | —                    |
| Cannon Tower | Splash     | Hoch    | Gering     | Niedrig   | AoE-Schaden          | dropped out of scope
| Slow Tower   | Debuff     | —       | Hoch       | Mittel    | Verlangsamt Gegner   | dropped out of scope
| Sniper Tower | Long Range | Sehr hoch | Sehr hoch | Sehr niedrig | Boss-Fokus       | dropped out of scope

**Verhalten**
- Keine Zielauswahloption: nächstes Ziel wird automatisch angegriffen

---

## 💰 4. Ressourcen & Wirtschaft

**Ressourcentypen**

| Ressource| Quelle            | Verwendung               |
|----------|--------------------|---------------------------|
| Gold     | Gebäude, Start     | Gebäude, Mauern           | dropped out of scope
| Holz     | Sägewerk           | Gebäude, Mauern           |
| Stein    | Steinbruch         | Geäbude, Mauern           |
| Eisen    | Eisenmine          | Gebäude, Mauern           |

**Wichtig**: Gegner geben **kein** Gold!

**ResourceBuildings**
- Größe: 2x2 bis 4x4 Tiles
- Produktion: regelmäßig
- Platzierung nur auf `resourcelayer`

---

## 🧠 5. Spielerfähigkeiten & Meta

**Zentrale Fähigkeit: Zeitrückspulen**
- Aktivierbar nur vom HQ
- Effekt: Versetzt Spielzustand (Gebäude, Ressourcen, Gegner) um einen "Tag" zurück
- Cooldown: z. B. alle 10 Minuten

!Wurde aktuell aus Scope entfernt, da zu viel Aufwand!

Keine weiteren Skills oder Mana-System geplant.

---

## 🗺️ 6. Map- & Levelstruktur

**TMX Layer**

- `bottomlayer`: Logik (walkable, buildable, spawnpoint)
- `decorationslayer`: Deko
- `resourcelayer`: Felder für ResourceBuildings (Wood, Stone, Iron)

**Bewegung**
- Gegner bewegen sich frei zur nächsten Prioritätsstruktur
- Spieler kann Wege beeinflussen und auch komplett blockieren

**Sieg / Niederlage**
- Sieg: HQ überlebt / Ziel erreicht
- Niederlage: HQ zerstört

---

## 🏗️ 7. Gebäudeanimationen & Effekte

**Continous Animations:**
- HQ
  - 
- Resource Buildings
  - Produzieren / Dekoration für Bewegung

- Türme
  - Idle animation

- Enemies
  - Movement

**Conditional Animations:**

- Hq
  - Schaden bekommen
  - Beschädigt
  - Zerstört

- Resource Buildings
  - Schaden bekommen
  - Beschädigt
  - Zerstört

- Türme
  - Angriff
    - Verschiedene Türme andere Projektile
  - Schaden bekommen
  - Beschädigt
  - Zerstört
  
- Enemies
  - Angriff
  - Tod
  - Schaden bekommen

**Round Animations:**
- HQ Sanduhr
  - X Runden -> state change

- Resource Buildings
  - Sammeln von Resourcen

**Activation Animation:**
- HQ
  - Time-Reset Fähigkeit


**Zustände**
Gebäude:

Gegner:


**Effekte**
- Bau: Gerüst statisch
- Upgrade: Pfeil nach oben
- Schaden bekommen: Leichtes "shaken" + rot werden
- Beschädigt: Je roter desto mehr schaden
- Tod Gegner: Animation + Ton
- Angriff Turm: Projektil fliegt + Ton
- Angriff Gegner: Nahkampft / Fernkampf + Ton
- Zerstörung: Staub, Trümmer
- Produktion: Ticker, Icons
- Time resett: Grosser Wirbel über Bildschirm

---

## 🔊 8. Sound & Musiksystem

**Musikphasen**
- Build-Phase: ruhig, strategisch
- Attack-Phase: intensiv, rhythmisch
- Victory/Defeat: kurzer Jingle

Aktuell ein Main-Theme.

**Ambience**
- Natur-, Wind-, Nacht- oder Stadtgeräusche je nach Karte dropped out of scope

**Soundeffekte**
- Bauen/Entfernen: Hammer, Klick, Abbruch
- Produktion: Ressourcenklänge
- HQ-Zeitreset: Rücklauf-Sound
- Gegner: Schritte, Treffer, Tod
- Türme: Schüsse, Treffer

dropped out of scope

---

## 9. Balancing-System (Platzhalter)

Hier sollen später Werte für Schaden, Produktionsraten, Gegnerstärke usw. definiert werden.

- Tower-DPS, Feuerraten, Reichweiten
- Ressourcenproduktion pro Sekunde
- Upgrade-Kosten vs. Nutzen
- Gegnerstärke pro Welle

---

## 10. Wellenstruktur

Struktur und Aufbau der Gegnerwellen.

Gegner werden anhand folgender Funktion berechnet:
`f(x) = a * b^(x * c) + d * sin(x + e) + f` 

a, b, c, d, e, f = Stellschrauben für das Verschieben der Kurve

x = Runden
y = Gegneranzahl

Die Grundfunktion bedient sich dem exponentiellen Wachstum und der Eigenschaft der Sinus-Funktion damit die Runden nicht einfach nur wachsen, sondern
es auch Runden gibt die einfacher sind.

Die Verteilung der Gegner wird in bestimmten Phasen eingeteilt. Es wird versucht eine Balance zu finden zwischen
den Standart-, Tank-, Speedgegner in dem man in bestimmten Abständen die Prozente anpasst.


---

## 11. Debug & Editor-Funktionen

Hilfreiche Tools für Entwicklung und Tests.

- Debug-Hotkeys (z. B. +Gold, Welle überspringen)
- Sichtbarkeit von Walkable/Buildable/Spawn-Feldern
- Mapvalidierung im Editor

---

## 12. Sieg- & Niederlagenbedingungen

Eine Siegbedingung gibt es nicht. Das Ziel is es so lange wie möglich durchzuhalten.

---

## 13. UI/UX-Spezifikationen (Platzhalter)

Geplante Benutzeroberfläche und visuelle Rückmeldungen.

- HUD-Elemente (Ressourcen, Wellenanzeige, HQ-Zustand)
- Visuelles Feedback bei Angriff, kritischen Zuständen
- Tooltip-System, Hotkeys

---

## 14. Speicher- & Ladesystem

Mechanik zur Speicherung und Fortsetzung des Spiels.

- Manuelles Speichern / Autosave
- Rücksprung zu letzter Welle dropped out of scope

## 🕒 15. Rundenkonzept

Vorschlag Kevin:

Das Spiel ist **rundenbasiert strukturiert**, in Anlehnung an Spiele wie *Dotage*. Der Spielverlauf gliedert sich in **abwechselnde Phasen**:

### 🧱 1. Bau- & Planungsphase *(Spielereingabe)*  
- Spieler kann Gebäude **bauen**, **reparieren** oder **entfernen**
- Benötigte Ressourcen für geplante Aktionen werden **vorgemerkt**
    - Es werden auch die Resourcen angezeit die in der **Collection Phase** produziert werden
- Gebäude erscheinen noch nicht sofort – sie befinden sich „im Bau“
- Der Spieler beendet die Phase mit **„Next Turn“**

### 📦 2. Collection Phase *(automatisch)*  
- Alle **aktiven Resource-Buildings** generieren ihre Ressourcen
- Ressourcen werden direkt ins Lager übernommen

### 🏗️ 3. Building Progress Phase *(automatisch)*  
- Gebäude im Bau schreiten fort oder werden fertiggestellt  
- Die vorgemerkten **Ressourcen werden abgezogen**
- Gebäude erscheinen **sofort oder mit Timer** (je nach Gebäudetyp)

### 🔁 → Zyklus beginnt von vorn, bis eine Gegnerwelle eintritt

---

### ⚔️ 4. Gegnerwelle (Angriffsphase)
- Gegner greifen automatisch an  
- Spieler kann **nicht eingreifen**, sondern beobachtet die Verteidigung
    - Ausser mit HQ-Fähigkeit siehe **Punkt 5**

### 🔁 → Zyklus beginnt von ganz vorne **Punkt 1**

---

### ⏳ Wellenindikator
- UI zeigt an, **wie viele Zyklen** noch bis zur nächsten Welle verbleiben  
- Spieler kann sich entsprechend vorbereiten (Planung statt Reaktion)

---

### 🗂️ Flussdiagramm zum Rundenkonzept

![Rundenkonzept_Flussdiagramm](https://github.com/user-attachments/assets/a2a8287f-ae25-4f21-8db5-141d3d2c4168)






