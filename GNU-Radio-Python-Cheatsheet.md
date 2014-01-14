

Connecting blocks:
connect the output of block1 with the input of block2, the output of block2 with the input of block3 and so on.
`self.connect(block1, block2, block3, ...)`

Note: Don't foreget about ports, sometimes a device like a sound card can have multiple output ports therefore the code instead would look like this: `self.connect (src0, (dst, 0))`

[C++ API](http://gnuradio.org/doc/doxygen/)

[Python Video Tutorials](http://thenewboston.org/list.php?cat=36)
