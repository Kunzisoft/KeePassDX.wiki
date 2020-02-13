# File Manager

**KeePassDX App** uses external file manager of your device and uses the [connection capabilities](https://developer.android.com/guide/topics/providers/document-provider) of these third-party app to edit .kbdx files.

KeePassDX communicates with a separate file manager or cloud clients that can be online or offline, the goal is to encapsulate the components and stay in the philosophy of free software with the best security possible.

It is not planned to integrate the cloud APIs directly to KeePassDX because it would be necessary to integrate each client one by one (incidentally could cause security breaches and are not necessarily under free license with open code).

Competing data synchronization has not been developed yet but is planned.

# Explanation

You have to see KeePassDX as a file editor. Links in "recent databases" are only quick references to access historic links provides by external file manager.

Several file managers offer links with a limited duration or with break conditions. In this case, the link can be broken and KeePassDX shows the error "Could not find file. Try reopening it from you file browser". Ask the developers of your file manager app to modify this behavior.

*If the link is broken, reopen the file manager first, then select the .kdbx file from it. 
KeePassDX will then launch automatically with the right configuration.*

Note that opening a .kdb or .kdbx file from the KeePassDX "OPEN" button offers a better chance of keeping an active link (because it adds the flag [FLAG_GRANT_PERSISTABLE_URI_PERMISSION](https://developer.android.com/reference/android/content/Intent#FLAG_GRANT_PERSISTABLE_URI_PERMISSION))

# Compatibility

Several file managers ignore the file write request implicitly defined in the intent (flag [FLAG_GRANT_WRITE_URI_PERMISSION](https://developer.android.com/reference/android/content/Intent.html#FLAG_GRANT_WRITE_URI_PERMISSION)). To overcome this problem, KeePassDX explicitly requests write access rights.

In order to have the most complete visibility of online services that work with KeePassDX, you can leave comments to indicate if your file manager or cloud client is fully working or not.

*The creation of a file manager fully compatible with WebDav and Cloud clients is under study. Feel free to mention tools that would facilitate its construction or file managers that keep KeePass links.*

| File manager / Cloud Client App | Works | Pros | Cons | Officially tested
| --- | --- | --- | -------- | --- |
| File (default app) | Fully | Integrated by default with multiple android systems ([Lineage OS](https://lineageos.org/), [AOSP](https://source.android.com/), ...) | - | Yes
| [Material Files](https://f-droid.org/en/packages/me.zhanghai.android.files/) | Yes | Source code open, Free license | - | No
| [NextCloud](https://f-droid.org/en/packages/com.nextcloud.client/) | - | Source code open, Free license | More difficult to set up for a private server | No
| [OwnCloud](https://f-droid.org/en/packages/com.owncloud.android/) | Partially | Source code open, Free license | More difficult to set up for a private server | No
| [Google Drive](https://play.google.com/store/apps/details?id=com.google.android.apps.docs) | Partially, synchronization is not done. [#172](https://github.com/Kunzisoft/KeePassDX/issues/172) | Easy to use | Unopened source code, proprietary license | No
| [Dropbox](https://play.google.com/store/apps/details?id=com.dropbox.android) | Breaks the file link systematically ([issue](https://www.dropboxforum.com/t5/Discuss-Developer-API/why-using-Intent-ACTION-OPEN-DOCUMENT-does-not-list-the-Dropbox/td-p/209654)) | - | Unopened source code, proprietary license | No
| [OneDrive](https://play.google.com/store/apps/details?id=com.microsoft.skydrive) | - | - | Unopened source code, proprietary license | No
| [PCloud](https://play.google.com/store/apps/details?id=com.pcloud.pcloud) | - | - | - | No