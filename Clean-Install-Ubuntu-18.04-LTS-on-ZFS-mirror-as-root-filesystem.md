This guide will show you how to do a clean install of Ubuntu 18.04 LTS on ZFS as Root filesystem on a mirrored (Raid1) disk setup. 

The system will boot from the mirror using Grub. The mirror will consist of two identical SAS-disks (same brand and size). We will also use two dedicated SSD drives for ZIL (ZFS Intent Log).

Why ZIL?

ZIL (ZFS Intent Log) drives can be added to a ZFS pool to speed up the write capabilities of any level of ZFS RAID. It writes the metadata for a file to a very fast SSD drive to increase the write throughput of the system. When the physical spindles have a moment, that data is then flushed to the spinning media and the process starts over. Significant performance increase can be achieved by adding ZIL drives to our ZFS configuration. One thing to keep in mind is that the ZIL should be mirrored to protect the speed of the ZFS system. If the ZIL is not mirrored, and the drive that is being used as the ZIL drive fails, the system will revert to writing the data directly to the disk, severely hampering performance.

As you might know Ubuntu 18.04 LTS live-cd does not come with support for installing your System directly on ZFS. As a workaround we will first install our system to a usb-stick using ext4 filesystem and then move it to the mirror using some tricks. All steps will be carefully explained.

This guide will require you to have the following:

    * Server or Desktop Machine with controller in HBA/IT-mode (presents each drive individually to the host)
    * Two blank disks (or SSD:s) to be used for the bootable ZFS-mirror.
    * Two blank SSD for cache and log (mirrored)
    * (optional) Two blank disks for backup purposes (mirrored)
    * Ubuntu 18.04 LTS live-cd iso image burned to a dvd+r or dvd-r
    * USB-stick with enough space for your base system installation
    * Working internet connection (While installing ubuntu from live-cd)

My Setup for this guide:

    * 1U SuperMicro Server SYS-1027R-WRF, 8 x 2,5" drive slots, 32GB RAM, Dual Intel Xeon E5-2600 V2 6-cores each. 
    * LSI SAS 9207-8i controller card (MPT2BIOS-7.39.02.00)
    * Two Seagate Savvio 10k spins SAS disks
    * Two Samsung 845DC Pro SSD SATA disks
    * Two Seagate Constellation.2 SATA disks
    * One Sandisk Ultra 32GB usb-stick
    * One Samsung portable dvd-rw device

***

<a href="images/howto_zfs/IMG_0904_25.jpg">
<img src="images/howto_zfs/IMG_0904_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0906_25.jpg">
<img src="images/howto_zfs/IMG_0906_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0915_25.jpg">
<img src="images/howto_zfs/IMG_0915_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0920_25.jpg">
<img src="images/howto_zfs/IMG_0920_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0922_25.jpg">
<img src="images/howto_zfs/IMG_0922_25.jpg" width="252" height="189">
</a>

***

Plug your usb-stick and your usb-dvd-drive in the machine and boot from the Ubuntu media and go through the Ubuntu installation wizard...

<a href="images/howto_zfs/IMG_0927_25.jpg">
<img src="images/howto_zfs/IMG_0927_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0929_25.jpg">
<img src="images/howto_zfs/IMG_0929_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0932_25.jpg">
<img src="images/howto_zfs/IMG_0932_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0933_25.jpg">
<img src="images/howto_zfs/IMG_0933_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0935_25.jpg">
<img src="images/howto_zfs/IMG_0935_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0936_25.jpg">
<img src="images/howto_zfs/IMG_0936_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0938_25.jpg">
<img src="images/howto_zfs/IMG_0938_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0940_25.jpg">
<img src="images/howto_zfs/IMG_0940_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0941_25.jpg">
<img src="images/howto_zfs/IMG_0941_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0942_25.jpg">
<img src="images/howto_zfs/IMG_0942_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0943_25.jpg">
<img src="images/howto_zfs/IMG_0943_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0949_25.jpg">
<img src="images/howto_zfs/IMG_0949_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0954_25.jpg">
<img src="images/howto_zfs/IMG_0954_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0955_25.jpg">
<img src="images/howto_zfs/IMG_0955_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0957_25.jpg">
<img src="images/howto_zfs/IMG_0957_25.jpg" width="252" height="189">
</a>
<a href="images/howto_zfs/IMG_0958_25.jpg">
<img src="images/howto_zfs/IMG_0958_25.jpg" width="252" height="189">
</a>

Ok, installation done lets start installing ZFS and configure our system...

More to come here...

Under construction...please come back later!