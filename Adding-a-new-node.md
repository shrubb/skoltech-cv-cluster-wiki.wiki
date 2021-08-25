[*Back to Index*](.)

How we did it in August 2021:

* Install Ubuntu 20.04:
  * Disable Secure Boot.
  * On installing, choose "enable proprietary drivers".
  * On creating a new user, **don't use** your existing credentials! Instead, create a temporary account (e.g. `tmp.admin`) and delete it when done.
* `sudo apt install gcc htop lm-sensors ssh`.
* Make sure the node can reboot autonomously, without actions from user/GUI. That is, after `sudo reboot` over ssh, you should be able to ssh into it again soon.
* Just in case, install CUDA 11.2 *(the version isn't essential, but it's good to have identical software across nodes)*:
  * Select "deb (network)" [here](https://developer.nvidia.com/cuda-downloads).
  * Follow the instructions there, but at the last step install `cuda-11-2`. This will also install latest NVIDIA drivers.
  * Edit `/etc/environment` and prepend `PATH` with `/usr/local/cuda-11.2/bin:` (see "Post-installation Actions" [here](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)).
  * Remember that CUDA is just another library. There's really no need for a system-wide CUDA, any user should be able to install any CUDA for themselves without sudo.
* If the node has useful disk space to share over NFS (normally it won't), do share it:
  * `sudo apt install nfs-kernel-server nfs-common`
  * 
* ... (TODO)
* Edit `/etc/adduser.conf` to have `DSHELL=/bin/bash` and **`DHOME=/nfs/hpc-2`**.

[*Back to Index*](.)