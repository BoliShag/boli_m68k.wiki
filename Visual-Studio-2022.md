# Various Tidbits
Once you've opened the top project folder VS does a number of thing in support of open folder development:

* Creates a CppProperties.json file which influences how well (or poorly) Intellisense works.
* Creates a .vs folder surfaced as "Local Settings" in the Solution Explorer. Of interest there is the "tasks.vs.json" file.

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

Do NOT add it to the GIT .ignore. That's seems to cause VS to disregard its contents, breaking intellisense.

## tasks.vs.json
Generally, you right-click Makefile solution items and the below will append 68k gcc specific build actions.
```
{
  "version": "0.2.1",
  "tasks": [
    {
      "taskLabel": "gcc-68k LIBS make install",
      "appliesTo": "code/software/libs/Makefile",
      "type": "launch", "contextType": "custom", "inheritEnvironments": [ "gcc_68k" ], "workingDirectory": "${fileDirname}",
      "command": "wsl", "args": [ "-e bash -lic \u0022export LC_CTYPE=C; make install\u0022" ]
    },
    {
      "taskLabel": "gcc-68k LIBS make install Rev1X",
      "appliesTo": "code/software/libs/Makefile",
      "type": "launch", "contextType": "custom", "inheritEnvironments": [ "gcc_68k" ],
      "workingDirectory": "${fileDirname}",
      "command": "wsl", "args": [ "-e bash -lic \u0022export REVISION1X=1; export LC_CTYPE=C; make install\u0022" ]
    },
    {
      "taskLabel": "gcc-68k make",
      "appliesTo": "Makefile",
      "type": "launch", "contextType": "custom", "inheritEnvironments": [ "gcc_68k" ],
      "workingDirectory": "${fileDirname}",
      "command": "wsl", "args": [ "-e bash -lic \u0022export LC_CTYPE=C; make all\u0022" ]
    },
    {
      "taskLabel": "gcc-68k make Rev1X",
      "appliesTo": "Makefile",
      "type": "launch", "contextType": "custom", "inheritEnvironments": [ "gcc_68k" ],
      "workingDirectory": "${fileDirname}",
      "command": "wsl", "args": [ "-e bash -lic \u0022export REVISION1X=1; export LC_CTYPE=C; make all\u0022" ]
    },
    {
      "taskLabel": "gcc-68k clean",
      "appliesTo": "Makefile",
      "type": "launch", "contextType": "custom", "inheritEnvironments": [ "gcc_68k" ],
      "workingDirectory": "${fileDirname}", 
      "command": "wsl", "args": [ "-e bash -lic \u0022export LC_CTYPE=C; make clean\u0022" ]
    },
    {
      "taskLabel": "gcc-68k dir",
      "appliesTo": "*",
      "type": "launch", "contextType": "custom", "inheritEnvironments": [ "gcc_68k" ],
      "workingDirectory": "${fileDirname}",
      "command": "${env.COMSPEC}", "args": [ "dir" ]
    }
  ]
}
```

Keep in mind:
* Do NOT right-click a solution item and select "Configure Tasks"! This will try to add a new entry to the above, 
but it will likely clobber the above contents without warning or any chance to save it or recover. The JSON serializer in this case seems to give up quickly if its not in its expected format (line-breaks, no comments, etc) and then just plops a single new entry in place of existing content. I prefer the denser formatting in the above. Although you can comment out stuff with // and the reading/loading seems happy enough, just not round-tripping it when it tries add a entry.
* The build related commands generally invoke wsl to run one linux bash command line (-e).  
* The "-lic" tells bash to import its normal scripts (so the $PATH is setup), execute one command and exit.  
* The command line is enclosed in quotes (\u0022) and you can seem to have any number of semi-colon separated actions.  
* "args" a JSON array but breaking up the monolithic line into space separated array items doesn't not seem to work due to how the piping between wsl.exe and the linux terminal handle single and double quotes. 
* The VS Output Window doesn't like the type of unicode characters that the gcc compilers uses in error and warning diagnostics. So the "export LC_CTYPE=C" is added so VS gets back plain old ascii instead.
* The "workingDirectory": "${fileDirname}"  -> the path to the right-clicked item's folder
* Save a copy of it somewhere after you make changes.
