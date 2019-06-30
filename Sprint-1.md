# Sprintplanung (23.04.2019)

> Die unten angegebenen Abhängigkeiten beschreiben Aufgaben, die
> abgeschlossen sein müssen, damit die zugeteilte Aufgabe begonnen
> werden kann.
> 
> **Aufgabennummerierung:**   A.`Userstory`.`Zielkriterium`.`Aufgabennummer`

### Anwesende Gruppenmitglieder 
#### [Thomas Bertling]:
* **[A1.1.1]**: Temperatursensor nach Herstellervorgaben verkabeln und am Funduino anschließen. 
(Abhängigkeiten: [nicht vorhanden])
* **[A1.1.2]**: Echtzeituhr nach Herstellervorgaben verkabeln und am Funduino anschließen. 
(Abhängigkeiten: [A1.1.1])
* **[A1.1.3]**: Temperatursensorausgabe und Echtzeituhr über serielle Ausgabe testen.
(Abhängigkeiten: [A1.1.1])
* **[A1.2.1]**: Temperatursensorsignal in ein Temperaturwert umrechnen.
(Abhängigkeiten: [A1.1.1])
* **[A1.2.2]**: Einen Temperaturdurchschnittswert bilden von einer bestimmten Anzahl an Messungen. 
(Abhängigkeiten: [A1.1.1])  
* **[A1.2.3]**: Temperaturdurchschnittswert plus Uhr seriell ausgeben.
(Abhängigkeiten: [A1.1.1]) 

#### [Vorname Nachname]:
* **[A2.1.1]**: [Formulierung der Aufgabe A2.1.1] (Abhängigkeiten: [nicht vorhanden])
* **[A4.1.2]**: [Formulierung der Aufgabe A4.1.2] (Abhängigkeiten: [A1.1.1])
* [...]

#### [Malte Rutz]:
* **[A3.1.1]**: [Nach Herstellerangaben den Potentiometer am Arduino anschließen] (Abhängigkeiten: [nicht vorhanden])
* **[A3.1.2]**: [Potentiometer mit serieller Ausgabe testen] (Abhängigkeiten: [A3.1.1])
* **[A3.2.1]**: [Nach Herstellerangaben den Feuchtikeitssensor am Arduino anschließen] (Abhängigkeiten: [nicht       
vorhanden])
* **[A3.2.2]**: [Testen des Feuchtigkeitssensors mit serieller Ausgabe] (Abhängigkeit: [A.3.2.1})
* **[A3.3.1]**: [Nach Herstellerangaben den Taster anschließen] (Abhängigkeit: [nicht vorhanden])
* **[A3.3.2]**: [Testen des Tasters mit Onboard-LED] (Abhängigkeit: [A3.3.1])

#### [Loic Saha]:
* **[A4.1.1]**: Not-Aus Schalter auf dem Breadboard anschließen und mit Funduino verkabeln. (Abhängigkeiten: [nicht vorhanden])
* **[A4.2.1]**: Display auf dem Breadboard anschließen und mit Funduino verkabeln. (Abhängigkeiten: [nicht vorhanden])
* **[A4.2.3]**: Startbildschirm  “Willkommen”  mit einem Sonderzeichen des Datentyps char danach anzeigen.(Abhängigkeiten:[A4.02.01]) 
* **[A4.3.1]**: Reglerwert in Drehzahl vom Lüfter umrechnen.
* **[A4.3.2]**: Drehzahl auf LCD-Display ausgeben.

# Sprintabschluss-Meeting  ([Datum])
### Anwesende Gruppenmitglieder 
 1. [Vorname Nachname]
 2. [Vorname Nachname]
 3. [Vorname Nachname]
 4. [Vorname Nachname]

## Projektstatus
### User-Story 1 - [in Bearbeitung]
* **[A1.1.1]:** [abgeschlossen] 
* **[A1.1.2]:** [abgeschlossen] 
* **[A1.1.3]:** [abgeschlossen] 
* **[A1.2.1]:** [abgeschlossen] 
* **[A1.2.2]:** [abgeschlossen] 
* **[A1.2.3]:** [abgeschlossen] 
* **[Z.1.1]:** [abgeschlossen] ([0f171cf](https://github.com/TUBSAPISS2019/pm-frenchcore/commit/0f171cfc5e44037948918ce956a5b44f6d5a7ba8))
* **[Z.1.2]:** [abgeschlossen] ([f205a9f](https://github.com/TUBSAPISS2019/pm-frenchcore/commit/f205a9ffe855bf057712b0ec7ebe155214b41f6a))

### User-Story 2 - [in Bearbeitung]
* **[A2.1.1]:** [abgeschlossen] 
* **[A2.1.2]:** [in Bearbeitung] 
* **[A2.1.3]:** [nicht begonnen] 
* [...]

### User-Story 3 - [in Bearbeitung]
* **[Z.3.1]:** [abgeschlossen] ([Revisionsnummer])
* **[A3.2.1]**: [in Bearbeitung]
* [...]
## Retrospektive
Die Aufgaben waren kleinteilig genug und die Aufgabenverteilung war angemessen und für jeden einzelnen gut durchführbar. Beim Anschluss des LCD-Display gab es Probleme hinsichtlich der Verkabelung, ein Potentiometer zur Kontrasteinstellung hat gefehlt. Bei weiteren Verkabelungen die durchgeführt werden müssen, sollte vorher ein kurzes Treffen abgehalten werden um erneute Hindernisse vorzeitig zu beseitigen. Das parallele arbeiten an den Aufgaben könnte nicht immer garantiert werden, da oft Hartware zum programmieren benötigt wurde. Die Verteilung der Hartware muss für die nachfolgenden Sprints besser geplant werden um schnelleres vorankommen zu ermöglichen.