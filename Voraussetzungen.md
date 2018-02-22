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

#### Firewall
Auf den zu startenden Rechnern, muss die Firewall so konfiguriert sein, dass der Rechner über UDP Port 9 eingehend erreichbar ist (Inbound Rule).

### Die Router
Bei manchen Netzwerkkonstellationen kann es vorkommen, dass das Script trotz korrekter Einrichtung der PCs nicht funktioniert. In diesen Fällen könnte es sein, dass auf den Netzwerkroutern WakeOnLan (WoL) nicht erlaubt und daher im Netzwerk das "magic packet" nicht weitergeleitet wird. Ist dies der Fall, bitte in den Einstellungen des Routers / Switches sicherstellen, dass WoL in den betroffenen Netzwerksegmenten unterstützt wird.
