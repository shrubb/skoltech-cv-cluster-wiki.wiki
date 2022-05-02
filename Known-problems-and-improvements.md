* ws-05: GPU #1 is down ("Unable to determine the device handle for GPU 0000:02:00.0: Unknown Error")
* hpc-2, hpc-3, ws-02, ws-03, ws-05 and ws-06 overheat (from ws-05: "Xid 79 ... GPU has fallen off the bus").
![](https://user-images.githubusercontent.com/9570420/138733895-055ccb5d-6974-4e68-a377-788780f10c26.png)
![](https://user-images.githubusercontent.com/9570420/132769747-19fe8747-cefb-45b9-8976-10db25c77978.png)
![](https://user-images.githubusercontent.com/9570420/137482757-f4bd84ea-4ab7-4a29-93b0-3c5070640cc6.png)

hpc-2: loading just one GPU (#2) at ~200W brings it to 87C hot and the fan to 76%, other idling GPUs heat up to 65C. Loading GPU #2 and #3 gives 89C with fan at 86%.
* One GTX 1080 Ti in ws-06 has its fans stuck. Removed it (Egor B). Needs to be repaired at a shop.
* hpc-2 occasionally freezes with kernel panic (see picture below). Most likely, the SSD fails. Reseat the SSD cable, [reinstall Linux](Adding-a-new-node) with proper partitioning. If the problem persists, replace the SSD or install Linux on the HDD.
![](https://user-images.githubusercontent.com/9570420/139277310-8e8f8ceb-93b5-47b7-aed0-c185f580bd7c.png)

* Need to be run on hpc-3, hpc-2 (to account for [the 2022 CUDA repo key rotation](https://developer.nvidia.com/blog/updating-the-cuda-linux-gpg-repository-key/)):
    ```
    sudo apt-key del 7fa2af80
    wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-keyring_1.0-1_all.deb
    sudo dpkg -i cuda-keyring_1.0-1_all.deb

    sudo vi /etc/apt/sources.list # and remove last lines with CUDA repos
    sudo apt update
    ```
* SLURM isn't set up yet.
* Either use hpc-4 when compiling (against system libraries) or don't use it for computing. It has an older OS (Ubuntu 16), and thus older libraries, older glibc etc. Eventually, we should update hpc-4 to Ubuntu 20.
* If ws-04 fails, nobody can login to any node, sometimes even with physical access (!!!). This is because nodes try to read `~/.bashrc` and `~/.ssh` on login. For that, we have `local-admin` accounts on every node, with home in `/`.
* ws-01 originally had 1 small HDD and 3 large HDDs. With any of the large ones, the machine stuck on boot (wouldn't even let into BIOS setup), so I (Egor B) had to remove all three. Maybe the trouble comes from RAID settings. Possible solution: update the BIOS.
* Docker isn't set up yet. Old containers are backed up at `/nfs/hpc-2/hdd/hpc2_ssd_temporary_backup/var/lib/docker/`.
* Home directories that are now in `/nfs/hpc-2/ssd/` were backed up at `/nfs/hpc-2/hdd/hpc2_ssd_temporary_backup/home/`, and that backup should be removed mid-2022.
* *"The backup GPT table is corrupt, but the primary appears OK"* on ws-01's 300 GB HDD.
* ws-02's 230 GB SSD is MBR-partitioned (*Disklabel type: dos*) instead of GPT.
* There's a software RAID 1 on ws-04, possibly can be done via hardware.
