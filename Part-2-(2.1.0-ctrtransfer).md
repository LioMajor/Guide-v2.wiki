**ACHTUNG!!!** Es ist wichtig das bevor hier weiter gemacht    
wird eine Internetverbindung möglich und eingeschaltet ist.    

1. Führt `HBL` aus und startet `Decrypt9`    
   (Sollte D9 einen Blackscreen anzeigen, wartet ca. 30 Sekunden, sollte dann     
   D9 nicht geladen haben, startet die Konsole neu und probiert es erneut.)     
2. Geht zu `SysNAND Options`, dann `SysNAND Backup/Restore`, dann `Nand Backup`    
   und erstellt eine Sicherheitskopie von eurem NAND als `NAND.BIN` (siehe 1')    
3. Ist das Backup fertig, geht mit `B` zurück und wählt `CTRNAND Transfer`    
   und dann `Auto CTRNAND Transfer` aus    
3. `2.1.0-4E_ctrtransfer_o3ds.bin` ist vorausgewählt, drückt `A` zur Auswahl    
4. `NANDmin.bin` muss nicht erstellt werden, dies kann übergangen werden.    
5. Wartet bis der ctrtransfer 2.1.0 eingespielt wurde    
   (Das kan einiges an Zeit dauern - SHA Prüfung und diverse Fixes!)    
6. Wenn er fertig ist, entfernt die Speicherkarte und startet die Konsole neu    
   (Die Speicherkarte kann eingesteckt werden nach dem booten.)    

1' Derzeit besteht anscheinend ein Bug, in meinem Test beim new3DS war es nicht möglich    
   mit emuNAND9 einen funktionierenden emuNAND zu erstellen der von Luma3DS geladen wird!     
   Änderung folgt sowie das Problem genau lokalisiert wurde!    

Weiter geht es mit: [Part 3 - arm9loaderhax](https://github.com/liomajor/Guide-v2/wiki/Part-3-%28arm9loaderhax%29)    