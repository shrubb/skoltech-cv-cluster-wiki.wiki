1. Ask the user to send you their public key (for example, `id_ed25519.pub` or `id_rsa.pub` or a piece of text similar to `ssh-rsa AAAAB3NzaC1yc2EA...`). The concept of keys is explained e.g. [here](http://blakesmith.me/2010/02/08/understanding-public-key-private-key-concepts.html), the manual for the user is [here](https://docs.rightscale.com/faq/How_Do_I_Generate_My_Own_SSH_Key_Pair.html).
> By default, users won't be able to log in with passwords, only with key files.

2. Log in to `hpc-2`.
3. Add an account to hpc-2 with `sudo adduser --disabled-password --gecos "John Smith" j.smith`.
> The username must allow to easily identify the full name. Normally, we use `n.surname` for Name Surname; for example, `j.smith` for John Smith.

> Please avoid `useradd`.

4. `sudo mkdir /nfs/hpc-2/ssd/j.smith/.ssh`
5. Copy their public key to `/nfs/hpc-2/ssd/j.smith/.ssh/authorized_keys` (more info [here](https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/)).
6. Restore permissions:
```bash
sudo chown -R j.smith /nfs/hpc-2/ssd/j.smith/.ssh
sudo chmod 700 /nfs/hpc-2/ssd/j.smith/.ssh
sudo chmod 600 /nfs/hpc-2/ssd/j.smith/.ssh/authorized_keys
```

7. **Important**: UIDs must match across nodes. So get the UID with `id -u j.smith` and remember it.
8. On every other node repeat step 3 but with UID flag (`--uid [UID from step 7]`). For example, you can use ssh in a bash for loop.
9. Add the `j.smith` directory to every volume in `/nfs/*` with ownership `j.smith:users` and permissions `755`. In our system, using `sudo` via NFS is disallowed, so this should require logging in to a node that hosts the respective volume.