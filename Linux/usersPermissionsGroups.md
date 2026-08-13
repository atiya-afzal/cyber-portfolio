# Linux Foundations — Day 2: Users, Groups & Permissions

## What I Learned

- Linux users, groups, UID/GID
- Root vs normal users
- File permissions: `r`, `w`, `x`
- Owner, group, others
- Numeric permissions (`4=r`, `2=w`, `1=x`)
- Directory permissions and how they differ from file permissions
- `chmod` — numeric and symbolic permissions
- `chown` — changing file ownership
- `chgrp` — changing group ownership
- `sudo` and least privilege
- Group-based access and shared directories
- Permissions on every directory in a path affect access

## Commands Practiced

```bash
whoami
id
groups
who
ls -l
ls -ld
chmod
chown
chgrp
sudo
groupadd
usermod
Hands-on Practice
Created test files and directories in my Linux VM.
Created and used a second user (cipher).
Tested file and directory permissions between users.
Created the cyberteam group and added cipher.
Created a shared directory and tested group-based access.
Changed file ownership and group ownership.
Tested sudo and observed privilege restrictions.
Security Takeaways
Directory x permission allows traversal.
Directory w controls creation/deletion/renaming of entries.
A user can receive access through group permissions even when they are not the owner.
Changing ownership does not move a file.
sudo provides controlled privilege elevation.
Least privilege limits what a compromised account can do.
