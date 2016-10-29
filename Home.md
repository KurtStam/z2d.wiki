Welcome to the z2d wiki!

Release process notes:

After running the z2d scripts.

* Switch NetworkManager for network.
* install and run ntpd and docker. 
* Add the pine64 scripts from the ubuntu distribution to /usr/local/sbin
* run the pine64 update scripts to update boot and kernel.
* run the pine64_mackeeper.sh script to add the mac-address setting to uEnv.txt

To copy the microSD card to an image on disk use

~~~~
sudo dd bs=1m of=centos-7-docker-20161029-longsleep-pine64-8GB.img if=/dev/rdisk2
tar cfJ centos-7-docker-20161029-longsleep-pine64-8GB.img.tar.xz centos-7-docker-20161029-longsleep-pine64-8GB.img
~~~~

Finally upload to the release.




Handy commands

To copy the image to the microSD card use

sudo dd bs=1m if=centos-7-docker-20161029-longsleep-pine64-8GB.img of=/dev/rdisk2

To mount an image partition first find the offset of the partition using fdisk

~~~~
fdisk -lu xubuntu-xenial-mate-20160528-longsleep-pine64-8GB.img

Disk xubuntu-xenial-mate-20160528-longsleep-pine64-8GB.img: 7780 MB, 7780433920 bytes, 15196160 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x808ac36f

                                                Device Boot      Start         End      Blocks   Id  System
xubuntu-xenial-mate-20160528-longsleep-pine64-8GB.img1           40960      143359       51200    c  W95 FAT32 (LBA)
xubuntu-xenial-mate-20160528-longsleep-pine64-8GB.img2          143360    15138815     7497728   83  Linux
~~~~
The offset for the 2nd partition is 143360 * 512 = 73400320

Now we can to the mount

~~~~
mkdir /mnt/tmp
mount -t auto  -o loop,offset=73400320 xubuntu-xenial-mate-20160528-longsleep-pine64-8GB.img /mnt/tmp
~~~~

and now you can browse the partition at /mnt/tmp.
