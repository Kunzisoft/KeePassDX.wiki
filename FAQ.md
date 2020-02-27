## Why KeePassDX?
It is an Android app implementation of the KeePass password manager.

KeePassDX was created to meet the security and usability needs of having a KeePass app on Android:
 * Easy secure password management and form filling tools.
 * Only libre software tools to guarantee the security of the app.
 * Libre software store and no closed API
 * Native langage (Java) for weight, security and a better integration of the app.
 * Android design, architecture and ergonomics.

## What makes KeePassDX stand out from other password managers?
 * Your sensitive data is not stored on a private server or in a closed cloud. You have control of your passwords.
 * KeePass file standards are used to maintain compatibility and portability with different devices (computers and portable devices with different operating systems).
 * The code is libre software, meaning you can check how the encryption algorithms are implemented.
 * The developers are attentive to your needs, and can even integrate the features you define.
 * No advertising. Not even in the free version.

## Can I open my database without my master key (master password and/or keyfile)?
**No**, you can not open a database file without the master password (and/or) the associated keyfile. Be sure to remember your master password and save the keyfile in a safe place.

## Can I open my database easily other than with a password?
**Yes**, there is a secure fingerprint opening option for Android devices that support this feature, so no one can access the app without scanning your fingerprint or enter your master key. (You must always know your master password, the fingerprint is only a quick unlock tool.)

## How am I sure my passwords are safely stored in the app?
Users are allowed to save and use passwords, keys and digital identities in a secure way by **integrating the last encryption algorithms** and **Android architecture standards**. All the source-code can be used, studied, changed, and distributed freely.

You can increase the security of your database by changing the encryption algorithm and increase the rounds of encryption keys. (In Settings → Database Settings when your database is open) _Warning: Increase the number of rounds sparingly to maintain a reasonable opening time._

## Why not an online version?
The offline and online client concepts only exists ih other apps because the file access network tools are directly integrated into the code of the main app. This is a very dubious choice considering **it is not normally the purpose of an Android password management app to take care of external file synchronization on clouds** (which can be under closed licensed and recover your database), it is rather the purpose of the [file manager app](https://developer.android.com/guide/topics/providers/document-provider).

## Can I store my data in cloud storage?
Yes. You can of course add the cloud app of your choice to your file manager ([NextCloud](https://f-droid.org/en/packages/com.nextcloud.client/). We recommend using a cloud with a personal server and AGPLv3+ license, like [NextCloud](https://f-droid.org/en/packages/com.nextcloud.client/). If you want a minimal tool, use [BorgBackup](https://borgbackup.readthedocs.io/en/stable/).

## How do I open my database file from a cloud?
KeepassDX uses the default file manager on your device. **If this manager is not connected to your cloud, you need to open your cloud app and select your database file.** The linked file provided by the content provider may have a strange name with a series of numbers and letters (like eab4678a-33f1-4890-acba-42f1b5cbac13), the alias feature can be used for better visibility.

Creating or modifying an existing libre file manager app would make it easier to open remote files.

## Why do I see an error asking me to re-open the database file from my file browser?
KeePassDX uses one of your device's file manager and stores the generated links in the "recent databases" list.
If the selected file manager breaks the link, it is necessary to re-open the file from your manager because it does not have the functionality to keep the persistent links. (More info on this in [File Manager and Sync](https://github.com/Kunzisoft/KeePassDX/wiki/File-Manager-and-Sync))

## Can I recover my passwords on another device if I loose my main device?
**Yes**, but you **must save the .kdb or .kdbx file from your database to external storage first** (like a hard-drive or to a secure cloud). It is recommended to save your data after each modification in case you loose your Android device. That way you can retrieve the data and import it into a new installation of KeePass DX on your new Android device.

## Does this app display attachments?
Not at the moment, but it's planned. Other features take precedence.

## Why is the database file smaller after a save?
The code for the database is constantly optimized (by ordering the nodes, managing the compression, and using the adapted version of the base). The filesize will be smaller, but all data will be present.

## Why are updates not available at the same time on all stores?
 - the **Play Store** only needs an APK to be generated and manually signed to be added, it usually takes a few hours to be available because it is deployed with Fastlane. The management of the APK and its data by the Google servers is obscure.
 - On **F-Droid**, to ensure the code is libre, it checks the sources of the Git repository directly (by checking the presence of new tags). Then an APK is built that the server signs during the compilation of the code and dependencies. Updating the project takes 1-5 days for F-Droid to analyze all available repositories, build sources and deploy the generated APK. So F-Droid is slower for deployment, but is run by volunteers and guaranteed to be a clean APK. :)

## Why a Libre, Free and Pro version?
All versions currently have the same usage features.

 * [The Libre version](https://www.f-droid.org/en/packages/com.kunzisoft.keepass.libre/) is the version provided by F-Droid, it is guaranteed to have no proprietary code, and is not linked to any closed services. The app is automatically signed and compiled from the GitHub repository. It is possible to unlock the themes with a procedure.
 * [The Free version](https://play.google.com/store/apps/details?id=com.kunzisoft.keepass.free), for everyday use, is the basic version at the Google Play Store. It is compiled and signed by the developers, and sent to the Play Store to be cataloged by Google. It has the same features as other versions with alternative themes blocked.
 * [The Pro version](https://play.google.com/store/apps/details?id=com.kunzisoft.keepass.pro), is for people who want everything, is the unlocked version of the Google Play Store. It has unlocked themes, the possibility to configure the Steam TOTP and will have content to facilitate the integration of entries for commonly used services. (It is currently available only to assist development.)

For the moment, there is no difference between the Libre, Free and Pro version of the code (except for access to the alternative themes and for Steam TOTP generation). Later, the pro version will offer content to easily fill in entries for the most used commercial services, (mainly sign-in icons and templates for Google, Amazon …) but no services in the background of the app.
The Libre version will remain a version without any proprietary content and will not offer basic tools facilitating the recording of commonly used inputs.

## Why not give direct access to alternative themes?
Instead of providing any functionality, they are a cool incentive to contribute, and replace the advertisement.

The procedure to unlock these themes in KeePass Libre is sent by e-mail manually so feel free to ask at [contact@kunzisoft.com](mailto:contact@kunzisoft.com) if you have made a contribution.

## Why is KeePassDX still in beta?
**Developments are not yet completed** and basic features such as managing attachments and synchronization are not yet integrated. Of course, the app respects a specific update workflow to avoid bugs even in its beta version.

## Is an iOS version planned?
**Yes**, but the Android version is used by a majority of users and only if there is high demand.

## Can I suggest features and report bugs for the app?
**Yes**, do so on GitHub: [https://github.com/Kunzisoft/KeePassDX/issues](https://github.com/Kunzisoft/KeePassDX/issues)