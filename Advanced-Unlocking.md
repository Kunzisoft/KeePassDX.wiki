Biometric recognition allows unlocking your database in a number of ways,
by connecting your password to the biometric system set up on your device.

Depending on the devices, it is possible to unlock with:
* Fingerprint
* Face unlock
* Other secure locking systems compatible with your device

**Warning: Advanced unlocking does not exempt you from remembering the master password of your database. This is only a convenient way to open your database.**

# How to set up biometric scanning for advanced unlocking?

## A. Configure biometrics in the device
*This procedure is based on version 10 of Android to register a fingerprint. If you want to register a facial print or if you have another version of Android, the procedure may be different, please refer to the manual of your device.*

1. Click on the biometric button when no fingerprint is saved on the device.

[[images/biometric/not_set_up.jpg]]

2. Select "Fingerprint" from the menu.

[[images/biometric/fingerprint_setting.jpg]]

3. Choose a screen lock

[[images/biometric/fingerprint_setting_screen_lock.jpg]]
[[images/biometric/fingerprint_setting_set_password.jpg]]

**Note: KeePassDX will not be able to operate biometric recognition if a screen lock is not defined.**

4. Register your fingerprint

[[images/biometric/fingerprint_setting_explanation.jpg]]
[[images/biometric/fingerprint_setting_added.jpg]]

[[images/biometric/fingerprint_setting_list.jpg]]

*You should see the new fingerprint saved in your device*

5. Return to KeePassDX to link a database to the registered fingerprint

## B. Link database credentials to biometric recognition

1. Insert the credentials of the database (password, key file, ...)
2. Open the biometric prompt by clicking the biometric button.

[[images/biometric/type_passord.jpg]]

4. Use your biometric unlock method to store your database lock password securely.

[[images/biometric/save_recognition.jpg]]

**Note: the database must open by itself, if this is not the case, an error has occurred. Check if the credentials are correct and the error messages.**

## C. Use biometric recognition to open the database

1. Open the biometric prompt by clicking the biometric button when a database is linked to a fingerprint (The credentials check boxes should not be checked).

[[images/biometric/open_database.jpg]]

2. Scan your fingerprint to open the database.

[[images/biometric/open_recognition.jpg]]

## D. _Optional_ Change preference to quickly open the biometric prompt
It is possible to automate the opening of the biometric prompt in the parameters (to not repeat step C.1.) in: 
  * *Settings → Advanced unlock → Auto open biometric prompt*

# Errors
If the errror `User changed or deleted their auth credentials` is displayed, try to delete keys in _Settings → Advanced Unlock → Delete encryption keys_.

If a keystore error is displayed, the keystore on your device is not accessible to store or retrieve a secure biometric key.
The problem can happen if:
* You have just registered or modified a fingerprint and a device restart is required.
* Your device does not have a security system turned on when it is unlocked after sleeping. (PIN / pattern / etc.)
* The keystore operation failed. Your custom ROM or firmware may have disable key writing. Check in your device settings.
* The keystore has invalidates or corrupted keys. In this case, it may be necessary to delete the current keys from the app. (_Settings → Advanced Unlock → Delete encryption keys_) or delete the keystore file (/data/misc/keystore/user_0/)
* Your device completely blocks access to its keystore. In this case, there is nothing to do, simply disable biometric recognition.