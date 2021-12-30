## Windows and MacOS installation instructions:

1- Build a SIO2PC cable outlined in SIO2PC_Build_Instructions.pdf

   Very simple - Download  Windows or MacOS.
   
   Unzip and run the AspeQt 32 or 64 bit exe application on Windows.   
 
   Unzip and mount the AspeQT image  on MacOS
   
   Allow AspeQT to run in MacOS Settings > Security and Privacy > Allow Apps Downloaded From


##. Ubuntu/Raspberry Pi installation instructions:

1- Build a SIO2PC cable outlined in SIO2PC_Build_Instructions.pdf

$ sudo apt update

$ sudo apt upgrade

$ sudo apt install ./AspeQt-2K21-Ubuntu.deb

$ sudo usermod -a -G dailout (username)

reboot for usermod

$ AspeQt



## Other Debian based Linux build instructions:

1- Build a SIO2PC cable outlined in SIO2PC_Build_Instructions.pdf

2- Download AspeQt source zip file.

3- Create a source folder. Unzip source into the new folder

4- Update the Pi

$ sudo apt update

$ sudo apt upgrade

5- Install Qt and gcc

$ sudo apt install make gcc qt5-default

$ sudo apt-get install libqt5serialport5

$ sudo apt-get install libqt5serialport5-dev

6- Compile and install AspeQt

$ cd (source folder created above)

$ qmake

$ make clean

$ make

$ sudo usermod -a -G dailout (username)

7- Reboot for usermod -  Plug in the cable and run the AspeQt server.

$ ./AspeQt

#### NOTE: If you installed Raspbian Lite onto your Micro-SD card you will probably get an error saying "unable to open x display", you will likely need to run the following commands to load ldxe, x11 & lightdm:

$ sudo apt-get install lxde lxde-core lxterminal lxappearance (answer Y for y/n question... this takes a loooong time to install)

$ sudo apt-get install lightdm (this also takes a long time to load - be patient)

$ sudo apt-get install xserver-xorg

$ sudo apt-get install xinit

$ sudo apt-get install x11-xserver-utils (answer Y for y/n question)

$ sudo apt-get install xterm

$ startx (Opens X window)
