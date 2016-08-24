**Ich habe eine neue Speicherkarte und will die alte übernehmen:**    

1. Formatiert die neue Speicherkarte in das FAT32 Format mit z.B. 'HP USB SD FORMAT TOOL'    
    Ist die Speicherkarte grösser als 32 GB muss nachträglich mit 'FAT32 Formatieren' mit    
    Clustersize 32KB angepasst werden. (Alternativ kann mit emuNAND9 dies gemacht werdewn)
1. Sichern der alten Speicherkarte: Startet 'Decrypt9'
1. emuNAND Options > emuNAND Backup/Restore > NAND Backup
1. Kopiert alle Dateien in einen Ordner der Wahl am PC
1. Legt die neue Speicherkarte in die Konsole
1. Startet mit 'SELECT' den Boot Manager und ruft 'emuNAND9' auf
1. Führt das 'Complete EmuNAND Setup' aus mit die Partition erstellt wird    
(Die Speicherkarte ist nach dem Vorgang leer!)
1. Kopiert am PC alle Dateien wieder zurück auf die neue Speicherkarte
1. Legt die neue Speicherkarte in die Konsole
1. Startet mit 'SELECT' den Boot Manager und ruft 'Decrypt9' auf
1. EmuNAND Options > EmuNAND Backup/Restore > NAND Restore
1. Gebt die notwendige Tastenkombination ein und wählt mit hoch/runter    
    euer vorhin erstelltes Backup aus zum wiederherstellen

    Ist der 'emuNAND' wiederhergestellt, ist die neue Speicherkarte    
    einsatzbereit. Das Backup kann gesichert oder gelöscht werden.
    
    Die alte Speicherkarte hat noch den 'emuNAND',    
    mit 'HP USB SD FORMAT TOOL' lässt dieser sich    
    entfernen!   

**WICHTIG!:**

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

**Das Backup/wiederherstellen der SD Karte ist nur erfolgreich wenn das**    
**System nicht formatiert oder der jeweilige NAND wieder eingesetzt wird!!!**