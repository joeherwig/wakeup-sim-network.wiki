<img src="img/wakeup-sim-network-logo.svg" style="max-height:100px; float:left; margin-right:25px;"/>
<img src="https://joeherwig.github.io/EDST-Flightsim-Scenery_Hahnweide-Kirchheim-unter-Teck/images/JOE-Simtech-Logo.svg" style="max-height:100px; float: right; margin-left:25px;">
# automatischer Start vernetzter Simulationsrechner
Jeder der Flugsimulation mit mehreren vernetzten Rechnern betreibt (WideFS, abgesetzte Instrumente etc.) kennt die Problemstellung, dass vor einem Flug erst mal die ganzen Rechner hoch gefahren werden müssen.

Während Hardwarelösungen wie Master-Slave-Steckdosenleisten oder Funksteckdosen immer eine zusätzliche Investition sind, kann heute kostenlos und rein softwarebasiert derselbe Komfort erreicht werden.

Um auf das manuelle Starten der vernetzten und oft verdeckt eingebauten Rechner verzichten zu können, hat Joe Herwig eine kleine Softwarelösung bereitgestellt. Diese weckt per WakeOnLan die vernetzten Rechner aus dem komplett stromlosen Ruhezustand beim Start von FSX oder Prepar3D automatisch auf.
Damit ist es möglich, auch größere Netzwerkinstallationen so aufzusetzen, dass erst beim Start des Simulators die zusätzlich benötigten Rechner hoch gefahren werden. Das unnötige gemeinsame hoch fahren, wenn auf dem Simulationsrechner gar nicht geflogen wird, entfällt damit. Auch die Möglichkeit nur auf einem der anderen Rechner zu arbeiten - ohne den Hauptrechner einzuschalten wie dies bei Master-Slave-Steckdosen erforderlich ist - besteht damit.

Erreicht wird dies mittels eines Addon Eintrags in der exe.xml der beim Start des Simulators ein Script ausführt.

Um einen schnellen Einstieg in das Thema zu erhalten, stehen unter https://goo.gl/whPv8a neben einem Installer für FSX und Prepar3D v2, v3 und v4 in einem Wiki auch die Anleitungen und Tips zur Einrichtung von WakeOnLan im Netzwerk zur Verfügung.

Joe Herwig hat dies alles als open Source [veröffentlicht](https://github.com/joeherwig/wakeup-sim-network) und freut sich, wenn die Community dabei unterstützt, den Installer für FSX:SE und XPlane zu erweitern.
