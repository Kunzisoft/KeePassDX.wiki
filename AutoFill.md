**Autofill service can fill out the views in other apps** with credentials provided by KeePassDX.

The Autofill service is managed by the system and has limitations. KeePassDX only sends visuals and content that will be displayed and filled by this Android service (as a popup or in the keyboard if it is compatible).

# Set-up

1. Activate KeePassDX Autofill:
 * Click on `Settings → Form filling → Set default autofill service` or `Settings → Form filling → Credential provider service` since version 4.2.0

2. Select **KeePassDX** in the *Autofill service* or *Passwords, Preferred service for passwords, passkeys & autofill* menu on your device.
_Once selected, the `Set default autofill service` or `Credential provider service` toggle is now on, it switches back to off if another Credential provider / Autofill service in the system is selected._

3. A dialog box may ask you if you are sure to trust the app:

**KeePassDX is open source**, so you just need to check the points that matter to you in the source code and validate if you agree.

4. Activate Browser Autofill:

For Chrome and its derivatives: 
 * `Chrome → Settings → Autofill services → Autofill using another service`

5. Activate special OS settings:

Activating settings in your system may be necessary to use Autofill, otherwise you will not be able to open the app from the key button.

*Some systems require the activation of special permissions (Xiaomi - MIUI)*:
 * In `Settings → Manage Apps → KeePassDX → Other permissions`, turn on `Display pop-up windows while running in the background` permissions.

Alternatively, you can disable MIUI optimizations which block a lot of elements in an unjustified way on the device:
 * Activate the developer mode in `Settings → About Phone` by tapping `Build number` seven times.
 * In `Settings → Additional Settings → Developer Options`, turn off `MIUI optimization` and restart the device.

*Battery saver*:
 * Some systems restrict applications to save battery. This may affect the opening of the Autofill. In this case, set the parameter `Battery Saver` to `No restriction`. (Note that the app does not use the battery unnecessarily)

# Form security

Please note that the use of the Autofill service in third party forms cannot be secured by KeepassDX, make sure you trust the applications and the websites using it.

# Usage

## Inline suggestions

Instead of a pop-up, an inline suggestion card is displayed directly in your keyboard. It works the same way as a popup but always stays in the same place on the keyboard and does not move around the form. This feature is available since Android R.

![Sign_In_Inline](https://user-images.githubusercontent.com/19224038/110775061-ca72f400-825e-11eb-814a-5ec641c78610.jpg)

**_Note that this feature is only a visual aid, the popup may reappear from time to time if your system's autofill does not recognize suggestions correctly or is not fast enough (for example, after an entry selection)._**

The option is enabled by default, you can disable it in `Settings → Form filling → Autofill settings → Inline suggestions` (If the option is not available, your device is simply not compatible.)

## Popup

Press the small pop-up when it appears, you will then be asked to select an entry (also to unlock a database if none is open)

![Screenshot from 2020-06-25 13-27-22](https://user-images.githubusercontent.com/19224038/85712396-95327000-b6e8-11ea-903a-5a2298b1595b.jpg)

The service automatically fills in the user and password fields if the automatic search is activated and an entry matches to the form, otherwise the user is asked to select an entry from those available.

If no database is open during the launch of the autofill, the user will be asked to open a database that has already been opened.
*It is not possible at the moment to open a new database in selection mode, it is recommended to open a database in normal mode before using the selection mode.*

# Auto search

It is possible to configure entries to automatically proposes the correct credentials, simply check that the setting `Settings -> Autofill settings -> Auto search` is enabled.

You can create any fields you want for automatic searches, as the parser examines all input fields, but returns up to a maximum of 10 credentials.

_Note : If the list does not show the entry you are looking for in the list of 10 entries, just choose "select entry..." when the setting `Settings -> Autofill settings -> Manual selection` is enabled._

## Auto save field for auto search

The automatic search is facilitated by the integration of new fields (_AndroidApp_ and _URL_) when selecting your entries.

The addition of this new field implies a possible automatic save of your database. If you don't want this behavior when activating autofill, simply deactivate the settings: `Settings -> Autofill settings -> Save search info` and `Settings -> Autofill settings -> Ask to save data`.

Then, it is possible to manually fill in the entry fields for the search, but it is advisable to respect the conventions below for better compatibility.

## Manual save field for auto search

### Application

This field is a **custom field** with the name `AndroidApp` and as value the application Id of the app. You can add other `AndroidApp_[X]` fields by replacing the `[X]` with a number, this allows an entry to be associated with several applicationId.

If you want to fill it in manually, it is easy to see the application id when the autofill requests to connect.
_It is indicated next to the "app" icon on a green background._

![autofill_applicationId](https://user-images.githubusercontent.com/19224038/85716367-aa110280-b6ec-11ea-85cc-5bb1e11705b1.jpg)

### Website

This field is a standard filed `URL` with the corresponding http or https link. It is possible to add other URLs by adding `URL_[X]` custom fields by replacing the `[X]` with a number.

_Note_: only the web domain is really important (it may be different if you are on a mobile version of the visited site) 

If you want to fill it in manually, it is easy to see the web domain when the autofill requests to connect.
_It is indicated next to the "web" icon on a green background._

![autofill_webDomain](https://user-images.githubusercontent.com/19224038/85716375-ad0bf300-b6ec-11ea-9f28-f3f513ab56ff.jpg)

_**Important : If you are experiencing Autofill search result problems with domains containing a TLD country code (ie www.example.com.au), or that you have different entries for different subdomains of the same domain, you can activate the search by subdomain in : `Settings → App settings → Subdomain search`**_

# Blocklist

It is possible to add an application ID or a web domain to the blocklist to prevent the popup from opening for a specific application:

1. Check that no database is open.
2. Click on the Autofill "Sign-in with KeePassDX" popup.
3. Close the biometric prompt if it opens automatically.
4. In the selection mode bar, press the blocking button at right.

![selection_mode](https://user-images.githubusercontent.com/19224038/110775368-2178c900-825f-11eb-8026-28440747eaa6.jpg)

4. Restart the app that displays the autofill popup for the changes to take effect.

You can manually add and remove applicationIds and webDomains from blocklists in the settings. 
For webDomains go to:
`Settings → Form filling → Autofill settings → Web domain blocklist`,
For applications go to: 
`Settings → Form filling → Autofill settings → Application blocklist`

**Important note: If the autofill is correctly integrated in the web browser which displays the form, it is possible to block only the current URL, but this feature does not work for web browsers that use the autofill compatibility mode (like Chrome).**

The list of apps that use the autofill compatibility mode is available [here](https://github.com/Kunzisoft/KeePassDX/blob/master/app/src/main/res/xml/dataset_service.xml).

This is due to a non-implementation of the autofill methods on the host browser app, so you must contact the developers of the corresponding browser to add this functionality.

# Improvements

There may be improvements or small bugs to fix, in this case, check if a corresponding issue is not already open and leave your comment indicating how to upgrade the service. Autofill feature is constantly evolving with a custom algorithm according to your remarks.

## Why is the auto-fill not available for Android devices before Android 8.0?
The [auto-fill](https://developer.android.com/guide/topics/text/autofill) service is built directly into the heart of the Android system, and was not present in versions before Android 8.0 (API level 26).

## Why not use the accessibility service?

KeePassDX will not use the [accessibility service](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService) for older devices. It is a service which is not made for this purpose, the accessibility service is present for people with disabilities. If we use this service for something else, it's like we have a ramp for the disabled, and we use it for biking. Sure, it works but people who need this service for something else are blocked. (Google documentation : https://support.google.com/googleplay/android-developer/answer/10964491)

As this service is not designed for that, it can also be subject to security breaches. KeePassDX is above all security oriented and will not make this concession for ease of use at the expense of data security. (Study of the accessibility service by Inria : https://hal.inria.fr/hal-01929049/document)

You can however use the [Magikeyboard](https://github.com/Kunzisoft/KeePassDX/wiki/Magikeyboard), which was specifically created to overcome this problem and is compatible with older devices.

## Password form recognition
The form to fill in username and password is recognized if explicitly defined with [`android:autofillHints`](https://developer.android.com/reference/android/R.styleable#View_autofillHints) or if it contains [`input`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) elements (with types : *username* and *password*). Otherwise, the dialog box is not offered. When KeePassDX is started in autofill mode (after clicking "Sign in with KeePassDX"), each entry becomes a callback function that returns username and password. If you want other behavior, please request it.

## Web Browser
Some browsers do not offer the possibility to use autofill, this is a known bug depending of the browser, that cannot be resolved from the KeePassDX app.
In this case, try to:
 - Check if your browser is natively compatible with autofill service (look at the table below)
 - Update your browser (if it doesn't help, leave a message to the authors of the app concerned to find a solution)
 - Switch to another browser

### Compatibility Mode

The autofill service in compatibility mode is normally used temporarily while waiting for browser developers to implement native recognition.  In compatibility mode, forms are not optimized for autofill and are parsed automatically, so this method takes resources and there may be slowdowns depending on devices.
This mode requires Google Play services installed and does not allow registration from forms.
https://developer.android.com/reference/android/service/autofill/AutofillService#compatibility-mode

It is recommended that you use native autofill compatible web browsers to optimize form filling, for security and to use registration.

Here is a non-exhaustive table of the compatibility of browsers with autofill:

| Browser | Tested Version | Store | Autofill | Description
| --- | --- | --- | --- | ---
| **Lightning** | 5.1.0 | F-Droid | Native | -
| **FOSS Browser** | 7.2 | F-Droid | Native | -
| **Firefox** | 81.1.1 - 85.1.3 | Play Store | Native | A firefox bug causes the autofill popup to disappear, workaround not working all the time (https://github.com/Kunzisoft/KeePassDX/issues/725#issuecomment-704909385) Firefox Nightly doesn't have this bug.
| **DuckDuckGo** | 5.68.0 | F-Droid | Native | -
| **Fennec** | 82.1.1 | F-Droid | Native | -
| **Chrome** | 83.0.4103.106 | Play Store | Compatibility | Native autofill has been removed from Chrome at the expense of the Google auth connection since version 78.0.3904.96 (https://github.com/Kunzisoft/KeePassDX/issues/551#issuecomment-627224788). May not work all the time in compatibility mode
| **Chrome** | from 131 | Play Store | Native | Native autofill has been readded to Chrome https://android-developers.googleblog.com/2024/10/chrome-3p-autofill-services.html?m=1
| **Chrome beta** | 86.0.4240.68 | Play Store | Compatibility | -
| **Edge** | 45.09.2.5079 | Play Store | Compatibility | -
| **Chromium** | 86.0.4240.68 | - | No | Upstream bug for Chromium is https://bugs.chromium.org/p/chromium/issues/detail?id=1015381
| **Bromite** | 94.0.4606.109 | bromite.org | Yes | Has native Android auto-fill support since version 94.0.4606.109
| **Brave** | 1.21.74 | Play Store | Compatibility | -
| **Brave Beta** | 1.22.55 | Play Store | Compatibility | -
| **Vivaldi** | 3.6.2178.47 | Play Store | No | Doesn't work at all, even with compatibility mode
| **Samsung Browser** | 12.1.4.3 | Play Store / Device | No / Compatibility | Works on older Samsung models but newer models knowingly prevent the use of autofill

_Note that several browsers derived from Chromium code will not be compatible with autofill because the native code in this app has been removed._

# Possible errors

## No Autofill view display

If no form is detected and no autofill view shown, there may be several reasons: 

* You have disabled the setting that prevents Autofill suggestion pop-ups from appearing when you use the Magikeyboard. In that case, simply re-enable `Settings -> Form filling -> Autofill settings -> Autofill suggestions`.

* The KeePassDX Autofill service is enabled in the system but not initialized. Following a structural update _(such as version 4.2.0 which adds Passkey)_, the autofill service may no longer be recognized. **Simply disable the KeePassDX Autofill toggle and re-enable it even if it's already selected.**:
  - Select `None` in `Android settings -> preferred autofill service`
  - Go back
  - Select `KeePassDX` in `Android settings -> preferred autofill service`

* Chrome and its derivatives (Brave, etc...) require you to enable the `Setting -> Autofill services -> Autofill using another service directly from the browser` from a specific version, otherwise the compatibility service will be used and may not be compatible with your browser or operating system.

* Some keyboards capture Autofill service but do not display remote views. In this case, use another compatible keyboard or disable the setting: `Settings > Form filling > Auto fill settings > Inline suggetions` to display Autofill views as pop-ups. (https://github.com/Kunzisoft/KeePassDX/issues/2639#issuecomment-5284286516)

* If the problem persists, go to chrome://flags in Chrome 141 (or brave://flags) and enable: #autofill-update-context-for-web-contents.

## Autofill OTP Token

A study was done on the recognition of OTP token forms for automatic filling. Unfortunately, it is not possible to efficiently recognize the field to be filled in and autofill is therefore not possible in many cases _(see below)_. To overcome this problem, OTP tokens are now available directly in the entry list and can be copied from there or accessible easily from the Magikeyboard. (issue https://github.com/Kunzisoft/KeePassDX/issues/553#issuecomment-912936390)

### Recognized OTP Forms

_From version 4.3.0_
In order to maximize recognition of non-standard forms for OTP, KeePassDX uses several techniques:
* **Autofill hints** Input fields with an `autocomplete` attribute are widely recognized and are intended for autofill.
* **HTML Attributes** Recognize keywords in input attributes, simply consists of checking whether the ‘id’ or ‘name’ fields contain otp keywords.

The problem also stems from multiple input fields where each input contains only a single character, recognition becomes very complicated.
Here is a table showing the forms that have been tested. Feel free to provide HTML in an issue to debug the form for your preferred service.

| URL | Form | Means | Recognized | Verification date
| --- | --- | --- | --- | ---
| **AGH University** | `<input name="code" type="text" class="form-control" id="extcode" trplaceholder="code" autocomplete="one-time-code" placeholder="Code" aria-label="Code">` | Autofill Hint **autocomplete:one-time-code** | **OK** | 2025/12/30
| **Allegro** | `<input name="code" inputmode="numeric" autocomplete="off" maxlength="7" id="code" type="text" placeholder="kod z aplikacji" autocorrect="off" aria-describedby="code-error" class="mjyo_6x mqu1_21 mli8_k4 mse2_40 mp4t_0 m3h2_0 mryx_0 munh_0 mh36_8 mg9e_8 mj7a_8 m911_5r mefy_5r mnyp_5r mdwl_5r msbw_jn mldj_jn mtag_jn mm2b_jn mgmw_wo msts_pt mgn2_14 mp0t_0a m9tr_5r og861 m0ux_fp mp5q_jr f7a5m f156m" aria-invalid="true" data-input-state="invalid">` | HTML Attributes **name:code** | OK | 2025/12/30
| **Atlassian** | `<input aria-describedby=" " aria-labelledby="otpCode-uid19-label" id="two-step-verification-otp-code-input" type="tel" maxlength="6" pattern="\d{6}" data-ds--text-field--input="true" name="otpCode" required="" class="_19itidpf _11c82smr _12ji1r31 _1qu2glyw _12y31o36 _vchhusvi _1bsb1osq _1ul9idpf _bfhk1j28 _syaz1kw7 _80om1kw7 _14jiu2gc _olc6u2gc _1kod12x7 _7ba012x7 _1goxglyw _13xeglyw _1n7e1l2s _1idr131l" autocomplete="off">` | HTML Attributes **name:otpCode** | OK | 2025/12/20
| **AWS** | `<input aria-labelledby="mfaCode-label" name="mfaCode" placeholder="enter code" id="mfaCode" class="awsui_input_2rhyz_6kb1z_149" autocomplete="off" type="text" inputmode="numeric">` | HTML Attributes **name:mfaCode** | OK | 2025/12/20
| **Emnify** | `<input type="text" class="form-control ng-pristine ng-scope ng-empty ng-invalid ng-invalid-required ng-valid-minlength ng-valid-maxlength ng-touched" name="mfaCode" ng-model="mfaWithoutLeadingZeros" placeholder="6-digits MFA Code" required="" style="text-align: center" ng-minlength="6" ng-maxlength="6" ng-if="expiry != 'expired'" focus-if="" autocomplete="off">` | HTML Attributes **name:mfacode** | OK | 2025/12/20
| **Facebook** | `<input dir="auto" data-bloks-name="bk.components.TextInput" aria-label="Code" inputmode="numeric" class="wbloks_1 wbloks_66" placeholder="" style="background: transparent; color: rgb(10, 19, 23); font-family: &quot;Optimistic 95&quot;; font-size: 15.2px; line-height: 1.3; caret-color: rgb(10, 19, 23);" type="text">` | No exploitable attributes | **KO** | 2025/12/20
| **Firefox** | `<input class="pb-1 pt-5 px-3 font-body rounded text-start w-full" data-testid="input-field" name="code" type="text" maxlength="6" spellcheck="false" autocomplete="one-time-code" inputmode="numeric">` | Autofill Hint **autocomplete:one-time-password** | **OK** | 2025/12/20
| **Fritzbox** | `<div class="js3-input__input-container"><input ref-h3ixe="input" class="js3-input__input" type="text" value="" inputmode="numeric" maxlength="1" style="--combined-input-length: 1.5ch"><span class="js3-input__divider" ref-h3ixe="divider"></span><input ref-h3ixe="input" class="js3-input__input" type="text" value="" inputmode="numeric" maxlength="1" style="--combined-input-length: 1.5ch"><span class="js3-input__divider" ref-h3ixe="divider"></span><input ref-h3ixe="input" class="js3-input__input" type="text" value="" inputmode="numeric" maxlength="1" style="--combined-input-length: 1.5ch"><span class="js3-input__divider" ref-h3ixe="divider"></span><input ref-h3ixe="input" class="js3-input__input" type="text" value="" inputmode="numeric" maxlength="1" style="--combined-input-length: 1.5ch"><span class="js3-input__divider" ref-h3ixe="divider"></span><input ref-h3ixe="input" class="js3-input__input" type="text" value="" inputmode="numeric" maxlength="1" style="--combined-input-length: 1.5ch"><span class="js3-input__divider" ref-h3ixe="divider"></span><input ref-h3ixe="input" class="js3-input__input" type="text" value="" inputmode="numeric" maxlength="1" style="--combined-input-length: 1.5ch"></div>` | No exploitable attributes in multiple input | KO | 2025/12/21
| **Google Authentication** | `<input type="tel" pattern="[0-9 ]*" class="whsOnd zHQkBf" jsname="YPqjbf" autocomplete="off" spellcheck="false" tabindex="0" aria-label="Enter code" aria-describedby="c7" name="totpPin" aria-disabled="false" autocapitalize="none" id="totpPin" autocorrect="off" dir="ltr" data-initial-dir="ltr" data-initial-value="">` | HTML Attributes **id:totppin** | OK | 2025/12/20
| **Jetbrains** | `<input name="code" autocomplete="off" inputmode="numeric" pattern="[0-9]*" id="code" class="_inner_1xc6iin_171" type="text" placeholder="6-digit code" aria-invalid="false" data-test="input__inner">` | HTML Attributes **name:code** | OK | 2025/12/20
| **Microsoft** | `<input type="text" placeholder="" id="floatingLabelInput5" aria-describedby="field-6__validationMessage" class="fui-Input__input r12stul0 ___j4z8wj0 fk8j09s flt1dlf" autocomplete="off">` | No exploitable attributes | **KO** | 2025/12/20
| **ORCID** | `<input _ngcontent-ng-c4069539094="" matinput="" formcontrolname="verificationCode" cdkfocusinitial="" apptrim="" autocomplete="off" class="mat-mdc-input-element mat-mdc-form-field-input-control mdc-text-field__input ng-pristine ng-valid cdk-text-field-autofill-monitored ng-touched" id="mat-input-2" aria-invalid="false" aria-required="false">` | No exploitable attributes | **KO** | 2025/12/30
| **Posteo.de** | `<div class="p_login-form__group p_login-2fa-totp"><label class="p_hidden" for="totp_token">One-time password</label><input autocomplete="one-time-code" class="user_session_totp_token" id="totp_token_1" inputmode="numeric" maxlength="1" name="totp_token" pattern="[0-9]*" type="text" value=""><input autocomplete="one-time-code" class="user_session_totp_token" id="totp_token_2" inputmode="numeric" maxlength="1" name="totp_token_2" pattern="[0-9]*" type="text" value=""><input autocomplete="one-time-code" class="user_session_totp_token" id="totp_token_3" inputmode="numeric" maxlength="1" name="totp_token_3" pattern="[0-9]*" type="text" value=""><input autocomplete="one-time-code" class="user_session_totp_token" id="totp_token_4" inputmode="numeric" maxlength="1" name="totp_token_4" pattern="[0-9]*" type="text" value=""><input autocomplete="one-time-code" class="user_session_totp_token" id="totp_token_5" inputmode="numeric" maxlength="1" name="totp_token_5" pattern="[0-9]*" type="text" value=""><input autocomplete="one-time-code" class="user_session_totp_token" id="totp_token_6" inputmode="numeric" maxlength="1" name="totp_token_6" pattern="[0-9]*" type="text" value=""></div>` | Autofill Hint (Multiple Input) **autocomplete:one-time-code** and **id:totp_token_1** ... **id:totp_token_6** with **maxlength:1** | **KO** | 2025/12/21
| **Proton Mail** | `<div class="flex flex-nowrap" dir="ltr"><div class="input flex flex-nowrap items-stretch flex-1 relative" data-testid="input-root" style="width: 45px; min-width: 45px; height: 52px; font-size: 22px; margin-right: 15px;"><div class="flex flex-1"><input autocomplete="off" autocapitalize="none" autocorrect="off" spellcheck="false" aria-invalid="false" data-testid="input-input-element" id="totp" type="tel" inputmode="numeric" aria-label="Enter verification code. Digit 1." aria-describedby="id-36" class="input-element w-full text-center p-0 shrink-0"></div></div><div class="input flex flex-nowrap items-stretch flex-1 relative" data-testid="input-root" style="width: 45px; min-width: 45px; height: 52px; font-size: 22px; margin-right: 15px;"><div class="flex flex-1"><input autocapitalize="none" autocorrect="off" spellcheck="false" aria-invalid="false" data-testid="input-input-element" id="totp-1" type="tel" inputmode="numeric" aria-label="Enter verification code. Digit 2." aria-describedby="id-36" class="input-element w-full text-center p-0 shrink-0"></div></div><div class="input flex flex-nowrap items-stretch flex-1 relative" data-testid="input-root" style="width: 45px; min-width: 45px; height: 52px; font-size: 22px;"><div class="flex flex-1"><input autocapitalize="none" autocorrect="off" spellcheck="false" aria-invalid="false" data-testid="input-input-element" id="totp-2" type="tel" inputmode="numeric" aria-label="Enter verification code. Digit 3." aria-describedby="id-36" class="input-element w-full text-center p-0 shrink-0"></div></div><div style="min-width: 30px; width: 30px;"></div><div class="input flex flex-nowrap items-stretch flex-1 relative" data-testid="input-root" style="width: 45px; min-width: 45px; height: 52px; font-size: 22px; margin-right: 15px;"><div class="flex flex-1"><input autocapitalize="none" autocorrect="off" spellcheck="false" aria-invalid="false" data-testid="input-input-element" id="totp-3" type="tel" inputmode="numeric" aria-label="Enter verification code. Digit 4." aria-describedby="id-36" class="input-element w-full text-center p-0 shrink-0"></div></div><div class="input flex flex-nowrap items-stretch flex-1 relative" data-testid="input-root" style="width: 45px; min-width: 45px; height: 52px; font-size: 22px; margin-right: 15px;"><div class="flex flex-1"><input autocapitalize="none" autocorrect="off" spellcheck="false" aria-invalid="false" data-testid="input-input-element" id="totp-4" type="tel" inputmode="numeric" aria-label="Enter verification code. Digit 5." aria-describedby="id-36" class="input-element w-full text-center p-0 shrink-0"></div></div><div class="input flex flex-nowrap items-stretch flex-1 relative" data-testid="input-root" style="width: 45px; min-width: 45px; height: 52px; font-size: 22px;"><div class="flex flex-1"><input autocapitalize="none" autocorrect="off" spellcheck="false" aria-invalid="false" data-testid="input-input-element" id="totp-5" type="tel" inputmode="numeric" aria-label="Enter verification code. Digit 6." aria-describedby="id-36" class="input-element w-full text-center p-0 shrink-0"></div></div></div>` | HTML Attributes (Multiple Input) **id:totp** ... **id:totp-5** without maxlength | **KO** | 2025/12/20
| **Slack** | `<div class="display_flex align_items_center margin_bottom_50" data-qa="confirmation_code_input"><div class="display_flex"><div class="two_factor_input_item focused"><input autocomplete="one-time-password" type="text" inputmode="numeric" pattern="\d*" aria-disabled="false" maxlength="1" aria-label="digit 1 of 6"></div><div class="two_factor_input_item"><input autocomplete="off" type="text" inputmode="numeric" pattern="\d*" aria-disabled="false" maxlength="1" aria-label="digit 2 of 6"></div><div class="two_factor_input_item"><input autocomplete="off" type="text" inputmode="numeric" pattern="\d*" aria-disabled="false" maxlength="1" aria-label="digit 3 of 6"></div><div class="two_factor_input_item"><input autocomplete="off" type="text" inputmode="numeric" pattern="\d*" aria-disabled="false" maxlength="1" aria-label="digit 4 of 6"></div><div class="two_factor_input_item"><input autocomplete="off" type="text" inputmode="numeric" pattern="\d*" aria-disabled="false" maxlength="1" aria-label="digit 5 of 6"></div><div class="two_factor_input_item"><input autocomplete="off" type="text" inputmode="numeric" pattern="\d*" aria-disabled="false" maxlength="1" aria-label="digit 6 of 6"></div></div></div>` | Autofill Hint (Multiple Input) **autocomplete:one-time-password** with **maxlength:1** only on the first input | **KO** | 2025/12/20


## Autofill disabled

The autofill may not work if the form has explicitly requested to disable autofill (with [`importantForAutofill="no"`](https://developer.android.com/reference/android/R.styleable#View_importantForAutofill) or [`autocomplete="off"`](https://developer.mozilla.org/en-US/docs/Web/Security/Securing_your_site/Turning_off_form_autocompletion)). In this case, ask the application or website to remove these tags.


*Part of the autofill code is inspired by [Android-AutofillFramework](https://github.com/googlesamples/android-AutofillFramework).*