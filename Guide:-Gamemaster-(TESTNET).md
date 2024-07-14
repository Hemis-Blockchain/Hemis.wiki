This is a guide on how to install a Gamemaster on Hemis testnet. If you're looking to install a Gamemaster on main net please refer to the main net guide. This guide will cover two ways on how to set up a testnet Gamemaster. One using your own machine and one using your own machine and a remote VPS. Using a VPS is generally considered best since for a Gamemaster to function properly it needs to be online 24/7.

## Method 1: VPS

For this to work you will need a clean VPS. Don't try this on a VPS that is already running Hemis. It will break stuff. Make sure your testnet wallet contains at least 1001 tHMS. 

### On your VPS

First of all you will login to your VPS and paste in the following command:

`wget https://raw.githubusercontent.com/Hemis-Blockchain/Hemis/test/vps-install.sh && bash vps-install.sh`

This will run a modified version of the Hemis install script.

### On your local wallet

Open the tab **GAMEMASTERS** and click **Create Gamemaster Controller**. This will open a pop up window. Here you will give your Gamemaster a name (anything you like). Next you will enter the IP address of your VPS. The port is already filled in. Clicking **next** will close the pop up and send a transaction containing to collateral to your own wallet.

You will see your newly created gamemaster in the Gamemasters list. Now **click the three dots** next to your Gamemaster and select **Info**. This displays a screen with various information about your Gamemaster. At the bottom you will see 