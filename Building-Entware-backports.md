Realization:  much stuff may not build at all... lots of aging packages written for 2.4 and 2.6 kernels...
Take-away:  build the most important packages... better than having none...

-1. Reminder : re-enable make in the .config (it did build)
0. This is my experimental method, not maurerr's ... I don't think he has an updated repo of the toolchain..
1. Clone Entware-ng
2. replace feeds.conf with maurerr's feed.conf
3. make/symlinks
4. replace old package/nettle with 3.4 or newer & fix /toolchain/config/libubactrace
5. use attached config -> .config :  disabled the following and more
   1.   xz and lzma
   2.   bash 5  (maybe bash 4 would have worked... https://github.com/Entware/entware-ng-packages/blob/master/utils/bash/Makefile)
   3.   python 3 
   4.   libboost-iostream
   5.   mariadb-client?
   10.   and a lot of other stuff (kernel 2.6. problems?)
6. caution: toolchain had some odd behaviors:  I had bash and xz disabled (checked by make menuconfig and manually) but it still insisted on trying to build them.  I had to disable the Makefile -> Makefile-disabled
