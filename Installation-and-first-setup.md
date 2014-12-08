## Important
- Make sure you have sqlite3 and node.js installed and have sqlite3 compiled for your machine
- Run the sqlite3 daemon

## Install core
- Create a folder with mkdir /home/printspot
- Go to that folder with cd /home/printspot
- Download a zipped version of the repository (see 'version') and put it in /home/printspot
- Unzip the zip, this should create several folders and files in /home/printspot
- Delete the zip (if you want)

## Install interface
- Download an interface app from GitHub or check one out
- Put it a folder in the /home/printspot folder (gitignore should ignore this interface folder)

## Setup
- run printspot-core/setup.js first to populate the database

## Start
- Start up the printer driver (qclient, nectarClient or qclient-simulator) that hosts a TCP server on port 1338
- Run node start.js --interface=printspot-formide-dashboard (port 1336 for interface, 1337 for core)
- Add --dev for debug info
- Add --simulator when no printer driver client is available (port 1338)
- Add --slicer when no slicer is available (port 1339)

## Local dashboard
- Go to your browser (http://localhost:1336 during development)