### GitHub aktuelle Releases:          
1. [Decrypt9Wip](https://github.com/d0k3/Decrypt9WIP/releases)               
2. [Hourglass9](https://github.com/d0k3/Hourglass9/releases)               
3. [emuNAND9](https://github.com/d0k3/EmuNAND9/releases)                 
4. [GodMode9](https://github.com/d0k3/GodMode9/releases)                
5. [FBI](https://github.com/Steveice10/FBI/releases)            

### DECRYPT9WIP:
```no-highlight
XORpad Generator Options      - Erstellen von XORpads zum entschlüsseln
 - NCCH Padgen                - XORpads für Spiele erstellen
 - SD Padgen                  - XORpads für den Speicherkarten Inhalt erstellen
 - CTRNAND Padgen             - XORpad für die FAT16 die im NAND liegt erstellen
 - TWLNAND Padgen             - XORpad für TWL (DSi) das im NAND liegt erstellen
 - FIRM0FIRM1 Padgen          - XORpad für die FIRM die im NAND liegt erstellen
```
```no-highlight
Titlekey Decrypt Options
 - Titlekey Decrypt           - Tickets entschlüsseln (z.B. für FunkyCIA2)
```
```no-highlight
SysNAND Options
 - SysNAND Backup/Restore     - Den NAND sichern oder wiederherstellen
 - CTRNAND Transfer           - Den CTR Teil vom NAND einspielen/sichern
   - Auto CTRNAND Transfer    - Zum installieren von Firmware 2.1 für A9LH
   - Forced CTRNAND Transfer  - Erzwungener CTR Transfer
   - Dump transferable CTR... - Aus dem NAND seinen CTR exportieren
   - Autofix CTRNAND          - CTRNAND fixen
 - Partition Dump             - Eine Partition aus dem NAND dumpen
 - Partition inject           - Eine Partition in den NAND injezieren
 - File Dump                  - Dateien aus dem NAND dumpen
 - File inject                - Dateien in den NAND injezieren
 - Save Dump                  - Dumpen von seed/nag/nnid/friend/config save
 - Save Inject                - Injecten von seed/nag/nnid/friend/config save
 - Miscellaneous
   - Health&Safety Dump       - Die Applikation der Sicherheitshinweise dumpen
   - Health&Safety inject     - Die Applikation der Sicherheitshinweise injezieren
   - Update SeedDB            - Crypt Schlüssel dumpen (für cryptofixen)
```
```no-highlight
EmuNAND Options               - Selbe Funktion wie beim SysNAND für den emuNAND
                                der sich in der Speicherkarte befindet.
```
```no-highlight
Content Decryptor Options     - Entschlüsselung für Spieldaten
 - NCCH/NCSD Decryptor        - Spieldatei entschlüsseln (.3ds)
 - NCCH/NCSD Encryptor        - Spieldatei verschlüsseln (.3ds)
 - CIA Decryptor              - CIA Spieldatei entschlüsseln
 - BOSS Decryptor             - Spotpass Daten entschlüsseln
 - BOSS Encryptor             - Spotpass Daten verschlüsseln
 - SD Decryptor/Encryptor     - Speicherkarte ent/verschlüsseln
 - SD Decryptor SysNAND       - Speicherkarte anhand SysNAND entschlüsseln
 - SD Decryptor EmuNAND       - Speicherkarte anhand EmuNAND entschlüsseln
```
```no-highlight
Gamecart Dumper Options
 - Dump Cart (FULL)           - Das Spiel wird komplett gedumpt
 - Dump Cart (TRIM)           - Das Spiel wird ohne überflüssiges Update und
                                00 Bytes gedumpt (schlecht für Card 2 Games)
 - Dump & Decrypt Cart (FULL) - Wie Dump Cart (FULL) nur entschlüsselt
 - Dump & Decrypt Cart (TRIM) - Wie Dump Cart (TRIM) nur entschlüsselt
 - Dump Cart to CIA           - Aus einer Spielekarte eine CIA erstellen
 - Dump Private Header        - Der Private Header wird gedumpt
```
### EMUNAND9:
```no-highlight
Complete EmuNAND Setup        - Ersteinrichtung falls noch keine Partition
                                für den EmuNAND (Gateway nutzt diesen) in
                                der Speicherkarte besteht. Es wird dabei
                                Die Partition erstellt und der SysNAND dazu
                                geclont in die Speicherkarte.
```
```no-highlight
Complete RedNAND Setup        - Das selbe wie beim EmuNAND, nur das die
                                Partiton anders positioniert ist und nicht
                                für Gateway genutzt werden kann.
```
```no-highlight
SD Format Options...
 - Format SD...               - Formatierung der Speicherkarte
 - Format SD & setup starter  - Formatierung der Speicherkarte und
                                anschliessend die ersteinrichtung
```
```no-highlight
EmuNAND Manager Options...    - Eine Partition muss bereits vorhanden sein dafür
 - Clone SysNAND to EmuNAND   - Den SysNAND in den EmuNAND clonen
 - Clone SysNAND to RedNAND   - Den SysNAND in den RedNAND clonen
 - Restore File to EmuNAND    - Eine Sicherungsdatei in den EmuNAND einsetzen
 - Restore File to RedNAND    - Eine Sicherungsdatei in den RedNAND einsetzen
 - Backup SysNAND to file     - Den SysNAND in eine Datei sichern
 - Backup EmuNAND to file     - Den Emu/RedNAND in eine Datei sichern
 - Convert EmuNAND -> RedNAND - Aus den EmuNAND ein RedNAND machen
 - Convert RedNAND -> EmuNAND - Aus den RedNAND ein EmuNAND machen
```
### OTPHelper:
```no-highlight
One Click Setup               - Eine Komplettlösung zum unbrick/validieren/einsetzen als SysNAND
Unbrick FW 2.1 EmuNAND        - Den downgegradeten EmuNAND für new3DS umrechnen auf old3DS Verschlüsselung
otp.bin > otp0x108.bin        - Eine bestehende OTP.BIN duplizieren mit fehlenden Daten für OTP0x108.BIN
NAND Validation Options       - Den NAND überprüfen (bevor man diesen als SysNAND verwendet!)
NAND Backup & Restore         - NAND sichern oder wiederherstellen (Sys/EmuNAND)
CTRNAND Dump & Inject         - FAT16 dumpen oder injezieren in den NAND (Sys/EmuNAND)
FIRM Dump & Inject...         - FIRM dumpen oder injezieren in den NAND (Sys/EmuNAND)
NAND XORpads...               - XORpads erstellen für FAT16 / FAT16 mit old3DS crypt / TWL / FIRM
```
Nur in der ARM (ARM11 / 9 .BIN) Version gibt es die Dump Funktion für OTP&OTP0x108.BIN!

### GodMode9:    

![GODMODE9](http://abload.de/img/snap0008gjjs.jpg)    
Das ist ein einfacher Dateibrowser der erlaubt direkt    
auf die Speicherkarte und existierende NAND Inhalte    
zuzugreifen.    
```no-highlight
SDCARD  ist der Inhalt der Speicherkarte
CTRNAND ist der jeweilige FAT16 Bereich
TWLN/P  ist der jeweilige DSi Bereich
VIRTUAL ist der jeweilige NAND Bereich aus dem sich Daten dumpen/injekten lassen
IMGNAND ist eine gemountete NAND Datei die von der selben Konsole stammt
```
Ausser dem virtuellen Bereich können Dateien kopiert oder gelöscht werden.    
Als Sicherheitsfunktion müssen Sys oder EmuNAND erst dafür entsperrt werden.    

Die Tools sind in der Entwicklung von d0k3 und können jederzeit verändert werden. Dies soll    
euch lediglich einen Überblick der Grundfunktionen bringen und das verwenden erleichtern.    

