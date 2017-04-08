### Priorität welche Datei beim einschalten gestartet wird

Dieses ist abhängig von der Payload die in meinem Pack installiert wird!            

1. Speicherkarte:`\a9lh\bootmanager\bootctr9.bin`
2. Speicherkarte:`\arm9loaderhax.bin`
3. Speicherkarte:`\arm9loaderhax_si.bin`

D.H. wird 1 nicht gefunden, prüft er ob 2 vorhanden ist und           
dann 3. Ist keine der dreien auf der Speicherkarte oder diese           
wurde entfernt, lädt sofern integriert die arm9loaderhax.bin              
aus dem FAT16 vom NAND (Erklärung dazu gibt es: >[hier](https://github.com/liomajor/Guide-v2/wiki/Part-3-(Update&Abschluss)#e-die-konsole-bootbar-machen-ohne-speicherkarte)<)           

1 & 2 starten ohne Screen Init, 3 ist mit Screen Init             
und nicht mit Gateway kompatibel > Konsole friert ein!                

Somit bleibt man transparent und ist kompatibel selbst wenn man         
aus fremder Anleitung arm9loaderhax.bin aus dem Hauptverzeichnis               
laden muss (ohne BootManager aus dem OTP-Pack).               

**BootCTR9** startet einen BootManager der im Hintergrund läuft                   
und lediglich vordefinierte Tasten überwacht beim einschalten                    
der Konsole (siehe `\a9lh\bootmanager\bootctr9.ini`).

Es ist voreingestellt das bei `Einschalten` + `SELECT` Taste der                 
**CTR BootManager** startet mit einem Auswahlmenü der auch neben               
den vordefinierten Programmen (`ctr.cfg`) einen Dateibrowser hat.            

Sofern keine Taste gehalten wird beim einschalten, startet Luma3DS          
von der eingelegten Speicherkarte aus `\luma\arm9loaderhax.bin`.              

Die Einstellungen was wie geladen wird, lässt sich in den jeweiligen                           
Configurationsdateien der BootManager anpassen (bootctr9.ini / ctr.cfg).                    

Wenn Software dem Auswahlmenü entfernt oder hinzugeführt werden                    
soll, muss dazu die Config Datei vom CTR BootManager (ctr.cfg)              
angepasst werden.              