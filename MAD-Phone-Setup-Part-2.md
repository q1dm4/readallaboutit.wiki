#### PogoDroid

3. PogoDroid - Install [PogoDroid](https://www.maddev.de/apk/PogoDroid.apk) (only necessary for MITM mode) on the phone.
 
-----3.1. Configure the POST destination for PogoDroid as `http://ipofyourserver:8000`

-----3.2. To login into PogoDroid you need to be a [Patreon supporter](https://www.patreon.com/user?u=14159560).  Become a supporter and link your account to Discord.  

-----3.3. You can obtain a token by clicking on `Get Token` in PogoDroid and sending the command `!settoken <your_token>` to the MAD Discord Bot.

-----------So this part I only documented after I already had one phone setup.  

-----------3.3.1. Click "Get Refresh Token", then when you get to the next page it will tell you to copy a password and API Token.  Copy both, put them in a notepad (if you dont have a notepad app, nows the time to get one).  I think the API is useless, but still copy/paste both.  

-----------3.3.2. On next screen login with the password they just gave you.  Click "Passwords" on the top.

-----------3.3.3. On the password page it should tell you your Device Count allowed.  Below that it shows you the password for your phones.  If your adding a new phone, create a new password.  Copy that into a notepad.  Logout of this whole thing.

-----------3.3.4. Go back to PogoDroid.  Use your email address and that new "Device Password" you setup in the previous step to login.

4. Now time to configure PogoDroid

**External Communication Section**
* -Disable external comm = Off
* -Post Destination = `http://ipofyourserver:8000`
* -Post Origin = Make this match what you put in RGC
* -Disable last sent notifications = On
* -Auth = Off

**External Communication Section**
* -Broken: Repackage - don't touch
* -Export Settings - don't touch
* -Injection Delay - don't touch
* -Lower SELinux to permissive = On
* -Full daemon mode = On
* -Start Pogodoid with a delay (seconds) - don't touch
* -Enable OOm override = On
* -Test feature: Mock location patching = Off



Final Steps

* Turn on Airplane mode and make sure Wifi is still connected.

* Before we finish, go inside of Magisk and run the Safetynet Check one last time.  You need to see all green before proceeding.


#### Rubberbanding
If you are experiencing weird and quick GPS jumps to the actual location from the phone, you can try these steps to fix it.

**Keep in mind that any of these possible fixes can cause boot loops or crashes. Please create a backup of your phone, if you don't want to start over.**

 - Use tinfoil around your phone (seriously)
 - Enable GMS reset
 - Disable Google Play Services background data
 - Set the device to GPS only
 - Disable Wi-Fi location (same settings tab as GPS)
 - Try flightmode with only Wi-Fi enabled