

# Debian
```
sudo apt install flex
sudo apt install texinfo
sudo apt install libgmp-dev
sudo apt install libmpfr-dev
sudo apt install libmpc-dev
```

Some gcc 12.x.x versions have a bad interaction with newer binutils which causes g++ build problems related to libiberty.
These older versions do work:
```
binutils-2.36.1
gcc-11.1.0
```


## vasm
   ...\vasm\Makefile
```
 # define STRUCT to enable support for struct/estruct
 CFLAGS = -c -std=c90 -O2 -pedantic -Wno-long-long -DUNIX $(OUTFMTS)  -DSTRUCT 
 make CPU=m68k SYNTAX=mot
```    


## srecord 1.64
```
 sudo apt install libtool-bin
 sudo apt install libboost-dev
 sudo apt install libgcrypt20
 sudo apt install libcrypto++-dev

 # even after installing above crypt libs config still unhappy, but it was at least then able to recommended adding --without-gcrypt 
 ./configure --prefix $HOME/opt/cross  --without-gcrypt
```



