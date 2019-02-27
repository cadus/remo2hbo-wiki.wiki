## Technical Requirements

Electronic patient monitoring will require data to be collected with regard to
1. temperature
2. SpO2
3. heart rate
4. blood pressure (NiBP)
5. ECG

Die Signale sollen in konstanten Samplingraten gemessen werden. Die vier grundlegenden Vitalparameter

| Vitalparameter | Einheit | Genauigkeit | min. Samplingrate (AD-Wandler) | min. Samplingrate (Monitor) | Standardtechnik | Notes |
|----------------|---------|-------------|-------------------|-----------------|-----------------|-------|
| Temperatur     | °C      |    0.1         |     | 1 x pro Minute, >= 5 min (Stefan)
| Blutsauerstoff SpO2 | %       |   1%          | 1 kHz             | 2 x Sekunde       | 
| Herzfrequenz   | Hz      |     1 Hz      | 1 kHz             | von Schlag zu Schlag | 
| Blutdruck (NiBP) | mmHg    | 10 %          | 2 min             | alle zwei Minuten |
| EKG          |  ???  | ???  | ???  |  ???  |   |    | 

* bei der Blutdruckmessung mit Manschette gibt es auch eine maximale Samplingrate von ca. 1 Minute, wegen der Gefahr des Blutstaus hat. Stefan geht von 2 Minuten aus, da durch den Druck auch das Gewebe geschädigt werden kann.
* Als weiteren optionalen Parameter schlägt Stefan von CADUS die Kapnometrie vor (nice to have)
