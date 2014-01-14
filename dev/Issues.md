**BUILDING SAMPLE GRC BLOCK**

If you are trying to build the sample grc block from here: http://gnuradio.org/redmine/projects/gnuradio/wiki/Tutorials

You will more than likely run into a problem with the `sudo make` command.

To currently remedy this please add:
`-I/usr/local/include/gruel/swig`
to your list of STD_DEFINES_AND_INCLUDES

Its currently a problem with were the gruel libraries are placed.