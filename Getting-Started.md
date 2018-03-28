* To help the LZChess project get stronger by running self-play training games
on your own computer, see Downloading the client and engine, 
and then Running the client for training. The LZChess project depends
on users like you donating their CPU and GPU time to improve!

* To use the LZChess engine, see Downloading the client and engine (client is optional),
and then Using the engine.

## Downloading the client and engine

### Windows

Right now there is not a single zip with all files together. You need to download
three separate pieces and put them all in the same folder. Two pieces are LZChess
specific, and one piece is from LZGo, the sister project LZChess is based on.

* Download the latest client.exe and lczero.exe:
  * https://github.com/glinscott/leela-chess/releases
* Download LZGo:
  * https://github.com/gcp/leela-zero/releases/download/v0.12/leela-zero-0.12-win64.zip
* Unzip LZGo, and copy LZChess client.exe and lczero.exe into the same folder.

## Running the client for training

Double click on client.exe. It will prompt for username and password, 
and account will be setup automatically and you are good to go!


### Missing MSVCP140.dll/ Weird exit code/ Client just shuts down
Download and install the VC Redistributable 2015 x64 here: 
https://go.microsoft.com/fwlink/?LinkId=746572

### Nothing is happening after I create my account ?

If this is the first time you are running the client, lczero has to tune your GPU for max performance, don't worry and just wait for about 5 minutes.

## Using the engine

* To use the engine you need to download one more file, the network weights.
These are being updated frequently, download the latest one from the top of the list here: 
  * http://lczero.org/networks
* Unzip the file and put it in the same folder as lczero.exe. 
For convenience you can rename the file latest.txt.
* Use this command line in your chess GUI
  * `lczero.exe -w latest.txt`
* If the engine doesn't work, open a Command Prompt window, cd to the directory of lczero, and run the same command as above. You can see the raw program output to help debug the problem.

## Support

Use [#88](https://github.com/glinscott/leela-chess/issues/88) for support.
