[Google Colaboratory](https://colab.research.google.com) (Colab) is a free machine learning education tool by Google -- a cloud Python notebook running on a personal VM with access to an NVIDIA Tesla K80 GPU, which you may use as you wish.

This example shows how to run an **LCZero client on the K80 GPU to contribute training games**. At ~1000 nps, a single K80 client is faster than a 16-core CPU Google Cloud server (50-60 nps/client/core). 

Note: Google offers **free and unlimited access to the GPU**, but each session will **stop running after 12 hours of use and need to be restarted**. You must also keep the tab open. More details are below.

## Running the GPU client

* Signed in to your Google account, open [Google Colab](https://colab.research.google.com).
* Click **New Notebook** -> **New Python 3 Notebook**. A blank notebook will open.
* Download the following [notebook file](https://drive.google.com/open?id=1nGIZyvmGdyOXGLnBGx0JqSSt6PsXeim1
) to your PC.
* **File** -> **Upload Notebook** and select the downloaded notebook file.
* When the uploaded notebook opens, click **Runtime** -> **Run All**, which will run each of the cells in order. This will take around 10 minutes to complete.

If everything has gone well, you should see similar output as shown in the image below. If you'd like to change your username/password, you can stop the last cell to stop the client, edit the command, and start it again. 
![Example working client](https://i.imgur.com/pdSgckZ.png)

Note: Google offers **unlimited access to the GPU**, but each session will **stop running after 12 hours of use and need to be restarted**. The animated spinning "stop" symbol will turn into a static red "play" symbol when the cell has stopped. You can restart with **Runtime** -> **Restart Runtime** followed by **Runtime** -> **Run All**. A simple macro would work to automate the restarting process. 

A session will also stop if you close the browser tab running colab (about ~1.5 hours after closing the tab). To insure the client runs for the full 12 hours, please keep the tab open.

## Troubleshooting
 * If you get a "core dumped" error when running the client, this means there are no GPUs available on Google Colab. Try restarting the runtime and trying again, or try again another time.
