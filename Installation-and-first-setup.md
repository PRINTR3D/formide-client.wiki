## Important
- Make sure you have Node.js + NPM installed

## Install core
- Create a folder with mkdir `/home/USER/formideOS`
- Go to that folder with cd `/home/USER/formideOS`
- Download a zipped version of the repository (see 'version') and put it in `/home/USER/formideOS/formideOS-client` or checkout this repo in `/home/USER/formideOS`.
- Unzip the zip (if zip used)
- Create the following folders inside `/home/USER/formideOS`: uploads, storage, node_modules.
- Create the following folders inside `/home/USER/formideOS/uploads`: tmp, modelfiles, gcode, images.
- Delete the zip (when zip install method used).

## Install interface
- Download an interface app from GitHub or check one out.
- Put it a folder in the `/home/USER/formideOS` folder.

## Setup
- Install node.js dependencies with npm update.
- Check the config in formideOS-client/config/production. There are several files in here defining paths to the drivers, interface and slicer. Also, some other global settings are defined. Fill in to your likings.
- Run `sudo node bootstrap.js --setup`.

## Start
- Go to the `formideOS-client` folder
- Start up the printer driver (Formidium or NectarClient) that hosts a TCP server on port 1338
- Run `sudo node bootstrap.js`.

## Local dashboard
- Go to your browser and visit your machines local address on port 1336.