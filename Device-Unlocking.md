**Device unlocking** features allow unlocking your database in a number of ways, by connecting your password to the biometric system or by using your device credential.

Depending on the devices, it is possible to unlock with:
* Device credential :
   * PIN
   * Password
   * Schema
* Biometric :
   * Fingerprint
   * Face unlock
   * Other secure biometric locking systems compatible with your device

**Warning: Device unlocking does not exempt you from remembering the master password of your database. This is only a convenient way to open your database.**

# How to set up device unlocking?

Device unlocking requires that you have a secure device, which implies that you have already set the lock of your device with a PIN, Password or Scheme (an internal secure [keystore](https://developer.android.com/training/articles/keystore) must also be configurable).

**Without having secured your device with a device credential, it is not possible to use device unlocking.**

_For more information on device credential registration procedures, refer to your device manufacturer's manual._

## Biometric unlocking

Biometric unlocking requires that you have a secure device, in order to activate dual identification directly with the device's tools.

Indeed, this allows you to use biometric unlocking only if your device has previously been unlocked by a credential only known by the device user (the principle of knowledge, possession and inheritance factors is therefore respected.)

With the biometric unlocking mode, user authentication is requested from the KeyStore and is therefore less permissive than the device credential unlocking.

**This is the recommended unlocking method.**

_Remember to lock your device when you are done using it and set a device timeout adapted to your use._

## Device credential unlocking

Device credential unlocking is based on the device credential previously configured and makes it easier and faster to unlock your KeePass database.
This is especially useful if you have entered a strong password to your database which is long and tedious to enter at each opening.

_This method is however less secure than the fingerprint because it only uses the credentials of the device (something you know copyable with a prying eye) and does not require user authentication in the KeyStore with certificate for older versions (7 and lower) of Android (https://github.com/Kunzisoft/KeePassDX/issues/1417#issuecomment-1277801072). It is recommended to use this method if you use a second factor to open your database (keyfile with OTG or unregistered location, hardware key, ...) to multiply the required keys and add extra security in case an attacker has access to your device unlocking method._

_Note: Your device may also offer biometric unlocking if only device unlocking mode is enabled; your system simply offers this option in addition, but other systems do not. It is recommended to only use biometric unlock in this case, which requires user authentication from the KeyStore._

## A. Configure biometrics in the device
**If your fingerprint is already enrolled in your device, go directly to step B.**

*This procedure is based on version 10 of Android to register a fingerprint. If you want to register a facial print or if you have another version of Android, the procedure may be different, please refer to the manual of your device.*

1. Configure a fingerprint or other locking system in your device settings

[[images/biometric/fingerprint_setting.jpg]]

2. Choose a screen lock for your device if it is not already set (PIN, Schema, Password, etc...)

**Note: KeePassDX will not be able to operate biometric recognition if a screen lock is not defined.**

3. Register your fingerprint

[[images/biometric/fingerprint_setting_added.jpg]]

*You should see the new fingerprint saved in your device*

4. Return to KeePassDX to link a database to the registered fingerprint

## B. Link database credentials to device unlock recognition

1. Go to the settings `Settings → Device unlocking`.

2. Activate the desired type of device unlocking, it is recommended to use "Biometric unlocking" if it is compatible with your device. 

[[images/biometric/advanced_unlocking_settings.jpg]]

3. A window will tell you that this feature uses the KeyStore of the device. 
Click "OK" after checking the security conditions of your device and the operating system you use. (Some custom ROMs may not be certified and the Keystore may not work)*

[[images/biometric/popup_settings.jpg]]

4. Return to the main credentials screen of your database. _A new "Unavailable" button should have appeared on the unlocking screen._

[[images/biometric/no_credential_stored.jpg]]

5. Insert the credentials of the database (password, key file, ...). The button text changes to *Device unlock link* telling you that it is possible to link these credentials to device unlocking. _Note: you can currently only add device unlock to the password._

[[images/biometric/type_password.jpg]]

6. Open the device unlock prompt by clicking the **device unlock link** button in the bottom left corner.

[[images/biometric/save_recognition.jpg]]

7. Use your device unlock method to store your database lock password securely. The database should open and link the device unlocking if you have filled in the right credentials.

**Note: the database must open by itself, if this is not the case, an error has occurred. Check if the credentials are correct and the error messages.**

## C. Use device unlock recognition to open the database

1. If the device unlocking prompt does not open automatically, open it by clicking the device "Unlock" button (with fingerpritn icon) when a database is linked to a device unlock method _(the credentials check boxes should not be checked)_.
`Settings → Device unlock → Auto-open prompt` allows to activate the automatic opening of the prompt.

[[images/biometric/open_database.jpg]]

2. Use your device unlock to unlock your database _(e.g. by scanning your fingerprint)_.

[[images/biometric/open_recognition.jpg]]

# Temporary encrypted key memory

A temporary memory can be used to store the encrypted content related to device unlocking. This allows device unlock content to be deleted after a specific period of time or after restarting the device.

_Note: A notification will appear indicating the time remaining before the memory dump and to clear the memory manually. You can hide this notification in the settings of your device._

 * `Settings → Device unlocking → Temp device unlocking` to use the temporary memory
 * `Settings → Device unlocking → device unlocking expiration` to define the timeout

It is possible to delete the encrypted unlocking content of a database with the "_Delete device unlock key_" menu ("crossed out key" icon).

_Warning : From version 4.1.0 onwards, the temp advanced unlocking timer is reset each time the database is opened._

# Why not _Quick Unlock_?

Unlike _Device Unlocking_ which can only be used if the database is closed and encrypted, the _Quick Unlock_ feature of other KeePass applications and plugins leaves the database decrypted in RAM and reduces access to it by offering authentication with part of the master password.

This feature will not be implemented because some users think that the database is encrypted while the _Quick Unlocking_ is active and never really close their database. Moreover it requires to check what are the last characters of the master password, which is not practical when a long master password is used and changed regularly.

To replace it, you can use the **Temporarily Device Unlocking** (with [_Temporary encrypted key memory._](https://github.com/Kunzisoft/KeePassDX/wiki/Device-Unlocking#temporary-encrypted-key-memory)) if you don't want to bind your password to _Device Unlock_ permanently.

Adding the [Usage Verification](https://github.com/Kunzisoft/KeePassDX/wiki/User-Verification) feature also allows to restrict user actions such as Quick Unlock, and applies specifically to each sensitive action (editing an entry, visualizing or copying a protected field) so that the status of the open database is clearly visible and each sensitive action remains subject to restrictions.

Nevertheless, if you are still not satisfied with this method and absolutely want to reproduce the _Quick Unlock_ behavior with KeePassDX, you can use an Android launcher that has the ability to authenticate an application with specific credentials and leaving your database open. 
This will allow quick access to already decrypted database content with overlay authentication. (CAUTION: this method is not recommended for a long period of time and if you are not using your device in a secure environment).

_Study of the Quick Unlock feature : [https://github.com/Kunzisoft/KeePassDX/issues/102#issuecomment-636650198](https://github.com/Kunzisoft/KeePassDX/issues/102#issuecomment-636650198)_

# Errors

KeePassDX only works **locally and uses a symmetric key system that must be very strongly protected** (Level 3 with Keystore in Strongbox hardware chip). If other applications do not use this level of security or are simply services with asymmetric key APIs in server exchange, the **biometric recognition can work for these other apps but not with KeePassDX** because the technical prerequisites are not the same.

## `Keystore error`

If the "error -x" occurs _(typically -28 or -100)_, your system is in a state where it no longer recognizes the encrypted keys in its keystore, which may be related to a system update. In that case, you will need to reset your biometric system:

Method A:
1. Under ‘Unlock with Face and Fingerprint’, disable ‘Verify your identity in apps / Use fingerprint’
2. Restart the device
3. Re-enable ‘Verify your identity in apps / Use fingerprint’

Method B: 
1. Completely remove all unlocking credentials in Android settings (biometrics, pin, password etc.)
2. Turn of the phone then turn it on.
3. Add your password, fingerprints etc. again
4. Activate biometric unlocking in KeePassDX

Method C:
1. Clear all KeepassDX data
2. Disable device unlocking by fingerprint
3. Reboot
4. Enable fingerprint setting in KeePassDX

https://github.com/Kunzisoft/KeePassDX/issues/2426#issuecomment-4108287326

## `Not implemented` (internal keystore)

If you see the message `Not implemented`, it means that the key **cannot be stored in the device's dedicated hardware chip**.

https://developer.android.com/privacy-and-security/keystore#HardwareSecurityModule

In most cases, this is due to poor implementation of the biometric API by the OS, where a certificate to access this secure space is incorrect, causing the ROM to lose this functionality.

It is also possible that your system's biometric API may malfunction and cause this error. Please **restart your device to complete your OS update**. If the same error is still displayed after this, **you cannot use biometrics**. Try to unlock with the device credential or simply disabling this feature.

If another application works with biometrics on your device, this does not mean that its implementation is identical and uses the same security levels.
https://github.com/Kunzisoft/KeePassDX/issues/2426#issuecomment-3896320315

## `User changed or deleted their auth credentials`

If the errror `User changed or deleted their auth credentials` or `Invalid key blob (internal Keystore code -33)` is displayed, try to delete keys in :
`Settings → Device unlocking → Delete encryption keys`.

## `Key user not authenticated`

If a keystore error is displayed or an error indicates `Key user not authenticated`, the keystore on your device may not accessible to store or retrieve a secure key.
The problem can happen if:
* You have just registered or modified a fingerprint and a device restart is required.
* Your device does not have a security system turned on when it is unlocked after sleeping. (PIN / pattern / etc.)
* The keystore operation failed. Your custom ROM or firmware may have disable key writing when authentication is needed. Check in your device settings or simply use device credential unlock. _(There is a high probability that this is a ROM bug, describe the problem to your ROM developer to understand why the Keystore cannot be used if [KeyGenParameterSpec.Builder.setUserAuthenticationRequired()](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder#setUserAuthenticationRequired(boolean)) is set to `true`)_
* The keystore has invalidates or corrupted keys. In this case, it may be necessary to delete the current keys from the app in : 
`Settings → Device unlocking → Delete encryption keys`
 or delete the keystore file _/data/misc/keystore/user_0/_
* Your device completely blocks access to its keystore. In this case, there is nothing to do, simply disable device unlock recognition.

## Freezes or `Too many operations`

If an error indicates `Too many operations` or the app freezes with device unlock enabled, your device has a non-standard behavior for the keys in its keystore. It is therefore recommended not to use device unlocking. Issue for more information : [https://github.com/Kunzisoft/KeePassDX/issues/1269#issuecomment-1075449893](https://github.com/Kunzisoft/KeePassDX/issues/1269#issuecomment-1075449893)