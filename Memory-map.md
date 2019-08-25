**Please note this probably applies only to the RAQ550**

| Starting Address  | Size | Name             | Description                            |
| ----------------- |:----:| ---------------- | -------------------------------------- |
| 0x00100000 (1MB)  |      | RAM_LINUX_LOAD   | Linux Kernel base address              |
| 0x01000000 (16MB) | 6MB  | RAM_DECOMP_AREA  | Buffer for decompressing kernel        |
| 0x01600000 (22MB) | 1MB  | RAM_MONITOR_CODE | Monitor                                |
| 0x01700000 (23MB) | 4MB  | RAM_SERIAL_LOAD  | Space for kernel loading (all methods) |
| 0x01B00000 (27MB) | 5MB  | RAM_HEAP_SPACE   | Heap space                             |
| 0x01F00000 (31MB) | 1MB  |                  | Stack                                  |

``RAM_LINUX_LOAD`` is the memory area where the Linux kernel is relocated for starting it.

``RAM_DECOMP_AREA`` is the output buffer used for decompressing the kernel. Its maximum size determines the maximum uncompressed size of the kernel that can be loaded.

``RAM_MONITOR_CODE`` is the address where the Monitor application is loaded. This is outside of our scope.

``RAM_SERIAL_LOAD`` is the buffer used for loading a kernel. No matter how you load the kernel (i.e. serial terminal, netboot, disk) this is used. The size of this area determines the maximum size of the compressed kernel.
``RAM_HEAP_SPACE`` is the memory used as heap for the firmware.
