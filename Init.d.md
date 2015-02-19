All formideOS repo's (client, drivers, katana) have init.d scripts in the `scripts` folder of that repo. You can use these the following way:

Install with:

1. `sudo cp SCRIPTNAME /etc/init.d/SCRIPTNAME `

2. `sudo chmod 755 /etc/init.d/SCRIPTNAME `

3. `sudo chown root:root /etc/init.d/SCRIPTNAME `

Commands:

1. Start: `sudo /etc/init.d/SCRIPTNAME start`

2. Stop `sudo /etc/init.d/SCRIPTNAME stop`

3. Restart `sudo /etc/init.d/SCRIPTNAME restart`

4. Status `sudo /etc/init.d/SCRIPTNAME status`

Add to boot sequence with:

1. `sudo update-rc.d SCRIPTNAME start`