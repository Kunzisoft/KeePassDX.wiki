# What is Passkeys?

**Passkeys** are a passwordless sign-in method using cryptographic key pairs stored on your devices to log into websites and apps more securely and easily.
KeePassDX allows you to create and use Passkeys since version 4.2.0, it allows you to use this authentication system securely completely offline.

# Why Passkeys ?

This authentication method should be preferred against password filling because :
* It's **more secure**, Passkeys are bound to the website or app they were created for. You can't be tricked into using your passkey on a fake site, unlike passwords. The website/app only stores your public key. If their server is breached, attackers don't get your actual credential (the private key, which stays on your database). With passwords, a breached database often means stolen password hashes. Each passkey is cryptographically strong and unique per site, eliminating problems of weak or reused passwords.
* It offers a **better user experience**, logging in is typically as easy as opening your KeePass database and there is no problem with form recognition.

# Set-up

**_The service that manages passkeys is only available on Android version 14 (API 34) and above, so make sure you have a device with a compatible ROM._**

1. Activate KeePassDX Credential Provider / Autofill:
* Click on `Settings → Form filling → Credential provider service`

2. Select **KeePassDX** in the `Passwords, Preferred service for passwords, passkeys & autofill` menu on your device.

_Once selected, the `Credential provider service` toggle is now on, it switches back to off if another Credential provider / Autofill service in the system is selected._

3. A dialog box may ask you if you are sure to trust the app:

**KeePassDX is open source**, so you just need to check the points that matter to you in the source code and validate if you agree.

**Note: If no passkey window appears, check that your web browser is compatible and up to date. Otherwise, try restarting the Credential Provider Service by disabling and re-enabling the toggle.**

## Create a Passkey entry

KeePassDX makes it easy to create Passkey credentials by saving them in an entry in your database.
Of course, the service you want to connect to must offer Passkey creation and usage.

1. When the service prompts you to create a Passkey, for example with a dedicated button, a dialog box appears.

2. Click on the main button to start the creation. If an error message appears, refer to the [Errors](#Errors) section.

3. KeePassDX launches in Registration Mode (Passkeys), open your database if it is not already open.

4. Click the `+` button and `Add Entry` to add a new passkey entry.

5. Verify that the **title** is correct and press the validate button. **Note: It is not recommended to modify the other fields as they contain information that will enable the cryptographic passkey challenges to be performed correctly.**

6. Press the confirmed button, your passkey for this service has been created.

## Use a Passkey entry

### Local use

_Local use is the easiest way and allows you to retrieve Passkeys from the service on the device where KeePassDX is installed._

1. Click the Passkey login button for your service.

  * If your **database is already open and there is only one passkey entry** for this service, then the connection is established without any further action.
  * If your **database is already open and there are multiple passkeys entries** for this service, one of the keys will be chosen at random in the main button. However, you can select the one you want by clicking `Sign-in options`.
  * If your **database is closed**, clicking on the main button will allow you to open it.

2. Click on the main button to start the usage workflow. If an error message appears, refer to the [Errors](#Errors) section.

3. KeePassDX launches in Selection Mode (Passkeys), open your database.

4. Select the entry corresponding to your service.

  * If **there is only one passkey entry in your database**, the authentication is made automatically
  * If **there are multiple passkeys entries in your database**, simply select the one you want to use manually.

### Cross Device Authentication

_You can also use your Passkeys from your phone to log in to a service from another device by bluetooth without going through the internet. This is very convenient for easily connecting to a web service on a PC, for example._

_**Please note: There are still limitations to this method, which depends on the Credential Provider API of your phone and the remote device. If the two are not compatible, the procedure will fail. Refer to the documentation for your second device for more information.**_

1. On your other device (here on a Windows web browser), click the Passkey login button.

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/73297c17-d463-45f4-9f81-ccf70f0abc7c" />

2. Choose Android device (the first option).
3. A dialog box will ask you to activate Bluetooth. Activate it if it is not already activated, and a QR code will be displayed.

<img width="500" alt="Image" src="https://github.com/user-attachments/assets/3b2045d7-1330-43f9-9d78-b3df2b43eb7b" />

4. Scan from your Android device containing KeePassDX with your QR code reader app. 

5. Connect the devices (establish device trust) in the system dialog on the phone.

6. A link will redirect you to KeePassDX to select the Passkey entry to use.
  Voilà! The selected entry will allow you to connect to your second device.

7. After the device trust has been established, the phone will appear the next time you try to log in with a passkey. I.e. on https://webauthn.io use the option Authenticate.

<img width="500" alt="Image" src="https://github.com/user-attachments/assets/be1614e4-4fd0-486d-843f-80b762c2d175" />

_Thanks @alensiljak_, [tested](https://github.com/Kunzisoft/KeePassDX/issues/1421#issuecomment-3424039332) with Windows and Android 16 on a Samsung phone, using the [passkeys.io](https://passkeys.io) website. 

# Errors

## Privileged Apps

A dialog box displaying the message `Origin is not being returned as the calling app did notmatch the privileged allowlist` indicates that you are attempting to use an unrecognized browser in privileged applications. Therefore, it cannot provide a correct web origin.

_This can happen if, for example, you try to use the Chrome browser, which is not open source, with KeePassDX Libre._
If you trust the browser application to delegate Passkeys authentication tasks, then you can add it as a privileged custom application in `Setting → Form filling → Passkeys settings → Privileged apps`.

## Signature Missing

A dialog box displaying the message `Signature missing` appears if the calling app is not recognized. This dialog box shows the package name and signature of the application attempting to use the key, this usually happens if a key has been registered in another program.

In order to meet minimum security requirements, KeePassDX verifies that a passkey is being requested for use by a recognized application.

 * If it is a web browser that has not yet been used for this purpose, cancel the operation and manually select the browser you trust in `Settings - Form filling - Passkeys settings - Privileged apps.`
 * If the package name and signature match an application that you want to trust to access the passkey, simply press OK. The app signature will be added to the Passkey entry _(if the database is open for writing)_ and the passkey will be issued.

## Out of time

`Out of time` simply indicates that the time for creating or using the Passkey has expired. You must therefore repeat the procedure by closing and reopening the dialog box.