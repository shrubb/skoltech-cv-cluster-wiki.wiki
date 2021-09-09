* SLURM isn't set up yet.
* ws-* aren't set up yet. And they have ancient Ubuntu 14.
* Use hpc-4 when compiling (against system libraries)! It has an older OS (Ubuntu 16), and thus older libraries, older glibc etc.
* hpc-2 probably has cooling issues. Loading just one GPU (#2) at ~200W brings it to 87C hot and the fan to 76%, other idling GPUs heat up to 65C. Loading GPU #2 and #3 gives 89C with fan at 86%.
* Same for hpc-3:
![](https://user-images.githubusercontent.com/9570420/132769747-19fe8747-cefb-45b9-8976-10db25c77978.png)
* Docker isn't set up yet. Old containers are backed up at `/nfs/hpc-2/hdd/hpc2_ssd_temporary_backup/var/lib/docker/`.
* Home directories that are now in `/nfs/hpc-2/ssd/` were backed up at `/nfs/hpc-2/hdd/hpc2_ssd_temporary_backup/home/`, and that backup should be removed mid-2022.
* There are old user accounts to delete.
* We don't know where is hpc-4 physically. We couldn't find it in room 251 (blue building)!