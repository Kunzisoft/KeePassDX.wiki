For the moment, Auto-fill works with a basic algorithm and may not recognize all forms, but will be improved with the code of [Android-AutofillFramework](https://github.com/googlesamples/android-AutofillFramework) for better recognition of forms and browsers.

![device-2018-03-27-141209](https://user-images.githubusercontent.com/19224038/37966524-1396eec8-31c9-11e8-8f07-6fc1c7fd4c42.png)

The user must select the entry to fill in username and password in a field explicitly defined with `android:autofillHints` or if it contains keywords (username and password).

Copy/paste is a different function of the app. When the app is started in auto-fill mode (after clicking "Sign in with KeePassDX"), each entry becomes a callback function that returns username and password.

## Why is the auto-fill not available for Android devices running anything before Android N (7.0 API 24)?
The [auto-fill](https://developer.android.com/guide/topics/text/autofill) service is built directly into the heart of the Android system, and was not present in earlier versions.

KeePassDX will not use the [accessibility service](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService) for older devices. It is a service which is not made for this purpose, and this technical aspect is deprecated by Google. In addition, this will require too much work for devices that are no longer produced.

You can however use the [Magikeyboard](https://github.com/Kunzisoft/KeePassDX/wiki/Magikeyboard), which was specifically created to overcome this problem and is compatible with older devices.