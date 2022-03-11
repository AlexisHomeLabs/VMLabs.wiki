Welcome to the VMLabs wiki!

Remember credentials, IP address and enable SSH when doing the Ubuntu Server initial startup.

## Windows 10/Host machine

On Host connect to the VM with Power Shell Admin.

* ssh username@ip
* enter password 


***
## Terminal
* sudo apt update
* sudo apt upgrade

install the appropriate java version to match and work with your minecraft version, for
1.18.2 will be Java 17.

* sudo add-apt-repository ppa:linuxuprising/java
* sudo apt update
* sudo apt install oracle-java17-installer

Say yes to prompt

click ok for installer

Yes to accept license terms otherwise it won't install

* mkdir minecraft
* cd minecraft

![startnogui](https://user-images.githubusercontent.com/101372740/157812438-95d72f14-377c-49f2-824f-49c9b3df8080.PNG)

Right click server, copy link address

* wget https://launcher.mojang.com/v1/objects/c8f83c5655308435b3dcf03c06d9fe8740a77469/server.jar
* java -Xmx1024M -Xms1024M -jar minecraft_server.1.18.2.jar nogui
*nano eula.txt

search for eula=false, adjust to eula=true

save adjustment 
* java -Xmx1024M -Xms1024M -jar minecraft_server.1.18.2.jar nogui

Start with "x" GB, use max "x" GB; I use 6144 (6GB) for both.

server will start now 


![Capture](https://user-images.githubusercontent.com/101372740/157812828-c74ec7e4-8291-444d-a150-44dc0e256d02.PNG)

 You will have to use the "java -Xmx1024M -Xms1024M -jar minecraft_server.1.18.2.jar nogui" command each time to start the server, if you find another command let me know. 
