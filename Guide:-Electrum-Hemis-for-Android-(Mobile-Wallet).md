# What is Electrum Hemis for Android?

Electrum Hemis is a port of the popular Electrum light wallet that was originally developed for Bitcoin in 2011. A light wallet is a wallet that does not keep a full copy of the blockchain, but instead connects to a full node server. This allows for faster synchronisation without compromising security.

This is a wallet for Android, intended for use on your mobile telephone or tablet.

# Why was Electrum ported to Hemis?

The Electrum infrastructure offers a lot beyond the basic light wallet. It will allow support for hardware wallets such as Trezor and Ledger, it supports Android and will be a building block for other future services.

# Should I download this wallet?

If you want to try it out: sure. Its is not intended as a replacement for the Hemis Core wallet though. The Electrum Hemis wallet for Android is very basic, and only supports basic transactions. You will not be able to stake, run Gamemasters or participate in the DAO through the Electrum wallet. It will, however, allow you to send and receive transactions on your mobile device.

# How do I install it and how does it work?

You can install Electrum Hemis by downloading the app from the Google Play Store:

[https://play.google.com/store/apps/details?id=tech.hemis.electrumhms](https://play.google.com/store/apps/details?id=tech.hemis.electrumhms)

Please always make sure you are dealing with the actual app, by double checking the developer.

If you cannot or don't want to install through the Google Play Store you can also download the .aab from Hypermist's (the dev) github and install manually. You'll need to change some settings on your Android device to allow for installs from untrusted sources so please google that up. The link for the .aab is here:

https://github.com/hypermoist/electrum-hemis/releases/tag/4.5.5.0

# Installation

After downloading and installing Hemis Electrum for Android you will be greeted by an opening screen. Let it load and press `Next`.

![Screenshot_20241002-005917_Electrum-HMS](https://github.com/user-attachments/assets/0b97a569-af3a-47f1-bdfd-d8606206f282)

The next screen will ask you to name your wallet. You can either name it or leave the default.

![Screenshot_20241002-005935_Electrum-HMS](https://github.com/user-attachments/assets/e8127421-8e32-428a-9bcd-81bfef5d0ebe)

The next screen will ask you what kind of wallet you want to make. You can again leave this at default and press `Next`.

![Screenshot_20241002-005945_Electrum-HMS](https://github.com/user-attachments/assets/e431560d-ce90-4d68-97ce-075d3ef52230)

You'll now be asked whether you want to restore an existing wallet or make a new one. For the purpose of this guide we'll make a new one an leave this at `Standard Wallet`  

For a full and detailed explanation of all the functionality of the Electrum wallet we'd like to refer you to the official Electrum documentation over at `Create a new seed` and press `Next`.

![Screenshot_20241002-005953_Electrum-HMS](https://github.com/user-attachments/assets/16d2bbff-b86b-485e-8747-7fad86464516)

Due to security restrictions in the app there is no screenshot for the next step. You will be presented with a string of 12 random words. **Please write these down and save them in a safe place.** This is the seed phrase for your wallet. This means that all your addresses and keys will be generated from this string of words and you can restore your balance from this string of words. Do not lose it! This also means that anyone else who has access to your seed phrase can do the same. Hence the restrictions on taking screenshots.

Write them down, save them, and on the next screen you will be asked to input the string of words you just saved. This is a check to see if you saved your seed correctly. Put in your seed phrase and press `Next`.

You'll now be asked to input a password for your mobile wallet. This is to prevent someone who has access to your device from making transactions. Use a strong password that you will be able to remember. If you lose your password for Electrum Hemis you will still be able to restore your wallet by using your seed phrase.

![Screenshot_20241002-010345_Electrum-HMS](https://github.com/user-attachments/assets/f0ac9178-36b5-4d3e-afc2-1943a650747c)

Congrats! You have succesfully installed and set-up the Mobile Wallet for Hemis!

![Screenshot_20241002-010406_Electrum-HMS](https://github.com/user-attachments/assets/82f8f9bc-9f71-4835-a124-e4ce3597f950)

For a full and detailed explanation of all the functionality of the Electrum wallet we'd like to refer you to the official Electrum documentation over at:

[https://electrum.readthedocs.io/en/latest/](https://electrum.readthedocs.io/en/latest/)

Please note that this is documentation for Electrum Bitcoin. Not all of the functionality described in the official documentation is available for Electrum Hemis.