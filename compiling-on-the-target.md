Sometimes it can be useful to compile simple programs on the target or check a program without having to spend time to figure out how to cross compile it. It needs some patients though...

First of all, make sure there is free space on the rootfs, see [machines](https://github.com/victronenergy/venus/wiki/machines). Available space can be checked with `df -h`
```
/opt/victronenergy/swupdate/resize2fs.sh
```

Thereafter run 
```
opkg update
opkg install packagegroup-core-buildessential
```
A working c, c++, make and autotools should now be installed on the target
```
printf '#include <stdio.h>\nint main()\n { \n puts("Hello, World!"); \n return 0; \n }' > hello.c
gcc hello.c -o hello
./hello
```