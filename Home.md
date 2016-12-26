Welcome to the MobileAgentPi wiki!
The repository contains the code for Raspberry Pi Java application for a Mobile Agent.

### Connections:
- with Arduino via USB cable 
- with Server via Internet (please specify the server ip address in ServerConfig.txt)

### Running:
- via remote connection in Netbeans (however you are not allowed to write any steering commands)
- via SSH in eg. putty
- via remote desktop
(the best way is to connect Raspberry Pi to the Internet using WiFi and give it a static ip)

Console command:
`java -Djava.library.path="/usr/lib/jni" -jar /home/pi/NetBeansProjects/MobileAgentPi/dist/MobileAgentPi.jar`, 
**where JAVA version is 8!**
Remember to provide the configuration files!

### Sending configuration files:
you can do it using FileZilla

### Libraries:
Two most important files are rxtxParallel.dll and rxtxSerial.dll (in Windows / on Pi they have an extension .so)
On Raspberry Pi and Linux systems they can be downloaded running command: 
`sudo apt-get install librxtx-java` (after that they can be found in `"/usr/lib/jni"`)
On Windows they can be found in this repository in dist folder or downloaded from website:
http://rxtx.qbang.org/wiki/index.php/Main_Page

All the jars are in lib subfolder.
