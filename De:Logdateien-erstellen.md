Das Gerät muss hier per ADB verbunden sein und der Zugriff muss autorisiert sein.
###Tombstones
`adb pull /data/tombstones`  
Im aktuellen Verzeichnis habt ihr dann die Datein tombstone_xx, die alle zippen und hochladen.
###Logcat
`adb logcat > logcat.log`  
Im aktuellen Verzeichnis eine Datei namens logcat.log geschrieben, zippen und hochladen.
###Dmesg
`adb shell dmesg > dmesg.log`  
Im aktuellen Verzeichnis eine Datei namens dmesg.log geschrieben und hier wieder zippen und hochladen.