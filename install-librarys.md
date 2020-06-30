# Wiringpi

http://wiringpi.com/
```bash
sudo apt-get install wiringpi
```

# bcm2835

https://www.airspayce.com/mikem/bcm2835/
```bash
# download the latest version of the library, say bcm2835-1.xx.tar.gz, then:
tar zxvf bcm2835-1.xx.tar.gz
cd bcm2835-1.xx
./configure
make
sudo make check
sudo make install
```

# pca9685
https://github.com/Reinbert/pca9685
```bash
# 1 You can include pca9685.h and pca9685.c directly in your project

# 2 compile it to lib
# in src folder
sudo make install
# This will install pca9685 in your /usr/lib, /usr/local/lib and /usr/local/include directories.
# To include the files add the line
#include <pca9685.h>
# include "wiringPiPca9685" in your linked files during compilation
```

# opencv3.4
https://opencv.org/opencv-3-4/
```bash
# [compiler]
sudo apt-get install build-essential
# [required]
sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
# [optional]
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev

unzip opencv.3.4.0.zip
cd opencv-3.4.0
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local/opencv-3.4.0 ..
sudo make -j2 # runs 2 jobs in parallel
sudo make install

# add following 2 lines to ~/.bashrc
export PKG_CONFIG_PATH=/usr/local/opencv-3.4.0/lib/pkgconfig
export LD_LIBRARY_PATH=/usr/local/opencv-3.4.0/lib

source ~./bashrc

# check version
pkg-config --modversion opencv
```

# CRIU
https://criu.org/Main_Page
https://github.com/checkpoint-restore/criu
```bash
sudo apt-get install libprotobuf-dev libprotobuf-c0-dev protobuf-c-compiler protobuf-compiler python-protobuf
tar -xzf criu-3.14.tar.gz
cd criu-3.14
sudo make
sudo make install

# may meet problems
sudo apt-get install -y nftables
sudo apt-get install -y libnftables-dev
sudo apt-get install -y libprotobuf-c-dev
sudo apt-get install -y libnet-dev
sudo apt-get install -y libcap-dev
sudo apt-get install -y asciidoc
```