# Building Debian packages for RaspberryPi (Raspbian Jessie)

two hosts involved: development host and RaspberryPi

1) On the developmnet host:

copy and paste the following into a terminal


     mkdir ~/raspirepo
     mkdir ~/git
     cd ~/git
     git clone git@github.com:martinrunge/muroa.git
     
     sudo apt-get install nfs-kernel-server
     
     sudo cat <<EOF >> /etc/exports
     
     # Exports needed to build Debian packages for RaspberryPi. Insert your name
     ${HOME}/raspirepo    192.168.13.0/24(rw,sync,subtree_check)
     ${HOME}/git/muroa    192.168.13.0/24(rw,sync,subtree_check)
     EOF
 
     sudo exportfs -a


2) On the RaspberryPi:

add the following variables to you .bashrc:

    cat <<EOF >> ~/.bashrc
    
    # Varibales needed to build Debian packages. Insert your name and GPG key
    DEBEMAIL="martin.runge@web.de"
    DEBFULLNAME="Martin Runge"
    DEBSIGN_KEYID=5FBF5DA1
    export DEBEMAIL DEBFULLNAME DEBSIGN_KEYID
    EOF

make the NFS exports mountable by user:

    sudo cat <<EOF >> /etc/fstab
    
    # mount NFS shares from development host for package building
    t530:/home/martin/raspirepo  /home/pi/raspirepo  nfs4 defaults,user   0  0
    t530:/home/martin/git/muroa  /home/pi/git/muroa  nfs4 defaults,user,exec   0  0 
    EOF

   
mount the two folder on the reaspi:
    
    mount /home/pi/raspirepo
    mount /home/pi/git/muroa


Build muroa on the development host:

    mkdir ~/git/muroa/release_arm
    cd ~/git/muroa/release_arm
     cmake -DCMAKE_TOOLCHAIN_FILE=../aux/cmake/arm-raspi-jessy.cmake  -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -Dmuroad=yes -Dmsessiond=no -Dmqtclient=no  ..
    ../aux/scripts/deploy2dpkg.sh