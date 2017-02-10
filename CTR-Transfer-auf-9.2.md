Solltet Ihr kein Backup vom NAND haben um auf die vorherige Firmware Version               
zurück zu kehren, lässt sich ein CTR Transfer auf 9.2 machen um wieder booten               
zu können.              

Ohne eigenes Backup wird nach CTR Transfer alle Daten die vorher existiert               
haben inkompatibel sein und jegliche Käufe sowie NNID neu eingerichtet werden              
müssen bzw. gedownloaded.               

###CTR Transfer auf 9.2

1. Kopiert die passende CTR Transfer Dateien für FW 9.2 in den `Files9` Ordner           
   z.B. 9.2.0-20`E`_ctrtransfer_`n3ds`.bin und 9.2.0-20`E`_ctrtransfer_`n3ds`.bin.sha             
   n3ds = new3DS | o3ds = 2DS / old3DS | E = Europe               
2. Startet `Decrypt9`                 
3. Geht auf `SysNAND Options > CTRNAND Transfer > Auto CTRNAND Transfer`                
4. Stellt sicher das `9.2.0-20E_ctrtransfer` angezeigt                   
   wird und bestätigt mit `A` eure Auswahl zum starten                   
5. Erstellt wenn er fragt ein Backup mit `A`               
   (Name kann mit den Cursor Tasten angepasst werden)                 
6. Wartet bis der ctrtransfer eingespielt wurde                 
(Das kann einiges an Zeit dauern - SHA Prüfung und diverse Fixes!)                  
Wenn er fertig ist, wurde die Konsole auf FW 9.2 geändert                  