LVM supports different allocation methods for storage:
* Linear volumes (which is the default)
* Mirrored volumes (in a more-or-less active/standby setup)
* Striping (RAID0)
* Mirrored volumes (RAID1 - which is more an active/active setup)
* Striping with parity (RAID4 and RAID5)
* Striping with double parity (RAID6)
* Striping and mirroring (RAID10)

## Linear volumes
Linear volumes are the most common kind of LVM volumes. LVM will attempt to allocate the logical volume to be as physically contiguous as possible. If there is a physical volume large enough to hold the entire logical volume, then LVM will allocate it there, otherwise it will split it up into as few pieces as possible.

Because linear volumes have no special requirements, they are the easiest to manipulate and can be resized and relocated at will. If a logical volume is allocated across multiple physical volumes, and any of the physical volumes become unavailable, then that logical volume cannot be started anymore and will be unusable.


## Mirrored volumes
LVM supports mirrored volumes, which provide fault tolerance in the event of drive failure. Unlike RAID1, there is no performance benefit - all reads and writes are delivered to a single side of the mirror. 

