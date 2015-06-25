(Source: http://www.linux-mag.com/id/7582/, http://www.computerweekly.com/RAID-chunk-size-the-key-to-RAID-striping-performance)

Data striping is a commonly used technique for improving performance. It breaks data into pieces that are assigned to various physical devices, usually storage devices, in a round-robin fashion. One of the reasons that this concept was developed is that processors are capable of generating IO (reads and writes) much faster than the storage device can store or recall it. But if you can split the data among multiple storage devices then you can perhaps improve IO performance.

The process is very simple. In the case of a write function, the incoming data is split into pieces with the first piece being sent to the first device, the second piece being sent to the second device, and so on until all the devices have received a data piece or all the data has been written. If there are still pieces of data to be written then the next piece is sent to the first device and the process continues. Data throughput is improved because the system can send one piece of data to one storage device and immediately move on to the next piece of data and the next storage device without having to wait for the first one to complete. If you like, the data storage is parallelized. In Linux there are two primary ways to achieve this: mdadm RAID 0 and LVM striping. Of course, other types of RAID can increase performance too. But unlike the RAID 0 they realize also a data redundancy.

## mdadm RAID 0
One way to achieve data striping is to use mdadm RAID 0. There are two terms that help define the properties of RAID 0:
* Stripe Width - This is the number of stripes that can be read to or written from, at the same time. Very simply, this is the number of drives used in the RAID 0 group.
* Chunk Size - The phrase refers to the size of the stripes on each drive. The phrases block size, stripe size, stripe length or granularity will sometimes be used in place of chunk size but they are all equivalent.

RAID 0 can in many cases help IO performance because of the data striping. If the data is smaller than the chunk size then it will be written to only one disk not taking advantage of the striping. But if the data size is greater than the chunk size, then read/write performance should increase because of the ability to use more than one disk for a read or write. Increasing the stripe width adds more disks and can improve read/write performance if the chunk size is greater than the data size.

### Chunk size
When striping data across drives, you need to be sure that data is being spread across them evenly and that the size of data written to each disk is of optimum size for the type of file you're working with. The piece of a stripe that's written to each drive is called a chunk.

The RAID chunk size should suit the I/O characteristics of the data you're working with. The key here is the size of the average I/O request you're going to place on the RAID array; as a rule of thumb, if you want big I/O requests, you should opt for smaller RAID chunk sizes, and if I/O will be small, you should go for larger chunks.

For example if your business works with lots of video or large image files, you will want to ensure maximum throughput. That means you will need to spread data across individual drives as much as possible. For this use case smaller RAID chunk sizes (for example 512 bytes -- one block -- to 8 KB) fit the bill because you want to take data from one drive while the others seek the next chunks to be read.

At the other extreme in terms of use cases would be running a database in which the amount of data read on each operation is small say up to 4 KB. Here you want a single I/O to be dealt with by one drive with one seek action rather than be spilt between more than one drive and multiple seeks. So, for use cases such as databases and email servers, you should go for a bigger RAID chunk size, say, 64 KB or larger.

## LVM striping
![LVM striping image](https://github.com/matejstepanek/storage-visualization/blob/master/wiki/striping.png)

(Image from http://www.linux-mag.com/id/7582/)

Striped mapping maps the physical volumes to the logical volume that is then used as the basis of the file system. LVM takes the first few stripes from the first physical volume (PV0) and maps them to the first stripes on the logical volume (LV0). Then it takes the first few stripes from the next physical volume (PV1) and maps them to the next stripes in LV0. The next stripes are taken from PV0 and mapped to LV0 and so on until the stripes on PV0 and PV1 are all allocated to the logical volume LV0.

The advantage of the striped mapping is similar to RAID 0. When data is read from or written to the file system and if the data is large enough, it spans multiple stripes so that both physical devices can be used, improving performance.

## Contrasting mdadm RAID 0 and LVM striping
From the previous discussions it is obvious that both RAID 0 and LVM achieve improved performance because of data striping across multiple storage devices. So in that respect they are the same. However LVM and RAID are used for different purposes, and in many cases are used together. Let’s look at both techniques from different perspectives.

The size (capacity) of a RAID 0 group is computed from the smallest disk size among the disks in the group, multiplied by the number of drives in the group. For example, if you have two drives where one drive is 250 GB in size and the second drive is 200 GB, then the RAID 0 group is 400 GB in size, not 450 GB. So RAID 0 does not allow you to use the entire space of each drive if they are different sizes.

On the other hand, LVM allows you to combine all of the space in all of the drives into a single virtual space. You can use stripe mapping across the drives as you would in RAID 0, with the capacity being the same as RAID 0. However LVM allows you to also use the remaining space for additional logical volumes.

In the case of mdadm RAID 0 on Linux, you cannot grow a RAID 0 group. You can only grow a RAID 1, RAID 5, or RAID 6 array. This means that you can’t add drives to an existing RAID 0 group without having to rebuild the entire RAID group but having to restore all the data from a backup.

However with LVM you can easily grow a logical volume. But you cannot use stripe mapping to add a drive to an existing striped logical volume because you can’t interleave the existing stripes with the new stripes.
