![portsdown banner](/doc/img/Buster_Header_Image.JPG)
# Portsdown 2020 Build for W6CX and Fred Board


**THIS IS A NTSC/W6CX SPECIFIC BUILD**

This build has customizations designed for the W6CX ATV repeater in Norhtern California. The main changes are enforcing/fixing the NTSC Resalutions, doing some audio  balancing, and fixing install apt sources.

This build ONLY supports//fixes the Fred Coe WB6ASU board/Portsdown board. 

**DO NOT USE THIS BUILD FOR SDRs.**  Migrate to a Pi4 for that.


**The Portsdown 2020** is a DVB-S and DVB-S2 digital television transmitter and receiver for the Raspberry Pi 3B and 3B+.  Although named 2020, this software continues to be updated in 2023 and is sometimes referrred to as the Portsdown 3.  The core of the transmitter was written by Evariste Courjaud F5OEO and is maintained by him.  This BATC Version, known as the Portsdown Transmitter, has been developed by a team of BATC members for use with a LimeSDR Mini, a DATV Express PCB or an external synthesized oscillator and modulator/filter board to produce a signal suitable for driving a high power amateur television transmitter on the amateur bands.  The intention is that the design should be reproducible by someone who has never used Linux before.  Detailed instructions on loading the software are listed below, and further details of the complete transmitter design and build are on the BATC Wiki at https://wiki.batc.org.uk/The_Portsdown_Transmitter.  There is a Forum for discussion of the project here: https://forum.batc.org.uk/viewforum.php?f=103

The Portsdown software can be used with a LimeSDR (Mini or USB), a DATV Express or the bespoke filter-modulator board.

This version is based on Raspios Buster and is compatible with the Raspberry Pi 3B and 3B+.  A separate build, the Portsdown 4, is required if you are using a Raspberry Pi 4.  The older Jessie (2018) and Stretch (2019) Portsdown versions are no longer supported.

Our thanks to Evariste and all the other contributors to this community project.  All code within the project is GPL.

# Installation for BATC Portsdown 2020 Raspberry Pi 3 Version (Portsdown 3)

The preferred installation method only needs a Windows PC connected to the same (internet-connected) network as your Raspberry Pi.  Do not connect a keyboard or HDMI display directly to your Raspberry Pi.

1. First download the 2023-05-03 release of Raspberry Pi OS Lite (Legacy) on to your Windows PC from here 
https://downloads.raspberrypi.org/raspios_oldstable_lite_armhf/images/raspios_oldstable_lite_armhf-2023-05-03/2023-05-03-raspios-buster-armhf-lite.img.xz

2. Unzip the image (using 7zip as it is a .xz compressed file) and then transfer it to a Micro-SD Card using Win32diskimager https://sourceforge.net/projects/win32diskimager/ OR the official raspberry pi imager. (If you use the official raspberry pi imager, DO NOT customize anything outside of adding SSH keys or timezone. The username MUST stay pi.)

3. Look at the card with windows explorer; the volume should be labeled "boot". 
   IF YOU DONT: Remove the SD card and plug it back in. If it still doesn't show up, rick click start and goto  up disk management, Find the sd card that has a label as "boot" and right click, and select "change drive letters and paths" then ADD a drive letter (any letter is fine)
   
   Create a new empty file called ssh in the top-level (root) directory by right-clicking, selecting New, Text Document, and then change the name to ssh (not ssh.txt).  
   You should get a window warning about changing the filename extension.  Click OK.  
   **If you do not get this warning, you have created a file called ssh.txt and you need to rename it ssh.**
     IMPORTANT NOTE: by default, Windows (all versions) hides the .txt extension on the ssh file.  To change this, in Windows Explorer, select File, Options, click the View tab, and then untick "Hide extensions for known file types". Then click OK.

4. If you have a Pi Camera and/or touchscreen display, you can connect them now.  Power up the RPi with the new card inserted, and a network connection.  Do not connect a keyboard or HDMI display to the Raspberry Pi. 

5. Find the IP address of your Raspberry Pi using an IP Scanner (such as Advanced IP Scanner http://filehippo.com/download_advanced_ip_scanner/ for Windows, or Fing on an iPhone) to get the RPi's IP address. If you use Ubiquiti Unifi, you can find it in your Unifi console.

6. From your windows PC use Putty (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) to log in to the IP address that you noted earlier.  You will get a Security warning the first time you try; this is normal.

7. Log in (user: pi, password: raspberry) then cut and paste the following code in, one line at a time:

```sh
wget https://raw.githubusercontent.com/BritishAmateurTelevisionClub/portsdown-buster/master/install.sh
chmod +x install.sh
./install.sh -u Marx1
```

  The initial build can take between 45 minutes and one hour, however it does not need any user input, so go and make a cup of coffee and keep an eye on the touchscreen.  When the build is finished the Pi will reboot and start-up with the touchscreen menu.

8. Access the portsdown menu via /home/pi/rpidatv/scripts/menu.sh and goto station and set your callsign. Everything else is already set.

The DEFAULT configuration for this build is built to run as the normal Fred board setup is:

- DVB-S2 on 1273mhz
- 2222 ksymbols/s
- 1/2 FEC
- Analog Cam input
- Fred Board/BATC Modulator Board
- Auto TX on boot.
