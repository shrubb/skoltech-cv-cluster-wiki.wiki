# Computing Power

Where GPUs overheat, **be careful**. Stop using a GPU if its
- temperature reaches 90C, or
- fans reach 100%, or
- fans don't work.

In "Notes", GPUs are numbered from 0.

| Hostname | IP          | GPUs                | Logical CPU cores | RAM   | Notes |
| -------- | ----------- | ------------------- | ----------------- | ----- | ----- |
| hpc-2    | 10.16.88.5  | 4 x Titan X Maxwell | 12                | 32 GB | Down after power cut. Disk fails. **GPUs OVERHEAT** |
| hpc-3    | 10.16.88.12 | 4 x Titan X Maxwell | 12                | 32 GB | Down after power cut. **GPU №2 OVERHEATS** |
| hpc-4    | 10.16.88.15 | 4 x Titan X Maxwell | 40                | 64 GB | |
| ws-01    | 10.16.88.16 | 2 x Titan X Maxwell | 16                | 64 GB | |
| ws-02    | 10.16.88.4  | 2 x GTX 1080 Ti     | 8                 | 32 GB | **OVERHEATS**, use GPU №1 |
| ws-03    | 10.16.88.1  | 2 x GTX 1080 Ti     | 8                 | 32 GB | Down after power cut. **OVERHEATS**, use ONE GPU |
| ws-04    | 10.16.88.14 | 2 x GTX 1080 Ti     | 8                 | 32 GB | **OVERHEATS**, use ONE GPU |
| ws-05    | 10.16.88.13 | 2 x GTX 1080 Ti     | 8                 | 32 GB | **OVERHEATS**, use GPU №0 |
| ws-06    | 10.16.88.7  | 1 x GTX 1080 Ti     | 8                 | 32 GB | |

# Shared Storage

Local path for every volume is same as network path but with `/media` in place of `/nfs`.

| Hostname | Network path  | Drive type | Size    | [RAID level](https://en.wikipedia.org/wiki/Standard_RAID_levels) | Notes |
| -------- | ------------- | ---------- | -------:| ---------------------------------------------------------------- | ----- |
| hpc-3    | /nfs/garfield | HDD        | 3667 GB |        | Down after power cut |
| hpc-4    | /nfs/tom      | HDD        | 1834 GB | RAID 1 |  |
| ws-04    | /nfs/home     | HDD        | 1833 GB | RAID 1 |  |
| hpc-2    | /nfs/leopold  | SSD        |  321 GB |        | Can fail, back up & avoid for now |
| hpc-2    | /nfs/vasiliy  | HDD        | 3637 GB |        | Can fail, back up & avoid for now |
| ws-01    | —             | HDD        | 3000 GB | RAID 3 | Down, [details here](Known-problems-and-improvements) |

To admins: it's a security policy that sudo doesn't work in `/nfs`. Use `/media` instead.