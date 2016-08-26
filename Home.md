-----------------------------------------------------------------------    

**DERZEIT KANN DURCH DECRYPT9 KEIN `EMU` NAND MIT LUMA3DS FUNKTIONIEREN,    
SOWIE DECRYPT9 EINE LÖSUNG ZUM BACKUP VOM NCSD BEKOMMT, KANN DER EMU    
NAND WIEDER VON LUMA3DS GESTARTET WERDEN. EIN RED NAND IST DAVON NICHT    
BETROFFEN, IST ABER NICHT GATEWAY TAUGLICH.**    
    
**TEMPORÄR BITTE EIN BACKUP VOR ERSTELLEN VON A9LH MACHEN UND DANN ALS    
EMU NAND EINSPIELEN, NACH DEM DIE SPEICHERKARTE MIT EMUNAND9 FORMATIERT    
WURDE!**

-----------------------------------------------------------------------    

###Tutorial zum extrahieren der [OTP.BIN](URL="https://3dbrew.org/wiki/OTP_Registers) zur Verwendung mit A9LH

**Nur für EUR**

emuNAND kann auf 11.0 geupdated werden!

**Einleitung:**

**Hier eine kurze Zusammenfassung was gemacht wird:**    
* Die Speicherkarte formatiert    
* Die Speicherkarte wird mit einer CFW und anderen Daten bespielt     
* Der Nand wird gesichert    
* Ein vorgefertigter CTRNAND (Transfer) mit FW 2.1 wird eingespielt
* Wir sichern die notwendige OTP binaries und stellen die Konsole wieder her    
* A9LH wird installiert    
* Das System wird wieder auf Firmware 9.2 zurück gespielt
* Die Speicherkarte wird gesichert
* Es wird ein emuNAND erstellt und upgedated

Der Zeitaufwand liegt bei ca. 1-2 Stunden.

**Was bringt eine A9LH basierende CFW?**    
* Nach einschalten ist sign abgeschaltet (100% Laderate ohne Fehlboot)    
* Alle CIA's funktionieren ohne starten von Gateway oder laden von zusätzlicher CFW    
(.3ds/z kann nur verwendet werden mit Flashkarte oder Ihr wandelt es um zu einer .cia)    
* Der Kartenslot ist nicht durch Gateway's Software blockiert (mounten)
* Kein 3D / Headtracking Fehler wie bei Gateway    
* MSET kann auf 9.2 bleiben (Gateway kann mit einer .bin gestartet werden)    
* Decrypt9 / emuNAND9 und diverse andere Tools beim einschalten (a9lh basierend)
* NTR kann direkt nachgeladen werden (bis FIRM 11.0)    
* FIRM0/1 Schutz durch Luma3DS    
* UVM.    

_Ohne eingelegte Speicherkarte und bootctr9.bin in a9lh/bootmanager_    
_startet die Konsole in den sysNAND mit sign abgeschaltet!!!_

**Risiken:**    
> Sowie mit dem _sysNAND_ gearbeitet wird besteht die Chance zu bricken    
> und kann im Worst Case einen _HardwareMod_ benötigen um die Konsole    
> wiederherzustellen. Auch wenn die Chance dabei sehr gering ist, sollte man   
> sich dessen bewusst sein.   

**Ausschluss:**
> Der Ersteller von diesem Tutorial ist in keiner Weise für irgendwelche    
> Schäden verantwortlich. Die Verwendung erfolgt auf eigenes Risiko!    