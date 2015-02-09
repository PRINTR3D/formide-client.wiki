Here's what the folder structure should look like in order to make everything work. You can change the storage and uploads paths, but be sure to update the json files in core/config/production.

- uploads
  - gcode
  - images
  - modelfiles
  - tmp
- storage
  - printspot.log
  - printspot.sqlite
- formideOS-driver (driver)
- katana-slicer (slicer)
- formideOS-interface (example)
- formideOS-client
  - config
  - logs (not in git)
  - node_modules (not in git)
  - bootstrap.js
  - managers
  - utils
  - Printspot.js

Before starting:
- We advise to put the main printspot folder in a directory like /home/debian/formideOS or /var/node/formideOS
- The folders logs, node_modules, interfaces and uploads should be created before running the app