(Source: https://wiki.gentoo.org/wiki/LVM)

LVM (Logical Volume Manager) allows administrators to create meta devices that provide an abstraction layer between a file system and the physical storage that is used underneath. The meta devices (on which file systems are placed) are _logical volumes (LV)_, which use storage from storage pools called _volume groups (VG)_. A volume group is provisioned with one or more _physical volumes (PV)_ which are the true devices on which the data is stored.

Physical volumes can be partitions, whole SATA hard drives grouped as JBOD (Just a Bunch Of Disks), RAID systems, iSCSI, Fibre Channel, eSATA etc.

<br>

Image: simple lvm configuration
![example of lvm storage configuration](https://github.com/matejstepanek/storage-visualization/blob/master/wiki/lvm_example.png)