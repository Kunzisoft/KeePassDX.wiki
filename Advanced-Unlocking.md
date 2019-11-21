Biometric recognition allows you to unlock your database in a number of ways by connecting your password to the biometric system set up in your device.

Depending on the devices, it is possible to unlock with:
* Fingerprint
* Face unlock
* Other secure locking systems compatible with your device

**Warning: Advanced unlocking does not exempt you from retaining the master password of your database. This is only an help to the opening.**

# How to set up biometric scanning for advanced unlocking ?
1. Save your biometric for your device in device settings.
2. Enter database lock credentials
3. Open the biometric prompt by clicking on biometric button.
4. Use your biometric unlock method to store your database lock password securely.

# Usage
1. Open the biometric prompt by clicking on biometric button.
2. Scan your fingerprint to open the database when password is turned off.
3. _Optional_ : You can change the preference to quickly open the biometric prompt (to not repeat step 1.) in : 
  * Settings -> Advanced unlock -> Auto open biometric prompt

# Errors
If "The keystore is not properly initialized." is displayed, the keystore on your device is not accessible to store or retrieve a secure biometric key.
The problem can happen if:
* Your device does not have a security system enables when it is unlocked after a sleep. (pin / pattern / etc ...)
* The keystore has corrupted keys. In this case, it may be necessary to delete the current keys from the application. (Settings -> Advanced Unlock -> Delete encryption keys) or delete the keystore file (/data/misc/keystore/user_0/)
* Your device completely blocks access to its keystore. In this case, there is nothing to do, simply disable biometric recognition.