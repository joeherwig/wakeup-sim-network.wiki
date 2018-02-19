# Was macht "wakeup-sim-network"?
Es fährt alle für die Flugsimulation benötigten Rechner deines Netzwerks beim Start des Simulators automatisch hoch und nimmt dir das manuelle Einschalten der Rechner ab.

## Hintergrund
Jeder der seinen Simulator mit mehreren vernetzten Rechnern betreibt (WideFS, abgesetzte Instrumente etc.) kennt die Problemstellung, dass vor einem Flug erst mal die ganze Hardware hoch gefahren werden muss.
Um auf das manuelle Starten der vernetzten und oft verdeckt eingebauten Rechner verzichten zu können, habe ich hier einige Scripte und einen kleinen Installer bereitgestellt.

## Voraussetzungen
Damit Wake On Lan (WoL) über das Startup Script funktioniert, muss auf den Rechnern der Ruhezustand aktiv und im Netzwerk der Transport der WoL magic packets möglich sein.
Details siehe [[detailierte Voraussetzungen|Voraussetzungen]]

## Installation
Die Installation erfolgt nach Download und start des Installers von ...

### Simulator nicht gefunden
Der Installer versucht die exe.xml des Simulators selbstständig zu finden und den benötigten Eintrag zu hinterlegen.
Ist die exe.xml noch nicht vorhanden, aber der passende Simulator scheint installiert, so wird die exe.xml einfach angelegt.
Konnte aber der benötigte Pfad keines unterstützen Simulators gefunden werden, kann es notwendig sein, den Eintrag selbst vorzunehmen.
Bitte füge dazu selbst den Block 
```
	<Launch.Addon>
		<Name>Startup networked computers via WakeOnLan</Name>
		<Disabled>false</Disabled>
		<Path>C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe</Path>
                <CommandLine>C:\wakeup-sim-network-master\wakeup-machines.ps1 C:\wakeup-sim-network-master\machines.csv</CommandLine>
	</Launch.Addon>
```

in deine exe.xml ein und stelle sicher, dass der Pfad im Tag `<CommandLine>` auf dein Installationverzeichnis aus dem Installationsprozess verweist.
