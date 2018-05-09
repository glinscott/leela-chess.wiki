If you have an newer intel CPU and no dedicated GPU, you can boost your nps by using Intel's Math Kernel Library. Please note that you should keep track of your CPU temperature especially if you have an older Haswell CPU. Task Manager and [HWInfo64](https://www.hwinfo.com/download.php) are great tools for tracking resource usage.

1) Head over to https://software.intel.com/en-us/mkl
2) Register
3) Download the MKL libraries for Windows
4) Install the package
5) You only need the Intel MKL core libraries for C/C++ for Intel 64, so you can uncheck everything else

![lol](https://i.imgur.com/YcIVkKp.png)

6) Go to your installation directory (usually C:\Program Files (x86)\IntelSWTools\compilers_and_libraries_2018.2.185\windows\redist\intel64_win\mkl) and find three dlls: mkl_avx2.dll, mkl_core.dll, and mkl_sequential.dll
7) Copy them to your cpu-win folder (where you previously extracted cpu-win stuff)
8) Extract and replace lczero.exe with the one from lczero_v0.9_avx2_mkl.zip (https://github.com/glinscott/leela-chess/releases/download/v0.9rc1/lczero_v0.9_avx2_mkl.zip)
***

9) Run client.exe
***

***
* 
***
