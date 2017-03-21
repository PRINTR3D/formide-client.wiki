To set up a USB webcam on Raspberry Pi, please follow these steps. This guide assumes you have the latest version of Raspbian installed on your Raspberry Pi and you're using a Raspberry Pi 2 or 3.

Before starting, please connect your USB webcam once and verify it shows up in Linux by running `ls /dev/video*`. That should print out at least `/dev/video0`, which will be the device we're gonna use in our scripts.

### 1. Create udev rule
The first thing to do is trigger a system event whenever a USB camera is connected on port `/dev/video0`. We need this trigger later on for our `systemd` service script that will start the webcam software.

Navigate to `/etc/udev/rules.d` and create a new file called `80-webcam.rules`. Then fill it with the following contents:

``` bash
KERNEL=="video0", SYMLINK="video0", TAG+="systemd", ENV{SYSTEMD_WANTS}="mjpeg-streamer.service"
```

## 2. Install the webcam application
For processing the webcam stream we use a small program called `mjpeg-streamer` that captures your webcam video and sends it to a web page. You can find more details about that program [here](https://github.com/jacksonliam/mjpg-streamer). It is a GitHub clone of the original source which was posted on [SourceForge](https://sourceforge.net/projects/mjpg-streamer/). However the GitHub clone is easier to use when installing it. Run the following commands to install and build the application:

``` bash
cd ~
sudo apt-get install subversion libjpeg8-dev imagemagick libav-tools cmake
git clone https://github.com/jacksonliam/mjpg-streamer.git
cd mjpg-streamer/mjpg-streamer-experimental
export LD_LIBRARY_PATH=.
make
```

## 3. Create webcam application service script
To run `mjpg-streamer` whenever a webcam was connected, we need a `systemd` service script with a trigger on the `video0` udev rule. Create a new file in `/etc/systemd/system` called `mjpeg-streamer.service`. Fill this file with the following contents:

``` bash
[Unit]
Description=MJPEG Streamer
BindsTo=dev-video0.device

[Service]
ExecStart=/home/pi/mjpg-streamer/mjpg-streamer-experimental/mjpg_streamer -i "/home/pi/mjpg-streamer/mjpg-streamer-experimental/input_uvc.so -d /dev/video0" -o "/home/pi/mjpg-streamer/mjpg-streamer-experimental/output_http.so -p 8081 -w /var/www"
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=mjpeg-streamer
User=pi
Group=pi

[Install]
WantedBy=multi-user.target
```

If you use the Raspberry Pi camera instead of another USB webcam, replace the `ExecStart` line with the following:

``` bash
ExecStart=/home/pi/mjpg-streamer/mjpg-streamer-experimental/mjpg_streamer -i "/home/pi/mjpg-streamer/mjpg-streamer-experimental/input_raspicam.so -fps 5" -o "/home/pi/mjpg-streamer/mjpg-streamer-experimental/output_http.so -p 8081 -w /var/www"
```

As you can see this uses a different input script parameter when running the application to use the RaspiCam instead of a device on `/dev/video0`.

Finally, run the following line to enable the webcam service script in Linux:

``` bash
systemctl enable mjpeg-streamer.service
```

Depending on your permissions, you might need to use `sudo` for this. If it succeeded, you will see the log confirming creating a symlink in your console.

## 4. Watch your printer!
Formide can now use the webcam feed on that port in it's interface! To get webcam images in the cloud on [Formide.com](https://formide.com), please following [this guide](https://formide.zendesk.com/hc/en-us/articles/212076949-How-do-I-access-my-webcam-from-Formide-) to setup your router with port forwarding.