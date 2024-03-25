# My Playground for the [rosco_m68k](https://github.com/rosco-m68k/rosco_m68k) 

The general setup is Windows 10 and Wsl 1 and to clone the github into a Windows folder (i.e. C:\dev\Git).

I followed the toolchain.md non-homebrew install steps substituting newer versions of gcc and binutils.


WSL bash terminal: cd to it 
```  
cd /c/dev/Git/boli_m68k/2.4/code/software/libs
make all
```
Note that to get Docker to work I altered the WSL settings so the path from Linux => Windows is "/c/..." instead of "/mnt/c/..."

Or more typically using Visual Studio:  Open Folder "c:\dev\Git\boli_m68k"