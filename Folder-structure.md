Here's what the folder structure should look like in order to make everything work. You can change the storage and uploads paths, but be sure to update the json files in core/config/production.

- uploads
  - gcode
  - images
  - modelfiles
  - tmp
- storage
  - printspot.sqlite
- formidium (driver)
- katana-slicer (slicer)
- interface-formide (example)
- core
  - config
  - logs (not in git)
  - node_modules (not in git)
  - bootstrap.js
  - managers
  - utils
  - Printspot.js

Before starting:
- We advise to put the main printspot folder in a directory like /home or /var/node
- The folders logs, node_modules, interfaces and uploads should be created before running the app