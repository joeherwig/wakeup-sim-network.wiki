<img src="https://raw.githubusercontent.com/wiki/joeherwig/wakeup-sim-network/img/wakeup-sim-network-logo.svg?sanitize=true" height="300px"/>

# What does "wakeup-sim-network" do?
It starts all the for your simulation experience needed and networked (LAN) computers automatically, triggered by the start or your flight simulator.

## Why?
Everybody who is running his flight simulator in a networked environment with mutliple computers knows how annoying it can be to manually start all computers before being able to fly.
I was annoyed by this manual process so i created this repository containing a brief installation and a small Installer to let your simulator boot up your networked systems.

## Prerequesities
To get Wake On Lan (WoL) running via our startup script, it is neccesary that the computers to boot up support Suspend mode and WoL.
see [[detailierte Prerequesities|Prerequesities]] for details.

## Installation
Just download the installer from [here](https://github.com/joeherwig/wakeup-sim-network/raw/master/Installer/Setup.exe) and run it on your simulation computer. It should be installed on the machine which you will continue to start manually.

If you downloaded the `Setup.exe` and Windows defender warns you because the Setup isn't from a "known publisher" from Microsoft Point of View. So you can either "trust us" or just get the repository. All codes are public and can be checked before downloading. :-)

### Simulator not found
The installer tries to find the `exe.xml` of your simulators in their respective locations and update them.
If the exe.xml was not yet created, this is done by the Installer.
If you modified the pathes of your installation manually it might happen, that this installer can't find your exe.xml. In this case you need to add the block
```xml
	<Launch.Addon>
		<Name>Startup networked computers via WakeOnLan</Name>
		<Disabled>false</Disabled>
		<Path>C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe</Path>
		<CommandLine>C:\wakeup-sim-network-master\wakeup-machines.ps1 C:\wakeup-sim-network-master\machines.csv</CommandLine>
	</Launch.Addon>
```
by yourself into your `exe.xml` and ensure that the path at `<CommandLine>` points to your path of this installation.

## Configuration
The wakeup-script needs to be told, which computers to start.
This is done within the `machines.csv` in your installation path in which you add the computers to start.

E. g.
```
Name,MacAddress,IpAddress
Glareshield_left,A0DEF169BE02,192.168.0.11
Glareshield_right,AC1708486CA2,192.168.0.12
FCU,FDDEF15D5401,192.168.0.13
```

### How can i get the configuration data?
E.g. in Windows via (Start > Run) oder [Strg]+[r] by entering the command "cmd" followed by pressing the "OK"-button.

Then you get the console window. There you just type `ipconfig /all` and press [Enter]
See the "Glareshield_left" computer for instance:

![ipconfig /all](img/ipconfig_de.png)

Please choose from the list of available network devices that one, via that the computer is connected with the network to the main simulation computer.
Take from the listed values the physical- (MAC-)adress (column 2 in  `machines.csv`) and the IP-Adress (column 3) into the `machines.csv` and save it. The Name of the computeris only for readability purposes and can be assigned as desired.

**Take care**: The MAC-adress contains the dashes only for a better readability. Those aren't neccesary at the `machines.csv` and are omitted.

## How does it work?
When your Simulator starts up the Powershell-Script `wakeup-machines.ps1` is executed. This reads the computers from the `machines.csv` which you configured in the step before and sends a magic-packet to all those via your network. If all  [[prerequesities|Prerequesities]] are ok they'll boot up.
