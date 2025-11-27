Fetching the code
-----------------

Fetch the code :

.. prompt:: bash $

   git clone https://gitlab.baylibre.com/baylibre/amlogic/atv/u-boot.git -b u-boot/v2026.01-rc1/integ bootloaders


Build
-----

Install build dependencies:

.. prompt:: bash $

   sudo apt install gcc-aarch64-linux-gnu bc bison build-essential curl u-boot-tools flex git libssl-dev python3 python3-pip wget -y
   pip3 install pyamlboot --user


Download fip package and generate script:

- VIM3: https://gitlab.baylibre.com/baylibre/amlogic/atv/aosp/device/amlogic/yukawa/-/raw/master/bootloader/fip_packages/fip-collect-g12b-kvim3-khadas-vims-pie-20210111-211833.tar.gz
- VIM3L: https://gitlab.baylibre.com/baylibre/amlogic/atv/aosp/device/amlogic/yukawa/-/raw/master/bootloader/fip_packages/fip-collect-g12a-kvim3l-khadas-vims-pie-20210111-211224.tar.gz

.. prompt:: bash $

   cd bootloaders/
   wget <package_file>
   wget https://gitlab.baylibre.com/baylibre/amlogic/atv/aosp/device/amlogic/yukawa/-/raw/master/bootloader/scripts/generate-bins-new.sh

Extract FIP package :
   
.. prompt:: bash $

   tar xvf <package_file>

Generate uboot image using:

.. prompt:: bash $

   export CROSS_COMPILE=aarch64-linux-gnu-
   make khadas-vim3_android_ab_defconfig|khadas-vim3l_android_ab_defconfig
   make -j"$(nproc)"

Generate fip binary:

.. prompt:: bash $

   chmod +x generate-bins-new.sh
   ./generate-bins-new.sh <fip-directory> u-boot.bin


Flash bootloader
----------------

flash result with:

.. prompt:: bash $

   fastboot flash bootloader uboot-bins/u-boot.bin
   fastboot erase bootenv
   fastboot reboot bootloader

after reboot if partitions table need to be updated:
        
.. prompt:: bash $

   fastboot oem format
