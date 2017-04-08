Nach dem A9LH aktiviert wurde, ist die Software für Homebrew Launcher          
obsolet. Die Tools haben alle entweder eine A9LH oder CIA Umsetzung!!!            

Nicht jede Software startet mehr über HBL bei A9LH, als            
Alternative [SalfFW](https://github.com/RShadowhand/SaltFW/releases) suchen+starten bevor HBL genutzt wird. 

### Was noch gemacht werden muss:           

  1. Die Speicherkarte aufräumen (nicht benötigtes löschen)              
  2. Um den Abschluss zu machen, müsst Ihr euch entscheiden ob ein emuNAND             
     eingesetzt werden soll oder nicht. Wer eine Gateway Karte nutzt, muss einen             
     emuNAND erstellen! Wer keinen emuNAND will, kann Punkt B überspringen.           
  3. Die Konsole updaten            
  4. FBI einsetzen in Health&Safety mit Spiele installiert werden können etc.             
  5. Die Konsole bootbar machen ohne Speicherkarte         

### A.) Aufräumen der unbenötigten Daten:

**Wichtig**, es müssen auf den PC der Inhalt von `files9` und               
die `otp.bin` aus dem `A9LH` Ordner gesichert werden. Diese                  
Dateien dürft Ihr niemals verlieren!!!                 

Wer die Tools aus dem `CIA Ordner` nicht benötigt, kann diesen entfernen.

Alles ausser folgendes löschen auf der Spielkonsole:
  * a9lh Ordner
  * files9 Ordner
  * luma Ordner
  * Launcher.dat (Wer keine Gateway nutzt, kann diese löschen)             
  * ctrtransfer Ordner (Nur löschen wenn ein Backup gemacht wurde!)          

Aus dem a9lh Ordner kann entfernt werden:
  * firm0.bin
  * firm0_100.bin
  * firm1.bin
  * payload_stage1.bin
  * payload_stage1.bin.sha
  * payload_stage2.bin
  * payload_stage2.bin.sha
  * secret_sector.bin
  * OTP.BIN (nur wenn ein Backup besteht!)

Wer Gateway nicht nutzt, kann den `GW Ordner` löschen.     

### B.) emuNAND erstellen (z.B. für Gateway Nutzer):            

**Wer keinen emuNAND einsetzen will, kann diesen Punkt überspringen!**

  1. Sichert den Inhalt der Speicherkarte auf den PC          
  2. Startet die Konsole mit gedrückter `SELECT` Taste    
  3. Wählt emuNAND9 aus der Liste aus und startet es mit `A`  
  4. Setzt einen NAND ein in die Speicherkarte über `Complete 1'NAND Setup`    

     1'**WER GATEWAY EINSETZEN WILL, SETZT EINEN EMU NAND EIN!   
     ALLE ANDEREN VERWENDEN HIER EINEN RED NAND!**

     (Kommt eine Fehlermeldung, kann die ignoriert und weiter gemacht werden!)      

     **Ist das fertig, ist die Speicherkarte leer!!!**    
  5. Schaltet die Konsole aus und kopiert die Dateien   
     vom PC zurück auf die Speicherkarte    

### C.) Die Konsole updaten: (Luma3DS confen!)

Aktuell ist Gateway nur bis FW 11.2 kompatibel wenn              
die FW nicht gepatcht wird. Bei Interesse im Forum               
anfragen.               

Je nach dem ein emu oder sysNAND vewendet wird, muss                   
das Update in dem jeweiligen NAND gemacht werden zum               
aktualisieren der Konsole!              

Verwendung mit emu/redNAND:            

  1. Schaltet die Konsole ein    
  2. Luma3DS startet beim ersten mal in sein Config Menu    
  3. Macht bei folgenden Punkten Haken rein:    
     `(X) Use custom Path`            
     Optional (nicht zwingend):            
     `(X) Show NAND or user string in System Settings`           
     `New 3DS CPU Clock+L2(X)` (Nur bei einem new3DS!)    
     `Splash Before(X)`    
  4. Drückt die `START` Taste zum speichern und starten     
  5. Nach dem der emu/red NAND gestartet hat, updated diesen    
     durch die Systemeinstellungen auf die neueste Version    

Verwendung mit sysNAND: (Es wird kein emuNAND genutzt)             

  1. Macht wie bei emu/redNAND Punkt 1-3          
  2. Setzt ZUSÄTZLICH `(X) Autoboot Sysnand`
  3. Drückt die `START` Taste zum speichern und starten     
  4. Nach dem die Konsole gestartet hat, updated diese    
     durch die Systemeinstellungen auf die neueste Version              

**Hinweis:** Ein Update online über Nintendo darf nicht gemacht werden wenn              
man noch auf ***FW 2.1*** ist! Wer keine aktuellere Firmware oder Backup davon               
besitzt, kann mit `9.2.0-20E_ctrtransfer` jeweils für 2/old3DS oder new3DS                
den sysNAND auf FW 9.2 bringen genauso wie beim Downgrade erklärt.          

### D.) FBI in die Health & Safety installieren:

  1. Startet die Konsole mit gedrückter `START` Taste    
  2. Geht auf `SysNAND Options` > `Miscellaneous` > `Health&Safety Dump`    
  3. Speichert die `hs.app` durch drücken der `A` Taste   
  4. Drückt `B` und dann `SELECT` zum unmounten der Speicherkarte   
  5. Kopiert die `hs.app` aus dem `files9` Ordner auf den PC    
     nach `Tools\Universal-Inject-Generator\input`    
     (Eine aktuelle FBI.CIA kann immer von hier bezogen werden: [FBI](https://github.com/Steveice10/FBI/releases))            
  6. Führt die `go.bat` aus und kopiert die erstellte    
     `FBI_inject_with_banner.app` in den `files9` Ordner    
     auf der Speicherkarte    
  7. Legt die Speicherkarte wieder in die Konsole und drückt `B`    
  8. Injected mit `Health&Safety Inject` die `FBI_inject_with_banner.app`   
     in den SysNAND. (Hoch / Runter zur Auswahl der Datei)
  9. Wer einen emuNAND hat, injected die Datei ebenfalls da rein    
     (`B > B > B > EmuNAND Options > Miscellaneous > Health&Safety Injekt`)    

Ist das abgeschlossen, wurden die Sicherheitsinformationen (Dreieck) mit FBI getauscht.

Sichert euch die `hs.app`!!! sollte ein FBI Update bestehen, könnt Ihr              
mit der aktuellen FBI.CIA eine neue `FBI_inject_with_banner.app`                  
erzeugen.                  

Eine neue Firmware kann FBI wieder entfernen wenn das Update die                        
Sicherheitsinformationen aktualisiert. GGF. erneut installieren!               

### E.) Die Konsole bootbar machen ohne Speicherkarte           

1. Haltet `SELECT` beim einschalten gedrückt um das Bootmenü zu öffnen                 
2. Startet `GodMode9`            
3. Geht in den Pfad `SDCARD > luma` (`A` zum wechseln und `B` für zurück)               
4. Stellt den Cursor auf luma's `arm9loaderhax.bin` und drückt `Y`               
5. Geht mit `B` ganz zurück und wählt dann `SYSNAND CTRNAND` aus             
6. Drückt erneut `Y` und wählt dann `Copy path(s)` aus              
7. Bestätigt das unlocken mit `A` und gebt die verlangte Tastenfolge ein            
8. Haltet den `R` Trigger fest und drückt `START` (Konsole schaltet sich ab)            
9. Entfernt die Speicherkarte und schaltet die Konsole mit gedrückter `SELECT`                 
   wieder Taste ein (Luma's Konfigurationsmenü öffnet sich)                                 
10. Optional (nicht zwingend): Legt folgende Konfiguration fest:             
    `(X) Enable game patching`          
    `(X) Show NAND or user string in System Settings`              
    `New 3DS CPU Clock+L2(X) (Nur bei einem new3DS!)`                  
11. Speichert mit `START` die Einstellungen (Konsole bootet)                

Die Speicherkarte kann jetzt wieder eingelegt werden,              
und ab jetzt kann mit oder ohne die Konsole booten!             

## Die Installation ist somit abgeschlossen

Es wird bei A9LH immer als erstes **bootctr9.bin** geladen.         

Die `bootctr9.ini` gehört zu `BootCTR` und `ctr.cfg` zu `CTR BootManager`.                   
BootCTR entscheidet was gebootet werden soll und CTR ist das Auswahlmenü.                 

A9LH hat eine 100% Bootrate! Jetzt könnt Ihr CIA Spiele installieren und spielen.    

### Vordefinierte Tastenbelegung (halten beim einschalten):
```
Einschalten = Luma3DS (emuNAND)
L           = Luma3DS (sysNAND)
Start       = Decrypt9
Select      = CTR BootManager
Y           = Gateway Menu/GW starten
X           = Hourglass 9
````
Eine Erläuterung welche Prioritäten es gibt beim starten findet Ihr: >[hier](https://github.com/LioMajor/Guide-v2/wiki/Ausf%C3%BChrungs-Priorit%C3%A4t)<.            

Luma3DS Config öffnen = Mit `SELECT` in den CTR BootManager starten,    
`SELECT` drücken und halten, mit `A` starten zum einstellen der Config.    
(Alternativ Config Datei im Ordner `Luma` löschen.)    

Tauscht man per Config das er immer in den sysNAND starten    
soll, dreht sich die Funktion zum für Einschalten und L.    

Wird `SELECT` beim einschalten gehalten ohne eingelegte Speicherkarte            
öffnet sich das Konfigurations Menü für Luma3DS das im NAND abgelegt            
wurde. Die zum NAND Luma3DS gehörige config.bin liegt in:               
`SYSNAND CTRNAND > rw > luma`               

Alle Erklärungen und Features zu `Luma3DS` gibt es hier: [Luma3DS](http://gbatemp.net/threads/411110/)

### Für Gateway Nutzer:       

Wenn Ihr wollt das Gateway immer als erstes ladet, könnt ihr die            
Default Einstellung in der Config von BootCTR ändern/tauschen.           

Dazu `a9lh/bootmanager/bootctr9.ini` editieren                   
und `[DEFAULT]` mit `[KEY_Y]` untereinander tauschen.                       

Bevor ein Update des emuNAND's gemacht wird, sichert euch die alte Version       
falls die neue inkompatibel ist, und/oder prüft die Gateway Webseite ob eine           
neue Launcher.DAT verfügbar ist.           

