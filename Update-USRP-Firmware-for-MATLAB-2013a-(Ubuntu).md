###Reflash USRP-N210###
First make sure USRP-N210 is powered on, and the Ethernet cable is plugged in.

Open up a terminal, and run the following commands:

Go to tmp 
`cd /tmp`

Get necessary files
`wget users.wpi.edu/~traviscollins/tools/usrp_matlab.tar.gz`

Unpack files
`tar zxvf usrp_matlab.tar.gz`

Go into new folder
`cd usrp_matlab`

Begin Install
`sh install.sh`

###When done###
Assuming MATLAB is open and the SDRu support package is installed type `findsdru`

You should receive a status message with 'Success'