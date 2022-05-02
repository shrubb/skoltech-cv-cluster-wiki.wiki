How we did it in August 2021:

1. Install Ubuntu 20.04:
    * In BIOS setup, disable Secure Boot and any kind of "Fast boot".
    * On installing, pick "minimal installation" and disable proprietary drivers by unticking "install third-party software for graphics ...".
    * Make sure to install in UEFI mode. (1) Ideally, the Live USB should have been created in a UEFI system; (2) you should boot from USB via UEFI, not Legacy (to verify: open the terminal, the directory `/sys/firmware/efi` must exist); (3) choose "Something else" to partition disks manually, click "new partition table"; then allocate first 300 MB for "logical"/"EFI system partition", last 32 GB (or whatever is the size of your RAM) for "swap partition", and the rest in the middle for "primary"/"ext4"/"mount point /".
    * When asked for a username, **don't use** your name! Instead, create a temporary account (e.g. `tmp-admin`) and delete it when done.
    * "Computer name" should be in line with other names of the cluster, for example "ws-07".
1. Install vital & common packages:
    * `sudo apt update && sudo apt upgrade`
    * `sudo apt install ssh git gcc htop lm-sensors nfs-kernel-server nfs-common autofs libopenblas0 ffmpeg imagemagick curl`.
1. Make sure the node can reboot autonomously, without actions from user/GUI. That is, after `sudo reboot` over ssh, you should be able to ssh into it again soon.
    * In particular, untick everything like "Wait for F1 on error" in BIOS.
1. Just in case, install CUDA 11.2 *(the version isn't essential, but it's good to have identical software across nodes)*:
    * Select "deb (network)" [here](https://developer.nvidia.com/cuda-downloads).
    * Follow the instructions there, but at the last step install `cuda-11-2`. This will also install latest NVIDIA drivers. In case of package conflicts, run `sudo apt purge "nvidia-*" "libnvidia-*"`.
    * Edit `/etc/environment` and prepend `PATH` with `/usr/local/cuda-11.2/bin:` *(more info: "Post-installation Actions" [here](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html))*.
    * Remember that CUDA is nothing more than another library. In fact, there's really no need for a system-wide CUDA, any user can install any CUDA for themselves without sudo provided that it supports the current system-wide NVIDIA driver.
    * Prevent Ubuntu from automatically updating the NVIDIA driver: edit `/etc/apt/apt.conf.d/50unattended-upgrades` and add these two lines to the `Unattended-Upgrade::Package-Blacklist` section:
    ```
    Unattended-Upgrade::Package-Blacklist {
        "(lib)?nvidia-";
        "xserver-xorg-video-nvidia";
    ```
1. Assign this node a DNS name, for example `ws-07.skoltech.ru`:
    * Here, "ws-07" is the "Computer name" (aka hostname) that you chose during Ubuntu installation.
    * Run `ip addr`.
    * For the currently active Ethernet interface, there should be an IP address next to it (e.g. `inet 10.16.88.5/24 ...`). Write it down.
    * There also should be a MAC address of that interface (e.g. `link/ether 10:c3:7b:47:4c:98 ...`). Write it down.
    * Just in case, write down MAC addresses of all other Ethernet cards, if available.
    * Fill an "IP reservation & VPN" request at the Skoltech Helpdesk. They will assign the new node a domain name of your choice (e.g. "ws-07.skoltech.ru"), and it will be available through VPN. Put extra MAC addresses in the request too.
1. If the node has useful disk space to share over NFS (normally not the case), set up NFS server:
    * Add `NEED_IDMAPD=yes` to `/etc/default/nfs-common`.
    * If possible, allocate this space a separate partition. Make it auto-mount on startup.
    * `sudo mkdir /nfs-exports`. Our shared volumes/folders will be accessible from here.
    * Let them bind there at startup. Add lines like `/path/to/hdd /nfs-exports/hdd none rbind 0 0` to `/etc/fstab`.
    * Let Linux reload `/etc/fstab`:
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl restart local-fs.target
    ```
    * Create user dirs in every such folder (`/nfs-exports/hdd`, `/nfs-exports/ssd` etc.) with proper ownership (more details [here](Adding-a-new-user)).
    * Add a line like this to `/etc/exports` (you can copy it from e.g. hpc-2's `/etc/exports`):
    ```
    /nfs-exports localhost(rw,fsid=0,nohide,insecure,no_subtree_check,async) hpc-2.skoltech.ru(rw,fsid=0,nohide,insecure,no_subtree_check,async) hpc-3.skoltech.ru(rw,fsid=0, ...
    ```
    * For each directory in `/nfs-exports`, add a similar line to the above file, but without `fsid=0` option and with its path (e.g. `/nfs-exports/hdd`) in place of `/nfs-exports`.
    * Let Linux reload `/etc/exports`: `sudo exportfs -a`.
    * `sudo /etc/init.d/nfs-kernel-server restart` (more info [here](https://help.ubuntu.com/community/NFSv4Howto))
    * On every other node:
      * Suppose that the new node is ws-07.skoltech.ru.
      * Add a line like `/nfs/ws-07/hdd -fstype=nfs4 ws-07.skoltech.ru:/hdd` to `/etc/auto.nfs`. Here, in `ws-07.skoltech.ru:/hdd`, `/hdd` is the path on ws-07 relative to `/nfs-exports`.
      * `sudo service autofs reload`
      * Check if it worked: `ls /nfs/ws-07/hdd`.
1. Set up NFS client *(more info [here](https://help.ubuntu.com/community/Autofs))*:
    * On every node: if `/etc/exports` has lines that describe sharing with our nodes, add ` ws-07.skoltech.ru(rw,nohide,insecure,no_subtree_check,async)` (or whatever is the DNS name or IP of the new node) to the end of each such line.
    * Let Linux reload `/etc/exports`: `sudo exportfs -a`.
    * Add the line `/-      /etc/auto.nfs` to `/etc/auto.master`.
    * Copy `/etc/auto.nfs` from some other node.
    * `sudo service autofs restart`
    * Check if it worked: `ls /nfs/home`.
1. Create user accounts:
    * **Important**: edit `/etc/adduser.conf` to have `DSHELL=/bin/bash`, `DHOME=/nfs/home`, `USERGROUPS=no` and `NAME_REGEX="^[a-z]\.[a-z][-a-z0-9]+$"`.
    * On the new node, run `ls -l /nfs/home` to get the list of users (including yourself) with UIDs. Or something else, say `lastlog -t 1500` or `less /etc/passwd`.
    * Create accounts with `sudo adduser --disabled-password --gecos "" --uid [UID] [username]` *(more info: ["Adding a new user"](Adding-a-new-user))*.
    * If ws-04 fails, then you likely won't be able to login to ANY node because the node will hang forever trying to read home directory over nfs. For that, create a backup admin account `local-admin` with home in `/`:
      * `sudo adduser --gecos "" --home / --no-create-home --uid 1999 local-admin`
      * Set the standard password for `local-admin` (ask other admins for it).
    * Add every admin (`grep -Po '^sudo.+:\K.*$' /etc/group` on any other node), including `local-admin`, to superusers on the new node: `sudo usermod -a -G sudo [username]`.
    * **Set a password for your usual account!**
    * Log in with your usual account. Check that sudo works: `sudo pwd`.
    * Delete the temporary admin account (`tmp-admin` from step 1 above). Delete its home dir as well as `/home`.
1. Disable graphical display manager so that it doesn't use GPUs (more info [here](https://askubuntu.com/a/1046655)):
    * Make sure no user is logged in via graphical session (`w`'s output mustn't include `gdm-x-session`).
    * Prevent GDM from loading on reboot: `sudo systemctl set-default multi-user.target`
    * Shut down GDM: `sudo service gdm stop`
    * Should you need graphical interface, `sudo service gdm start` will hopefully work.
1. Set up Docker (more info [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker)):
    * Install:
    ```bash
    curl https://get.docker.com | sh && sudo systemctl --now enable docker
    distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
      && curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
      && curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
            sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
            sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
    sudo apt-get update
    sudo apt-get install -y nvidia-docker2
    sudo systemctl restart docker
    ```
    * Enable safe+secure non-root usage: TODO
    * Set up a local registry: TODO
1. Set up SLURM (more info [here](https://slurm.schedmd.com/quickstart_admin.html)):
    * TODO
