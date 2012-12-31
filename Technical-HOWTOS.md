## Building a cross toolchain for RaspberryPi's Raspbian distribution

Download Linareo toolchain



Getting a strange link error when using the Linareo ARM Cross toolchain from [https://github.com/raspberrypi/tools](https://github.com/raspberrypi/tools) to link against boost libraries copied from RaspberryPi:

Link error:
    (cmdline.o): defined in discarded section  ...  '/usr/lib/libboost_program_options-mt.a'

References:
* [http://sourceware.org/bugzilla/show_bug.cgi?id=13252](http://sourceware.org/bugzilla/show_bug.cgi?id=13252)
* [http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=644255](http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=644255)