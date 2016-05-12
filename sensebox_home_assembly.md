### 1. Assembly of your senseBox
Learn how to assemble your measuring station in few steps.

#### 1.1 Connect the sensors
In slot B of your senseBox case you will find four small circuit boards; these are the sensors.
The actual sensors are only a few millimeters big, and are placed on the topside of the board.
To prevent damage to the board, avoid touching the sensitive sensors but grab the board on its sides.

Connecting the sensors is quite simple: Just use the connection cables to connect the sensors to the board.
The order of the sensors does not matter.

![Connection](https://github.com/sensebox/OER_EN/wiki/images_home/02_connection.png)

The senseBox may be powered via USB or the power supply, so you only need to connect the power supply after loading the software onto the senseBox.

#### 1.3 Additional accessories
To set up your senseBox outdoors, you need additional components, which are not included with your box;
a long ethernet cable and a case.
The case has to meet some requirements to ensure a minimal impact on the measurements. It has to have...

- a transparent top cover, without a filtering effect (G-UVT plexiglass normally does the job). This ensures proper light measurements
- a white color / material, so it reflects most of the longwave radiation, allowing proper temperature measurements.

Um die SenseBox draußen aufzubauen, braucht ihr noch ein ausreichend langes Netzwerkkabel, sowie ein Gehäuse. Bei dem Gehäuse müsst ihr darauf achten, dass es einen transparenten Deckel ohne Filterwirkung hat, damit sinnvolle Lichtmessungen gemacht werden können. Zusätzliche Kosten für ein Gehäuse belaufen sich 20 bis 30 Euro. Der Einbau der SenseBox in ein Gehäuse wird nicht in dieser Anleitung thematisiert, zusätzliche Tutorials dafür findet ihr aber auf unserer Homepage.

---

###2. Vorbereitung
Bevor die SenseBox aktiviert werden kann müsst ihr Treiber, sowie eine Software auf eurem Computer installieren. Außerdem ist es vor Inbetriebnahme der SenseBox ratsam, einen Testlauf durchzuführen, um zu überprüfen, ob die Sensoren korrekt funktionieren und die Kommunikation mit dem Internet reibungslos läuft. Wir erläutern hier die Installation für Windows 7.

Falls etwas bei dem Testlauf schief geht, meldet euch am besten bei unserem Support. Kontaktdaten und Ansprechpartner findet ihr im Anhang.

####2.1 Arduino Software installieren
Das Mainboard der SenseBox ist eine modifizierte Version des Arduino Uno Mikrocontrollers. Um ein Programm auf das Board zu laden, braucht ihr die integrierte Entwicklungsumgebung von Arduino, kurz Arduino IDE. So ladet ihr die neuste Version als Zip-Datein von der Arduino Homepage herunter:

[www.arduino.cc/en/main/software](https://www.arduino.cc/en/main/software)

![Arduino_DL](https://github.com/sensebox/OER/wiki/images_home/03_arduino-dl.png)

Arduino ist ein Open Source Projekt und wird durch Spenden mit finanziert. Daher werdet ihr vor dem Download nach einer Spende gefragt, das könnt ihr überspringen indem ihr auf „Just Download“ klickt.

![Arduino_donate](https://github.com/sensebox/OER/wiki/images_home/04_donate.png)

Legt auf eurer Festplatte einen neuen Ordner an und entpackt darin die Zip-Datei.

####2.2 Arduino Erweiterungen installieren
Um die Sensoren und die Netzwerkkarte nutzen zu können, müssen noch ein paar Erweiterungen installiert werden. Ladet auf der folgenden Seite die Erweiterungen herunter

[Downloads](https://github.com/sensebox/oer/wiki/Downloads)

Integriert nun die beiden Ordner „examples“ und „libraries“ aus dem Verzeichnis in den Arduino Ordner. Wenn ihr gefragt werdet ob bestehende Dateien ersetz werden sollen, folgt den Anweisungen unten auf der Seite.

![Copy](https://github.com/sensebox/OER/wiki/images_home/06_copy.png)

Setzt im folgenden Dialogfeld den Haken unten und bestätigt mit „Ja“. Daraufhin öffnet sich ein neues Fenster, in dem ihr wieder den Haken setzt, und „Kopieren und ersetzen“ auswählt.

![Replace](https://github.com/sensebox/OER/wiki/images_home/07_replace.png)

####2.3 Treiber Installieren
Ladet zum Schluss noch einen aktuellen FTDI Treiber für euer Betriebssystem runter und installiert ihn. Den passenden Treiber findet ihr in einer Tabelle weiter unten auf der Seite:
[www.ftdichip.com/Drivers/VCP.htm](http://www.ftdichip.com/Drivers/VCP.htm)

![FTDI_Driver](https://github.com/sensebox/OER/wiki/images_home/08_driver.png)

Entpackt die Datei und installiert den Treiber mit einem Doppelklick auf „dpinst-x86.exe“. Falls ihr ein 64 Bit Betriebssystem nutzt, erscheint eine Meldung, woraufhin ihr die Anwendung „dpinst-amd64.exe“ ausführen müsst. Nachdem die Installation fertig ausgeführt wurde sollte folgender Dialog erscheinen:

![Ready](https://github.com/sensebox/OER/wiki/images_home/09_ready.png)

Verbindet die SenseBox über das USB-Kabel mit eurem Computer. Wenn ihr die SenseBox zum ersten Mal mit dem Computer verbindet müsst ihr kurz warten, bis der Mikrocontroller von Windows erkannt wurde. Das kann unter Umständen ein paar Minuten dauern. Unten rechts in der Taskleiste wird dann eine entsprechende Meldung erscheinen:

![Tray](https://github.com/sensebox/OER/wiki/images_home/10_tray.png)

####2.4 Sensoren und Internetverbindung testen
Weiter geht’s mit den folgenden Schritten:

 - Arduino Anwendung starten
 - Unter Werkzeuge → Board das Arduino Uno auswählen
 - Unter Werkzeuge → COM-Port den entsprechenden Anschluss wählen

Falls bei Schritt 3 mehrere Auswahlmöglichkeiten angezeigt werden, müsst ihr zuerst den richtigen COM-Port im Geräte Manager raus suchen. Dazu findet ihr eine ausführliche Beschreibung im Anhang. Ladet nun das Programm, um die Sensoren zu testen und übertragt es auf die Messstation:

 - In der Menüleiste Datei → Beispiele → SenseBox → _01_sensor_test auswählen
 - Das Programm über das **Pfeil** Icon auf den Mikrocontroller laden
 - Warten bis das Programm übertragen wurde
 - Den seriellen Monitor über das **Lupe** Icon starten

Ihr könnt durch experimentieren überprüfen, ob Temperatur, Luftfeuchtigkeit oder
Beleuchtungsstärke sich verändern. Der Luftdruck lässt sich nicht ohne weiteres beeinflussen. Er sollte grob, je nach Höhenlage und Wetterverhältnissen, zwischen 60.000 Pa und 100.000 Pa liegen. Die Intensität des UV-Lichts kann nur mit speziellen Lampen oder durch direkte Sonneneinstrahlung getestet werden. In einem geschlossen Raum sollte keine bzw. nur minimale UV-Strahlung gemessen werden können.

![Serial](https://github.com/sensebox/OER/wiki/images_home/11_serial1.png)

Nun wird noch die Internetverbindung getestet:

- Seriellen Monitor (Fenster mit den Messwerten) schließen
- Netzwerkkabel von eurem Heimnetzwerk mit der SenseBox verbinden
- In Menüleiste Datei → Beispiele → SenseBox → _02_network_test auswählen
- Das Programm über das **Pfeil** Icon auf den Mikrocontroller laden
- Den seriellen Monitor über das **Lupe** Icon starten

Wenn die Verbindung klappt, bekommt ihr eine entsprechende Meldung im seriellen Monitor angezeigt.

![Serial2](https://github.com/sensebox/OER/wiki/images_home/12_serial2.png)

Im folgenden zeigen wir euch die Registrierung der senseBox auf der OpenSenseMap [weiter](https://github.com/sensebox/oer/wiki/sensebox_home_reg)
