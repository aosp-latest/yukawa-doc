Building Android
----------------

Prebuilt Images
^^^^^^^^^^^^^^^

If you don't want to build Android from source, you can download prebuilt images:

- `Android 16 for VIM3 <https://public.amlogic.binaries.baylibre.com/releases/2025/20251218-android-16-vim3.tar.gz>`_
- `Android 16 for VIM3L <https://public.amlogic.binaries.baylibre.com/releases/2025/20251218-android-16-vim3l.tar.gz>`_

Extract the archive and follow the :ref:`flashing instructions <VIM3_3L>`.

Building from source
^^^^^^^^^^^^^^^^^^^^

Fetching the code
^^^^^^^^^^^^^^^^^

Fetch the code using ``repo``:

**For Android 16 :**

.. prompt:: bash $

   mkdir ~/src/khadas-aosp-16 && cd $_
   repo init -u https://gitlab.baylibre.com/baylibre/amlogic/atv/aosp/manifest.git -b yukawa-android-16
   repo sync

For more information about ``repo``, visit `Android's official
documentation <https://source.android.com/setup/build/downloading>`__


.. note::
   To save same disk space, pass the ``--depth=1`` option to ``repo init``:

.. prompt:: bash $

   repo init -u https://gitlab.baylibre.com/baylibre/amlogic/atv/aosp/manifest.git -b yukawa-android-16 --depth=1

Setup
^^^^^

Refer to:

-  `Android's Build
   requirements <https://source.android.com/setup/build/requirements>`__.
-  `Android's Establishing a Build
   Environment <https://source.android.com/setup/build/initializing>`__
   guide.

Build
^^^^^

**For Android 16 :**

.. warning::

   The AOSP for yukawa requires a vendor package to be extracted prior to
   building the image. The vendor package contains all the binaries which
   have been removed removed from the AOSP device tree.
   Use the :file:`fetch-vendor-package.sh` script to download the latest
   compatible version.

.. prompt:: bash $

   cd ~/src/khadas-aosp-16
   ./device/amlogic/yukawa/fetch-vendor-package.sh
   source build/envsetup.sh
   lunch LUNCH-TARGET
   m

Supported Lunch target:
^^^^^^^^^^^^^^^^^^^^^^^

===================================  =========================
  Android lunch target                  Android Variant
===================================  =========================
 ``yukawa-bp2a-userdebug``              TV Debug (VIM3/VIM3L)
===================================  =========================


We also support the following build flags to enable optional features:

-  ``TARGET_KERNEL_USE=6.12|mainline`` : Select Kernel version (default is 6.12)
-  ``TARGET_VIM3=true`` : Build for VIM3 Board
-  ``TARGET_VIM3L=true`` : Build for VIM3L Board (**Default target**)
-  ``TARGET_BUILTIN_EDID=true`` : This option allows to preload 1920x1080 EDID structure
-  ``TARGET_USE_TABLET_LAUNCHER=true`` : Use tablet launcher instead of Android TV launcher

.. note::
   AVB (Android Verified Boot) is now enabled by default and cannot be disabled.

Initial Flashing instructions
-----------------------------

Initial flashing instructions:

- For VIM3/3L, see :ref:`VIM3_3L`

Flashing instructions
---------------------

To reflash on a device which already has Android installed, run:

1. Reboot to U-Boot

.. prompt:: bash $

   adb reboot bootloader

2. Flash using the script: in a different terminal,
   change directory to ``out/target/product/yukawa`` and run :

.. prompt:: bash $ auto

   # for VIM3
   $ fastboot flash bootloader u-boot_kvim3_ab.bin && fastboot erase bootenv && fastboot reboot bootloader

   # for VIM3L
   $ fastboot flash bootloader u-boot_kvim3l_ab.bin && fastboot erase bootenv && fastboot reboot bootloader

3. Reset U-Boot environment to default values:

Interrupt the U-Boot autoboot by pressing any key, then run the following commands:

.. prompt:: bash =>

   env default -a
   saveenv
   reset

After the board resets, interrupt U-Boot again and enter fastboot mode:

.. prompt:: bash =>

   fastboot 0

4. Flash all partitions using the automated script:

.. prompt:: bash $

   ./flash.sh

.. note::
   The ``flash.sh`` script automatically handles:

   - Formatting the device with ``fastboot oem format``
   - Flashing all required partitions (boot, super, dtbo, vbmeta, vendor_boot, init_boot, etc.)
   - Erasing misc and frp partitions
   - Formatting metadata partition
   - Rebooting the device

   The script will reboot the device automatically when complete.
