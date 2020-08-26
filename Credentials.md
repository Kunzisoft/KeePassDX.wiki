# N-factor authentication

KeePassDX uses 2 types of factors identifier to unlock a database file:
 - master password
 - key file

*The integration of authentication by [physical keys](https://github.com/Kunzisoft/KeePassDX/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Hardware+key%22) is under study.*

These factors are all optional and can be combined with each other. The number of factors you use to open the database influences the global authentication that opens a database.

* *If you are using a master password and a key file, you are therefore using 2-factor authentication.*

* *If you are using a single master password, you are therefore using only one factor.*

* *It is possible not to use a factor, but in this case the database is not protected at all.*

**It is only possible to open a database with the credentials you have provided, there is no help for the lost password, so you must be careful and not lose your access.**

## Master password

The master password is the most used factor, it is recommended to always use it. 

The choice of the master password is important because it is the first bulwark against unwanted decoding of your file. It must therefore be chosen with care in order to be difficult to decipher but relatively easy to remember.

## Key file

The key file should not be overlooked as it increases the level of security if you already use a password.

A key file can be any file! A hash of the file is made in order to have a unique identifier.
It is therefore recommended to use a file that contains unpredictable data.

*Caution: A key file must not be modified because its hash would become different.*

### Mistakes
**A key file is not a database file! If you are trying to put your database file as a key file, your database will be unusable. 
It's like locking a safe with a key and sending the locking key to the same safe...**

# Remember credentials

*What will happen to the entries saved in the database if the credentials are forgotten or lost?*
This question should be answered during the database creation and it's up to you to set up a suitable backup system for your credentials.

You can talk about it to your loved ones and make a cell letter with the master password written inside and / or a USB key with the key file, it's up to you to set the level of reminder.

It is also important to have access to your database file by performing regular [backup](https://github.com/Kunzisoft/KeePassDX/wiki/Backup).