
# OpenCV fix for naoqi SDK:
download and build opencv 2.4.9
copy all libraries into the SDK

# Python fixes on Ubuntu 16.04
1. include the qi framework shared object in the LD_LIBRARY_PATH. The error is happening because the __init__.py couldn't find the shared object. Add the following line to your .bashrc file

`export LD_LIBRARY_PATH="/path/to/naoqi:$LD_LIBRARY_PATH"`

2. You need boost 1.55.0 shared objects in your environment to run naoqi. It seems that libqipython.so or libalthread.so are the wrapper of the boost shared object. Install naoqi C++ sdk and do :

`sudo cp -a /path/to/naoqicpp/lib/libboost_*.so.* /path/to/naoqi/`
 