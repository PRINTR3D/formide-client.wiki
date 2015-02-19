Here's what the folder structure should look like in order to make everything work. You can change the storage and uploads paths, but be sure to update the json files in core/config/production.

- formideOS-client (this repo)
- formideOS-interface (choose an interface repo)
- formideOS-recovery (coming soon)
- formideOS-driver (drivers)
- katana-slicer (slicer)
- uploads
  - gcode
  - modelfiles
  - tmp
- storage
  - printspot.log
  - printspot.sqlite

Before starting:
- We advise to put this in a directory like `/home/debian/formideOS`
- The folders run `npm update` in all node.js related repo's to ensure that all dependencies are installed