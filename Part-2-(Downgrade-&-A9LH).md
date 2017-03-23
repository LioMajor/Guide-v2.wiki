**ACHTUNG!!!** Es ist wichtig das bevor hier weiter gemacht    
wird eine Internetverbindung möglich und eingeschaltet ist.    

### A.) Der Downgrade:

1. Startet `Decrypt9`            
   - Ist dein 2DS/old3DS auf FW 4.0-8.1 sich Decrypt 9             
     über eine der folgenden URL's starten:                   

     `https://dukesrg.github.io/?Decrypt9WIP.dat`                                  
     `http://www.reboot.ms/3ds/load.html?Launcher.dat`                       
     `http://dukesrg.dynu.net/3ds/rop?GW17567.dat&Launcher.dat`                      
     `http://go.gateway-3ds.com/`                    

     Die Launcher.dat von Decrypt9 bekommt Ihr hier: [Decrypt9WIP](https://github.com/d0k3/Decrypt9/releases)              

     Die bestehende Launcher.dat von Gateway muss temporär dafür                    
     umbenannt bzw. ausgetauscht werden auf der Speicherkarte!                 
                    
   - Ist deine Konsole auf FW 9.0-9.2, startet [HBL](https://github.com/liomajor/Guide-v2/wiki/HBL-starten) und öffnet `Decrypt9`  
   - Ist deine Konsole über FW 9.2
     1. Startet HBL mit SoundHax wie hier beschrieben: [HBL starten](https://github.com/liomajor/Guide-v2/wiki/HBL-starten)                    
        (Die Speicherkarte muss sich nach kopieren benötigter Dateien in der Konsole befinden)                 
     2. Startet FastHax und kehrt mit `START` zu HBL zurück
     3. Wenn FastHax funktioniert hat startet SafeHax (wenn nicht, startet die Konsole neu)              
        SafeHax lädt dann aus dem Hauptverzeichnis (Decrypt9) safehaxpayload.bin.                  
   
     Bei dem eine aktuelle FastHax + SafeHax nicht funktionieren will, kann an dessen            
     Stelle versuchen direkt `SafeFast` zu starten. 

    Sollte D9 einen Blackscreen anzeigen, wartet ca. 30 Sekunden, sollte dann     
    D9 nicht geladen haben, startet die Konsole neu und probiert es erneut.     
    Hängt Decryp9 bei `Initialiazing SD...`, versucht eine andere Speicherkarte      
    wenn formatieren mit 32/64 KB Clustersize nicht hilft.         
2. Nach dem `Decrypt9` gestartet ist, geht auf `SysNAND Options`,    
   `CTRNAND Transfer`, und dann `Auto CTRNAND Transfer`    
3. `2.1.0-4E_ctrtransfer_o3ds.bin` ist vorausgewählt, drückt `A` zur Auswahl    
   (2.1.0 ist für alle 2/(n)3DS gleich, da OTP.BIN nur dort erstellt werden kann!)             
4. Erstellt wenn er fragt das `NANDmin.bin` Backup mit `A`
5. Wartet bis der ctrtransfer 2.1.0 eingespielt wurde    
   (Das kann einiges an Zeit dauern - SHA Prüfung und diverse Fixes!)    
6. Wenn er fertig ist, entfernt die Speicherkarte und startet die Konsole neu    
   (Die Speicherkarte kann eingesteckt werden nach dem booten.)    

***Die Konsole befindet sich ab jetzt auf Firmware 2.1***

**WICHTIG:** Niemals auf FW 2.1 das System formatieren!

### B.) arm9loaderhax installieren: (OTP.BIN wird erstellt)

>LASST NIEMALS BEI FIRMWARE 2.1 BIS A9LH INSTALLIERT WURDE DIE    
KONSOLE IN DEN SCHLAFMODUS GEHEN, DIES KANN DIESE BRICKEN     
###### (Bestätigt bei New3DS, bisher noch nicht bekannt bei 2DS / old3DS)

***Es darf auf keinen Fall während man auf Firmware 11.2 ist A9LH aktiviert werden.***

Eine OTP.BIN wird in dem Vorgang ***nur*** auf Firmware 2.1 erstellt!             

1. Startet den Browser und ruft `http://dukesrg.github.io/2xrsa.html?install.bin` auf           
   (Wichtig - Die Speicherkarte muss dabei eingelegt sein!)
2. Im `SafeA9LHinstaller` mit `SELECT` A9LH installieren lassen und per Tastendruck     
   die Konsole dann abschalten.         
   (Sollte das Bild verpixelt sein, 2. so durchführen, Aurora ist dies bekannt - [issue #16](https://github.com/AuroraWright/SafeA9LHInstaller/issues/16))                   
   Eine `OTP.BIN` wird jetzt im Ordner A9LH während man auf FW 2.1 ist erstellt.              
   Es darf sich ***KEINE*** fremde OTP.BIN dabei auf der Speicherkarte befinden!                  
3. Haltet die `X` Taste und schaltet die Konsole ein um `Hourglass9` zu starten    
   Sollte die Konsole hängen bleiben, entfernt vorher den `Nintendo3DS` Ordner!
4. Wählt `SysNAND Backup/Restore > SysNAND Restore (keep A9LH)` und stellt euer Backup   
   (Die Sicherheitskopie von eurem originalen NAND vor A9LH Installation) wieder her.              
   ***Es darf unter keinen Umstand von 2.1 die Konsolen geupdated werden über dessen             
   System!!!*** Das würde die Konsole bricken > HardwareMod notwendig zum beheben!!!         

Wenn die Ausgangsfirmware 3.X - 4.X gewesen ist, kann die Konsole starten           
mit der passenden Firmware.bin und CETK wenn diese im `/luma` Ordner liegen.         
(Siehe `/luma/3.0-4.5` Ordner auf der Speicherkarte zum verschieben. Wurde          
dann die Konsole geupdated, nicht vergessen die beiden Dateien zu löschen!)          

Wer kein Backup hat von der Firmware bevor auf 2.1 gedowngraded wurde                    
oder die Firmware war kleiner als 9.X, kann ein CTR Transfer passend für                      
seine Konsole auf 9.2 machen <[CTR Transfer auf 9.2](https://github.com/LioMajor/Guide-v2/wiki/CTR-Transfer-auf-9.2)>          

Sollte SafeA9LHInstaller nicht funktionieren,           
geht es hier weiter: [A9LH Installations Troubleshoot](https://github.com/LioMajor/Guide-v2/wiki/Troubleshoot-f%C3%BCr-A9LH-Installation)     

### Es ist normal das auf 2.1 mit A9LH:

1. Die Konsole nicht in die 2/3DS Software bootet           
2. Ohne Speicherkarte die Konsole sich abschaltet        
3. Ohne [notwendige Dateien](https://github.com/LioMajor/Guide-v2/wiki/PWR---LED-GEHT-AUS---KONSOLE-SCHALTET-AB) die Konsole sich abschaltet                        

Im Abschluss wird die Konsole ge-updated mit man diese mit A9LH + CFW booten kann!

Es ist besonders wichtig das die Daten die erstellt wurden gesichert werden,    
dies betrifft den `files9` Ordner und die `otp.bin` im `a9lh` Ordner auf der    
Speicherkarte!!!    

**Sichert JETZT die Daten an einen sicheren Ort!**

Weiter geht es mit: [Part 3 - Update & Abschluss](https://github.com/LioMajor/Guide-v2/wiki/Part-3-%28Update&Abschluss%29)     