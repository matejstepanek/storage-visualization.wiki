## dm-crypt
dm-crypt is the standard device-mapper encryption functionality provided by the Linux kernel. The management of dm-crypt is done with the cryptsetup command line interface. It can be used for the following types of block-device encryption: LUKS (default), plain.
* LUKS, used by default, is an additional convenience layer which stores all of the needed setup information for dm-crypt on the disk itself and abstracts partition and key management in an attempt to improve ease of use and cryptographic security.
* plain dm-crypt mode, being the original kernel functionality, does not employ the convenience layer. It is more difficult to apply the same cryptographic strength with it. When doing so, longer keys (passphrases or keyfiles) are the result.

LUKS is the standard for Linux block device encryption. In the following text by encryption we mean LUKS.