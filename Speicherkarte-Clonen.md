**Ich habe eine neue Speicherkarte und will die alte übernehmen:**    

Wer keinen emuNAND besitzt, kann seine Speicherkarte nach               
formatieren 1:1 kopieren. Siehe [Speicherkarte formatieren](https://github.com/LioMajor/Guide-v2/wiki/Speicherkarte-formatieren).

1. Sichern des aktuellen emuNANDs: Startet `emuNAND9`                 
2. `emuNAND Manager Options > Backup emuNAND to File > Namen wählen > Starten`                     
3. Drückt `SELECT` zum auswerfen der Speicherkarte                  
4. Kopiert alle Dateien am PC in einen Ordner der Wahl           
5. Legt die neue Speicherkarte in die Konsole                       
6. Geht zurück in das Hauptmenü in emuNAND9           
7. Führt das `Complete EmuNAND Setup` aus mit die Partition erstellt wird            
(Die neue Speicherkarte hat dann eine sysNAND Kopie als emuNAND!)               
8. Drückt `SELECT` zum auswerfen der Speicherkarte                  
9. Kopiert am PC alle Dateien wieder zurück auf die neue Speicherkarte                     
10. Legt die neue Speicherkarte wieder in die Konsole ein                
11. Geht zurück in das Hauptmenü in emuNAND9        
12. `emuNAND Manager Options > Restore file to emuNAND > Namen wählen > Starten`                     

Ist der 'emuNAND' wiederhergestellt, ist die neue Speicherkarte    
einsatzbereit. Das Backup kann gesichert oder gelöscht werden.
  
Die ***alte*** Speicherkarte hat noch den 'emuNAND',    
mit 'HP USB SD FORMAT TOOL' lässt sich dieser    
entfernen!   

**WICHTIG wenn man sys und emuNAND trennen will!**

Beim System formatieren des 3DS wird die ID die in den Ordnernamen steckt neu ausgewürfelt.    
Also das ->`Nintendo 3DS\ Ordner mit langer Zeichenkette \ Ordner mit langer Zeichenkette`<-    

Sind _sys_ und _emuNAND_ getrennt, hat man sogar 2 Unterordner mit verschiedenen ID's   
im _Nintendo 3DS_ Ordner.   

**Je nachdem ob _sys_ oder _emuNAND_ formatiert wird, verliert man dessen sämmtliche**    
**Installationen und Zugriff auf Spielstände!!!**

> Ist das formatieren notwendig, sollte man die Spielstände exportieren über ein Savegame    
> Tool wie z.B. JK Savegame Manager oder SaveDataFiler und auslagern auf den PC.

Die Spiele selber lassen sich neu installieren, aber die    
Saves wären sonst verloren ohne vernünftiges Backup!!!

Das Backup/wiederherstellen der SD Karte ist nur erfolgreich wenn         

A) System nicht formatiert wird oder           
B) der jeweilige NAND wieder eingesetzt wird.