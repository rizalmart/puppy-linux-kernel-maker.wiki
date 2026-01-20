Puppy Linux kernel is a linux kernel used on puppy linux distributions.

## How Puppy Linux kernel differs from other kernel distributions?
1. Mandatory builtin
> * Layered filesystem drivers such as AUFS or OverlayFS
> * Filesystem drivers
2. Required to be builtin
> * Storage controller drivers
> * IDE, SATA, and USB mass storage drivers
> * Keyboard input drivers
3. Its kernel modules are stored in squashfs image file as module. Which is processed by the Puppy Linux initrd init script.