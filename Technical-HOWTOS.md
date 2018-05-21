## Building a cross toolchain for RaspberryPi's Raspbian distribution
current version: Debian Stretch

Use crosstool-ng 1.23.0 to build a cross compiler. I assume you install the cross toolchain to $HOME/x-tools-stretch:


Download crosstool-ng:
```
mkdir -p ~/Downloads
cd ~/Downloads
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.23.0.tar.bz2
```
unpack, configure and build it:
```
tar -xjf crosstool-ng-1.23.0.tar.bz2
cd crosstool-ng-1.23.0
./configure --prefix=$HOME/Downloads/ct-ng-build
make && make install
```
If all went well, ct-ng is now installed in $HOME/Downloads/ct-ng-build/. Now you can continue to build a cross toolchain with it. Use this .config file to get all the config settings match Raspbian Stretch: 
```
cd $HOME/Downloads/ct-ng-build
wget .config
bin/ct-ng oldconfig
bin/ct-ng build
```




### Sync the raspi's sysroot into the cross toolchain

This step adds many (most) libraries and header files installed on the Pi to the cross toolchain, so you can use them in a cross build.

```bash
cd ~/x-tools/arm-unknown-linux-gnueabihf/arm-unknown-linux-gnueabihf/sysroot
rsync -rav \
--include='/usr' \--exclude='/usr/bin' \
--include='/usr/include/***' \
--exclude='/usr/lib/python*/' \
--exclude='/usr/lib/pypy*/' \
--exclude='/usr/lib/pymodules/' \
--exclude='/usr/lib/pyshared/' \
--exclude='/usr/lib/ruby*/' \
--exclude='/usr/lib/libreoffice/' \
--exclude='/usr/lib/jvm/' \
--include='/usr/lib/***' \
--exclude='/lib/modules/' \
--exclude='/lib/udev/' \
--exclude='/lib/firmware/' \
--exclude='/lib/systemd/' \
--include='/lib/***' \
--include='/etc' \
--include='/etc/ld.so.conf' \
--include='/etc/ld.so.conf.d/***' \
--exclude='/etc/***' \
--include='/opt' \
--include='/opt/vc' \
--include='/opt/vc/lib/***' \
--include='/opt/vc/include/***' \
--exclude='*' \
pi@<raspi-hostname>:/* .

# unfortunately, the cross linker does not respect the included files in /etc/ld.so.conf.d/, so include them in in /etc/ld.so.conf
cat etc/ld.so.conf.d/* >> etc/ld.so.conf

#  any symlinks that pointed to absolute paths on the target need to become relative seen from sysroot
~/bin/adoptsymlinks -s $(pwd)
```



Getting a strange link error when using the Linareo ARM Cross toolchain from [https://github.com/raspberrypi/tools](https://github.com/raspberrypi/tools) to link against boost libraries copied from RaspberryPi:

Link error:
    (cmdline.o): defined in discarded section  ...  '/usr/lib/libboost_program_options-mt.a'

References:
* [http://sourceware.org/bugzilla/show_bug.cgi?id=13252](http://sourceware.org/bugzilla/show_bug.cgi?id=13252)
* [http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=644255](http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=644255)