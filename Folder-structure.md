Here's what the folder structure should look like in order to make everything work via start.js.

- printspot
  - logs (not in git)
  - node_modules (not in git)
  - core
  - interfaces (not in git)
        - INTERFACE_FOLDER_1
        - INTERFACE_FOLDER_1
  - printspot-katana-simulator
  - printspot-qclient-simulator
  - uploads (not in git)
        - modelfiles
        - gcode
        - tmp
        - images
  - start.js

Before starting:
- We advise to put the main printspot folder in a directory like /home or /var/node
- The folders logs, node_modules, interfaces and uploads should be created before running the app