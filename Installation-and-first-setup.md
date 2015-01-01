## Important
- Make sure you have sqlite3 and Node.js + NPM installed and have sqlite3 compiled for your machine
- Run the sqlite3 daemon

## Install core
- Create a folder with mkdir /home/pi/printspot
- Go to that folder with cd /home/pi/printspot
- Download a zipped version of the repository (see 'version') and put it in /home/pi/printspot or checkout this repo in /home/pi
- Unzip the zip, this should create several folders and files in /home/pi/printspot (when zip install method used)
- Create the following folders inside /home/pi/printspot: uploads, interfaces, logs, node_modules
- Create the following folders inside /home/pi/printspot/uploads: tmp, modelfiles, gcode, images
- Delete the zip (when zip install method used)

## Install interface
- Download an interface app from GitHub or check one out
- Put it a folder in the /home/pi/printspot folder (gitignore should ignore this interface folder)

## Setup
- run core/utils/setup.js first to populate the database, more advanced setup will come later

## Start
- Start up the printer driver (Formidium or NectarClient) that hosts a TCP server on port 1338
- Run node start.js --interface=printspot-formide-dashboard (port 1336 for interface, 1337 for core). Defaults to FormideOS when --interface is not given.
- Add --dev for debug info
- Add --driver when no printer driver client is available (port 1338)
- Add --slicer when no slicer is available (port 1339)

## Local dashboard
- Go to your browser (http://localhost:1336 during development)