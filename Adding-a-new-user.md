1. Ask the user to send you their public key (for example, `id_ed25519.pub` or `id_rsa.pub` or a piece of text similar to `ssh-rsa AAAAB3NzaC1yc2EA...`). The concept of keys is explained e.g. [here](http://blakesmith.me/2010/02/08/understanding-public-key-private-key-concepts.html), the manual for the user is [here](https://docs.rightscale.com/faq/How_Do_I_Generate_My_Own_SSH_Key_Pair.html).
> By default, users won't be able to log in with passwords, only with key files.

2. Log in to `ws-04` (or whatever node hosts home folders). Add an account to ws-04 with
```bash
NEW_USER_NAME=j.smith # !!! change this
sudo adduser --disabled-password --no-create-home --gecos "John Smith" $NEW_USER_NAME
```
> The username **must** allow to easily identify the full name. Use `n.surname` for Name Surname; for example, `j.smith` for John Smith.

> Please avoid `useradd`.

3. Create the home directory:
```bash
cd /media/home
sudo cp -r /etc/skel $NEW_USER_NAME
sudo chown -R ${NEW_USER_NAME}:users $NEW_USER_NAME
```

4. `sudo mkdir /media/home/$NEW_USER_NAME/.ssh`
5. Copy their public key to `/media/home/$NEW_USER_NAME/.ssh/authorized_keys` (more info [here](https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/)).
6. Restore permissions:
```bash
sudo chown -R $NEW_USER_NAME /media/home/$NEW_USER_NAME/.ssh
sudo chmod 700 /media/home/$NEW_USER_NAME/.ssh
sudo chmod 600 /media/home/$NEW_USER_NAME/.ssh/authorized_keys
```

7. **Important**: UIDs must match across nodes. So get the UID with `id -u $NEW_USER_NAME` and remember it.
8. On every other node repeat step 2 but with UID flag (`--uid [UID from step 7]`). For example, you can use ssh in a bash for loop.
9. Add the `j.smith` directory to every volume in `/nfs/*` with ownership `j.smith:users` and permissions `755`. In our system, using `sudo` via NFS is disallowed, so this should require logging in to nodes that host the respective volumes.