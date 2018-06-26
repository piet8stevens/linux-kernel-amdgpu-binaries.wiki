Welcome to the linux-kernel-amdgpu-binaries wiki!

#past this point are only slain dragons and decapitated monkeys +1
--------------------------------------------------CUT HERE-----------------------------------------------------------
#!/bin/bash
#checkout the kernel in /usr/src
#Set the version to the new standard DEBIAN_REVISION MUST START WITH A NUMBER?
export LOCALVERSION=""
export DEBIAN_REVISION="0-amdgpu-18.20.60-ubuntu"

cd /usr/src/linux-kernel-amdgpu
#install our build deps
apt install kernel-package bison flex libelf-dev

#CLEAN THE EVIL + SIGN DIE DIE DIE!
sed -i s/\ \ \ \ scm=/#\ \ \ \ scm=/g scripts/setlocalversion
sed -i s/\ \ \ \ res=/#\ \ \ \ res=/g scripts/setlocalversion
make oldconfig
sed -i "s|CONFIG_LOCALVERSION_AUTO=.*|CONFIG_LOCALVERSION_AUTO=n|" .config

#Build the kernel and all the packages
DEBIAN_REVISION="$DEBIAN_REVISION" CONCURRENCY_LEVEL=8 make-kpkg --initrd --overlay-dir=$HOME/ubuntu-package kernel_image kernel_headers

--------------------------------------------------CUT HERE-----------------------------------------------------------
P.S. It uses your naming convention but the base debian naming system so the modules for virtualbox built automagicly with DKMS now.