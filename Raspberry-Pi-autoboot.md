To automatically start Formide client when booting your Raspberry Pi, please follow these steps. This guide assumes you have the latest version of Raspbian installed on your Raspberry Pi and you're using a Raspberry Pi 2 or 3.

## 1. Create a service script for Formide client
To let Linux know we want to start a program on boot, you need to create a new service script for `systemd`. Navigate to `/etc/systemd/system` and create a new file called `formide-client.service`. Then fill it with the following contents:

``` bash
[Unit]
Description=Formide Client

[Service]
ExecStart=/home/pi/.nvm/versions/node/v4.7.0/bin/node /home/pi/.nvm/versions/node/v4.7.0/lib/node_modules/formide-client/app.js
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=formide-client
User=pi
Group=pi
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

This tells `systemd` to start `formide-client` using NodeJS version 4.7.0 (installed using `nvm`) on boot. It will also restart the client when it crashes (which shouldn't happen of course).

Run the following line to enable the script:

```
systemctl enable formide-client.service
```

Depending on your permissions, you might need to use `sudo` for this. If it succeeded, you will see the log confirming creating a symlink in your console.

## 2. Reboot your Pi!
You can now reboot your Raspberry Pi and watch Formide client automatically start! If you have your Raspberry Pi connected to the Formide cloud platform, you'll see your device come online roughly 1 minute after plugging it in.