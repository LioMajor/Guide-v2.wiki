Solltet Ihr kein Backup vom NAND haben um auf die vorherige Firmware Version               
zurück zu kehren, lässt sich ein CTR Transfer auf 9.2 machen um wieder booten               
zu können.              

Sollte Ihr aus anderen Grund zurück auf Firmware 9.2 gehen wollen,               
werden zwar noch alle Dateien aus dem Nintendo3DS Ordner vorhanden              
sein, aber ohne die notwendigen Tickets wird der Inhalt nicht erkannt.            

Um die zu re-aktivieren benötigt man ticket.db, nnidsave.bin, friendsave.bin              
und seedsave.bin. Vor den Downgrade die Dateien exportieren um die nach den                  
CTR Transfer wieder zu importieren wenn mindestens 1x gebootet wurde vorher!             

### CTR Transfer auf 9.2

1. Kopiert die passende CTR Transfer Dateien für FW 9.2 in den `Files9`            
   Ordner aus dem Pack `Tools\9.2E CTR-Transfer` (entpacken). z.B.                  
   9.2.0-20`E`_ctrtransfer_`n3ds`.bin und 9.2.0-20`E`_ctrtransfer_`n3ds`.bin.sha             
   n3ds = new3DS | o3ds = 2DS / old3DS | E = Europe               
2. Startet `Decrypt9`                 
3. Geht auf `SysNAND Options > CTRNAND Transfer > Auto CTRNAND Transfer`                
4. Stellt sicher das `9.2.0-20E_ctrtransfer` angezeigt                   
   wird und bestätigt mit `A` eure Auswahl zum starten                   
5. Erstellt wenn er fragt ein Backup mit `A`               
   (Name kann mit den Cursor Tasten angepasst werden)                 
6. Wartet bis der ctrtransfer eingespielt wurde                 
(Das kann einiges an Zeit dauern - SHA Prüfung und diverse Fixes!)                  
Wenn er fertig ist, wurde die Konsole auf FW 9.2 geändert.