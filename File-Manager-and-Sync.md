# File Manager

The **KeePassDX** app uses your device's external file managers and the [*storage access framework* connection capabilities](https://developer.android.com/guide/topics/providers/document-provider) of these third-party app to edit .kbdx files.

KeePassDX communicates with a separate file manager, or cloud clients that can be online or offline, the goal is to encapsulate the components, in the philosophy of libre software with the best security possible.

It is not planned to integrate the cloud APIs directly in KeePassDX, because it would be necessary to integrate each client one-by-one (incidentally this could cause security breaches and is not necessarily compatible with the libre licensed code-base).

Competing data synchronization has not been developed, but is planned.

# Explanation

You should see KeePassDX as a file editor. Links in "recent databases" are only quick references to access historic links provides by an external file manager.

Several file managers offer links with a limited duration or with break conditions. In this case, the link can be broken and KeePassDX shows the error `Access to the file has been revoked. Please reopen it from the associated file manager.` or `Could not find file. Try reopening it from you file browser`. You must therefore reselect the database file from your file manager. (You can ask the developers of your file manager app to modify this behavior.)

*If the link is broken, re-open the file manager first, then select the .kdbx file from it. 
KeePassDX will then launch automatically with the right configuration.*

Note that opening a .kdb or .kdbx file from the KeePassDX "Open" button offers a better chance of keeping an active link (because it adds the flag [FLAG_GRANT_PERSISTABLE_URI_PERMISSION](https://developer.android.com/reference/android/content/Intent#FLAG_GRANT_PERSISTABLE_URI_PERMISSION))

# Compatibility

When using Storage Access Framework, write permissions are no longer required. But beware of the links provided, if you select your file from the list of recent files, the file may be read-only. Several file managers ignore the file write request implicitly defined in the intent (flag [FLAG_GRANT_WRITE_URI_PERMISSION](https://developer.android.com/reference/android/content/Intent.html#FLAG_GRANT_WRITE_URI_PERMISSION)).

In order to have the most complete visibility of the file services that work with KeePass, you can leave comments to indicate whether your file manager or your cloud client is fully working or not.

*The creation of a file manager fully compatible with WebDAV and cloud clients is under study. Feel free to mention tools that would facilitate its construction, or file managers that keep KeePass links.*

| File manager / cloud client app | Works | Pros | Cons | Officially tested
| --- | --- | --- | -------- | --- |
| File (default app) | Fully | Integrated by default with multiple Android systems ([Lineage OS](https://lineageos.org/), [AOSP](https://source.android.com/), ...) | - | Yes
| [Material Files](https://f-droid.org/en/packages/me.zhanghai.android.files/) | Yes | Libre | - | No
| [NextCloud](https://f-droid.org/en/packages/com.nextcloud.client/) | - | Libre | More difficult to set up for a private server | No
| [OwnCloud](https://f-droid.org/en/packages/com.owncloud.android/) | Partially | Libre | More difficult to set up for a private server | No
| [Google Drive](https://play.google.com/store/apps/details?id=com.google.android.apps.docs) | Partially, synchronization is not done. [#172](https://github.com/Kunzisoft/KeePassDX/issues/172) | Easy to use | Unopened source code, proprietary license | No
| [Dropbox](https://play.google.com/store/apps/details?id=com.dropbox.android) | Breaks the file link systematically ([issue](https://www.dropboxforum.com/t5/Discuss-Developer-API/why-using-Intent-ACTION-OPEN-DOCUMENT-does-not-list-the-Dropbox/td-p/209654)) | - | Unopened source code, proprietary license | No
| [OneDrive](https://play.google.com/store/apps/details?id=com.microsoft.skydrive) | - | - | Unopened source code, proprietary license | No
| [PCloud](https://play.google.com/store/apps/details?id=com.pcloud.pcloud) | - | - | - | No
| [Samsung "My Files"](https://play.google.com/store/apps/details?id=com.sec.android.app.myfiles) | Breaks the file link systematically | - | Unopened source code, proprietary license | No