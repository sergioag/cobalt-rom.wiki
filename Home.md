Welcome to the cobalt-rom wiki!

This is an attempt at improving the Cobalt firmware used on old Sun Cobalt servers. I'm targeting the Sun Cobalt RAQ550, since it's the only one I have. Maybe this can work on older systems, but I don't know.

To build the firmware you need:
- This repository
- My cobalt-rom-linux repository (see the Wiki on that repo for instructions on how to prepare the source tree before proceeding).
- A system running RedHat Linux 6.2 (note: NOT RedHat Enterprise Linux 6.2. I'm talking about the old RedHat Linux from circa 1999). I use the server installation, but the workstation one should also do. Make sure the kernel-headers RPM is installed.
- Nasm 0.98 RPM (which you can get [here](https://cdn.kernel.org/pub/dist/superrescue/v1/RPMS/nasm-0.98-1.i386.rpm))

Once you're sure you meet all the requirements, please proceed to the [build instructions](https://github.com/sergioag/cobalt-rom/wiki/Building).