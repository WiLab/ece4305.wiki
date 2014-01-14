`~/tmp % gr_modtool.py create howto`

`tmp/gr-howto % gr_modtool.py add -t general square_ff`

`mkdir build`    # We're currently in the module's top directory

`cd build/`

`cmake ../`      # Tell CMake that all its config files are one dir up

`make`           # And start building`