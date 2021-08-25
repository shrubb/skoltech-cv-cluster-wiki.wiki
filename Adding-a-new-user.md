[*Back to Index*](https://github.com/shrubb/skoltech-cv-cluster-wiki/wiki/)

The username must allow to easily identify the full name. Normally, we use `n.surname` for Name Surname; for example, `j.smith` for John Smith.

Log in to `hpc-2` and:
1. Add account to hpc-2 with `sudo adduser j.smith`.
2. Set some password with `sudo passwd j.smith`, communicate it to John and tell them to change it.
3. Get UID with `id -u j.smith` and remember it.

Then on every other node repeat steps 1 (but with UID: `sudo adduser --uid <UID from step 3> j.smith`) and 2.

[*Back to Index*](https://github.com/shrubb/skoltech-cv-cluster-wiki/wiki/)