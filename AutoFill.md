For the moment, Autofill works with a basic algorythm and may not recognize all forms but will be improved with the code of [android-AutofillFramework](https://github.com/googlesamples/android-AutofillFramework) for better recognition of forms and browsers.

![device-2018-03-27-141209](https://user-images.githubusercontent.com/19224038/37966524-1396eec8-31c9-11e8-8f07-6fc1c7fd4c42.png)

The user must select the entry to fill username and password in field explicitly defined with `android:autofillHints` or if contains keywords (here username and password).

Copy/Paste is not the same feature of the app, when the app is started in Autofill mode (after a click on "Sign in with KeePass DX"), each entry becomes a callback function who returns username and password.

## Why is the autofill not available for Android devices below Android N (7.0 API 24)?
The [autofill](https://developer.android.com/guide/topics/text/autofill) is a service built directly into the heart of the Android system and is not present in older versions.

KeePassDX will not use the [accessibility service](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService) for older devices. It is a service which is not made for this purpose and this technical aspect is deprecated by google. In addition, this will require too much work for devices that are no longer produced.

But you can use the [Magikeyboard](https://github.com/Kunzisoft/KeePassDX/wiki/Magikeyboard), which was specifically created to overcome this problem and is compatible with older devices.