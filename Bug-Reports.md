## Bug-Report ([Vorname, Nachname])

### [Link zum Issue](https://github.com/TUBSAPISS2018/Template/issues/1)
oder:
### Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)

## Bug-Report (Thomas, Bertling)
### Laufnummer: 1
### Revisionsnummer: [c62e824](https://github.com/TUBSAPISS2019/pm-frenchcore/commit/c62e8243b9b5f3123d1183ea5fe279041a0ba1a6)
### Fehlerbeschreibung:
Rote LED fängt bei 30°C Umgebungstemperatur an zu flackern, da die eingelesene Temperatur bzw. die Umgebungstemperatur um 30°C minimal schwankt.
### Reproduktion:
Im Normalbetrieb (Handbetrieb oder Automatikbetrieb) Umgebungstemperatur bzw. Temperatursensor auf 30°C bringen.
### Fehlerbehebung:
Durch Einfügen eines Schaltintervalls zwischen Ein - und Ausschalttemperatur der LED (bei kritische Temperatur LED ein und erst bei größeres Unterschreiten der kritischen Temperatur (z.B kritische Temperatur - 2°C) wieder ausschalten) könnte der Fehler behoben werden.
* Reversionsnummer: [29e2a4a](https://github.com/TUBSAPISS2019/pm-frenchcore/commit/29e2a4a93b9f93032b227e961b21440998d478ea)



## Bug-Report (Jannik, Sehle)
### Laufnummer: 2
### Revisionsnummer: [d15a4a7](https://github.com/TUBSAPISS2019/pm-frenchcore/commit/d15a4a7db1c579ef08e0940410e5f9f3ae55e0b2)
### Fehlerbeschreibung:
Die Temperatur die durch den Temperatursensor eingelesen wird ist nicht plausibel. (viel zu hoch) Sobald z.B. der Lüfter über den Analog Pin angesteuert wird bricht die Spannungsversorgung zusammen. Fehler ist Hardwareseitig und es kann nur eine Revisionsnummer zu dem Zeitpunkt angegeben werden, zu dem wir den Bug bemerkt haben.
### Reproduktion:
Nicht Softwareseitig möglich, Fundoino ohne externes Netzgerät betreiben sollte den Fehler reproduzieren.
### Fehlerbehebung:
Durch ein externes Netzgerät(12V) für den Lüfter (Ansteuerung über Transistot) und ein weiteres für alle anderen Verbraucher(5V) konnte der Fehler umgangen werden.


## Bug-Report (, )
### Laufnummer: 4
### Revisionsnummer:
### Fehlerbeschreibung:
Drehzahl lässt sich im Handbetrieb nicht ändern.
### Reproduktion:
Wenn Handbetrieb aktiv ist lässt sich mit dem Potentiometer die Drehzahl nicht vom Wert "0" ändern.
### Fehlerbehebung:
In der Funktion zum Umrechen des Potentiometerwert in ein PWM-Signal wurde die Zahl mit Kamma (0,249) anstatt mit Punkt angegeben (0.249). Die Korrektur hat den Fehler behoben. 