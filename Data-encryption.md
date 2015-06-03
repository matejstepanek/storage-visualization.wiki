Defined as encrypting only the user's data itself (often located within the \texttt{/home} directory or on removable media like a data DVD), data encryption is the simplest and least intrusive use of disk encryption but has some significant drawbacks.

In modern computing systems there are many background processes that may cache/store information about user data or parts of the data itself in non-encrypted areas of the hard drive like:
* swap partions - potential remedies: disable swapping or use encrypted swap as well
* /tmp (temporary files created by user applications) - potential remedies: avoid such applications or mount /tmp inside a ramdisk
* /var (log files and databases and such; for example mlocate stores an index of all file names in /var/lib/mlocate/mlocate.db)