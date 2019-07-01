## User Story 1 (Thomas Bertling)

Als Hausmeister möchte ich, dass die Umgebungstemperatur und Uhrzeit ermittelt wird, um diese Daten auf ein Display ablesen zu können und das außerdem eine Lampe (LED) bei Überschreiten einer kritischen Temperatur beginnt zu leuchten. 

## Zielkriterien

* Z1.1: Die Temperatursensor wird automatisch eingelesen und die Uhrzeit wird ermittelt.
* Z1.2: Aus dem Signal des Temperatursensors wird ein Temperaturdurchschnittswert ermittelt. 
* Z1.3: Temperaturdurchschnittswert und Uhrzeit werden auf ein Display angezeigt.
* Z1.4: Rote LED leuchtet bei Überschreiten einer kritischen Temperatur.

## User Story 2 (Jannik Sehle)

Als Vermieter des Tentomax möchte ich, dass die Lüfter, abhängig von der aktuellen Temperatur,
angesteuert/geregelt werden, um angenehme Bedingungen für alle Besucher des Zeltes zu
gewährleisten.

### Zielkriterien

* Z2.1: Temperatursignal wird über eine Zweipunktregelung in ein PWM-Signal umgewandelt.
* Z2.2: Der Lüfter soll auch bei einer Luftfeuchte über 30% auf einem festen Wert laufen.
* Z2.3: Lüfter soll bei erreichen der Solltemperatur stoppen.
* Z2.4: Im Automatikmodus soll eine grüne LED leuchten.

## User Story 3 ([Malte Rutz])

Als Hausmeister der TU Braunschweig möchte ich eine manuelle Regelung eines Lüfter-Systems entwickeln, um eine Kühlung in Abhängigkeit von der aktuellen Temperatur und Feuchtigkeit zu ermöglichen.

### Zielkriterien

* Z3.1: Regelung des Lüfter-Systems mit Hilfe eines Potentiometers zwischen 0% und 100%
* Z3.2: Einbinden eines Feuchtigkeitssensors für weitere Informationen über die vorhandene Luftmasse + Anzeige der Feuchtigkeit auf LCD-Display
* Z3.3: Integrieren eines Tasters und ein Anzeigeelement um zwischen automatik und manuell zu wechseln
* Z3.4: Einbau eines Tasters, der es ermöglicht eine Wunschtemperatur für den Automatikbetrieb einzustellen

## User Story 4 (Loic Saha)

Als Hausmeister möchte ich, ein NOT-AUS Schalter haben, um bei Gefahr den Lüfter sofort stoppen zu können, außerdem möchte ich bei einem Erststart des Systems ein Startbildschirm sehen und die Lüfterdrehzahl auf den Display ablesen können. 

### Zielkriterien

* Z4.1: Integrieren eines NOT-AUS Schalters.
* Z4.2: Erstellen eines Startbildschirms beim Erststart des Systems.
* Z4.3: Lüfterdrehzahl auf Display anzeigen.
* Z4.4: Rote LED blinkt bei aktiven NOT-AUS + Anzeige auf LCD-Display.
