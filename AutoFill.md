For the moment, Autofill works with a basic algorythm and may not recognize all forms but will be improved with the code of [android-AutofillFramework](https://github.com/googlesamples/android-AutofillFramework) for better recognition of forms and browsers.

![device-2018-03-27-141209](https://user-images.githubusercontent.com/19224038/37966524-1396eec8-31c9-11e8-8f07-6fc1c7fd4c42.png)

The user must select the entry to fill username and password in field explicitly defined with `android:autofillHints` or if contains keywords (here username and password).

Copy/Paste is not the same feature of the app, when the app is started in Autofill mode (after a click on "Sign in with KeePass DX"), each entry becomes a callback function who returns username and password.