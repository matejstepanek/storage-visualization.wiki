(Source: whole paragraphs from https://wiki.archlinux.org/index.php/Disk_encryption)

Disk encryption ensures that files are always stored on disk in an encrypted form. The files only become available to the operating system and applications in readable form while the system is running and unlocked by a trusted user. An unauthorized person looking at the disk contents directly will only find garbled random-looking data instead of the actual files.


## Data encryption vs system encryption
### Data encryption
Defined as encrypting only the user's data itself (often located within the `/home` directory or on removable media like a data DVD), data encryption is the simplest and least intrusive use of disk encryption but has some significant drawbacks.

In modern computing systems there are many background processes that may cache/store information about user data or parts of the data itself in non-encrypted areas of the hard drive like:
* swap partions - potential remedies: disable swapping or use encrypted swap as well
* `/tmp` (temporary files created by user applications) - potential remedies: avoid such applications or mount `/tmp` inside a ramdisk
* `/var` (log files and databases and such; for example mlocate stores an index of all file names in `/var/lib/mlocate/mlocate.db`)

### System encryption
Defined as the encryption of the operating system and user data, system encryption helps to address some of the inadequacies of data encryption.

Benefits:
* prevents unauthorized physical access to (and tampering with) operating system files
* prevents unauthorized physical access to private data that may be cached by the system

Disadvantages:
* unlocking of the encrypted parts of the disk can no longer happen during or after user login; it must now happen at boot time

***

In practice there is not always a clear line between data encryption and system encryption and many different compromises and customized setups are possible.


## Stacked filesystem encryption vs block device encryption
### Stacked filesystem encryption
Stacked filesystem encryption solutions are implemented as a layer that stacks on top of an existing filesystem, causing all files written to an encryption-enabled folder to be encrypted on-the-fly before the underlying filesystem writes them to disk, and decrypted whenever the filesystem reads them from disk. This way, the files are stored in the host filesystem in encrypted form (meaning that their contents, and usually also their file/folder names, are replaced by random-looking data of roughly the same length), but other than that they still exist in that filesystem as they would without encryption, as normal files / symlinks / hardlinks / etc. 

### Block device encryption
Block device encryption methods, on the other hand, operate below the filesystem layer and make sure that everything written to a certain block device (i.e. a whole disk, or a partition, or a file acting as a virtual loop-back device) is encrypted. This means that while the block device is offline, its whole content looks like a large blob of random data, with no way of determining what kind of filesystem and data it contains. Accessing the data happens, again, by mounting the protected container (in this case the block device) to an arbitrary location in a special way.

## dm-crypt
dm-crypt is the standard device-mapper encryption functionality provided by the Linux kernel. It can be used directly by those who like to have full control over all aspects of partition and key management. The management of dm-crypt is done with the cryptsetup userspace utility. It can be used for the following types of block-device encryption: LUKS (default), plain.
* LUKS, used by default, is an additional convenience layer which stores all of the needed setup information for dm-crypt on the disk itself and abstracts partition and key management in an attempt to improve ease of use and cryptographic security.
* plain dm-crypt mode, being the original kernel functionality, does not employ the convenience layer. It is more difficult to apply the same cryptographic strength with it. When doing so, longer keys (passphrases or keyfiles) are the result.