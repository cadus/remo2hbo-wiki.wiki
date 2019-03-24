[German translation/ deutsche Übersetzung](https://github.com/cadus/remo2hbo-wiki/wiki/remo%C2%B2hbo-Messtechnik)

## Technical Requirements

Electronic patient monitoring will require data to be collected with regard to
1. temperature
2. SpO2
3. heart rate
4. blood pressure (NiBP)
5. ECG

The signals should be collected at constant sampling rates. The four basic vital signs:

| Vital Sign | Unit | Precision | min. Sampling Rate (AD-converter) | min. Sampling Rate (Monitor) | Standard Technology | Notes |
|----------------|---------|-------------|-------------------|-----------------|-----------------|-------|
| Temperature     | °C      |    0.1         |     | 1 x per minute, >= 5 min 
| arterial oxygen SpO2 | %       |   1%          | 1 kHz             | 2 x second       | 
| Heart rate   | Hz      |     1 Hz      | 1 kHz             | from beat to beat | 
| Blood pressure (NiBP) | mmHg    | 10 %          | 2 min             | every 2 minutes |         | siehe JBde
| ECG          |  ???  | ???  | ???  |  ???  |   |    | 

* When collecting blood pressure using a blood pressure cuff, the maximum sampling rate is ca. 1 minute as there is danger of blood clot. 
* An additional nice-to-have parameter would be capnometry. 

# Possible Solution Suggestions:
Please feel free to post your suggestions here or comment/post questions on existing suggestions posted by others.


JBde
Hier kommen jetzt medezinische "Leihenannahmen" die aber für Hard und Software als Fragen im Raum stehen! 

### Die Messhäufigkeit ist genauer zu beschreiben.
 
Bei der Erstaufnahme eines Patienten kann es erforderlich sein eine Messung kurzfristig zu wiederholen. Z.B Fehler beim Anlegen der Maschette oder beim Umlagern usw. So kann eine sofortige Neumessung, von Hand ausgelöst, erforderlich sein. Dann wäre die 2MinutenGrenze nicht gut, sondern lästige Wartezeit.

Die Häufigkeit der automatischen Messungen muss eingestellt werden können.
Am Tag= z.B. 15Min und in der Nacht =30Min. Je nach Notwendigkeit für den Patienten.

Da nicht alle automatischen Messungen gelingen, weil die Manschette verrutscht oder der Patient auf dem Schlauch zur Manschette liegt, ist eine "Richtig-Messerkennung" sinnvoll.
Wird ein Fehler erkannt, ist der falsche Messwert in den Patientendaten von Hand zu löschen und sollte dann richtig von Hand eingetragen werden können.
Da der Blutdruck schwanken kann, ist ein Referenzwert und die Schwankungsbreite (Voreinstellung z.B.20 mml Ausschlag) für den Patienten festzulegen.  Eine Messung kann als Referenz für den Patienen übernommen werden. Das kann bei er Erstaufname sein oder auch bei der Visite. Der Alarm richtigt sich nach den eingestellten Referenzwerten.
