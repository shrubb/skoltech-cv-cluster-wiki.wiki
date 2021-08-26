[*Back to Index*](.)

Log in to `hpc-2` and:
1. Add account to hpc-2 with `sudo adduser --disabled-password --gecos "John Smith" j.smith` (and not `useradd` please).
  - The username must allow to easily identify the full name. Normally, we use `n.surname` for Name Surname; for example, `j.smith` for John Smith.
2. Set some password with `sudo passwd j.smith`, communicate it to John and tell them to change it.
3. **Important**: UIDs must match across nodes. So get the UID with `id -u j.smith` and remember it.

Then on every other node repeat steps 1 (but with UID: `sudo adduser --uid <UID from step 3> j.smith`) and 2. For example, you can use ssh in a bash for loop.

[*Back to Index*](.)