* To help the LZChess project get stronger by running self-play training games
on your own computer, see Downloading the client and engine, 
and then Running the client for training. The LZChess project depends
on users like you donating their CPU and GPU time to improve! 

* For a midrange or above GPU, you will need to execute the client twice to fully utilize. A 1080 Ti requires 3. For CPU contributors, you have to execute client once for each core you want to use, so a quad core would use 4 (but maybe less if also contributing with GPU in parallel and hyperthreading isn't enough to maintain your game rate).

* To use the LZChess engine, see Downloading the client and engine (client is optional),
and then Using the engine.

## Downloading the client and engine

### Windows

* Download the latest client.exe and lczero.exe, it comes with the needed dlls:
  * https://github.com/glinscott/leela-chess/releases
* You may also need to download and install the VC Redistributable 2015 x64 here: 
https://go.microsoft.com/fwlink/?LinkId=746572 Many other programs rely on this
library so you may have it already.

### Mac OS X

* Get the latest version of `client_mac`: [Download it](https://github.com/glinscott/leela-chess/releases) or [build it yourself](https://github.com/glinscott/leela-chess/blob/master/go/src/client/).
  * Note that you will need to download the client using another browser than Safari, or else you will get a `.dms` file which will not work.
* Next, you'll have to compile lczero. To do this you will need [git](https://git-scm.com/downloads) and [homebrew](https://brew.sh/).

* First, clone the repo  
`git clone https://github.com/glinscott/leela-chess.git`
* then cd into the sources  
`cd leela-chess/src`
* The GPU version is bugged for now on mac, so you'll have to compile using cpu only. To do this open "config.h".  
`nano config.h`  or  `open -a TextEdit config.h`
* And add `#define FEATURE_USE_CPU_ONLY` at the top of the file.  
* (nano) Write the file `Ctrl+X` then it will ask for confirmation say `y` for yes then `Enter`
* (TextEdit) Paste the line and `Cmd+S`
* Install the boost library   
`brew install boost`
* Make !  
`make`
* Your lczero executable (located at `leela-chess/src/lczero`) is ready, put it in the same folder as client_mac
* Then you need to cd into the same folder as client_mac and lczero.
* Now run the client!
`chmod +x client_mac && ./client_mac`

### Linux

* Get the latest version of `client_linux`: [Download it](https://github.com/glinscott/leela-chess/releases) or [build it yourself](https://github.com/glinscott/leela-chess/blob/master/go/src/client/).

* Next, you'll have to compile lczero. To do this you will need git.  
`sudo apt-get install git-all`

* First, clone the repo  
`git clone https://github.com/glinscott/leela-chess.git`
* then cd into the repo  
`cd leela-chess`
* Import missing gtest folder  
`git submodule update --init --recursive`
* To make a CPU only lczero, you will need to do this modification. 
  * cd into the sources `cd src`
  * open "config.h". `nano config.h` 
  * And add `#define FEATURE_USE_CPU_ONLY` at the top of the file.  
  * Write the file `Ctrl+X` then it will ask for confirmation say `y` for yes then `Enter`
  * Come back to main folder `cd ..`
* Install dependencies  
`sudo apt install libboost-all-dev libopenblas-dev opencl-headers ocl-icd-libopencl1 ocl-icd-opencl-dev zlib1g-dev`
* Check OpenCL compatibility  
`sudo apt install clinfo && clinfo`
* Build and make  
`mkdir build && cd build`  
`cmake ..`  
`make`  
* Your lczero executable (located at `leela-chess/build/lczero`) is ready, put it in the same folder as client_linux
* Then you need to cd into the same folder as client_linux and lczero.
* Now run the client!  
`chmod +x client_linux && ./client_linux`

## Running the client for training

Double click on client.exe. It will prompt for username and password, 
and account will be setup automatically and you are good to go!


### Missing MSVCP140.dll/ Weird exit code/ Client just shuts down
Download and install the VC Redistributable 2015 x64 here: 
https://go.microsoft.com/fwlink/?LinkId=746572

### Nothing is happening after I create my account ?

If this is the first time you are running the client, lczero has to tune your GPU for max performance, don't worry and just wait for about 5 minutes.

## Setting up Leela (to play with Leela) in your computer(windows version)
* Currently Arena chess 3.5.1 is the best GUI to install Leela as it supports command line
1. Download Arena 3.5.1, it is free.
http://www.playwitharena.com/?Download:Arena_3.5.1
2. Download Leela GPU or CPU.
 https://github.com/glinscott/leela-chess/releases
3. Download  the network weights.
These are being updated frequently, download the latest one from the top of the list here: 
  * http://lczero.org/networks
* Unzip the file and put it in the same folder as lczero.exe. 
For convenience, you can rename the downloaded file name to "latest"
![](https://user-images.githubusercontent.com/22065315/38469271-8f054cb6-3b84-11e8-916e-d67ed55c2558.PNG)

* Set up in Arena, Engine--->Install new engine-->choose Leela--> Engine type is Uci. 
* After setting up Engine,Engine---> Engine management, click Details, type "-w latest" in command line box.
![](https://user-images.githubusercontent.com/22065315/38463425-34cada60-3b2d-11e8-9b78-21f557f22ab5.PNG)
* Use this command line in your chess GUI (Mac)
  * `./lczero -w latest.txt` (Mac)
* (Windows) If the engine doesn't work, open a Command Prompt window, cd to the directory of lczero, and run the same command as above. You can see the raw program output to help debug the problem.

## Optimising your setup

Please note, you can run more than one instance of client.exe at the same time - which will speed up game creation.

For example, in the CPU version, you simply run client.exe multiple times and leave them running simultaneously.

## Support

Join the [discord](https://discord.gg/pKujYxD) for quick help, it is usually very active.