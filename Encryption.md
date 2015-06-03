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


pokus