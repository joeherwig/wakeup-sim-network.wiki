# Was macht "wakeup-sim-network"?
Beim Ruhezustand wird der Rechner vom Nutzer in einen stromlosen Zustand versetzt, um später an gleicher Stelle weiterarbeiten zu können. Im Bereitschaftsbetrieb hingegen werden lediglich alle nicht benötigten Teile des Rechners (wie etwa die Festplatte) so weit wie möglich deaktiviert oder abgeschaltet, um die Stromaufnahmen weitestgehend zu reduzieren und gleichzeitig möglichst schnell wieder alle benötigten Teile zu aktivieren. Sowohl dieses Versetzen in den Ruhezustand als auch das Reaktivieren erfordert meist erheblich weniger Zeit als ein vollständiges Herunterfahren des Rechners (allerdings auch deutlich mehr Zeit als beim Bereitschaftsbetrieb). Zudem können Benutzereingaben nach Arbeitsunterbrechungen an genau dem Punkt fortgesetzt werden, an dem zuvor aufgehört wurde. Das Wiedereinschalten des Rechners aus dem Ruhezustand stellt jedoch keinen Neustart dar, wie er gelegentlich nach Software- oder Systemaktualisierungen erforderlich wird.

Die technische Umsetzung erfolgt bei üblichen x86-PCs über den ACPI-Zustand „S4“ („suspend to disk“). Wechselt der Rechner in diesen Zustand, wird der Inhalt des Arbeitsspeichers auf die Festplatte geschrieben, und alle Systemkomponenten werden ausgeschaltet. Beim Einschalten des Rechners wird das auf der Festplatte gespeicherte Abbild wieder in den Arbeitsspeicher (RAM) geladen. Außerdem müssen ggf. die internen Zustände von Peripheriegeräten wiederhergestellt werden.

Im Gegensatz zum Bereitschafts-("Standby-")Modus schaltet sich der Computer im Ruhezustand vollständig ab und toleriert eine totale Abtrennung vom Stromnetz, sodass zum Beispiel bei Verwendung einer Steckerleiste mit Netzschalter keine weiteren Stromkosten anfallen.

Viele Betriebssysteme wie Linux, Windows und Mac OS bieten die Möglichkeit der Aktivierung des Ruhezustandes an; üblicherweise ist die Option zunächst deaktiviert.

Bezeichnungen[Bearbeiten | Quelltext bearbeiten]
Je nach Betriebssystem und Sprachversion sind die Bezeichnungen für Ruhezustand und Standbymodus unterschiedlich. So kann „Ruhezustand“ unter Mac OS etwas anderes bedeuten als unter Windows.

technisch	OS X dt.	OS X en.	Windows dt.	Windows en.	Xubuntu dt.	KDE SC 4 dt.
suspend to RAM (S3)	Ruhezustand	Sleep	Standbymodus	Stand By	Standby	Ruhezustand
suspend to disk (S4)	Ruhezustand	Hibernate	Ruhezustand	Hibernate	Ruhezustand	Tiefschlaf
suspend to RAM and disk	Ruhezustand	Safe Sleep	Energie sparen (hybrider Standbymodus ab Vista)	Stand By (hybrider Standbymodus ab Vista)	Hybrid-sleep	—
„Safe Sleep“ beinhaltet sowohl suspend-to-RAM als auch suspend-to-disk: Der Computer speichert seinen Zustand sowohl auf der Festplatte als auch im Hauptspeicher, die Festplattenkopie wird nur dann benutzt, wenn während des Ruhezustands die Stromversorgung ausfällt, beispielsweise durch einen leeren Akku.

Windows[Bearbeiten | Quelltext bearbeiten]
Unter Windows Vista und 7 gibt es auf den ersten Blick nur noch den Modus „Energie sparen“, der standardmäßig als hybrider Modus konzipiert ist. Das bedeutet, er nutzt die Vorteile des Standbymodus und des Ruhezustandes in einer Funktion. Der Modus versetzt das System dabei in den Standby-Modus (in der Regel der Zustand „S3“ – „suspend to RAM“) und schreibt zusätzlich den Inhalt des Arbeitsspeichers auf die Festplatte oder in stationären ReadyDrive- und ReadyBoost-Flashspeicher. Trennt man den PC nun vom Stromnetz ab und schaltet ihn später wieder ein, so fährt der Rechner so hoch, als wäre er in den Ruhezustand versetzt worden. Ohne Netztrennung wird der Vorteil der erheblich schnelleren Reaktivierung des Rechners aus dem Standby-Modus genutzt. Es ist jedoch auch möglich, unter Vista und 7 den herkömmlichen Ruhezustand wieder zu aktivieren.

Unter den Microsoft-Betriebssystemen Windows ME, Windows 2000, Windows XP, Windows Vista,

## Installation
Die Installation