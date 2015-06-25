(Source: http://unix.stackexchange.com/a/182503)

!!!!!!! upravit, doplnit

RAID (redundant array of independent disks) is a common way to get data redundancy (or performance improvement).
Software RAID can be implemented by LVM or by mdadm. For discussion about RAID 0 possibilities see [[Performance improvement]].

## mdadm vs LVM RAID
LVM RAID is actually mdraid under the covers. It basically works by creating two logical volumes per RAID device (one for data, called "rimage"; one for metadata, called "rmeta"). It then passes those off to the existing mdraid drivers. So things like handling disk read errors, I/O load balancing, etc. should be fairly mature.

However LVM also enables you to create mirrored logical volume not based on mdadm. (Unlike mdadm RAID 1, there is no performance benefit - all reads and writes are delivered to a single side of the mirror.) 

Current versions of LVM RAID do not support shrinking (lvreduce) a RAID logical volume. Nor do they support changing the number of disks or RAID level (lvconvert gives an error message saying not supported yet). lvextend does work, and can even grow RAID levels that mdraid only recently gained support for, such as RAID 10. Extending LVs is much more common than reducing them, so that's actually reasonable.

Some other mdraid features aren't present, and especially you can't customize all the options you can in with mdadm. That's why mdadm RAID and LVM on the top of that would be a recommended solution.
