MugenHook is distributed as an .ASI extension file, there is no way for M.U.G.E.N to detect these kind of files, we need an external solution. You need to use Ultimate ASI Loader by ThirteenAG (https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases). M.U.G.E.N is a 32bit application, that is why you should download the file without _x64 suffix. 

_NOTE: Even if you have a 64bit operating system, do not use the x64 version, it will not be compatible._



After downloading the file, extract the .zip file in your main mugen folder (main folder beign the place where executable is) You will find dinput8.dll there, rename the file to ddraw.dll, as that is the library M.U.G.E.N can detect. Make sure that ddraw.dll is near the executable!


_NOTE: Check if you do not have enabled hide known extensions feature, if you do, remember that there is no need to add .dll suffix in just that case, else if the file by default shows up with the .dll extension in name, just do the thing above._


Download latest release of MugenHook from releases section in Code tab (first tab), if you do use Windows XP, download _xp version. Place folder (cfg) and all files (.ini/asi/txt) in your main mugen folder.