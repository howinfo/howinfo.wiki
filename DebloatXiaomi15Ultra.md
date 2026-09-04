# How To Debloat Your Xiaomi 15 Ultra Without Rooting And Connecting It To The Computer

From https://trackerninja.codeberg.page/post/how-to-debloat-your-xiaomi-15-ultra-without-rooting-and-connecting-it-to-the-computer/

> **Please look through guide full from the top to the bottom before beginning 
to do anything.**
> 
> **Beware!** This guide is intended for experienced users and not half-baked 
newbies.

Initially, I planned to stop updating Android at the end of 2026, following the 
KeepAndroidOpen initiative. However, once I found out that Android 17 would be 
released for the Xiaomi 15 Ultra on August 27, I immediately decided to freeze 
my installation on Android 16. Stupid dumb asses > as if HyperOS 3 wasn't 
already shitty enough.

In this comprehensive guide, we will maximize what this device can do without 
rooting. We are locking the operating system to the final version of Android 16 
and skipping Android 17 entirely. Doin' so because version 17 brings too many 
nasty things to the table, and we all want to avoid them. More telemetry, more 
rights to them, less to user, more AI slop, more unswitchable services. Also, 
I'll not post many pictures to keep post clean and compact in size.

---

## ░▒▓█ FACTORY RESET

Of course you should backup your all data first at the very beginning of the 
procedure. By the way, I am not taking any responsibility if you brick your 
phone or render your data to an unusable state. Information here strictly 
mirrors my personal experience. Take the pill only as a reference.

```text
Settings -> My device -> Factory reset -> Erase all data

```

---

## ░▒▓█ INSTALLATION FROM SCRATCH

In this section I'll guide you through the first kickstart of your device and 
describe every single setting related to user privacy, this is the most 
complete guide on the old interwebs.

During installation decline following settings.

### BASIC SETTINGS

```text
Location -> OFF
Emergency location -> OFF
Automatic system updates -> OFF
Send usage and diagnostic data -> OFF
User experience program -> OFF
Child mode -> OFF
Interconnection -> OFF

```

### EXTENSION SERVICES

```text
Browser -> OFF
Caller ID -> OFF
Content Center -> OFF
Duokan -> OFF
Mi video -> OFF
Search -> OFF
Super Mi AI -> OFF
Wallet -> OFF
Xiaomi account -> OFF
Xiaomi home -> OFF
Xiaomi hyper AI engine -> OFF
Xiaomi share -> OFF

```

```text
Set screen lock -> Skip [we'll set pattern swipe later]

```

```text
System navigation mode -> Buttons [to keep it oldschool]

```

We can use Nova Launcher for even more advanced gestures stuff, way cooler 
interface than internal Android 16 implementation can provide.

---

## ░▒▓█ UPDATE DEVICE FIRMWARE

Update to the latest HyperOS version because it brings important camera 
application improvements, like remembering last used resolution any picture 
format.

Exact version number: `3.0.309.0.WOACNXM.C11`. As August 2026 it is the last 
Android 16 based version of HyperOS.

```text
Settings -> My device -> Tap on Xiaomi hyperos logo -> Install automatically -> 
NO
Settings -> My device -> Tap on Xiaomi hyperos logo -> ... -> Automatic updates 
-> OFF
Settings -> My device -> Tap on Xiaomi hyperos logo -> ... -> Download using 
mobile data -> OFF

```

Reboot device. Also you should update Bluetooth module and Battery firmware in 
appropriate sections. Modern Bluetooth implementation in HyperOS is highly 
unreliable and renders difficulties when pairing with older Android 11 devices.

Keep in mind that: after each update almost all custom permissions are wiped 
out, why? because it is a dog turd.

---

## ░▒▓█ REMOVE CHINESE BLOATWARE

Important note before we start, if you can't find certain option, try to search 
it in the settings search bar. Tool can help find settings that are not even in 
GUI! So remember that.

Second, not the main screen, can be uninstalled completely. Leave in peace only 
Security with green lightning shield on it. We'll deal with it later.

Embedded Browser is a good example on how to deal with bloated applications 
[blue globe icon]. I prefer to use privacy focused Firefox forks, so we don't 
need bloated chrome-based cr#p.

**FORCE IT TO STOP.**

```text
App info -> Force stop
App info -> Storage -> Clear data -> Clear cache
App info -> Network access -> turn off Mobile data / WLAN / Background data 
[Take a note that in some cases it is not possible in user GUI]
App info -> Power - Battery details -> Battery saver -> Restrict background apps
App info -> Permissions -> Autostart -> OFF
App info -> Permissions -> Permissions -> OFF [Watch out for the nestedness, 
turn off all settings and even sub settings, take a note that in some cases it 
is not possible in user GUI]

```

Here is a complete list of all possible permissions for Android 16 device:

```text
Location
Access camera
Microphone
Photos and videos
Music and audio
Messages
Contacts
Nearby devices
Other permissions
Send MMS messages
Read SMS and MMS
Receive SMS and MMS
Read your contacts
Access items in the clipboard
Save items to clipboard
Access device motion and orientation
Access list of installed apps
Adjust media volume
Home screen shortcuts
Service SMS
Show on Lock screen
Open new windows while running in the background
Display pop-up windows
Dynamic wallpaper services
Manage chain start

```

Turn off damn notifications!

```text
App info - Permissions - Notifications - OFF

```

---

## ░▒▓█ UPDATE CAMERA MODULE

On the first screen we need only GetApps application to update Camera and then 
you can restrict it as a Browser we did earlier. Upon first start untick 
checkbox *Update over WLAN* and agree to proceed. In a couple of time 
application will push refused suggestion again, so repeat denial.

Right after that there will be another attempt to push loads of shit to your 
device (They call it “essential apps”), reject it with a force.

After updating camera application remove ALL possible permissions from GetApps 
bloatfest abomination, especially restrict access to the list of installed 
applications.

---

## ░▒▓█ TURN OFF ADS AND USAGE TELEMETRY

```text
Privacy & security -> Security -> Additional settings -> Ad services -> 
Personalized ad recommendations -> OFF
Privacy & security -> Security -> Additional settings -> Enroll in User 
experience program -> OFF
Privacy & security -> Security -> Additional settings -> Usage and diagnostics 
-> OFF

```

Important: type in settings search **Ads** and select `Manage system ads > Ads 
in system apps > OFF`.

Some words about Virtual ID, it is almost placebo “privacy” feature introduced 
by Xiaomi. It has little to no use in terms of real privacy, so it is up to you 
to use or not.

```text
Settings -> Privacy & security -> Privacy -> Virtual ID

```

You can reset virtual ID, right after you install all needed software.

---

## ░▒▓█ TURN OFF FAKE MEMORY EXTENDER

Do this to get rid of stutters and micro freezes.

```text
Settings -> Additional settings -> Memory extension -> OFF

```

Reboot the device for a refresh.

---

## ░▒▓█ SECURITY APPLICATION

Ok back to those green shield (shit). In settings:

```text
Allow to connect to the internet and access location -> OFF
Online services -> OFF
Privacy -> Personalized recommendations -> OFF
Privacy -> Withdrawal of consent -> OFF

```

Take away all possible permissions and notifications, because it is super 
annoying thing. As for me I just “uninstalled” that sucker. But it can't be 
fully uninstalled since we don't have root. More over this shit will try to 
restore it in a while, so pay attention.

---

## ░▒▓█ TUNING PLAY STORE

Bring on some little tweaks to Play Store as well.

```text
Settings -> General -> Use device location -> OFF
Settings -> General -> App install optimization -> OFF
Settings -> Network preferences -> App download preference -> Ask me every time
Settings -> Family -> Content restrictions -> OFF
Play Protect -> OFF
Play Protect -> Top Gear -> Play Protect settings -> Scan apps with Play 
Protect -> OFF
Play Protect -> Top Gear -> Play Protect settings -> Improve harmful app 
detection -> OFF

```

---

## ░▒▓█ DEPLOY F-DROID REPOSITORY

Install F-Droid to get the reliable source of free applications. Get rid of 
embedded bloated Chinese keyboard and replace it with Unexpected Keyboard. Make 
sure to turn off native keyboards Baido IME and Sogou IME, they can be found in:

```text
Settings -> Additional settings -> Languages & input -> Manage keyboards

```

Before diving into deeper bloatware cleansing process I have to mention that I 
prefer to use not only third-party repository, but custom applications too. 
Application launcher, secure keyboard, weather prediction and so on and so 
forth. Also I do not use car.

---

## ░▒▓█ UNINSTALLING BLOATWARE

List of crap that you don't need. Limit permissions and notifications, restrict 
network where possible to the following things:

```text
All hieroglyphic stuff
Ad privacy
AI Call Assistant
AI Service
Baidu IME for Xiaomi
CarWith
Cleaner
Content center
Family guard
Find device
Gallery editor
iFlytek IME for Xiaomi
Mi AI speech engine
Mi Doc Viewer
Mi Drive
MI FIDO
Mi Game AI Service
Mi Wallpaper carousel
MiMacro
MiStore system components
MiWallpaper
Package installer
Screen recorder
Screenshot
Search
Smart cards
Web extension
Sogou IME for Xiaomi
System launcher
Talpus
Translate
Updater
XiaoaiRecommendation
Xiaomi account
Xiaomi Cloud
Xiaomi Hyper
XiaoAi
Xiaomi HyperAI engine
Xiaomi service framework
Xiaomi Share
Xiaomi SIM Activation Service

```

You will need XiaomiAccount for enabling USB/Wifi debugging, after you are done 
with tuneup you can safely restrict this process and its permissions. Advanced 
users can find the method to freeze these applications using the ADB shell 
below!

More automatic stuff to turn off:

```text
Quick apps service framework -> Performance optimization -> Preload pages -> OFF
Quick apps service framework -> Performance optimization -> Update 
automatically -> OFF

```

---

## ░▒▓█ DEFAULTS FOR EMBEDDED APPLICATIONS

Here you can setup default apps, all in one place:

```text
Settings -> Apps -> ... Other settings -> System app settings

```

As far as I remember correctly there should be some bloat in Messaging 
application. GetApps and Search is infested also.

### GETAPPS

```text
Preload gaming resources when connected to WLAN -> OFF
Privacy -> Personalized services -> OFF
Privacy -> Withdrawal of consent -> Agree
Privacy -> Manage permissions -> Access the list of apps installed on this 
device -> block ALL
Privacy -> Manage permissions -> Access calendar events -> block ALL
Privacy -> Manage permissions -> Collect device identifier IMSI -> OFF
Privacy -> Manage permissions -> Additional features -> turn down ALL
About -> Update GetApps automatically -> OFF
Notifications -> Turn OFF everything

```

As for me, it is better to cancel this service at all since we already acquired 
needed camera update, everything else is unneeded.

### SEARCH

```text
Permissions -> Access contacts -> OFF
Security alerts -> OFF
Ad filter -> OFF
About global search -> Withdrawal of consent -> ON
About global search -> Personalized content recommendations -> OFF
Personalized ads -> OFF

```

---

## ░▒▓█ ENABLING AND UPDATING GOOGLE SERVICES

If you need Google services, turn on Basic Google services:

```text
Settings -> Additional settings -> Accounts & sync -> Basic Google Services -> 
ON

```

You can install latest Google Play from APKPure if you want to be “UP-TO-DATE”.

---

## ░▒▓█ OVERCOME SHIT STORM OF BLOATWARE PISS

In this part we will tune system to our own preferences and continue to fight 
with pre-installed bloatware.

When you try to install any application from F-Droid you will be faced this 
hieroglyphs. Select right button to proceed. Later we'll deal with it harshly. 
Right after that system spits at you with next vomit like this. Reject with a 
force.

System will try to install Security green shield when you enter installed Apps 
menu. Reject the action.

```text
Settings -> Apps -> ... -> Show all apps
[This is the place for all your apps to handle]

Settings -> Apps -> Autostart
[Set to autostart here your Launcher, keyboard and camera application. Remember 
that three dots holds Show system apps. Remove all cr#p like AI and 
hieroglyphic applications to speed up system boot.]

Settings -> Apps -> ... -> Other settings -> Notify about updates -> OFF
Settings -> Apps -> ... -> Other settings -> Recommendations -> OFF
Settings -> Apps -> ... -> Other settings -> Smart app assistant -> Notify 
about errors -> OFF [We'll blast it later in the guide]
Settings -> Apps -> ... -> Other settings -> Default apps [Set your defaults 
for applications]

```

If you are installing third party launcher make sure to restrict System 
Launcher as much as possible. You will be shown a scary red danger sign with 
red buttons. Third party is way good especially abandoned ones.

Don't forget to take away Mobile data and Background data permissions from 
Package installer, just to minimize network queries, although WiFi traffic 
can't be turned off from GUI.
