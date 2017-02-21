***Wie kann ich mein Original sichern für eine spätere Installation?***

Wer seine gekaufte download Software für eine spätere Installation                  
sichern möchte, kann daraus einen CIA Installer erstellen (für z.B. FBI).           

1. Startet `Decrypt9`                   
2. `Content Decrypter Options > CIA Builder Options... > CIA Builder xxxNAND...`               
   (Wurde in den `sys`NAND installiert oder in den `emu`NAND - jeweiligen verwenden)              
3. Die `ID0` wird erkannt und mit den Cursortasten lässt sich jetzt anhand der `TitleID` browsen.                    
   Die Spiele wären in `/Title` > rechts drücken > `00040000` > rechts drücken, dann die                      
   jeweilige `TitleID LOW`. z.B. `0018f200` für `Dragon Quest VIII`, siehe `http://3dsdb.com/`                     
4. Mit `A` startet dann die Umwandlung in eine entschlüsselte (ohne Seed) `CIA Datei`                   
   (Startet man bereits ab 00040000, werden alle Spiele in eine CIA umgewandelt)                
   Der Vorgang dauert je nach Spiel lange, 3GB ca. 45 Minuten. Haltet also genug Akkuleistung              
   und benötigten Speicherplatz bereit mit das umwandeln durchgeführt werden kann.                     
5. Ist das umwandeln fertig, hat man eine neue CIA Datei im `/files9` Ordner die man später                      
   wieder installieren kann (Updates oder DLC können je nach Auswahl auch konvertiert werden).                
