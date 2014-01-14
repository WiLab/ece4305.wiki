1.) Open terminal

2.) Check Ubuntu version

    lsb_release -a

The dependencies that will be installed for your version of Ubuntu are listed here: [Dependencies](http://gnuradio.org/redmine/projects/gnuradio/wiki/UbuntuInstall)

3.) Get GNU-Radio build script

    wget http://www.sbrac.org/files/build-gnuradio

4.) Make script executable

    chmod +x build-gnuradio

5.) Run script

    ./build-gnuradio

This script will prompt you twice, type 'y' and hit enter both times.
This will compile gnuradio from the git repositories.
BTW this will take awhile

6.) Checking if USRP2 are visible

    uhd_usprs_probe

If you cannot connect to your USRP's go here: [Networking Issues](https://github.com/travisfcollins/Thesis/wiki/Networking-Issues)