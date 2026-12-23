# 0.3.6

- Die Popup-Bedingung (`condition`) akzeptiert jetzt auch eine Liste mehrerer Bedingungen. Das Popup öffnet sich nur, wenn **alle** erfüllt sind (UND-Verknüpfung); sonst greift `else_action`. So lässt sich z. B. „nur bei Leerlauf UND eingeschalteter Maschine" abbilden. Eine einzelne Bedingung funktioniert unverändert.

# 0.3.5

- Neues optionales Feld `notice` an der `popup`-Aktion: zeigt oben im Popup einen Hinweis-Banner (Icon + Text), solange eine Entität in einem bestimmten Zustand ist (`entity` plus `state`/`state_not`). Der Banner blendet sich live ein/aus, wenn sich der Zustand ändert.
- Popup-Felder nutzen jetzt die Theme-Tokens: Auswahl-/Zeitfelder haben eine transparente Füllung (fügen sich in die Kachel ein) mit Text-/Mutedfarben und Trennlinien aus dem aktiven Theme; Dialograhmen, Rand und Radius orientieren sich an den `--design-weather-*`-Variablen, falls vorhanden (sonst unveränderte Fallbacks).

# 0.3.4

- Popup-Felder stärker ans Kartendesign angeglichen: eingebettete Auswahl- und Zeitfelder (z. B. Programm-Dropdown, „Fertig um") erhalten dezente, zum Kacheldesign passende Füll- und Textfarben (über die `--mdc-*`-Variablen).
- Das Dropdown-Menü ist jetzt deckend statt durchscheinend: Die translucent-Überschreibung von `--card-background-color` wurde entfernt und `--mdc-theme-surface` deckend gesetzt.

# 0.3.3

- Popup wird jetzt im Shadow-Baum der Karte selbst eingehängt (stabiler Nachbar der `ha-card`, außerhalb deren `overflow`), statt im `home-assistant`-Element, das als Light-DOM angehängte Kinder nicht darstellt — dadurch ging in 0.3.2 gar kein Popup mehr auf. Das ist derselbe Einbettungskontext wie bei den Heizungs-/Lüfterkarten, in dem eingebettete Karten ihre Steuerelemente rendern. Popup-CSS liegt entsprechend im Shadow-Stylesheet.

# 0.3.2

- Popup wird jetzt im HA-App-Element (`home-assistant`) eingehängt statt als dessen Geschwister in `document.body`. Nur so erben eingebettete Karten das Theme und rendern verzögerte Steuerelemente wie Schalter-Toggles und Button-Karten zuverlässig (Behebung: fehlende Toggles/Start im Popup).
- Popup-Inhalt stärker an das Kartendesign angepasst: eingebettete Karten erhalten den gedämpften, abgerundeten Kachel-Hintergrund der Karte (über `--ha-card-*`/`--card-background-color`), dezente Rahmen und etwas mehr Abstand.

# 0.3.1

- Popup-Inhalt: eingebettete Karten erhalten nach dem Öffnen mehrere Render-Anstöße (frische `hass`-Referenz), damit verzögert geladene Steuerelemente wie Schalter-Toggles und Button-Karten zuverlässig erscheinen, auch wenn das Gerät im Leerlauf keine Statusänderung sendet.
- Neue optionale Felder `condition` (`entity` plus `state`/`state_not`) und `else_action` an der `popup`-Aktion: Ist die Bedingung nicht erfüllt, wird statt des Popups die `else_action` ausgeführt (z. B. Navigation zur Geräteseite). So lässt sich „im Leerlauf Popup, sonst Geräteseite" abbilden.

# 0.3.0

- Neue Tipp-/Halte-Aktion `popup` für Geräte und Subbuttons: öffnet ein zentriertes Dialog-Overlay im Kartenlook (gleicher Hintergrund, Radius und Rahmen) mit Kopf (Titel + Icon + Schließen).
- Inhalt des Popups sind frei konfigurierbare native HA-Karten (`cards:`), die laufend mit `hass` aktualisiert werden. Schließen per X, Klick auf den Hintergrund oder Esc.
- Die vorhandene Kachel bleibt unverändert; nur ihre Aktion wird auf `popup` gesetzt. Die Aktion wird per YAML/Code konfiguriert; der visuelle Editor zeigt dafür einen Hinweis und lässt die übrigen Felder unangetastet.

# 0.2.3

- Lüfterregler verwenden im ausgeschalteten und eingeschalteten Zustand dieselbe Grundfarbe wie die PI-Heating-Demand-Kacheln.
- Hintergrund bleibt bei 0 % blau getönt; aktive Füllung folgt derselben Farbe statt der nativen türkisfarbenen Lüfter-Zustandsfarbe.
- Farben ausschließlich auf die Geschwindigkeitskachel begrenzt; An/Aus/Lock und Thermostate unverändert.

# 0.2.2

- Lüftergeschwindigkeit verwendet dieselbe native HA-Kachel und Slider-Darstellung wie PI Heating Demand.
- An/Aus und optionaler Lock bleiben unverändert; Klick auf das Lüftericon schaltet, Klick auf die Kachel öffnet Details.

# 0.2.1

- Temperaturgraph erhält vor dem Nachladen einen festen Platz vor dem Heizungsbereich.
- Heizspalten und native Unterkarten auf die verfügbare Breite begrenzt; Thermostate erhalten wieder 248 px Höhe.
- Zusätzlicher Regressionstest für Graphposition nach asynchronem Laden.
- Live-Austausch von 0.2.0 wegen Darstellungsfehlern zurückgenommen; bestehende Heizbereiche wiederhergestellt.

# 0.2.0

- Neue Heating Control Card: bis zu zwei Fenster, Raumtemperatur/-feuchte, nativer Statistikgraph, bis zu zwei native Thermostate mit jeweils zugeordnetem PI Heating Demand.
- Separate Fan Control Card: An/Aus, Geschwindigkeit und optionaler Lock-Schalter, über GUI konfigurierbar.
- Native HA-Unterkarten bleiben bei Zustandsänderungen stabil; keine wiederholten Dashboard-Templates nötig.
- Bestehende Room Control Card unverändert. Kein automatischer Austausch bestehender Dashboard-Konfigurationen.
- 32 bestehende und sechs neue Funktionstests bestanden. Live-Prüfung nach Installation ausstehend.

# Changelog

## 0.1.4

- Behält ha-card und den Shadow-Root-Inhalt für externe Stile dauerhaft bei.
- Zustandsänderungen und Bedienaktionen ersetzen nur noch den eigenen Inhaltscontainer.
- Verhindert dadurch den Verlust von card-mod-Stilen und ihrer Template-Anbindung, etwa bei Anwesenheitsfarben oder Sichtbarkeitsregeln.
- Persönliche Farb-/Sichtbarkeitsregeln bleiben unverändert in der Dashboard-Konfiguration.
- Regressionstests für wiederholte Sensorupdates, Konfigurationsänderungen und Serviceaktionen.


## 0.1.3

- Companion-App bei maximal 600 px: Überschrift oben, Subbuttons darunter über volle Breite, gleichmäßige Buttons mit mindestens 38 px Höhe, keine Kopf-Trennlinie.
- Geräteaktionen einschließlich Dienstaufrufen und lokaler Navigation im nativen HA-Aktionseditor.
- Unabhängige Tipp- und Halteaktionen für Geräteicons, ohne verschachtelte Buttons.
- Optionale Subbutton-Farbregeln nach Entitätszustand mit Farbauswahl und Deckkraft im Editor.
- Eigene Statustexte für Geräte und Sensoren im Editor; Bewegungs-/Rauch-/Türsensoren berücksichtigen ihre device_class.
- Bisherige Aktionskurzformen bleiben kompatibel; card-mod und persönliche Zuordnungen bleiben erhalten.
- Unbeteiligte HA-Zustandsänderungen unterbrechen keine Halteaktionen mehr.


## 0.1.2

- Native HA-Icon-Auswahl mit Suche und Vorschau für Kartenkopf, Geräte, Statusfelder und Subbuttons.
- Optionale Subbuttons im Kartenkopf mit aufklappbarem Editor, Sortierung und Entfernen.
- Hintergrundfarbe, Deckkraft und Schrift-/Iconfarbe je Subbutton.
- Native HA-Aktionsauswahl für Tippen und Halten: keine Aktion, Details, Umschalten oder Aktion ausführen.
- Script-Entitäten erhalten als Vorbelegung script.turn_on; bestehende Geräte-/Statuskonfiguration bleibt erhalten.

## 0.1.1

- Standarddarstellung an die vorhandenen Raumkarten angepasst: Verlauf, 24-px-Rahmen, Titel mit Trennlinie, kompakte Geräte- und Statuskacheln.
- Geräte mit Icon-Hintergrund, Lichtzustände goldfarben und andere aktive Geräte blau; aktive Statusanzeigen grün.
- Helligkeit eingeschalteter Lampen als Prozentwert.
- Einstellungen pro Gerät und Statusfeld aufklappbar; Name und Entität bleiben in der Übersicht sichtbar.
- Bestehende Konfiguration, Aktionen und card-mod bleiben erhalten.

## 0.1.0

- Raum-/Abschnittsname und optionales Icon.
- Geräte und reine Status-/Sensoranzeigen in einer Karte.
- Visueller Editor zum Auswählen, Beschriften, Sortieren und Entfernen.
- Pro Element im Editor wählbare Tipp- und Halteaktionen mit passenden Vorgaben.
- Umschalten unterstützter Entitäten oder Öffnen der HA-Details; Statusfelder schalten niemals.
- Themevariablen und gezielte Ansatzpunkte für card-mod.
- Ohne Subbuttons und ohne externe Kartenabhängigkeiten.
