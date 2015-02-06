This process will accomplish three things:

1. Update the USRPN210 to a version compatible with MATLAB 2013a
2. Install the Support Packages required for MATLAB
3. Setup paths and startup scripts so the Support Packages doesn't need to be reinstalled every time

###Steps###
First make sure USRP-N210 is powered on, and the Ethernet cable is plugged in.

Open up a terminal, and run the following commands:

Go to tmp 
`cd /tmp`

Get necessary files
`wget users.wpi.edu/~traviscollins/tools/ECE4305_Installer_2013a.tar.gz`

Unpack files
`tar zxvf ECE4305_Installer_2013a.tar.gz`

Go into new folder
`cd ECE4305_Installer`

Begin Install
`sh install.sh`

###When done###
Go the home directory `cd`, this is the directory MATLAB should always be started from

Start MATLAB: `/opt/MATLAB/R2013a/bin/matlab&`

Type: `findsdru`

You should receive a status message with 'Success'