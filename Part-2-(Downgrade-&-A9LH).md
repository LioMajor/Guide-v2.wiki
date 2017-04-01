**ACHTUNG!!!** Es ist wichtig das bevor hier weiter gemacht    
wird eine Internetverbindung möglich und eingeschaltet ist.    

**Aktiviert WLAN und Tested Internet auf Funktion!**            
Startet erst wenn beides funktioniert, spätestens                
auf Firmware 2.1 wird Internet zwingend benötigt!!!  

### A.) Der Downgrade:

1. Startet `Safe CTR Transfer`            
   - Ist dein 2DS/old3DS auf FW 4.0 - 8.1 startet             
     SafeCTRTransfer über eine der folgenden URL's:                   

     `https://dukesrg.github.io/?SafeCtrTransfer.dat`                                  
     `http://www.reboot.ms/3ds/load.html?Launcher.dat`                       
     `http://dukesrg.dynu.net/3ds/rop?GW17567.dat&Launcher.dat`                      
     `http://go.gateway-3ds.com/`                    

     Die Launcher.dat von SafeCtrTransfer bekommt Ihr hier: [SafeCTRTransfer](https://github.com/d0k3/SafeCtrTransfer/releases)              

     Die bestehende Launcher.dat von Gateway muss temporär dafür                    
     umbenannt bzw. ausgetauscht werden auf der Speicherkarte!                 
                    
   - Hat deine Konsole FW 9.0 - 11.2
     1. Startet HBL mit SoundHax wie hier beschrieben: [HBL starten](https://github.com/liomajor/Guide-v2/wiki/HBL-starten)                    
     2. Startet FastHax und kehrt mit `START` zum HBL zurück
     3. Wenn FastHax funktioniert hat startet SafeHax (wenn nicht, startet die Konsole neu)              
        SafeHax lädt dann aus dem Hauptverzeichnis (SafeCTRTransfer) safehaxpayload.bin.                  
   
     Bei dem eine aktuelle FastHax + SafeHax nicht funktionieren will, kann an dessen            
     Stelle versuchen direkt `SafeFast` zu starten. 
        
2. Nachdem `SafeCTRTransfer` gestartet ist, wird ein Check gemacht ob alle Daten       
   in Ordnung sind. Gebt zum .sha Check und starten die Tastenkombination ein.        

3. Der Vorgang wird jetzt ein wenig dauern und ein Backup anlegen (serial_nand.bin).            
   Gibt es eine Fehlermeldung beim sha Check, ist die 2.1 Transfer Datei beschädigt.                
   Wenn beim installieren von 2.1 ein kritischer Fehler auftritt, muss mit GodMode9             
   das angelegte Backup wiederhergestellt werden!           
   - Wiederherstellen des Backups für den Notfall    
     
     1. Wählt `Run 0:/ctrtransfer/payload.bin` aus        
     2. Konnte GodMode9 gestartet werden, öffnet `SDCARD` > `ctrtransfer`            
     3. Drückt `A` auf dem Backup (serial_nand.bin) und dann `NAND image options...`             
     4. Mit `Restore SysNAND (safe)` das wiederherstellen starten             
     5. Um die Datei einzuspielen muss ge-unlockt werden         
        (Bei Aufforderung Tastenfolgen eingeben!)           
     6. Der Vorgang dauert einige Zeit, wenn das abgeschlossen ist startet die Konsole neu          

4. Zum neustarten der Konsole die Speicherkarte entfernen      
   
***Ist kein Fehler aufgetreten, wurde Firmware 2.1 erfolgreich installiert!***

**WICHTIG:** Niemals auf FW 2.1 das System formatieren!                  
Die 2.1 CTR Transferdatei ist unbrauchbar gemacht worden              
wenn die Installation abgeschlossen ist!!!                      

### B.) arm9loaderhax installieren: (OTP.BIN wird erstellt)

>LASST NIEMALS BEI FIRMWARE 2.1 BIS A9LH INSTALLIERT WURDE DIE    
KONSOLE IN DEN SCHLAFMODUS GEHEN, DIES KANN DIESE BRICKEN     
###### (Bestätigt bei New3DS, bisher noch nicht bekannt bei 2DS / old3DS)

***Es darf auf keinen Fall während man auf Firmware 11.2 ist A9LH aktiviert werden.***

Eine OTP.BIN wird in dem Vorgang ***nur*** auf Firmware 2.1 erstellt!             

1. Nachdem die Konsole gestartet ist, legt die Speicherkarte ein
2. Startet den Browser und ruft `http://dukesrg.github.io/2xrsa.html?install.bin` auf           
   (Geht Browser/Internet nicht, prüft die Einstellungen, löscht den Browsercache            
   und entfernt falls notwendig den Akku für ca. 1-2 Minuten.)           
   Es darf sich ***KEINE*** fremde OTP.BIN auf der Speicherkarte befinden!                  
3. Im `SafeA9LHinstaller` mit `SELECT` A9LH installieren lassen und per Tastendruck     
   die Konsole dann abschalten. Sollte das Bild verpixelt sein macht normal weiter und        
   wartet 30 Sekunden bevor Ihr abschalten lasst. Siehe [issue #16](https://github.com/AuroraWright/SafeA9LHInstaller/issues/16))                   
   Eine `OTP.BIN` wird jetzt im Ordner A9LH während man auf FW 2.1 ist erstellt.              

**A9LH wurde jetzt aktiviert und das Backup muss wiederhergestellt werden!**

Sollte SafeA9LHInstaller nicht funktionieren,           
geht es hier weiter: [A9LH Installations Troubleshoot](https://github.com/LioMajor/Guide-v2/wiki/Troubleshoot-f%C3%BCr-A9LH-Installation)     

### Es ist normal das auf 2.1 mit A9LH:

1. Die Konsole nicht in die 2/3DS Software bootet           
2. Ohne Speicherkarte die Konsole sich abschaltet        
3. Ohne [notwendige Dateien](https://github.com/LioMajor/Guide-v2/wiki/PWR---LED-GEHT-AUS---KONSOLE-SCHALTET-AB) die Konsole sich abschaltet                        

### C. Das Backup einspielen (A9LH bleibt dabei erhalten)
               
 1. Haltet die `SELECT` Taste und schaltet die Konsole ein
 2. Startet GodMode9 aus dem BootManager
 3. Öffnet `SDCARD` > `ctrtransfer`
 4. Drückt `A` auf dem Backup (serial_nand.bin) und dann `NAND image options...`             
 5. Wählt `Restore SysNAND (safe)` zum starten des wiederherstellen vom Backup            
 6. Um die Datei einzuspielen muss ge-unlockt werden (Bei Anfrage Tastenfolgen eingeben)           
 7. Der Vorgang dauert einige Zeit, wenn das abgeschlossen ist startet die Konsole neu 

   Wenn die Ausgangsfirmware 3.X - 4.X gewesen ist, kann die Konsole starten           
   mit der passenden Firmware.bin und CETK wenn diese im `/luma` Ordner liegen.         
   (Siehe `/luma/3.0-4.5` Ordner auf der Speicherkarte zum verschieben. Wurde          
   dann die Konsole geupdated, nicht vergessen die beiden Dateien zu löschen!)          

Wenn die Firmware Version unter 9.X gewesen ist bevor man gestartet hat, kann ein               
CTR Transfer passend für seine Konsole auf 9.2 machen <[CTR Transfer auf 9.2](https://github.com/LioMajor/Guide-v2/wiki/CTR-Transfer-auf-9.2)>          

Es ist besonders wichtig das die Daten die erstellt wurden gesichert werden,    
dies betrifft den `ctrtransfer` Ordner und die `otp.bin` im `a9lh` Ordner auf    
der Speicherkarte!!!    

**Sichert JETZT die Daten an einen sicheren Ort!**

Weiter geht es mit: [Part 3 - Update & Abschluss](https://github.com/LioMajor/Guide-v2/wiki/Part-3-%28Update&Abschluss%29)     