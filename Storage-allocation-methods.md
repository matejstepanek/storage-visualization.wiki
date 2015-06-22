LVM supports different allocation methods for storage:
* Linear volumes (which is the default)
* Mirrored volumes
* Striping (RAID 0)
* Mirrored volumes (RAID 1)
* Striping with parity (RAID 4 and RAID 5)
* Striping with double parity (RAID 6)
* Striping and mirroring (RAID 10)

## Linear volumes
Linear volumes are the most common kind of LVM volumes. LVM will attempt to allocate the logical volume to be as physically contiguous as possible. If there is a physical volume large enough to hold the entire logical volume, then LVM will allocate it there, otherwise it will split it up into as few pieces as possible.

Because linear volumes have no special requirements, they are the easiest to manipulate and can be resized and relocated at will. If a logical volume is allocated across multiple physical volumes, and any of the physical volumes become unavailable, then that logical volume cannot be started anymore and will be unusable.


## Mirrored volumes
LVM supports mirrored volumes, which provide fault tolerance in the event of drive failure. Unlike RAID 1, there is no performance benefit - all reads and writes are delivered to a single side of the mirror. 

## Striping (RAID 0)
Instead of a linear volume, where multiple contiguous physical volumes are appended, it possible to create a striped or RAID 0 volume for better performance. This will alternate storage allocations across the available physical volumes.

A thin pool can be striped like any other logical volume. All the thin volumes created from the pool inherit that settings - do not specify it manually when creating a thin volume.

It is not possible to stripe an existing volume, nor reshape the stripes across more/less physical volumes, nor to convert to a different RAID level/linear volume. A stripe set can be mirrored. It is possible to extend a stripe set across additional physical volumes, but they must be added in multiples of the original stripe set (which will effectively linearly append a new stripe set). 

## Mirroring (RAID 1)
Unlike RAID 0, which is striping, RAID 1 is mirroring, but implemented differently than the original LVM mirror. Under RAID 1, reads are spread out across physical volumes, improving performance. RAID 1 mirror failures do not cause I/O to block because LVM does not need to break it on write. 

## Striping with parity (RAID 4 and RAID 5)
RAID 0 is not fault-tolerant - if any of the physical volumes fail then the logical volume is unusable. By adding a parity stripe to RAID 0 the logical volume can still function if a physical volume is missing. A new physical volume can then be added to restore fault tolerance.

Stripsets with parity come in 2 flavors: RAID 4 and RAID 5. Under RAID 4, all the parity stripes are stored on the same physical volume. This can become a bottleneck because all writes hit that physical volume, and it gets worse the more physical volumes are in the array. With RAID 5, the parity data is distributed evenly across the physical volumes so none of them become a bottleneck. For that reason, RAID 4 is rare and is considered obsolete/historical. In practice, all stripesets with parity are RAID 5.

## Striping with double parity (RAID 6)
RAID 6 is similar to RAID 5, however RAID 6 can survive up to two physical volume failures, thus offering more fault tolerance than RAID 5 at the expense of extra physical volumes. 

## Striping and mirroring (RAID 10)
RAID 10 is a combination of RAID 0 and RAID 1. It is more powerful than RAID 0 + RAID 1 as the mirroring is done at the stripe level instead of the logical volume level, and therefore the layout doesn't need to be symmetric. A RAID 10 volume can tolerate at least a single missing physical volume, and possibly more.

### Thin RAID
It is not (yet) possible to create a RAID thin pool or thin volume. It is possible to create a RAID thin pool by creating a normal RAID logical volume and then converting the logical volume to a thin pool with lvconvert. Two logical volumes are required: one for the thin pool and one for the thin metadata; the conversion process will then merge them into a single logical volume.