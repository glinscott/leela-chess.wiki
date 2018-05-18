This guide will allow you to have Leela Chess Zero clients running in the cloud in 10 minutes or less. These clients will run self-play training games and help make Leela stronger. This guide is aimed at everyone and assumes no technical understanding.

If you've never had Google Cloud account before then this is something you can do for free. (For more information about the free trial click [here](https://cloud.google.com/free/docs/frequently-asked-questions))! 

Note, that if you're on the free trial you will **NOT** be charged if you run out of credits and forget to stop the trial (see 'Do I pay anything for the free trial?' [here](https://cloud.google.com/free/docs/frequently-asked-questions)).

## Creating your free Google Cloud Account
Create a free account on [Google Cloud Platform](https://cloud.google.com/compute/).

Once you've created an account, navigate to [Google Cloud Compute](https://console.cloud.google.com/compute). In the interface, this is also listed as "Compute Engine."

## Create a VM
Here you should have the option to create a VM instance. Click **Create**.
On the **Create an instance** page you have many options. You can ignore most of these for now. Here are the ones you need to modify:
* **Machine type**:
    Here you can select your memory and number of CPUs. Click on the dropdown and select 8 vCPUs / 7.2GB memory / **n1-highcpu-8**. This will change the number of cores (CPUs) to 8 (the free trial maximum), and the allotted memory to 7.2 GB (the minimum). 

* **GPUs**
    If you wish to run a [GPU on your cloud instance](https://cloud.google.com/gpu/), you must first [request a quota upgrade](https://cloud.google.com/compute/quotas#requesting_additional_quota), since by default your free trial GPU quota is 0.  Once the admins grant you additional GPUs, select a [zone that contains GPUs](https://cloud.google.com/compute/docs/gpus/) and then follow the instructions to [add GPUs](https://cloud.google.com/compute/docs/gpus/add-gpus). To reduce the cost of the GPU, select a [pre-emptable instance](https://cloud.google.com/compute/docs/instances/create-start-preemptible-instance). For example, [selecting a Tesla K80 GPU costs only $0.22/hour](https://cloud.google.com/compute/pricing#gpus)

Note that you get $300 in credit free for the period of the free trial. With these settings, your virtual machine will cost about $150 per month ($165/month with 1 CPU and 1 GPU),  meaning the free trial will help you train Leela for about two whole months!

* **Boot disk**:
    Select 'Ubuntu 16.04 LTS'
            
Now click on the **'Management, disks, networking, SSH keys'** drop-down.
    Under **'Startup script'** copy and paste the following:
```
#! /bin/bash
mkdir /lczero
rm -rf /lczero/*
curl -s -L https://github.com/glinscott/leela-chess/releases/latest | egrep -o '/glinscott/leela-chess/releases/download/v.*/client_linux' | head -n 1 | wget --base=http://github.com/ -i - -O /lczero/client_linux
chmod +x /lczero/client_linux
git clone https://github.com/glinscott/leela-chess.git /lczero/leela-chess
apt-get -qq update
apt-get install -y cmake g++ libboost-all-dev libopenblas-dev opencl-headers ocl-icd-libopencl1 ocl-icd-opencl-dev zlib1g-dev
sed -i '0,/\*\//s//\*\/ #define FEATURE_USE_CPU_ONLY/' /lczero/leela-chess/src/config.h
make -j -C /lczero/leela-chess/src/
cp /lczero/leela-chess/src/lczero /lczero/lczero
```

If you choose to select a GPU, then your startup script should look like this:

```bash
#!/bin/bash
echo "Checking for CUDA and installing."
# Check for CUDA and try to install.
if ! dpkg-query -W cuda-9-0; then
  # The 16.04 installer works with 16.10.
  curl -O http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_9.0.176-1_amd64.deb
  dpkg -i ./cuda-repo-ubuntu1604_9.0.176-1_amd64.deb
  apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
  apt-get update
  apt-get install cuda-9-0 -y
fi
# Enable persistence mode
nvidia-smi -pm 1

echo "Installing Leela Chess Zero prereqs"
apt-get -qq update
apt-get install -y --fix-missing --no-install-recommends cmake nvidia-cuda-toolkit  git libboost-all-dev libopenblas-dev linux-headers-generic nvidia-384 nvidia-opencl-dev nvidia-opencl-icd-384 opencl-headers zlib1g-dev clinfo

echo "Installing Leela Chess Zero"
rm -rf /lczero
mkdir -p /lczero
git clone https://github.com/glinscott/leela-chess.git /lczero/leela-chess
cd /lczero/leela-chess && \
    git submodule update --init --recursive && \
    mkdir -p build && \
    cd build && cmake .. && \
    make -j $(nproc)  && \
    cp lczero /lczero

echo "Downloading lczero client"
curl -s -L https://github.com/glinscott/leela-chess/releases/latest | egrep -o '/glinscott/leela-chess/releases/download/v.*/client_linux' | head -n 1 | wget --base=http://github.com/ -i - -O /lczero/client_linux && chmod +x /lczero/client_linux

echo "Optimizing leelaz_opencl_tuning"
echo '0;XgemmBatched;192;16;192;16; -DKWG=32 -DKWI=8 -DMDIMA=8 -DMDIMC=8 -DMWG=32 -DNDIMB=8 -DNDIMC=8 -DNWG=16 -DSA=0 -DSB=1 -DSTRM=1 -DSTRN=0 -DVWM=4 -DVWN=2;OpenCL: NVIDIA Corporation Tesla K80 @ 823MHz' > /lczero/leelaz_opencl_tuning


echo "Running Leela Chess Zero"
cd /lczero && screen -m -d ./client_linux --user "Google Cloud GPU" --password cloudgpu --gpu 0 
```
**Note** that the text to echo into `leelaz_opencl_tuning` is specific to the Tesla K80 GPU. If you select another GPU, you will need to run `lczero --weights weights.txt --full-tune --tune-only` to determine what the optimal tuning should be.  Also note that you don't need to ssh into your instance, since it is already running `lczero` If you wish to see the games it is playing, you can add the `--debug` flag to `client_linux`.  Also you may want to change the "Google Cloud GPU" username and password to your own username and password so you can see how many games you are contributing on the [LCZero page](https://lzcero.org)

And that's most of the hard work done. Now grab yourself a drink while the VM boots up and the startup script runs (which should take around 3-5 minutes).

## Starting Leela Chess Zero on your VM
Once your instance has built itself, you can now SSH into the VM. To do this, click on the **'SSH'** button on the **'VM Instances'** page. This should open up a terminal window for you where you're able to communicate with your VM.
If you're logging into the instance for the first time then there is one thing you need to do.
1. Run the command `sudo cp -r /lczero/* .` (with the full stop included).

If you get the error: `lczero: no such file or directory`, then the script probably hasn't finished running. If this happens then just wait a couple of minutes and run the commands like you're logging in for the first time again.

## Running the clients persistently
First, to check that everything is working, run `./client_linux`. You will be prompted to create a username and password. This username will allow you to track the number of games you've contributed on the main page.

Wait a few seconds, and you'll see some startup text appear, and then after a few more seconds you'll see a line that begins "info depth..." and contains a list of chess moves. If you see this, then everyone is working properly. Success! 

You'll now want to start the client persistently, so you can exit the SSH window and the the client will play training games without any input from you. To do this, first exit the current client by pressing control-C.

To start the client running persistently, run `nohup ./client_linux &`. This will run the client in the background so you'll be able to close the terminal session and the client will continue to run. Each time you run this command a new client will start running and on your VM. With the above settings you will be able to run 7 clients simultaneously, so enter the command 6 more times.

 To see how many clients you have running you can use the command `jobs -l`. This should show you the clients along with their ID.
 To stop any of these clients use `kill JOB_ID` where JOB_ID is the 4-5 digit ID found when using `jobs -l`. (If you have reconnected after logging out use `ps ax | grep client_linux` instead.)

## Monitoring your VMs performance
You can monitor your VMs by double clicking on your instance name on the **'VM instances'** page. This will direct you to the **'VM Settings'** page where you can see how much of your instances CPU is being used up (along with many other things). With 7 clients, you should be at about 90% CPU. 

## Monitoring your contributed games

After about 20-30 minutes, games from your clients will complete. After this happens, you'll be able to see the number of games you've contributed on the main page, lczero.org. To do this, navigate to the main page and ctrl-f for the username you entered earlier.

That's it! You can close all the windows and go on with your life. You will continue contributing training games until your free trial runs out.

Occasionally, bugs or client version updates will require the client to be restarted. You can check to see if this is needed by monitoring the main page. At the time of writing, the client is on version 6. If a new version is released, simply delete the current instance on Google Cloud and repeat the steps above. 

## Preemptible VM Instances
Users who want to maximize their Google Cloud credits should use "preemptible" instances, which Google offers at an **~80% discount**. The downside is that Google can turn off these instances when they please, and each instance will only run for a maximum 24 hours before being turned off. 

However, restarting the preemptible instance after a shutdown is a 1-click operation from the Google management page (or one command using Google Cloud Shell) -- the disk and instance do not get deleted, just turned off.

Add the following two lines to the above startup script for your preemptible instance. This will **automatically start 8 LCZero clients on starting the VM**, so you do not need to SSH. Restarting the VM will also upgrade you to the latest LCZero version. 
```
cd /lczero
for i in {1..8}; do screen -dm ./client_linux -user XXX -password XXX; done
```

## Running on Microsoft Azure
The scripts above can also be used with Azure, Microsoft's version of Google Cloud. Azure has [$200 in free trial credits](https://azure.microsoft.com/en-us/offers/ms-azr-0044p/) for new users, but be aware that they expire in 1 month. 

**Warning**: It appears Microsoft will **disable Azure accounts for TOS violation for constant 100% CPU usage**. This has not been reported with Google Cloud. If you want to try Azure even with this warning, try limiting overall CPU usage to <=25% per server (one client on a 4-core server) to avoid detection. 

The following is a simple guide to Azure's interface:

1. Go to the Azure dashboard after signing up.
2. Click "Create a Resource". Search for "Ubuntu 16.04 LTS," select it, and click Create. 
3. Put in a random name, user/password of your choice, resource group name of your choice, and region.
4. Choose F- or F_v2-series server (these have the fastest CPU).
5. Click OK for optional features tab, and click Create to deploy.
6. Once deployed, click the VPS tile, copy IP address, and use an SSH client like PuTTY to login to your server: `ssh <user>@<ip>`. Once logged in, type `sudo -s` to become the root user. Open the nano text editor and create a file called "script" with `nano script`. Using right-click menu (not keyboard shortcut), Paste the Google Cloud "Startup script" in the first section above into nano, `CTRL-X` to exit and `Y` to save. Type `./script` to run the script and install everything. Then, everything proceeds as above in the "Starting Leela Chess Zero" section. 