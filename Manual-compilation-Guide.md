#### Linux and macOS

Take Ubuntu as an example:

```
sudo apt-get install g++ libuv1-dev libnet libpcap #note!It's libuv1-dev
git clone https://github.com/iceonsun/rsock.git rsock
cd rsock
mkdir build && cd build
cmake .. -DRSOCK_RELEASE=1 && make
```

To accelerate compilation, you can specify -jNumOfCpuCores. e.g make -j2

**note**: libuv must be **libuv1-dev**, not libuv-dev. The libuv1-dev is the newer version.


#### Windows

I suggest to use binary provided. If you want to compile yourself.
If you insist on compiling your self, here are steps needed to be done:

1. Install winpcap **AND** winpcap developer pack.
2. Compile libuv or use one provided in repo. Compile it in **shared** mode. The default mode is static linking. You can resort to libuv [REAMDE](https://github.com/libuv/libuv#windows)
3. Compile libnet or use on provided in repo. You can resort to libnet page on [here](http://libnet.sourceforge.net/)
4. cd path/to/rsock
4. Edit CMakeFileLists.txt to include libnet, libuv, winpcap lib
5. mkdir build && cd build
6. cmake ..
7. Open visual studio and then generate target.
