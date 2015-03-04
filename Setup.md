This guide shows the steps of the setup process and the endpoints that the setup interface should call.

## Basic flow
1. Go to setup.formide.com.
2. Switch networks to TheElement (hardware will broadcast an AP with this SSID)
3. When connected successfully, the webpage will show a list of available wifi networks for The Element to connect to.
4. Select a network and enter password. the webpage also generates a random token and sends this to The Element as well.
5. Now, The Element will try to connect to the chosen network and register itself to the API with the random token. 6. When not successful, it will return to AP mode and the webpage will show a try again error.
7. When successful, the webpage will show a success message and you can now enter your Formide Cloud credentials (webpage has been polling the API with the same random token to see if client registration was successful).
8. After entering your credentials (or creating an account), you can setup your first printer.