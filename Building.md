Assuming you meet the requirements noted in [in the homepage](https://github.com/sergioag/cobalt-rom/wiki), building is pretty straightforward:

1. In the cobalt-rom folder, create a symlink named ``linux`` pointing to the source tree of the kernel you previously prepared. For example:

`ln -s ../cobalt-rom-linux linux`

2. Run ``make``. The output should be something like this:

```buildinfo.mk: done
romconf.h: done
rom.mk: done
tools/buildbin: done
tools/raw2hex: done
tools/romcsum: done
cobalt.logo: done
x86/romsig.txt: done
x86/common/: done
x86/monitor/: done
x86/ramcode/: done
x86/romcode/: done
x86/microcode/: done
x86/cobalt-x86.rom
sections:
    1: romsig.txt : 0x00000000 - 0x0000005f (95 bytes)
    2: ramcode/ramcode : 0x00000280 - 0x0000cddc (52060 bytes)
    3: romcode/romcode : 0x0000d000 - 0x0000fff3 (12275 bytes)
-------------------------------
Total       : 65536 bytes.

cobalt_romfs/co_mkfs: done
cobalt_romfs/co_ls: done
cobalt_romfs/co_touch: done
cobalt_romfs/co_cpto: done
cobalt_romfs/co_cpfrom: done
cobalt_romfs/co_cat: done
cobalt_romfs/co_mkdir: done
cobalt_romfs/co_rm: done
cobalt_romfs/co_rmdir: done

ROM: cobalt-1M-flat.rom
     adding file 'x86/monitor/monitor.bz2' as 'monitor.bz2' (72145 bytes)
     adding file '/usr/src/public_sources/cobalt/cobalt-rom/linux/vmlinux.bz2' as 'vmlinux.bz2' (773326 bytes)
     cobalt-1M-flat.rom created (1048576 bytes)

ROM: cobalt-1M.rom
     adding file 'x86/monitor/monitor.bz2' as 'monitor.bz2' (72145 bytes)
     adding file '/usr/src/public_sources/cobalt/cobalt-rom/linux/vmlinux.bz2' as 'vmlinux.bz2' (773326 bytes)
     cobalt-1M.rom created (1048576 bytes)

ROM: cobalt-2M-flat.rom
     adding file 'x86/monitor/monitor.bz2' as 'monitor.bz2' (72145 bytes)
     adding file '/usr/src/public_sources/cobalt/cobalt-rom/linux/vmlinux.bz2' as 'vmlinux.bz2' (773326 bytes)
     cobalt-2M-flat.rom created (2097152 bytes)

ROM: cobalt-2M.rom
     adding file 'x86/monitor/monitor.bz2' as 'monitor.bz2' (72145 bytes)
     adding file '/usr/src/public_sources/cobalt/cobalt-rom/linux/vmlinux.bz2' as 'vmlinux.bz2' (773326 bytes)
     cobalt-2M.rom created (2097152 bytes)

ROM: cobalt-4M-flat.rom
     adding file 'x86/monitor/monitor.bz2' as 'monitor.bz2' (72145 bytes)
     adding file '/usr/src/public_sources/cobalt/cobalt-rom/linux/vmlinux.bz2' as 'vmlinux.bz2' (773326 bytes)
     cobalt-4M-flat.rom created (4194304 bytes)
```

That leaves out the following output files:

* cobalt-1M-flat.rom
* cobalt-1M.rom
* cobalt-2M-flat.rom (this one is used for RAQ550)
* cobalt-2M.rom
* cobalt-4M-flat.rom
