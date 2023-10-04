# Installing our ROMs onto Samsung devices powered by Exynos 9611
### Galaxy A51 4G, Galaxy M21, Galaxy M31, Galaxy M31s, Galaxy F41

## WARNING!
* On Samsung, we don't have fastboot, we have only Odin
* VoLTE, VoWiFi, ViLTE/ViWiFi, etc are BROKEN!
> If you own Jio SIM, it will never work on AOSP!
> They're impossible to fix due to the nature of Samsung, using custom implementations of those on OneUI and  being incompatible with AOSP ones. It's currently impossible to make those working.
* Camera quality is significantly worse, even with Google Camera Go
> Making full Google Camera work is currently impossible here, due to missing Camera2 API in Full/Level 3.
> Porting Samsung one is also not possible
* Do NOT use TWRP for our ROMs, nor don't use multidisabler and/or Disable DM Verity/Force Encryption
> Our ROMs are force encrypted for security and better quality of fingerprint. Decryption is deprecated in Android since years ago, and this also may cause instability. Our vendor is in erofs, making it decrypted without proper knowledge is impossible anyways.
> If you use TWRP over provided recovery, DO NOT expect any support from our side.
* DRM is in L3, this is due to bootloader unlock, and technically unfixable now. 
> If you need Netflix/etc - use stock ROM with locked bootloader.

**The provided instructions are for our ROMs. These will only work if you follow every section and step precisely.
Do not continue after something fails!**

## Basic requirements 
1. Read through the instructions at least once before actually following them, so as to avoid any problems due to any missed steps!
2. Make sure your computer has `adb`. Setup instructions can be found [here](https://wiki.lineageos.org/adb_fastboot_guide).
3. Enable USB debugging on your device.
4. Boot your device with the stock OS at least once and check every functionality.
5. Our ROMs are provided as-is with no warranty. While we attempt to verify everything works you are installing this at your own risk!

> **WARNING**: Before following these instructions please ensure that the device is currently using Android 13 (Android 12 on devices without 13) firmware.
> If the vendor provided multiple updates for that version, e.g. security updates, make sure you are on the latest!
> If your current installation is newer or older than Android 13 (Android 12 on devices without 13), please upgrade or downgrade to the required version before proceeding (guides can be found on the internet!).

**By continuing reading you are confirming that you've met all of the basic requirements and read the warnings.**