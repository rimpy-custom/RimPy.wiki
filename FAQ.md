### To disable status bar help in development requests, add next line to Manual section of config.ini file: 
disableDonationsNotification = True

### I get "ERROR! Download item failed <numbersblahblah> (I/O Operation failed)" when using RimPy Downloader, how can I fix that?
Reinstall SteamCMD: delete SteamCMD folder and resetup it in RimPy. Also never run Hamachi when using downloader!

### Main RimPy window is white/blank after program startup
You GPU is too old and do not support OpenGL 2 functions. Check if you have opengl32sw.dll on your system and put in the same folder as Rimpy.exe. If you do not have it on your PC, try to get it from here:  
[http://download.qt.io/development_releases/prebuilt/llvmpipe/windows/opengl32sw-32.7z](http://download.qt.io/development_releases/prebuilt/llvmpipe/windows/opengl32sw-32.7z)

### [Linux] I get "error while loading shared libraries: libpcre.so.3: cannot open shared object file: No such file or directory"
Create RimPy.sh file in RimPy folder (with rights chmod +x):   
`#!/bin/bash`   
`LD_PRELOAD="libpcre.so.3:$LD_PRELOAD" ./RimPy`