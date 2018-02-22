## Deinstalliert
wird `wakeup-sim-network` wie üblich über die Windows Funktion "Programme hinzufügen oder entfernen".
Alternativ steht im Installationsordner die Datei `Uninstall.exe` zur Verfügung.

### exe.xml
Der Eintrag in der Datei exe.xml - wird vom Setup bei der Deinstallation nicht automatisiert entfernt. Um sicherzugehen, dass dir die exe.xml auch im Fehlerfall nicht zerschossen wird, müsstest Du - falls Du das Script nicht mehr nutzen möchtest - bitte den Eintrag manuell löschen oder im Tag den Wert von `<Disabled>False</Disabled>` auf `<Disabled>True</Disabled>` ändern.
