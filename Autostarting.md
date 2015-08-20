You can follow these steps to have the formideos process ran automatically when your device boots. This only works on ubuntu/debian based linux systems.

First, login as root user or run `sudo su` to switch to the root user.
Then go to the /etc/rc.local file by doing `vi /etc/rc.local` or `nano /etc/rc.local`.

Add the following lines to the end of this file: 

```
# Run FORMIDEOS on boot
formideos || exit 1
```