Created to securely copy the elements of an entry.
This automatic fill mode does not depend on the auto-fill services of the device, and does not share its info with other apps. **This is the safest way to copy an entry.**

# Activation

1. Activate "Magikeyboard" in the settings: 
  * In the KeePassDX app settings `Settings → Form filling → Device Keyboard Settings`
  * OR directly from the device settings, usually `Settings → Language & Input → Current Keyboard`

[[images/magikeyboard/input_settings.jpg]]
[[images/magikeyboard/keyboard_activation.jpg]]

2. Activate special OS settings:

Activating settings in your system may be necessary to use Magikeyboard, otherwise you will not be able to open the app from the key button.

*Some systems require the activation of special permissions (Xiaomi - MIUI)*:
 * In `Settings → Manage Apps → KeePassDX → Other permissions`, turn on `Display pop-up windows while running in the background` permissions.

Alternatively, you can disable MIUI optimizations which block a lot of elements in an unjustified way on the device:
 * Activate the developer mode in `Settings → About Phone` by tapping `Build number` seven times.
 * In `Settings → Additional Settings → Developer Options`, turn off `MIUI optimization` and restart the device.

**Important note:**  
It seems that some Xiaomi devices has changed the MIUI system to block the display of an application from a keyboard. Some users have used [App Ops](https://play.google.com/store/apps/details?id=rikka.appops) and turn on a closed "Unknown Ops" to bypass this behaviour.

*Battery saver*:
 * Some systems restrict applications to save battery. This may affect the opening of the Magikeyboard. In this case, set the parameter `Battery Saver` to `No restriction`. (Note that the app does not use the battery unnecessarily)

# Usage

## Entry selection from Magikeyboard

1. In your form, change the default keyboard with MagiKeyboard
  * By pressing the space bar (if your default keyboard permits it)
  * OR in another way: (**[Keyboard switcher](https://f-droid.org/en/packages/com.kunzisoft.keyboard.switcher/)** on [F-Droid](https://f-droid.org/en/packages/com.kunzisoft.keyboard.switcher/) or [Play Store](https://play.google.com/store/apps/details?id=com.kunzisoft.keyboard.switcher))

[[images/magikeyboard/keyboard_selection.jpg]]

2. Select your entry with : 

* A. The **key button** if the displayed application **package name** matches the one you want in your database, typically in a dedicated app.

[[images/magikeyboard/form_empty.jpg]]
[[images/magikeyboard/entry_selection.jpg]]

* B. The **sharing button in the web browser** to automatically search for the **web domain** (URL) of the form page.

If a database is open, it will be used to select the entry to integrate into the Magikeyboard. Otherwise you will have to open a database.
 
_Note that a bookmarked database with a star will be automatically proposed to you, if you don't want this behavior, just delete the bookmark._

_The setting `Settings → Form filling → Magikeyboard settings → Select shared info` must be enabled, otherwise the information will be searched but not returned to the Magikeyboard._

_If you have configured one entry with a compatible URL or package name linked to the search, KeePassDX will directly propose the entry in the Magikeyboard.
If there are no entries that match this information, an entry selection will be requested.
And if there are multiple entries that match, an entry selection will be requested after a search to filter the results._

_**Database learning : During this step, if the `Settings → Form filling → Magikeyboard settings → Save search info` option is enabled, the application will try to save the information in the entry so that the next search will propose this entry.**_

3. Fill in your fields using the entry elements buttons.

[[images/magikeyboard/fill_keyboard.jpg]]
[[images/magikeyboard/fill_form.jpg]]

_With the `Settings → Form filling → Magikeyboard settings → Auto key action` option enabled, the virtual tab key will be sent to automatically position the cursor on the next form field._

4. Lock the database and remove the entry in Magikeyboard with the lock button.

At this stage, the keyboard will be replaced by your previous keyboard if the setting `Settings → Form filling → Magikeyboard settings → (Switch Keyboard) Lock Database` is activated.

[[images/magikeyboard/close_database.jpg]]

[[images/magikeyboard/change_default_keyboard.jpg]]

## Entry selection from database

You can enable an option that allows you to fill in the values of an entry in the Magikeyboard when you access this entry from your database.

1. Activate the setting `Settings → Form filling → Magikeyboard settings → Entry selection`

2. Open the desired entry, a notification appears indicating that the entry is available in the Magikeyboard.

3. Open the page of the application or browser containing the form to be filled in.

4. If your keyboard is the default one, change it to the Magikeyboard (with a long press on the space bar or another method indicated in point A 1.)

5. The following steps are the same as Usage A from point 3.

# Tips

## Switch

You can return to your previous keyboard at any time by pressing the keyboard button. A long click on this button allows to select a keyboard.

## Entry selection

A click on the "key" icon will automatically search for the package name. A long click on this button will do a free entry selection.

## Subdomains

_If you are experiencing search result problems with URL domains containing a TLD country code (ie www.example.com.au), or that you have different entries for different subdomains of the same domain, you can activate the search by subdomain in : `Settings → App settings → Subdomain search`_

## OTP filling

_With a simple click on the OTP button, the OTP is sent to the form as normal text.
But by doing a long click, you will send the digits one by one to the form with tabs between each. This allows you to fill out OTP forms that have multiple fields (ie: Epic Games TOTP login)_