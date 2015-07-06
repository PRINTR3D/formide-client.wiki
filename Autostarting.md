You can use an init.d script to run FORMIDEOS as a service or autostart it when your device boots:

```
$ sudo cp scripts/formideos /etc/init.d/formideos
$ sudo chmod 755 /etc/init.d/formideos
$ sudo chown root:root /etc/init.d/formideos
```

Commands:
```
$ /etc/init.d/formideos start || service formideos start
$ /etc/init.d/formideos stop || service formideos stop
$ /etc/init.d/formideos restart || service formideos restart
$ /etc/init.d/formideos status || service formideos status
```

Add to boot sequence with:
```
$ update-rc.d formideos start
```
Or add the line `formideos start` to `/etc/rc.d`.