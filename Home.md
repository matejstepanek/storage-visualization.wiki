To see what storage-visualization GUI looks like check [[storage-visualization GUI in pictures]].

Other wiki pages try to summarize general rules for building a storage array.


# Building a storage array
When you build a storage array and think about encryption, data redundancy or performance improvement you have a bunch of tools providing these features: LVM, mdadm, btrfs, zfs, caches, dmcrypt, ... You can interchange some of them and gain a similar functionality, you can combine them in many ways. But not all combinations are effective and maybe not all combinations would work as you have expected. This guideline shows some good practices of combining available storage devices into a storage array with a chosen functionality.

Wiki concerns LVM (logical volume management), mdadm RAIDS and block device encryption LUKS.