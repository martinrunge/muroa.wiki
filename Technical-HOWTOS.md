## Building a cross toolchain for RaspberryPi's Raspbian distribution
### Sync the raspi's sysroot into the cross toolchain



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