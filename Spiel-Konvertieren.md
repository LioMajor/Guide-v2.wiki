Decrypt9 lässt sich ohne A9LH über den Homebrew Launcher starten,           
oder wer bereits A9LH hat, kann Decrypt9Wip.bin direkt ausführen. Z.B.            
über einen BootManager wie hier im Tutorial verwendet wird!             

### Spielkarte über die Konsole zu CIA konvertieren:

1. Aktuelle [Hourglass9](https://github.com/d0k3/Hourglass9/releases) oder [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases) starten           
2. Spielkarte einlegen                
3. Gamecart Dumper Options > Dump Cart to CIA                

### 3DS ROM über die Konsole zu CIA konvertieren:            

Alles was sich im files9 Ordner befindet wird konvertiert. **Doppelter Speicherplatz** wird                   
benötigt zum erstellen der Dateien! Die neue Datei heist dann <name>.3ds.cia im files9 Ordner.              

1. Kopiert eure .3DS Spieldatei nach `SPEICHERKARTE:/files9`          
   (Spiele mit 4 GB+ müssen vorher getrimmt werden wegen FAT32)       
2. Aktuelle [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases) starten            
3. `Content Decryptor Options > CIA Builder Options > Build CIA from NCCH/NCSD`           
4. Ist das konvertieren abgeschlossen, muss die Datei umbenannt werden. Dazu mit z.B.            
   FBI vorher das `.3ds` aus dem Namen entfernen, oder die Installation zeigt eine                
   Fehlermeldung. (`SD > files9 > Datei anklicken > umbenennen/installieren`)              
