# Various Tidbits
Once you've opened the top project folder VS does a number of thing in support of open folder development:

Creates a CppProperties.json file which influences how well (or poorly) Intellisense works.

Creates a .vs folder surfaced as "Local Settings" in the Solution Explorer. Of interest there is the "tasks.vs.json" file.

## CppProperties.json

```{
  "configurations": [
    {
      "inheritEnvironments": [
        "mingw_32"
      ],
      "name": "gcc_68k",
      "includePath": [
        "\\\\wsl.localhost\\Ubuntu-22.04\\home\\boli\\gcc-11.4.0\\gcc\\ginclude",
        "${workspaceRoot}\\code\\software\\libs\\build\\**",
        "${workspaceRoot}\\code\\firmware\\rosco_m68k_firmware\\include",
        "${workspaceRoot}\\code\\firmware\\rosco_m68k_firmware\\kernel\\include",
        "${workspaceRoot}\\..\\ginclude"
      ],
      "intelliSenseMode": "linux-gcc-x64",
      "environments": [
        {
          "MINGW32_ROOT": "C:\\gcc\\msys32\\mingw32",
          "BIN_ROOT": "${env.MINGW32_ROOT}\\bin",
          "FLAVOR": "x86_64-w64-mingw32",
          "TOOLSET_VERSION": "9.1.0",
          "PATH": "${env.MINGW32_ROOT}\\bin;${env.MINGW32_ROOT}\\..\\usr\\local\\bin;${env.MINGW32_ROOT}\\..\\usr\\bin;${env.MINGW32_ROOT}\\..\\bin;${env.PATH}",
          "INCLUDE": "${workspaceRoot}\\code\\software\\libs\\build\\include;\\\\wsl.localhost\\Ubuntu-22.04\\home\\boli\\gcc-11.4.0\\gcc\\ginclude;"
        }
      ]
    }
  ]
}
```
At one point I got the impression that the first "includePath" entry didn't seem to work (VS trying to traverse the wsl.localhost thing?) which is why I copied the ginclude folder to a sibling location and added the last entry.

In the "environments" section not much seems to matter except for "INCLUDE" 

## tasks.vs.json


