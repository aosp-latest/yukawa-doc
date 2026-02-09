.. _VIM3_3L:

VIM3/VIM3L
==========

Introduction
------------

VIM3 has an Amlogic A311D SoC and is made by Khadas. It's available on: `Khadas <khadas.com>`_

  .. image:: pictures/VIM3_V12_Perspective.png
    :width: 600
    :alt: VIM3_V12_Perspective.png

VIM3L has an Amlogic S905D3 SoC and is made by Khadas. It's available on: `Khadas <khadas.com>`_

  .. image:: pictures/VIM3L_Bareboard_Perspective.png
    :width: 600
    :alt: VIM3L_Bareboard_Perspective.png

.. note::

    Wiki from `Khadas docs <https://docs.khadas.com/vim3>`_ give all documentation needed for VIM3 and VIM3L.

Initial flashing procedure
--------------------------

For best results, VIM3 should be directly connect to host PC. Please avoid using USB hubs as they usually do not provide enough power to the board.

First time flashing method:
^^^^^^^^^^^^^^^^^^^^^^^^^^^
Flashing is done using the prebuild pyamlboot tool.

- Install pyamlboot via pip:

    .. prompt:: bash $

        pip3 install pyamlboot

    On Ubuntu 24.04 or later:

    .. prompt:: bash $

        pip3 install --break-system-packages 

Or look at the `github page <https://github.com/superna9999/pyamlboot#installation>`_ for other methods.

- Put Board in USB Upgrade MODE:

    .. image:: pictures/VIM3_V12_Top.png
        :width: 600
        :alt: VIM3_V12_Top.png


  1- Power-on VIM3

  2- Quickly press the F button 3 times in 2 seconds, then release the button.

You will see the Power-LED (Blue) blink for about 3 seconds. After the Power-LED (Blue) turns OFF, this indicates that the board is in Upgrade Mode .

- Flash Android Bootloader

.. prompt:: bash $

    # For VIM3
    export BOOTLOADER_NAME=u-boot_kvim3_ab.bin
    # For VIM3L
    export BOOTLOADER_NAME=u-boot_kvim3l_ab.bin

    cd ~/src/khadas-aosp-16/out/target/product/yukawa/
    boot-g12.py ${BOOTLOADER_NAME}

.. note::

    If you encounter permission issues, refer to the :ref:`udev rules section <fastboot_permissions>` to add the appropriate USB rules.


U-Boot should boot and run fastboot, then

.. prompt:: bash $

    fastboot oem format
    fastboot flash bootloader ${BOOTLOADER_NAME}
    fastboot erase bootenv
    fastboot reboot bootloader


Press the R (reset) button. After this, the board should boot into the just-flashed u-boot and enter fastboot mode.

- Reset U-Boot environment to default values:

Interrupt the U-Boot autoboot by pressing any key, then run the following commands to reset the environment:

.. prompt:: bash =>

    env default -a
    saveenv
    reset

After the board resets, interrupt U-Boot again and enter fastboot mode:

.. prompt:: bash =>

    fastboot 0

- Flash Android Images using the automated script:

.. prompt:: bash $

    cd ~/src/khadas-aosp-16/out/target/product/yukawa
    ./flash.sh

.. note::
    The ``flash.sh`` script automatically handles:

    - Formatting the device with ``fastboot oem format``
    - Flashing all required partitions (boot, super, dtbo, vbmeta, vendor_boot, init_boot, etc.)
    - Erasing misc and frp partitions
    - Formatting metadata partition
    - Rebooting the device

    The script will reboot the device automatically when complete.

