# Was macht "wakeup-sim-network"?
Es fährt alle für die Flugsimulation benötigten Rechner deines Netzwerks beim Start des Simulators automatisch hoch und nimmt dir das manuelle Einschalten der Rechner ab.

## Hintergrund
Jeder der seinen Simulator mit mehreren vernetzten Rechnern betreibt (WideFS, abgesetzte Instrumente etc.) kennt die Problemstellung, dass vor einem Flug erst mal die ganze Hardware hoch gefahren werden muss.
Um auf das manuelle Starten der vernetzten und oft verdeckt eingebauten Rechner verzichten zu können, habe ich hier einige Scripte und einen kleinen Installer bereitgestellt.

## Voraussetzungen

### Die Rechner
#### Betriebssystem
Notwendig damit das automatische Starten über das Netzwerk funktioniert, ist die Unterstützung des Ruhezustands (Seit Windows Vista auch "Energie Sparen") der zu startenden Rechner. 
Siehe https://de.wikipedia.org/wiki/Ruhezustand
#### BIOS
Kann dies im Betriebssystem nicht aktiviert werden, bitte im BIOS des Rechners sicherstellen, dass auch dort der Ruhezustand (S3 / S4) aktiviert ist.
#### Netzwerkkarte
In seltenen Fällen ist in den Einstellungen der Netzwerkkarte WoL deaktiviert. Auch hier muss dies aktiviert sein.
Siehe z. B. https://www.cnetsys.com/how-to-enable-wake-on-lan-wol-windows-7/

### Die Router
Bei manchen Netzwerkkonstellationen kann es vorkommen, dass das Script trotz korrekter Einrichtung der PCs nicht funktioniert. In diesen Fällen könnte es sein, dass auf den Netzwerkroutern WakeOnLan (WoL) nicht erlaubt und daher im Netzwerk das "magic packet" nicht weitergeleitet wird. Ist dies der Fall, bitte in den Einstellungen des Routers / Switches sicherstellen, dass WoL in den betroffenen Netzwerksegmenten unterstützt wird.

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

<img src="https://joeherwig.github.io/EDST-Flightsim-Scenery_Hahnweide-Kirchheim-unter-Teck/images/JOE-Simtech-Logo.svg" width="100px">
