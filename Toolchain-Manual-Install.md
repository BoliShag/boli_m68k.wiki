

#Debian

##vasm
   ...\vasm\Makefile
       # define STRUCT to enable support for struct/estruct
       CFLAGS = -c -std=c90 -O2 -pedantic -Wno-long-long -DUNIX **-DSTRUCT** $(OUTFMTS)
    


##srecord 1.64
   sudo apt install libboost-dev
   sudo apt install libgcrypt20
   sudo apt install libcrypto++-dev
   sudo apt install libtool-bin
   # after installing above crypt libs config still unhappy, but it recommended --without-gcrypt 
   ./configure --prefix $HOME/opt/cross  --without-gcrypt




