(Source: https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system)

## LVM on LUKS
The straight-forward method is to set up LVM on top of the encrypted partition. Technically the LVM is setup inside one big encrypted blockdevice. Hence, the LVM is not transparent until the blockdevice is unlocked and the underlying volume structure is scanned and mounted during boot.

This method does not allow you to span the logical volumes over multiple disks, even in the future. The #LUKS on LVM method does not have this limitation. 


## LUKS on LVM


## LUKS on mdadm RAID