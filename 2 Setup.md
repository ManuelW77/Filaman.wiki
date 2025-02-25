# Setup

## *DE*

* Nach der Installation startet der ESP32 neu und erstellt ein WLan Accesspoint mit dem Namen FilaMan. Darauf verbindest du dich und es öffnet sich eine Seite mit den Einstellungen für das eigenen WLan.

**Hinweis:** Sollte sich diese Seite nicht öffnen, du aber korrekt mit dem WLan FilaMan verbunden sein, dann öffne den Browser und gib [http://192.168.4.1](http://192.168.4.1) ein.

* Nachdem du dein WLan eingestellt und gespeichert hast, starte den ESP32 am besten einmal neu.
* Dann kommst du im Browser per [http://filaman.local](http://filaman.local) (oder http://ip-des-filamen) auf das Webinterface.

# Konfiguration
### Waage
* Als erstes gehst du auf "Scale" (Waage) und Kalibrierst die Waage erstmal. Beachte dazu die Schritte. Halte ein 500g Gewicht bereit, nimm am besten ein Glas und fülle es mit Wasser bis es 500g hat. Die Schritte werden die auf dem Display angezeigt, wenn du den Vorgang gestartet hast.

![Scale](_img/4-scale.png)

Sollte die Waage mal flasche Werte anzeigen, kannst du "Tare Scale" klicken oder die Kalibrierung erneut durchführen.

### Spoolman Einstellungen
* Als nächstes solltest du deine Spoolman Instantz verbinden. Dazu gehst du auf die Seite Spoolman/Bambu. Dort gibst du im oberen Bereich einfach die URL zu deiner Spoolman Instanz an.

**Hinweis:** Aktuell kann man in Spoolman keine [CORS](https://de.wikipedia.org/wiki/Cross-Origin_Resource_Sharing) Domains angeben, ein Update dafür wird aber wohl kommen. Daher musst du aktuell Spoolman im DEBUG laufen lassen und in der .env Konfiguration die folgende Zeile auskommentieren, also die # entfernen.

`#SPOOLMAN_DEBUG_MODE=TRUE`

### Bambulab Einstellungen
* Wenn du einen Bambulab Drukcer hast, kannst du diesen auch auf dieser Seite mit deinem FilaMan verbinden.
* Die Notwendigen Einstellungen findest du im Menu Einstellungen auf deinem Drucker Display.
* Wenn du "Auto Send to Bambu" aktivierst, wird nach dem Wiegen mit einem erkannten Tag solange auf eine neue Spule im AMS gewartet, wie du im Feld daneben eingegeben hast. Wird in dieser Zeit eine neue Spule erkannt und wurde diese mit Bambu Studio Kalibriert, dann wird automatisch das "Bambu fremde" Filament im AMS eingestellt. Wie das funktioniert folgt an anderer Stelle im Wiki.

**Hinweis:** Das ganze Bambu AMS Setting funktioniert nur so lange, wie Bambulab seine Schnittstelle offen lässt. Sollten sie diese, wie bereits angekündigt, für alle Drucker schließen, wird das nicht mehr funktionieren.

***

## *EN*

* After installation, the ESP32 restarts and creates a WLan access point with the name FilaMan. Connect to it and a page with the settings for your own WLan will open.

**Note:** If this page does not open, but you are correctly connected to the WLan FilaMan, then open the browser and enter [http://192.168.4.1](http://192.168.4.1).

* After you have set and saved your WLan, it is best to restart the ESP32 once.
* Then you can access the web interface in the browser via [http://filaman.local](http://filaman.local) (or http://ip-des-filamen).

# Configuration
### Scale
* First go to “Scale” and calibrate the scale first. Follow the steps. Have a 500g weight ready, preferably take a glass and fill it with water until it has 500g. The steps are shown on the display when you have started the process.

![Scale](_img/4-scale.png)

If the scale shows incorrect values, you can click “Tare Scale” or perform the calibration again.

### Spoolman settings
* Next, you should connect your Spoolman Instantz. To do this, go to the Spoolman/Bambu page. There you simply enter the URL to your Spoolman instance in the upper area.

**Note:** Currently you cannot specify [CORS](https://de.wikipedia.org/wiki/Cross-Origin_Resource_Sharing) domains in Spoolman, but an update for this will probably be coming. Therefore, you must currently run Spoolman in DEBUG and comment out the following line in the .env configuration, i.e. remove the #.

`#SPOOLMAN_DEBUG_MODE=TRUE`

### Bambulab settings
* If you have a Bambulab Drukcer, you can also connect it to your FilaMan on this page.
* The necessary settings can be found in the Settings menu on your printer display.
* If you activate “Auto Send to Bambu”, after weighing with a recognized tag, the system will wait for a new coil in the AMS for as long as you have entered in the field next to it. If a new spool is detected during this time and it has been calibrated with Bambu Studio, the “Bambu foreign” filament is automatically set in the AMS. How this works is explained elsewhere in the Wiki.

**Note:** The whole Bambu AMS setting only works as long as Bambulab leaves its interface open. If they close it for all printers, as already announced, it will no longer work.