# What is Passkeys ?

**Passkeys** are a passwordless sign-in method using cryptographic key pairs stored on your devices to log into websites and apps more securely and easily.
KeePassDX allows you to create and use Passkeys since version 4.2.0, it allows you to use this authentication system securely completely offline.

# Why Passkeys ?

This authentication method should be preferred against password filling because :
* It's **more secure**, Passkeys are bound to the website or app they were created for. You can't be tricked into using your passkey on a fake site, unlike passwords. The website/app only stores your public key. If their server is breached, attackers don't get your actual credential (the private key, which stays on your database). With passwords, a breached database often means stolen password hashes. Each passkey is cryptographically strong and unique per site, eliminating problems of weak or reused passwords.
* It offers a **better user experience**, logging in is typically as easy as opening your KeePass database and there is no problem with form recognition.

# Set-up

_The service that manages passkeys is **only available on Android version 14 (API 34) and above**, so make sure you have a device with a compatible ROM._

1. Activate KeePassDX Credential Provider / Autofill:
* Click on `Settings → Form filling → Credential provider service`

<img width="400" alt="activate service" src="https://github.com/user-attachments/assets/aab3cf74-a29d-41ee-881c-366be068662c" />

2. Select **KeePassDX** in the `Passwords, Preferred service for passwords, passkeys & autofill` menu on your device.

<img width="400" alt="preffered service" src="https://github.com/user-attachments/assets/830e24f8-e873-466e-9530-120d61a7cbe8" />

_Note: It is mandatory to set KeePassDX as the primary autofill service during setup, however once it is enabled, it will show up as an "additional service" in autofill settings, and you can change back to another primary autofill service while enabling KeePassDX as an additional service. This allows you to autofill passwords from a different password manager but still have KeePassDX respond to passkey requests._

_Once selected, the `Credential provider service` toggle is now on, it switches back to off if another Credential provider / Autofill service in the system is selected, but KeePassDX will still respond to passkey requests as long as it is enabled as an "additional service"._

3. A dialog box may ask you if you are sure to trust the app:

<img width="400" alt="trust new service" src="https://github.com/user-attachments/assets/c3c7e3f9-7fa3-4511-9404-355837ab60be" />

**KeePassDX is open source**, so you just need to check the points that matter to you in the source code and validate if you agree.

4. Since you will be using Passkeys to log in to websites, you must choose a compatible web browser that you trust and configure it to use an external Passkey service.
You will usually configure this behavior in your browser settings `Browser : Settings → Autofill → Use other services`.

5. For users using the _Libre_ build of KeePassDX, you will need to select the browser from the list of [privileged apps](#Privileged-apps) in `Settings → Form filling → Passkeys settings → Privileged apps`

<img width="select privileged app" alt="Image" src="https://github.com/user-attachments/assets/695b46bc-ee8b-4e59-b170-47eaefd4a1c2" />

6. In many browsers, you need to enable Autofill settings for third parties in order to use passkeys (see [Browser Autofill service](#Browser-Autofill-Service)).

7. The Credentials Providers service also enables the Autofill service by default, since the two are closely related. If you do not want to use Autofill, you can disable Autofill suggestions and pop-ups by enabling `Settings -> Form filling -> Autofill settings -> Autofill suggestions`.

## Settings

### Close Database

Allows the **database to be closed automatically** when a Passkey entry is selected manually or automatically for use.

Does not close the database when a Passkey entry is created.

### Privileged apps

A list automatically created dynamically that allows you **to select trusted browsers** to use as the relying party Passkey link mapper.

A **privileged application** is an application that links an Android application to a website via its relying party. For example, Chrome or Firefox are privileged applications that validate each Passkey URL `https://[relyingParty]`.

The privileged application also **automatically links between an Android application package and its website** by checking the file `https://[relyingParty]/.well-known/assetlinks.json`.

If an Android application is used to connect with a Passkey, KeePassDX needs to know its package name and signature for security reasons, which must be present in the corresponding entry. An entry created with KeePassDX will have its own parameters in custom fields (ie : `AndroidApp` and `AndroidApp Signature`), but this may not be the case if you created your Passkey with another KeePass client (see [Error Signature Missing](#Signature-missing) section).

An Android app used on its own, which does not have a website, does not need a privileged application, but these are rare cases for common services.

_Note : A privileged application is added to the list when an application installed on the system is capable of handling an https URL link._

### Auto Select

You can enable this option **to fill in an entry more quickly** only if the Passkey server allows it (for example, this option works with [https://webauthn.io/](https://webauthn.io/) but not with [https://www.passkeys.io/](https://www.passkeys.io/))

This allows you to **skip the step** of selecting the KeePassDX Credential Provider or validating the passkey if it is unique in the database.

### Backup Eligibility

The Backup Eligibility (BE) parameter allows to tell the passkey protocol that the public key credential source is **allowed to be backed up**. This variable is used by default only when creating a Passkey entry and has no effect once the Passkey has been created.

This is an important variable because some servers return an error when you use a passkey created from another Passkey client (see [Error server rejection](#Server-rejection)).

_Note: The corresponding value per entry should not be manually modified because it must remain consistent with the server value, which cannot be changed._

### Backup State

The Backup State (BS) parameter allows to tell the passkey protocol that a passkey entry, created with Backup Eligibility activated, **has been backed up externally**. In the case of KeePass, this means that you are using a **copy of the database on another Passkey client or on a different device**.

This value is used by default when creating an entry but only takes effect if Backup Eligibility is enabled.

It is possible to dynamically change its value for a specific entry by changing the custom field “Passkey Backup State” to 0 or 1.

# Create a Passkey entry

KeePassDX makes it easy to create Passkey credentials by saving them in an entry in your database.
Of course, the service you want to connect to must offer Passkey creation and usage.

1. When the service prompts you to create a Passkey, for example with a dedicated button, a dialog box appears.

![passkey_create_dialog](https://github.com/user-attachments/assets/db11ae70-b49f-45ed-9673-516929445715)

2. Click on the main button to start the creation. If an error message appears, refer to the [Errors](#Errors) section.

3. KeePassDX launches in Registration Mode (Passkeys), open your database if it is not already open.

4. Click the `+` button and `Add Entry` to add a new passkey entry.

5. Verify that the **title** is correct and press the validate button. **Note: It is not recommended to modify the other fields as they contain information that will enable the cryptographic passkey challenges to be performed correctly.**

<img width="400" alt="passkey entry creation" src="https://github.com/user-attachments/assets/b6726168-58c5-4a5f-8298-cbf23879a480" />

6. Press the confirmed button, your passkey for this service has been created.

<img width="400" alt="success passkey creation" src="https://github.com/user-attachments/assets/f2a1b67b-8b46-4058-aa53-a4f3d0583e95" />

## Passkey Entry

A Passkey entry is an entry like any other in KeePass, but with customized fields that may differ slightly from other KeePass clients.

The custom fields used follow the KeePassXC nomenclature with names beginning with `KPEX_PASSKEY_`, but the display is labeled for better visibility by the user.

KeePassDX adds two additional fields if Passkeys are also used to authenticate to applications:
 - `AndroidApp` which is also used by autofill to identify an Android application package
 - `AndroidApp Signature` which contains the signature of the corresponding `AndroidApp` package name.

# Use a Passkey entry

### Local use

_Local use is the easiest way and allows you to retrieve Passkeys from the service on the device where KeePassDX is installed._

1. Click the Passkey login button for your service.

<img width="400" alt="login passkey" src="https://github.com/user-attachments/assets/cce6b26c-436f-42fb-8489-4e339ab1e28f" />

  * If your **database is already open and there is only one passkey entry** for this service, then the connection is established without any further action.
  * If your **database is already open and there are multiple passkeys entries** for this service, one of the keys will be chosen at random in the main button. However, you can select the one you want by clicking `Sign-in options`.
  * If your **database is closed**, clicking on the main button will allow you to open it.

2. Click on the main button to start the usage workflow. If an error message appears, refer to the [Errors](#Errors) section.

3. KeePassDX launches in Selection Mode (Passkeys), open your database.

4. Select the entry corresponding to your service.

  * If **there is only one passkey entry in your database**, the authentication is made automatically
  * If **there are multiple passkeys entries in your database**, simply select the one you want to use manually.

<img width="400" alt="logged in" src="https://github.com/user-attachments/assets/b6c4f243-ba45-4c02-8074-0571a9464fd2" />

### Cross Device Authentication

_You can also use your Passkeys from your phone to log in to a service from another device by bluetooth without going through the internet. This is very convenient for easily connecting to a web service on a PC, for example._

_**Please note: There are still limitations to this method, which depends on the Credential Provider API of your phone which uses Google Play Services and depends on the remote device. If the two are not compatible, the procedure will fail. Refer to the documentation for your second device for more information.**_
1. The KeePassDX Free build does not need to perform this operation, it validates the Play services package by default, but if you are using the **KeePassDX Libre build**, you must set **Play services as a [privileged app](#privileged-apps)**. If you agree to have your Passkeys transferred to this service, then verify the `com.google.android.gms` signature and set the package as a privileged application. The known signatures : 
* `7C:E8:3C:1B:71:F3:D5:72:FE:D0:4C:8D:40:C5:CB:10:FF:75:E6:D8:7D:9D:F6:FB:D5:3F:04:68:C2:90:50:53`
* `D2:2C:C5:00:29:9F:B2:28:73:A0:1A:01:0D:E1:C8:2F:BE:4D:06:11:19:B9:48:14:DD:30:1D:AB:50:CB:76:78`
* `F0:FD:6C:5B:41:0F:25:CB:25:C3:B5:33:46:C8:97:2F:AE:30:F8:EE:74:11:DF:91:04:80:AD:6B:2D:60:DB:83`
* `19:75:B2:F1:71:77:BC:89:A5:DF:F3:1F:9E:64:A6:CA:E2:81:A5:3D:C1:D1:D5:9B:1D:14:7F:E1:C8:2A:FA:00`

2. On your other device (here on a Windows web browser), click the Passkey login button.

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/73297c17-d463-45f4-9f81-ccf70f0abc7c" />

3. Choose Android device (the first option).
4. A dialog box will ask you to activate Bluetooth. Activate it if it is not already activated, and a QR code will be displayed.

<img width="400" alt="Image" src="https://github.com/user-attachments/assets/3b2045d7-1330-43f9-9d78-b3df2b43eb7b" />

5. Scan from your Android device containing KeePassDX with your QR code reader app. 

6. Connect the devices (establish device trust) in the system dialog on the phone.

7. A link will redirect you to KeePassDX to select the Passkey entry to use.
  Voilà! The selected entry will allow you to connect to your second device.

8. After the device trust has been established, the phone will appear the next time you try to log in with a passkey. I.e. on https://webauthn.io use the option Authenticate.

<img width="500" alt="Image" src="https://github.com/user-attachments/assets/be1614e4-4fd0-486d-843f-80b762c2d175" />

_Thanks @alensiljak_, [tested](https://github.com/Kunzisoft/KeePassDX/issues/1421#issuecomment-3424039332) with Windows and Android 16 on a Samsung phone, using the [passkeys.io](https://passkeys.io) website. 

# Extensions

## Pseudo-Random Function

Starting with version 4.5.0, KeePassDX supports the Pseudo-Random Function (PRF) extension, that allows web applications to derive secret keys directly from an Entry during Passkey authentication. This unlocks end-to-end encrypted data or decrypting a secure third-party vault using only your passkey, without needing a separate password. Used, for example, to back up data in WhatsApp.
The `KPEX_PASSKEY_PRF` field contained in your Passkey entry is the secret used to encrypt the symmetric content requested by the extension.
You can try out the extension on: 
 - Corbado : https://webauthn-passkeys-prf-demo.explore.corbado.com
 - PasskeyPRF : https://www.passkeyprf.com/

# Errors

## No dialog appears

If no passkey window appears, check that your **Android ROM and web browser is compatible and up to date**. Otherwise, try restarting the Credential Provider Service by **disabling and re-enabling the toggle**.

### Browser Autofill Service

Please be sure to **enable the Autofill service for third parties in your browser**.
The _Credential Provider service_ is basically the same old _Autofill service_ with new features, and because browsers block services outside their ecosystem by default, you must configure this behavior manually from your browser. Feel free to leave feedback for the developers of your favorite browser to help change and improve this behavior.
https://github.com/Kunzisoft/KeePassDX/wiki/AutoFill#no-autofill-view-display

## Privileged Apps

A dialog box displaying the message `Origin is not being returned as the calling app did notmatch the privileged allowlist` indicates that you are attempting to use an unrecognized browser in privileged applications. Therefore, it cannot provide a correct web origin.

_This can happen if, for example, you try to use the Chrome browser, which is not open source, with KeePassDX Libre._
If you trust the browser application to delegate Passkeys authentication tasks, then you can add it as a privileged custom application in `Setting → Form filling → Passkeys settings → Privileged apps`.

## Signature Missing

A dialog box displaying the message `Signature missing` appears if the calling app is not recognized. This dialog box shows the package name and signature of the application attempting to use the key, this usually happens if a key has been registered in another program.

In order to meet minimum security requirements, KeePassDX verifies that a passkey is being requested for use by a recognized application.

 * If it is a web browser that has not yet been used for this purpose, cancel the operation and manually select the browser you trust in `Settings - Form filling - Passkeys settings - Privileged apps.`
 * If the package name and signature match an application that you want to trust to access the passkey, simply press OK. The app signature will be added to the Passkey entry _(if the database is open for writing)_ and the passkey will be issued.

## Wrong signature

If you try to log in to an app whose signature is not recognized by the passkey, a “Wrong signature for [appId]” error will appear.
This is a security measure designed to prevent you from signing in using an app that hasn't been signed by the developer of the app that generated the passkey, as the app may have been tampered with. Make sure you know where you downloaded the app from.

Some developers ship several apps that are meant to work with the same passkey. For example, [Telegram](https://telegram.org/) has a direct download from their website app with app id `org.telegram.messenger.web` and a Google Play Store app with id `org.telegram.messenger`. Passkeys are meant to work across versions and Telegram confirms that in their [assetlinks.json](https://telegram.org/.well-known/assetlinks.json). However, KeePassDX cannot fetch this file because it does not have internet access. This results in a wrong signature error if you try to use the passkey from one app version in the other.

You can fix this by manually editing the passkey entry. KeePassDX keeps track of which app the passkey belongs to with the entries`AndroidApp` and `AndroidApp Signature`. You can add an additional app by creating new entries `AndroidApp_1` and `AndroidApp Signature_1` with the appropriate values for the other app.

## User not verified

If the message `User verification is not allowed for this opened database` appears, it means that you have opened your database with User Verification mode disabled and that the service is requesting it. Simply close your database and restart the service authentication which will force your database to open in User Verification mode.

## Server rejection

In some cases, the server will reject the Passkey you are trying to use for authentication.
This can happen if you used **another Passkey client to create your keys** but the [Backup Eligibility](#Backup-Eligibility) variable was disabled, or if you saved the browser package directly to the entry.

### Passkey created externally

If the passkey has been saved by another client or on another device with BE disabled, there are two solutions:
- **Simply create a new Passkey entry for this service**. This is the recommended method.
- Add the unprotected custom field `KPEX_PASSKEY_FLAG_BE` with a value of `0` to the Passkey entry if the field label `Passkey Backup Eligibility` is not present. If that doesn't work try adding a `KPEX_PASSKEY_FLAG_BS` field with a value of `0` if the field label `Passkey Backup State` is not present. **This solution is not recommended**, as it manually changes a value on the assumption that the server will accept a backup (i.e., the use of a passkey on another client) simply because the variable has the same value but does not actually verify the client used.

### Bad signature

If you have registered your browser signature in the entry:
- Enable the browser in the list of [privileged apps](#Privileged-Apps)
- Remove the `AndroidApp` and `AndroidApp Signature` fields in the entry

### Request cancelled

In some native apps, creating a passkey entry is blocked because the app deliberately prevents you from manually saving a passkey entry in a new KeePassDX activity.
The solution is to create the passkey entry in a web browser in the same device and then sign in to the app by agreeing to save the app’s signature in the passkey entry you’ve already created.

_[Issue X (twitter) blocking passkey creation](https://github.com/Kunzisoft/KeePassDX/issues/2465)_

## Out of time

`Out of time` simply indicates that the time for creating or using the Passkey has expired. You must therefore repeat the procedure by closing and reopening the dialog box.