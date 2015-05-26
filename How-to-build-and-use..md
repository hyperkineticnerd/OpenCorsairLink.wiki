# Ubuntu

## Install Dependencies
```
cd ~
sudo apt-get qmake5  install autotools-dev autoconf automake libtool git qt5-default
git clone https://github.com/signal11/hidapi.git
cd ~/hidapi
./bootstrap
./configure
make
sudo make install
```

#Debian

## Install Dependencies
```
cd ~
sudo apt-get install pkg-config libusb-dev autotools-dev autoconf automake libtool
git clone  --recursive https://github.com/signal11/hidapi.git
cd ~/hidapi
./bootstrap
./configure
make
sudo make install
```

## Install and compile the software
```
git clone  --recursive https://github.com/audiohacked/OpenCorsairLink.git
cd OpenCorsairLink
qmake OpenCorsairLink.pro
make
sudo ldconfig
```
## Run it
```
sudo ./OpenCorsairLinkGui
```
or
```
sudo ./OpenCorsairLinkCli --help
```