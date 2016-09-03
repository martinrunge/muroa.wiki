# Building Debian packages for RaspberryPi (Raspbian Jessie)

three hosts involved: development host, package server, RaspberryPi

1) On the package server:

    mkdir ~/raspirepo
    mkdir -p ~/package-building/deb/`


2) On the development host:

add the following variables to you .bashrc:

    cat <<EOF >> ~/.bashrc
    
    # Varibales needed to build Debian packages. Insert your name and GPG key
    DEBEMAIL="martin.runge@web.de"
    DEBFULLNAME="Martin Runge"
    DEBSIGN_KEYID=5FBF5DA1
    export DEBEMAIL DEBFULLNAME DEBSIGN_KEYID
    EOF
    
