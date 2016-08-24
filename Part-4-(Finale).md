Es ist besonders wichtig das die Daten die erstellt wurden gesichert werden,    
dies betrifft den `files9` Ordner und die `otp.bin` im `a9lh` Ordner auf der    
Speicherkarte!!!    

**Sichert JETZT die Daten an einen sicheren Ort!**

Wer keinen emuNAND verwenden will, kann A. überspringen und    
bei C. zum aufräumen der unbenötigten Daten weiter machen:    
    
**A.** emuNAND einsetzen in die Speicherkarte:

1. Startet die Konsole mit gedrückter `SELECT` Taste    
2. Wählt emuNAND9 aus der Liste aus und startet es mit `A`  
3. Setzt einen NAND ein in die Speicherkarte über `Complete 1'NAND Setup`    

   1'**WER GATEWAY EINSETZEN WILL, SETZT EINEN EMU NAND EIN!   
   ALLE ANDEREN VERWENDEN HIER EINEN RED NAND!**

   (Kommt eine Fehlermeldung, kann die ignoriert und weiter gemacht werden!)      

   **Ist das fertig, ist die Speicherkarte leer!!!**    
4. Schaltet die Konsole aus und kopiert die Dateien   
   vom PC zurück auf die Speicherkarte    

**B.** Emu/RedNAND aktualisieren auf die derzeit aktuelle Version    

1. Schaltet die Konsole ein    
2. Luma3DS startet beim ersten start in sein Config Menu    
3. Macht bei folgenden Punkten Haken rein:    
   (X) Show current NAND in System Settings    
   (X) Show GBA boot screen in patched AGB_FIRM    
   (X) Display splash screen before payloads    
   New 3DS CPU Clock+L2(X)    
4. Drückt die `START` Taste zum speichern und starten     
5. Nach dem der emu/red NAND gestartet hat, updated diesen    
   durch die Systemeinstellungen auf die neueste Version    
      
**C.** Aufräumen der unbenötigten Daten

Folgendes wird auf der Speicherkarte nicht mehr benötigt:    

arm9.bin / arm11.bin / Decrypt9WIP.dat / Install.bin / SafeA9LH21.bin / firm0.bin    
firm1.bin / payload_stage1.bin / payload_stage2.bin / secret_sector.bin / boot.3dsx    
3ds Ordner   
    
Seine `OTP.BIN` und der Inhalt von `files9` ausser `aeskeydb.bin` kann ebenfalls runter   
genommen werden von der Speicherkarte **WENN** man sich diese schon gesichert hat!!!     

Es bleiben somit nur noch 4 Ordner und die Launcher.DAT auf der Speicherkarte.    

**D.** FBI in die Health & Safety (Sicherheitsinformationen - Dreieck) installieren    

1. Startet die Konsole mit gedrückter `START` Taste    
2. Geht auf `SysNAND Options` > `Miscellaneous` > `Health&Safety Dump`    
3. Speichert die `hs.app` durch drücken der `A` Taste   
4. Drückt `B` und dann `SELECT` zum unmounten der Speicherkarte   
5. Kopiert die `hs.app` aus dem `files9` Ordner auf den PC    
   nach `Tools\Universal-Inject-Generator\input`    
6. Führt die `go.bat` aus und kopiert die erstellte    
   `FBI_inject_with_banner.app` in den `files9` Ordner    
   auf der Speicherkarte    
7. Legt die Speicherkarte wieder in die Konsole und drückt `B`    
8. Injected mit `Health&Safety Inject` die `FBI_inject_with_banner.app`   
   in den SysNAND. (Hoch / Runter zur Auswahl der Datei)
9. Wer einen emuNAND hat, injected die Datei ebenfalls da rein    
   (`B > B > B > SysNAND Options > Miscellaneous > Health&Safety Injekt`)    

Es wird bei A9LH immer als erstes **bootctr9.bin**    
geladen. Die `bootctr9.ini` gehört zu `bootctr9.ini`    
und `ctr.cfg` zu `CTR BootManager`.    

A9LH hat eine 100% Bootrate! Jetzt könnt Ihr CIA Spiele installieren und spielen.    

**Vordefinierte Tastenbelegung (halten beim einschalten):**
```
Einschalten = Luma3DS (emuNAND)
L           = Luma3DS (sysNAND)
Start       = Decrypt9
Select      = CTR BootManager
Y           = Gateway Menu/GW starten
X           = Hourglass 9
````
Luma3DS Config öffnen = Mit `SELECT` in den CTR BootManager starten,    
`SELECT` drücken und halten, mit `A` starten zum einstellen der Config.    
(Alternativ Config Datei im Ordner `Luma` löschen.)    

Tauscht man per Config das er immer in den sysNAND starten    
soll, dreht sich die Funktion zum für Einschalten und L.    

Alle Erklärungen und Features zu `Luma3DS` gibt es hier: [Luma3DS](http://gbatemp.net/threads/411110/)
