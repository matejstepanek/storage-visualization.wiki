(Source: https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system)

## LVM on LUKS
The straight-forward method is to set up LVM on top of the encrypted partition. Technically the LVM is setup inside one big encrypted blockdevice. Hence, the LVM is not transparent until the blockdevice is unlocked and the underlying volume structure is scanned and mounted during boot.

This method does not allow you to span the logical volumes over multiple disks, even in the future. The LUKS on LVM method does not have this limitation.


## LUKS on LVM
To use encryption on top of LVM, the LVM volumes are set up first and then used as the base for the encrypted partitions. This way, a mixture of encrypted and non-encrypted volumes is possible as well. Unlike LVM on LUKS, this method allows normally spanning the logical volumes over multiple disks.


## LUKS and mdadm RAID
If you want to encrypt data in your mdadm raid array, the natural way is to create mdadm raid and then encrypt it. The other way (building raid on the top of encrypted disks) is not used. Encrypting each raid member separately is a useless redundancy.
