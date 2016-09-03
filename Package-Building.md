# Building Debian packages for RaspberryPi (Raspbian Jessie)

two hosts involved: development host and RaspberryPi

1) On the developmnet host:

    mkdir ~/raspirepo
    mkdir ~/git
    cd ~/git
    git clone 
    
    sudo apt-get install nfs-kernel-server
    
    sudo cat <<EOF >> /etc/exports
    
    # Exports needed to build Debian packages for RaspberryPi. Insert your name
    ${HOME}/raspirepo    192.168.13.0/24(rw,sync,subtree_check)
    ${HOME}/git/muroa    192.168.13.0/24(rw,sync,subtree_check)
    EOF
    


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


