there are two seperate things that you should look at:

deriva-py, which is in pypy.  This has the python APIs for modifying the catalog and retrieving and writing data, the stand alone auth client, the upload client, tools for dumping the catalog as a python program or an er diagram, and a lot of other spiffy tools

Chisel, which is a higher level set of tools (less well tested), for doing dynamic catalog evolution which also moves the data along with the catalog.  THis stuff is super cool.

https://github.com/informatics-isi-edu/chisel