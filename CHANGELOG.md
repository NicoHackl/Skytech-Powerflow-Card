# Changelog

Alle nennenswerten Änderungen an Skytech Power Flow Card.
Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
Versionierung nach [Semantic Versioning](https://semver.org/lang/de/).

Kategorien: `Hinzugefügt`, `Geändert`, `Veraltet`, `Entfernt`, `Behoben`, `Sicherheit`.

Einträge werden aus **Nutzersicht** formuliert — was sich für den Anwender ändert, nicht welche
Datei angefasst wurde.

## Anbindung an die Vorlage — 29.12.2026

- **Geändert:** Das Repo ist an die Vorlage (Git-Template) angebunden: `.skytech/vorlage.json` und Vorlagenblöcke in `AGENTS.md`.
- **Hinzugefügt:** `skytech-product.json` beschreibt das Produkt für die Überwachung durch Skytech X: Update-Entität, geprüfte Entitäten und Protokollfilter.

## EVMS-Vorbereitung — 07.12.2026

- **Entfernt:** Leistungsart Ampere. Das HEMS liefert seit D-074 nur noch Watt-Geräte; ein Gerät mit der früheren Art „ampere“ zeigt die Leistung aus dem HEMS-Status statt einer eigenen Umrechnung. **Zusammen mit SkytechHEMS aktualisieren.**
- Vertrag: `power_kind: ampere` ist veraltet und entfällt mit dem Ampere-Modus des HEMS (HEMS D-074). Die Karte wertet ihn bis dahin unverändert aus.

## EVMS-Vorbereitung — 06.12.2026

- Vertrag: Wallboxen des HEMS kommen jetzt mit `class: wallbox` und `power_kind: watt`. Die Karte zeigt sie wie bisher als regelbaren Verbraucher an; keine Änderung an der Karte nötig. Gemeinsam mit SkytechHEMS (D-073).

## EVMS-Vorbereitung — 21.10.2026

- Dokumentation und HEMS-Vertragskopie für additive Watt-Ladeziele abgeglichen.
  Laufzeit unverändert; gemeinsames Arbeitspaket EVMS-P0/P1.

## [Unveröffentlicht]

### Geändert

- Skytech X prüft jeden Stand auf `dev/dev` mit `scripts/check.sh` und schiebt grüne nach `dev/main`; nach `main`
  übernimmt sie nur der Repo-Besitzer. Der Test-Workflow auf GitHub entfällt, der Release-Workflow bleibt.

### Dokumentation — 20.10.2026

- Grundsatz der Skytech-Projekte in `contract/README.md` ergänzt: Jede Einheit, die anderen über
  Home Assistant etwas mitteilt, veröffentlicht dafür genau eine Entität
  `sensor.<einheit>_schnittstelle`. Die Flow-Card-Sensoren `sensor.skytech_hems_flow_config` und `sensor.skytech_hems_flow_status` sind als Ausnahme dokumentiert und bleiben unverändert; für die Karte ändert sich nichts.

### Dokumentation — 12.10.2026

- Kartenvertrag an den Anlagenstand angepasst: Der Batterieknoten ist für einen Speicher gedacht,
  den das HEMS nicht regelt. Ein vom HEMS geregelter Speicher – in der Referenzanlage inzwischen
  auch der E3DC (HEMS D-063) – erscheint als Gerät. Das Beispiel mit selbstregelndem E3DC bleibt
  als Beispiel gekennzeichnet stehen. Keine Änderung an Feldern oder Verhalten.

### Dokumentation — 06.10.2026

- Gemeinsame Contract-Ablage mit einem Ordner je Projektpaar und aktualisierten Verweisen.
- Vertragskopien auf den HEMS-Dokumentationsstand zu Zwang und frei wählbaren Icon-Sätzen abgeglichen.
- Regel zur Pflege projektübergreifender Verträge in `AGENTS.md` verankert, damit KI-Assistenten sie automatisch beachten.


### Behoben

- **Die Flusslinie zu einem Gerät hat jetzt dieselbe Farbe wie das Gerät selbst.** Wer im Skytech
  HEMS eine eigene Gerätefarbe hinterlegt, bekam sie bisher nur am Kreis zu sehen — die Linie
  dorthin blieb bei der Farbe, die die Karte selbst vergibt. Ein blau eingestellter Heizstab hing
  so an einer gelben Linie. Ohne eigene Gerätefarbe ändert sich nichts.

### Geändert

- **Der Ring eines freigegebenen Geräts ist jetzt standardmäßig weiß statt türkis.** Seine Farbe
  lässt sich in der Flow-Card-Konfiguration im Skytech HEMS je Anlage anpassen; ohne Angabe bleibt
  es beim weißen Standardwert. Der graue gestrichelte Ring eines gesperrten Geräts ist davon nicht
  betroffen.

## [0.3.0] — 27.08.2026

### Geändert

- **Die Schrift ist größer.** Namen und Werte stehen jetzt in 14 statt 12 px, Untertitel in 12
  statt 11 px; auf schmalen Karten in 12 statt 11 px. Die Knoten wachsen mit. Zwei Folgen: die
  Karte braucht rund 450 px Breite, bevor sie auf die kompakte Darstellung wechselt, und lange
  Gerätenamen werden ein Zeichen früher gekürzt — der volle Name steht weiterhin im Tooltip.
- **Die Schrift hebt sich deutlicher vom Kartenhintergrund ab.** Namen sind so hell wie der
  übrige Text des Dashboards, Ladestände und Hinweiszeilen so hell wie Nebentext. Zuvor lagen die
  Nebenzeilen unter dem Mindestkontrast und waren im dunklen Modus kaum zu lesen.
- **Die Verbindungslinien verlassen die Knoten seitlich statt oben und unten.** Alle Linien, die
  ein Knoten zur selben Seite verlässt, laufen gebündelt in einer Senkrechten. Das Haus hat damit
  einen gemeinsamen Ausgang nach rechts zu allen Überschussverbrauchern.

### Behoben

- **Linien laufen nicht mehr durch Beschriftungen.** Die Linie eines AC-Speichers strich zuvor
  quer durch Namen und Ladestand des Speichers darüber; dasselbe traf Haus und Netz. Bleibt eine
  Linie unvermeidbar hinter einem Text — zwei Knoten in derselben Spalte —, bricht sie am Text ab,
  statt ihn durchzustreichen.
- **Werte bleiben im Knoten.** Zeigte ein Knoten beide Richtungen zugleich, ragte die untere Zahl
  über den Kreisrand hinaus. Das Symbol weicht jetzt, und reicht das nicht, wird die Zahl bis zu
  zwei Punkte kleiner gesetzt.

## [0.2.3] — 27.08.2026

### Hinzugefügt

- **Ein Klick auf einen Knoten kann auf eine Dashboard-Ansicht springen.** Je Knoten — Erzeugung,
  Netz, Haus, Übriges Haus, Batterie und je Gerät — lässt sich im HEMS-Panel ein Ziel hinterlegen.
  Ohne Ziel öffnet der Klick wie bisher den More-Info-Dialog.
- Ein Knoten mit Ziel trägt `role="link"`, und seine Vorlesebeschreibung endet auf „öffnet eine
  andere Seite" — sonst merkt man den Seitenwechsel erst hinterher.

### Behoben

- **„Übriges Haus" war nicht anklickbar.** Die Karte machte Klickbarkeit an einer Leitentität
  fest, und dieser Knoten hat keine. Mit einem Ziel ist er es jetzt.

### Sicherheit

- Die Karte prüft ein Navigationsziel erneut, obwohl das Add-on es schon prüft: nur Pfade
  innerhalb derselben Home-Assistant-Instanz. `http://…` und `javascript:…` werden abgelehnt und
  fallen auf den More-Info-Dialog zurück.

## [0.2.2] — 27.08.2026

### Geändert

- **AC-Speicher werden als Speicher gezeichnet, nicht als Verbraucher.** Ein Gerät der Klasse
  `battery` stand bisher in der Gerätespalte zwischen Heizstab und Heizlüfter. Es steht jetzt
  unter dem Hausspeicher, in derselben Spalte — mit Ladestandsring, der Prozentzahl darunter und
  dem Akzentring, den jedes HEMS-Gerät trägt.
- Der Wert am Speicherknoten steht **immer positiv**. Die Richtung trägt der Pfeil und die
  Flusslinie: positiv heißt laden, negativ ins Haus speisen — dieselbe Lesart wie beim
  Hausspeicher.

### Behoben

- **Ein entladender AC-Speicher zeigte eine negative Zahl und keine Flusslinie.** Geräteflüsse
  wurden auf `max(0, Wert)` gedeckelt; ein Speicher, der das Haus speist, fiel damit auf `0`.
- **Seine Entladung fehlte in der gerechneten Hausleistung.** Die Bilanz kannte nur den
  Hausspeicher aus der Anlagenkonfiguration. Rechnet die Karte den Hausverbrauch selbst — also
  immer dann, wenn keine Hausleistung konfiguriert ist —, war er um die Entladung zu niedrig.
- Der Ladestand eines AC-Speichers wurde nicht angezeigt, obwohl das HEMS ihn mitliefert.

## [0.2.1] — 27.08.2026

### Behoben

- **Auf schmalen Karten liefen Leistungsangaben, Namen und Symbole ineinander.** Zwei Ursachen,
  beide behoben:
  - Die Anordnung brauchte mindestens 416 px Breite. Darunter wurde die **ganze Zeichnung**
    verkleinert und die Schrift mit ihr — bei 340 px Kartenbreite von 12 auf 8,5 px. Die Karte
    kennt jetzt einen zweiten, kompakten Maßstab mit kleineren Knoten und Symbolen. Sie wird damit
    kleiner **gezeichnet** statt verkleinert; ab rund 320 px bleibt die Schrift bei ihren echten
    11 px.
  - Die Abstände im Knoten waren schon im Entwurf zu klein: Symbol zu Wert 1,4 px, Kreisrand zu
    Beschriftung 2,3 px. Sie werden jetzt aus Symbol- und Schriftgröße gerechnet, mit 6 px als
    Untergrenze — und sind geprüft, was vorher nicht der Fall war.
- Beschriftung und Untertitel standen nur 12 px auseinander; Unterlängen und Oberlängen berührten
  sich. Der Zeilenabstand richtet sich jetzt nach der Schriftgröße.
- Die Karte hatte seitlich eine Polsterung, die von der gemessenen Breite abging — dadurch wurde
  die Zeichnung auch dann leicht verkleinert, wenn sie eigentlich gepasst hätte.

## [0.2.0] — 24.08.2026

### Geändert

- **Die Karte sieht anders aus.** Sie folgt jetzt der Bildsprache von `power-flow-card-plus`:
  Erzeugung oben, Netz links, Haus rechts, Speicher unten, die HEMS-Geräte als Spalte daneben.
  Die Werte stehen **im** Knoten, mit einem Richtungspfeil davor; die Beschriftung steht außen.
  Verbindungen laufen rechtwinklig mit einer gerundeten Ecke statt diagonal.
- **Knoten und Schrift behalten ihre Größe.** Vorher skalierte die ganze Zeichnung auf die
  Kartenbreite und schrumpfte die Beschriftung dabei unter die Lesbarkeit. Jetzt rechnet die Karte
  in Bildschirmpunkten; auf einer breiten Karte wird zentriert statt gedehnt.
- **Netz und Speicher zeigen beide Richtungen.** Statt einer vorzeichenbehafteten Zahl stehen
  Bezug und Einspeisung beziehungsweise Laden und Entladen untereinander — eine Zahl wie `−1,1 kW`
  an einem Knoten war nicht zu deuten.
- **Der Hausknoten trägt seine Herkunft.** Sein Ring ist nach Quelle in Bögen geteilt: wie viel des
  Verbrauchs gerade aus Erzeugung, Speicher und Netz kommt.
- **Die Leistung steckt in der Punktgeschwindigkeit, nicht in der Strichdicke.** Alle Linien sind
  gleich dünn. Vorher war der größte Fluss immer maximal dick, egal wie klein die Anlage war.
- Geräte bekommen eine eigene Farbe auf Rand, Symbol, Wert und Fluss.
- Erzeugungssensoren ohne Summenhaken erscheinen als Aufschlüsselung unter dem Knoten.

### Behoben

- **Beschriftungen lagen im Knoten darunter.** Die Zeilenhöhe war fest gesetzt und reichte für zwei
  bis drei Textzeilen nicht; bei Geräten ragte der Untertitel 22 px in den nächsten Kreis. Sie wird
  jetzt aus dem tatsächlichen Textblock gerechnet.
- **Symbole saßen rund 8 px nach oben links versetzt.** Der Rahmen um das Symbol war größer als das
  Symbol und zentrierte es nicht.
- **Bei unplausibler Hausbilanz verschwand jede Flusslinie.** Die Hausleistung wurde auf 0 geklemmt
  und deckelte damit jeden Gerätefluss auf 0 — die Karte zeigte Geräte mit mehreren Kilowatt, die
  an keiner Linie hingen. Eine unplausible Bilanz gilt jetzt als unbekannt; die Geräte behalten
  ihren eigenen Messwert, das Abzeichen bleibt.
- **Die Punkte sprangen statt zu laufen.** Ihre Geschwindigkeit hing am gerade größten Fluss der
  Anlage und änderte sich damit ständig; jede Änderung ließ die Animation von vorn beginnen. Sie
  kommt jetzt aus einem festen Erwartungsbereich und ist gerastert.
- **Die Karte zeichnete mehrmals pro Sekunde neu** (gemessen: 197 DOM-Änderungen in 12 Sekunden).
  Änderungen werden jetzt auf höchstens eine pro Sekunde zusammengefasst; ein neu angelegtes Gerät
  erscheint weiterhin sofort.
- **Pfeilspitzen waren zu groß und hatten die falsche Farbe.** Sie wuchsen mit der Strichbreite auf
  fast Knotengröße und erschienen in der Textfarbe statt in der Flussfarbe. Sie entfallen; die
  Richtung tragen die laufenden Punkte und die Pfeile in den Knoten.
- Linien mit dem Wert `0` verschwinden nicht mehr, sondern werden gedämpft gezeichnet — das Gerüst
  der Grafik bleibt stehen.

## [0.1.0] — 23.08.2026

### Hinzugefügt

- **Die Karte zeichnet den Leistungsfluss der Anlage** — Erzeugung, Netz, Speicher, Haus und die
  einzelnen Verbraucher. Im Dashboard genügt `type: custom:skytech-power-flow-card`; es wird
  keine einzige Entität verdrahtet. Alles Weitere liest die Karte aus zwei Sensoren, die das
  Skytech HEMS veröffentlicht.
- Ein im HEMS neu angelegtes Gerät erscheint von selbst, ein auf „nicht anzeigen" gesetztes
  verschwindet. Ein umbenanntes Gerät ändert seine Beschriftung, behält aber seine Position.
- Ein Sensor, der gerade nichts liefert, erscheint als `—` ohne Flusslinie — **nie** als `0 W`.
  Eine fehlende Messung sähe sonst aus wie ein ausgeschaltetes Gerät.
- Fällt ein Direktsensor aus, greift der Rückfallwert aus dem HEMS-Status.
- Kopfabzeichen melden, wenn das HEMS aus oder gesperrt ist, wenn seine Daten veralten oder wenn
  die Bilanz nicht aufgeht — etwa weil die Geräteleistung die Hausleistung übersteigt. Die Karte
  kürzt die Flüsse dann anteilig und sagt es, statt still eine falsche Grafik zu zeigen.
- Geräte, die das HEMS gerade regelt, tragen einen Ring in der Skytech-Farbe; ein ruhendes Gerät
  bekommt eine gestrichelte Linie und den Grund als Untertitel.
- Tippen auf einen Knoten öffnet den More-Info-Dialog von Home Assistant. Die Karte schaltet
  nichts.
- Lovelace-Editor mit drei optionalen Feldern: Überschrift, Konfigurations- und Status-Entität.
- Auslieferung über HACS und als Anhang am GitHub-Release, jeweils genau eine Datei.

### Sicherheit

- Die Karte macht keinen einzigen Netzwerkaufruf und speichert nichts. Sie liest ausschließlich
  `hass.states` und braucht keine Adminrechte.
