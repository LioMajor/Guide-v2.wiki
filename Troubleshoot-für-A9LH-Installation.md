**SafeA9LHInstaller startet auf FW 2.1 nicht / Konsole schaltet sich ab**          

***Nennt den `Nintendo3DS` Ordner um, z.B. nach n3DS***

### Fehlerquellen / Blackscreen unter 2.1                  

Meist liegt es daran das die Dateien nicht da liegen wo sie hingehören,             
falsch (um)benannt wurden, ein Fehler in der URL ist oder die Speicherkarte            
nicht geeignet ist!                

Alles zu überprüfen und ggf. den Cache des Browsers leeren                  
oder eine andere Speicherkarte zu nutzen kann abhelfen.                     

### SafeA9LHInstaller aktuellere Version benutzen

1. Ladet euch die aktuellste [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases) Version herunter                    
2. Entpackt die Datei und benennt `arm9loaderhax.bin` um in `ina9.bin`     
3. Tauscht die derzeitige `ina9.bin` mit der neuen aus auf der Speicherkarte                   
4. Versucht erneut A9LH zu aktivieren über                   
   `http://dukesrg.github.io/2xrsa.html?install.bin`

### Alternative OTPHelper

1. Ladet die aktuelle Version von [OTPHelper](https://github.com/d0k3/OTPHelper/releases) herunter          
2. Entpackt die Datei und kopiert `arm11.bin` und `arm9.bin` auf die Speicherkarte            
3. Startet OTPHelper über `http://dukesrg.github.io/2xrsa.html?arm11.bin`           
4. Dumpt die `OTP.BIN (0x100)` über OTPHelper und legt diese in den `A9LH` Ordner             
5. Kopiert aus dem `TOOLS\9.2E CTR-Transfer` Ordner die passende                   
   `9.2.0-20E_ctrtransfer` (.bin und .sha) nach `files9` auf der Speicherkarte                
   (n3ds = new3DS | o3ds = 2DS / old3DS | E = Europe)                      
6. Löscht `files9\2.1.0-4E_ctrtransfer_o3ds` (.bin und .sha) auf der Speicherkarte                
7. Sichert euch eure `files9` `NANDmin.bin` auf den PC!              
8. Kopiert aus `A9LH\Decrypt9WIP` `Decrypt9WIP.bin` in das Hauptverzeichnis                       
9. Nennt `Decrypt9WIP.bin` um nach `arm9.bin`              
10. Startet Decrypt9 über `http://dukesrg.github.io/2xrsa.html?arm11.bin`           
    ***Hinweis!*** Wessen NANDmin.bin ein Backup von FW 9.2 ist,                  
    kann den CTR Transfer überspringen und dieses wiederherstellen!                      
    Siehe Punkt 16 & 17.
11. Macht einen CTR Transfer nach Firmware 9.2 über:              
   `sysNAND Options > CTRNAND Transfer > Auto CTRNAND Transfer`              
   Erstellt dabei ***keine neue NANDmin.bin*** als Backup!!!            
12. Wenn die Konsole auf Firmware 9.2 ist, startet `HBL`             
13. Startet `SafeA9LHInstaller`            
14. Installiert mit `START` A9LH            
    **Hinweis:**              
    Ein CTR Transfer kennt keine bisherigen Käufe oder Spieldaten,          
    wenn diese bereits bestanden haben vor dem Start vom Tutorial,             
    muss vor dem verwenden das NAND Backup mit (keep A9LH)                 
    zurück gespielt werden!                    
    ---OPTIONAL FALLS KÄUFE ODER INSTALLATIONEN SCHON GEMACHT WURDEN---                   
15. Startet die Konsole mit gedrückter `START` Taste für Decrypt9               
16. Geht auf `sysNAND Options > sysNAND Backup/Restore > NAND Restore (keep A9LH)`          
17. Stellt eure ursprüngliche Firmware mit der `NANDmin.bin` wieder her           
18. Stellt euren `Nintendo3DS` Ordner mit den Käufen wieder her          

Sowie A9LH aktiviert wurde, könnt Ihr weiter im Tutorial machen!                   

