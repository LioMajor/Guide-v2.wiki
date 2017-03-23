Ladet sofern vorhanden die neue Luma3DS Version von:    
`https://github.com/AuroraWright/Luma3DS/releases`

### Luma3DS auf der Speicherkarte aktualisieren

1. Tauscht die arm9loaderhax.bin im luma Verzeichniss mit der neuen Datei aus

### Luma3DS im NAND aktualisieren

1. Nach dem Ihr bereits auf der Speicherkarte Luma3DS geupdated habt,                  
   legt die Speicherkarte falls nicht bereits geschehen wieder ein.                
2. Haltet `SELECT` beim einschalten gedrückt um das Bootmenü zu öffnen                 
3. Startet `GodMode9`            
4. Geht in den Pfad `SDCARD > luma` (`A` zum wechseln und `B` für zurück)               
5. Stellt den Cursor auf luma's `arm9loaderhax.bin` und drückt `Y`               
6. Geht mit `B` ganz zurück und wählt dann `SYSNAND CTRNAND` aus             
7. Drückt erneut `Y` und wählt dann `Copy path(s)` aus              
8. Bestätigt das unlocken mit `A` und gebt die verlangte Tastenfolge ein            
9. Da bereits eine `arm9loaderhax.bin` vorhanden ist, bestätigt               
   das überschreiben zum aktulisieren von Luma3DS              
10. Haltet den `R` Trigger fest und drückt `START` (Konsole schaltet sich ab)            

Wer keinen Bootmanager vorschalten will kann den Ordner a9lh\bootmanager entfernen    
und dann Luma3DS als arm9loaderhax.bin in das Hauptverzeichnis legen.    
        
Ab Luma3DS Version 6.3 wird kein Pathchanger mehr benötigt, muss aber dafür      
konfiguriert werden. Startet dazu das Konfigurationsmenü von Luma3DS durch           
halten der `SELECT` Taste beim starten oder entfernt die Konfigurationsdatei im           
`/luma` Ordner. Aktiviert die Option `Use custom path` und erstellt die Datei       
`/luma/path.txt` mit der Angabe wo sich die `arm9loaderhax.bin` von Luma3DS             
sich befinden. z.B. `/luma/arm9loaderhax.bin`.
