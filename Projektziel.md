# Projektziel

Ziele des Projekts sind 
1. die Erarbeitung, Umsetzung und Erprobung eines nachfolgend beschriebenen Spielgeräts inklusive der für das Spiel nötigen Infrastruktur und
2. die Erarbeitung und öffentliche Zurverfügungstellung der für einen Nachbau nötigen Quelldateien und Beschreibungen.

## Gegenstand

Kern des Projekts ist ein elektronisches Gerät mit einigen wenigen, einfach gehaltenen Ein- und Ausgabeoptionen. Zwei oder mehr dieser Geräte werden über einen Server miteinander verbunden, um an einem gemeinsamen Spiel teilzunehmen. Für einen ersten Prototypen soll ein möglichst einfaches Spiel realisiert werden.

Die dafür erforderlichen Komponenten sind nachfolgend beschrieben.

### Spielgerät

Das Spielgerät ermöglicht einem Spieler (oder mehreren Personen, die wie ein Spieler agieren) die Teilnahme an einem Spiel. Es ist ein bewusster Gegenentwurf zu bildschirmlastigen Netzwerkspielsystemen wie Smartphones, Computer und Spielkonsolen. Es soll einen festen Platz in der alltäglichen Umgebung des Spielers einnehmen und jederzeit und ausschließlich der Teilnahme an einem über längere Zeit laufenden Spiel dienen.

#### Allgemeine Anforderungen und Abgrenzungen

* Der für den Spieler relevante Spielstatus wird jederzeit und einfach ablesbar angezeigt.
* Eingaben können jederzeit und weitestgehend verzögerungsfrei getätigt werden.
* Das Gerät ist platzsparend klein, jedoch groß genug, um leicht wahrgenommen werden zu können und ausreichend Stabilität für einhändige, mechanische Eingaben zu bieten. Als grobe Richtlinie sollte das Gerät eine Größe einnehmen, die irgendwo zwischen einem Apfel und einer Ananas liegt.
* Die Energieversorgung erfolgt per Micro-USB-Netzteil. Energieeffizienz ist für den ersten Prototypen nicht kritisch. 
Ein Batteriebetrieb ist für nachfolgende Projektiterationen vorgesehen.
* Das Gerät ist für den Einsatz im Innenraum vorgesehen.
* Die Netzwerkverbindung wird per WLAN hergestellt.
* Das Gerät sollte einigermaßen ansehnlich gestaltet sein.
* Das Gerät muss sicher gestaltet sein und darf keine Gefahr für Personen oder Gegenstände darstellen, die sich in der Nähe des Geräts befinden oder Zugang zum Gerät haben (insbesondere Kinder und Haustiere berücksichtigen).

#### Gehäuse

* Das Gehäuse wird voraussichtlich mit Hilfe eines 3D-Druckers erstellt und muss entsprechend druckbar gestaltet sein.
* Gehäuse und funktionale Komponenten sind vor geringen mechanischen Einflüssen geschützt. Das Gerät sollte einen Sturz aus Tischhöhe unbeschadet überstehen.
* Ausgabeelemente müssen gut ablesbar angebracht sein.
* Eingabeelemente müssen gut bedienbar sein.
* Ein Beschriftungskonzept muss noch erarbeitet werden. Erste Ideen:
  * Dynamische Beschriftung durch austauschbare Schablonen / Masken ermöglichen
  * Pro Spiel in ihrer Bedeutung variierende Symbole verwenden
  * Personalisierbares Gehäusedesign mit Beschriftungen, die in der Firmware konfiguriert werden
  * Gehäusevariaten mit Beschriftungssätzen, die in der Firmware konfiguriert sind (Gehäsue Variante A ist beschriftet mit Entwicklernamen, Variante B mit Obstsorten usw.)

#### Funktionen

* Für spielrelevante Ausgaben besitzt das Gerät LEDs mit folgenden Anforderungen:
  * RGB LEDs
  * 8 Stück oder mehr (nicht mehr als 32) (12 oder 24 währen nett für eine Uhr-Funktion)
  * einzeln steuerbar
  * kreisförmig angeordnet
* Für Spieleingaben besitzt das Gerät einen Drehgeber mit Tastfunktion
  * Drehgeber im Zentrum der kreisförmig angeordneten LEDs. Diese unterstützen ggf. Eingaben durch Anzeige der virtuellen Position des Drehgebers.
  * Grobkonzept für Taster:
    * Kurzer Druck bestätigt Eingabe des Drehgebers
    * Langer Druck führt Sonderfunktion aus (z.B. Abbruch der Eingabe)
* Die Konfiguration des Geräts erfolgt über eine Weboberfläche, die ein auf dem Gerät laufender Webserver bereitstellt. Die Einstellungen sollen auf das nötigste reduziert sein. Voraussichtlich sind folgende Felder erforderlich:
  * WLAN Zugangsdaten
  * Spielserver
  * Spielerprofil (dazu noch Details an anderer Stelle)
  * Beschriftungsdetails (siehe Abschnitt Gehäuse)
* Wenn kein WLAN konfiguriert ist (oder keine Verbindung zum konfigurierten WLAN aufgebaut werden kann), bietet das Gerät einen WLAN Access Point an, um die Konfigurationsoberfläche erreichbar zu machen.
* Ggf. Reset- oder Sonderfunktionen nach Neustart des Geräts in Kombination mit Gedrückthalten des Tasters. Mal schauen. ;)
* Technische Sonderzustände (unvollständige Konfiguration, Probleme bei Serververbindung) über spezielle Anzeigemuster des LED-Rings.
* Optional: Buzzer für (seltene) Spielrelevante Ausgaben und Hinweis auf technische Ereignisse
* Anforderungen an die Kommunikation mit dem Server werden vorrangig im Rahmen der Serverentwicklung und zur Realisierung des ersten Spiels erarbeitet. Sie werden nur durch technische Einschränkungen des Clients durch diesen beeinflusst.

### 1. Spiel

Das erste Spiel soll leicht umsetzbar und leicht spielbar sein. Der Spielspaß ist diesen Vorgaben für den ersten Wurf untergeordnet.

Ein virtueller Ball wird von Spieler zu Spieler geworfen. Ziel jedes Spielers ist es, den Ball so selten wie möglich inne zu haben, d.h. die Gesamtzeit des Ballbesitzes zu minimieren.

#### Regeln

* Es gibt genau einen Ball, der sich stets bei genau einem Spieler befindet. Dieser Spieler hat den Ballbesitz.
* Jeder Spieler hat ein Zeitkonto, von dem sein Ranglistenplatz abgeleitet wird (mehr Zeit ist besser)
  * Zeiträume mit Ballbesitz werden vom Zeitkonto des Spielers abgezogen (Malus)
  * Zeiträume ohne Ballbesitz werden dem Zeitkonto des Spielers gutgeschrieben (Bonus)
  * Zeiträume ohne Verbindung des Spielgeräts zum Spielserver frieren das Zeitkonto des Spielers ein (um zu vermeiden, dass Ballbesitz durch Abschalten des Clients vermieden wird).
* Der Spieler mit Ballbesitz kann den Ball jederzeit an einen anderen Spieler abspielen. Dadurch ist der angespielte Spieler im Ballbesitz.
  * Das Abspielen des Balls schlägt fehl, wenn der Ball aufgrund technischer Probleme nicht vom angespielten Spielgerät angenommen wird.
* Wird ein Verbindungsverlust beim Spieler mit Ballbesitz festgestellt, dann
  * hat jeder Spieler die Möglichkeit, den neuen Ball einzuwerfen (um das Spiel fortsetzen zu können, falls der Spieler länger ausscheidet)
  * Wird die Verbindung des Ballbesitzers wiederhergestellt, bevor ein neuer Ball eingeworfen wurde, wird der ursprüngliche Ballbesitz inklusive des verbindungslosen Zeitraums fortgesetzt (etwa zur Überbrückung der nächtlichen Zwangstrennung oder eines kurzen Stromausfalls)
* Spiel und Wertung laufen kontinuierlich
* Eine Runde ist nicht zeitlich begrenzt. Sie endet, wenn
  * Ein neuer Spieler beitritt
  * Ein Spieler die Runde verlässt
  * Serverseitig eine entsprechende Funktion ausgelöst wird (z.B. Button "Runde jetzt beenden")

#### Umsetzung Spielgerät

* Der LED-Ring wird in gleichgroße Abschnitte unterteilt, sodass jeder teilnehmende Spieler durch einen Abschnitt repräsentiert wird.
* Ballbesitz eines anderen Spielers wird durch (dezentes) Leuchten seines Abschnitts angezeigt.
  * Optional: Ballbesitz eines anderen Spielers wird nur nach Tastendruck für einige Sekunden angezeigt
  * Optional: Ballbesitz eines anderen Spielers kann durch Tastendruck ein- und ausgeschaltet werden.
  * Optional: Ballbesitzanzeige kann mit Drehgeber gedimmt werden.
* Eigener Ballbesitz wird durch Pulsieren des eigenen Abschnitts angezeigt.
* Im Ballbesitz kann der Ball abgegeben werden:
  * Durch Drehen am Drehgeber wird ein anderer Spieler gemäß Richtung und Drehwinkel ausgewählt. Dabei leuchtet der Abschnitt des jeweiligen Spielers auf.
  * Durch Drücken der Taste wird der Ball an den ausgewählten Spieler abgespielt. Die Anzeige wechselt erst dann wieder in den Normalzustand, wenn die Transition bestätigt oder abgelehnt wurde.
  * Ist die Abwesenheit eines Spielgeräts bekannt, blinkt dessen Abschnitt rot und die Abgabe an ihn wird nicht versucht.
  * Ist kein anderer Spieler verfügbar, kann der Ball durch Tastendruck in die Luft geworfen werden. Er landet dann beim nächsten Spieler, dessen Verbindung wieder hergestellt wird.
* Besondere Zustände wie Verbindungsverlust oder Nicht-Teilnahme an einem Spiel müssen über vom regulären Spielbetrieb unterscheidbare Muster oder Animationen visualisiert werden.

#### Serveranforderungen

* Spieleranmeldung
  * Zu klären: per Spieler-Account oder Geräte-Id? Spierprofil (Name, LED-Farbe) Client- oder Serverseitig verwaltbar? Hängt an Account oder Geräte-Id?
* Verwaltung einer oder mehrerer Spielsessions
* Durchführung zuverlässiger Balltransitionen
* Verbindungsprüfung der Clients
  * Periodisch (keep alive)
  * bei fehlschlagender Transition
  * Tombstone-Meldung
* Aufzeichnung von Ereigniszeitpunkten zur Aktualisierung der Zeitkonten
  * Balltransaktionen
  * Verbindungsprobleme
* Webserver
  * Scoreboard
  * Anmeldung (? oder clientseitig?)
  * Spielsteuerung (Runde beenden)
  * Konfiguration

# Alte Projektzielbeschreibung

Jeder Spieler hat ein Spielgerät zu Hause, das mit allen anderen Spielgeräten vernetzt ist (z.B. über einen zentralen Spielserver). Das Gerät muss zwei Funktionen bieten:

1. Eine Eingabemöglichkeit, um den Ball an einen anderen Spieler zu "werfen", sofern man den Ball selbst gerade inne hat. Dies kann etwa über dedizierte Taster für jeden anderen Spieler realisiert sein
Eine Anzeige, ob man den Ball gerade inne hat. Dies kann z.B. über eine (blinkende) LED realisiert sein.
Optionale Anforderungen:

2. Eine Anzeige, bei welchem Spieler sich der Ball gerade befindet, z.B. über LEDs für jeden teilnehmenden Spieler.
Anzeige der Dauer des eigenen Ballbesitzes (7-Segment-Anzeigen, farbliche Codierung der Besitz-LED, Uhrzeiger, abgefahrenes Anzeigemedium)
Akustische Rückmeldung für Eingaben (Bestätigung bei erfolgreicher Ballübergabe, Fehlersignal bei Übergabeproblem)
Akustischer Hinweis auf Ballempfang / fortwährenden Ballbesitz
