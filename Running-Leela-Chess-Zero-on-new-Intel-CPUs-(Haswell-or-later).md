If you have an newer intel CPU and no dedicated GPU, you can boost your nps by using Intel's Math Kernel Library.

1) Head over to https://software.intel.com/en-us/mkl
2) Register
3) Download the MKL libraries for Windows
4) Install the package
5) You only need the Intel MKL core libraries for C/C++ for Intel 64 (if you are on a 64-bit machine), so you can uncheck everything else

![Example](https://imgur.com/a/hHEtCKc)

6) Go to your installation directory (usually C:\Program Files (x86)\IntelSWTools\compilers_and_libraries_2018.2.185\windows\redist\intel64_win\mkl) and find three dlls: mkl_avx2.dll, mkl_core.dll, and mkl_sequential.dll
7) Copy them to your cpu-win folder (where you extracted cpu-win stuff)
8) Extract and replace lczero.exe with the one from (https://github.com/glinscott/leela-chess/releases/download/v0.9rc1/lczero_v0.9_avx2_mkl.zip)
9) Run client.exe