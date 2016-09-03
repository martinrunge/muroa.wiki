# Building Debian packages for RaspberryPi (Raspbian Jessie)

three hosts involved: development host, package server, RaspberryPi

1) On the package server:

    mkdir ~/raspirepo
    mkdir -p ~/package-building/deb/`


2) On the RaspberryPi:

add the following variables to you .bashrc:

    cat <<EOF >> ~/.bashrc
    
    # Varibales needed to build Debian packages. Insert your name and GPG key
    DEBEMAIL="martin.runge@web.de"
    DEBFULLNAME="Martin Runge"
    DEBSIGN_KEYID=5FBF5DA1
    export DEBEMAIL DEBFULLNAME DEBSIGN_KEYID
    EOF
   
create the package skeleton in a directory, that is accessible from all three hosts (NFS mount)
 
    dh_make -p muroad_0.6.0 -s -n -c gpl3


