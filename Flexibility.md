(Source: https://en.wikipedia.org/wiki/Logical_volume_management, https://wiki.ubuntu.com/Lvm)

## LVM
LVM provides a method of allocating space on mass-storage devices that is more flexible than conventional partitioning schemes. In particular, a volume manager can concatenate, stripe together or otherwise combine partitions (or block devices in general) into larger virtual ones that administrators can re-size or move, potentially without interrupting system use.

### Resizing Partitions
With gparted you can expand and shrink partitions, but only if they are not in use. LVM can expand a partition while it is mounted, if the filesystem used on it also supports that (like the usual ext3/4). When expanding a partition, gparted can only expand it into adjacent free space, but LVM can use free space anywhere in the Volume Group, even on another disk. When using gparted this restriction often means that you must move other partitions around to make space to expand one which is a very time consuming process that can result in massive data loss if it fails or is interrupted (power loss).

### Moving Partitions
LVM can move a partition while it is in use and will not corrupt your data if it is interrupted. If your system crashes or loses power during the move, you can simply restart it after rebooting and it will finish normally. One reason you might want to move is to replace an old disk with a new, larger one. You can migrate the system to the new disk while using it and then remove the old one. 


### LVM thin provisioning
Thin provisioning gives you even more freedom in data organization. Thin logical volume within a pool can be "over-committed": its presented size can be larger than the allocated size - it can even be larger than the pool itself. Just like a sparse file, the extents are allocated as the block device gets populated.
