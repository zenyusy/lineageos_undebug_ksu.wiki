1. unlock, flash Lineage OS
2. install `KernelSU_Next.apk`
3. patch Lineage OS `init_boot.img`, choose by kernel version 6.1, not Android version
4. `fastboot flash init_boot kernelsu_patched_yyyymmdd_xxx.img`
5. check LKM working
6. download Wild AK3 Ace 5 kernel
7. install **fatalcoder524/KernelFlasher** apk
8. grant root to _KernelFlasher_: view, flash the AK3 kernel; do not flash bundled Sufs4Ksu. reboot
9. install module **sidex15/susfs4ksu-module**. reboot 