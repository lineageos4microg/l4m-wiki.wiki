Update: Wed 16 Dec 26

Android Backup and Restore Tools
-
Tried latest version (4.1) of   [Android Backup and Restore Tools project](https://github.com/AndDiSa/android_backup_project) with  [XDA Forum thread](https://forum.xda-developers.com/t/tools-zips-scripts-android-backup-and-restore-tools-multiple-devices-platforms.4016617/). It is still the best tool I have found for backing up a device, and migrating to a different device and / or a different custom ROM. It also partially works to 'downgrade' to an earlier  Android version.
- It now runs on MacOS (via java: `java -jar ART-V2.jar -h`). MacOS documentation is [here](https://github.com/AndDiSa/android_backup_project/tree/master/ART-V2)
- I backed up my Daily Driver Xperia 10v `pdx235` running LineageOS for microG 24.0 `java -jar ART-V2.jar -b -a -cs -g -bd x10v-dd`. This created the subdirectory `x10v-dd/qcom_2026-12-16_CP2A.260605.016
- I tried to restore using command `java -jar ART-V2.jar -r -a -g -bd x10v-dd/qcom_2026-12-16_CP2A.260605.016` on the following device. 
- restored to
  - Xperia Z3 `z3` running LineageOS for microG 18.1 (Android 12): some stuff didn't restore (Guardian, Facebook Messenger, Traveline SW Journey Planner, Android Auto, BBC Weather, Sport & Sounds, Forkgram, TP Link Tether, TFL App, Maprun 7, Second Nature, FUTO Voice Input, WhatsApp)
  - Xperia 10v running  iode 7.9 (23.2 Android 16): restore was pretty much complete
    - several (most) apps had all their user data, including Facebook Messenger, Thunderbird (no need to setup accounts again), Nationwide and Smile banking apps (no need to register the device), OS Maps: 
    - Some apps kept closing until data cleared, then needed setting up: Octopus, Element X, Signal, My Phonak
    - Some apps ran but had no data, and / or needed logging in or setting up again: DAVx5, ICSx5, Northern Rail, Guardian, Anker Power, Garmin Connect, QOwnNotes, NextCloud Dev,
  - Xperia 10 iii running LineageOS for microG 23.2 GSI: restore failed, because`adb root` does not work (even though rooted debuggung is enabled in Developer settings).
- As well as the app and data files a file `installers.txt` was created on the laptop lists the installer for each package, e.g.
```
package:com.ringapp  installer=com.aurora.store
package:com.sonyericsson.digitalclockwidget2  installer=com.aurora.store
package:com.murena.maps  installer=dev.imranr.obtainium.fdroid
package:app.comaps.fdroid  installer=org.fdroid.fdroid
package:com.beemdevelopment.aegis  installer=org.fdroid.fdroid.privileged
package:at.bitfire.icsdroid  installer=com.stevesoltys.seedvault
```
------------------------

Page updated Tue 27 Jan 26

> What is the recommended downgrade strategy without loosing data, downgrade by adb to previous version or copying the release to the phone and using the lineageos updater app?

I don't know of any way to downgrade without formatting / factory resetting and losing your data. I suggest the following:
1. Use any (or all) of the following to backup your user-installed apps and (some) data
    1. https://github.com/AndDiSa/android_backup_project/ - requires rooted debugging and a Linux machine, real or virtual. Will backup and restore all of your apps, and some data: See [this page in my personal wiki](https://codeberg.org/petefoths-projects/unofficial-l4m-builds/wiki/Using-%27Android-Backup-and-Restore%60-project) or [this post in the /e/OS forums](https://community.e.foundation/t/how-to-do-a-nandroid-backup-without-twrp/47519/8) for guidance on how to use the tool (but don't download the linked zip file from AndroidFileHost: get it from the github repo mentioned above) and [here](https://code.binbash.rocks:8443/mAid/issue_tracker/issues/101#issuecomment-654) for some info on what will and will not get restored. The tool also has [a thread on XDA Forums](https://xdaforums.com/t/tools-zips-scripts-android-backup-and-restore-tools-multiple-devices-platforms.4016617/). (20500229) And [a post in IodéOS community forums](https://community.iode.tech/t/feature-request-backup-solution/6187/17) where a user wrote:
    > Tried again, backing up from Lineage 22.2 and restoring to Lineage 22.2 after fresh install on another phone worked perfectly with AndDiSa/android backup project, very fast and there was no app that Neo Backup could restore and AndDiSa couldn’t.

    2. https://github.com/mrrfv/open-android-backup will only backup apps, not their data, but that's the biggest hassle when setting up after a format. Doesn't need root or rooted debugging. Works on Linux, MacOS & Windows (though you may need an 'unstable' bundle on MacOS - see [this issue](https://github.com/mrrfv/open-android-backup/issues/124)
    3. https://codeberg.org/izzy/Adebar also looks promising, but I haven't had time to test it yet.
    4. https://github.com/evermind-zz/android_backup_project - fork of `AndDiSa/android_backup_project/` with more options. ~~Looks good, but I've not tried it yet~~ (20500229) I did try this a while ago, but I couldn't make it work.
    5. (20500229)SeedVault: built-in to LineageOS and LOS-based ROMs. This is significantly better than it used to be, though some apps and some app data does not get backed up. The IodéOS user quoted above said of SeedVault
    > I also found that when doing backup / restore from Lineage 22.2 to Lineage 22.2, Seedvault actually works quite well. There were only a few apps that could be restored with AndDiSa or Neo Backup but not with Seedvault.

2. Use any in-app backup / export / sync  functionality provided by the apps you use. e.g.
    1.  K-9 has 'export settings', 
    2. QKSMS has in-app backup functionality, or you can use SMS Import Export from F-droid for messages, call logs & contacts
    3. Lawnchair launcher has in-app backup
    4. DAVx5 / ICSx5 /NextCloud Notes & Sync Client allow synching Contacts, Calendar, Notes, Tasks, and files / documents / photos

Then flash the new ROM using `adb sideload` without formatting your data partition (unless the instructions you are following say that you need to format / factory reset. In that case, follow the instructions). If you are lucky, the older version ***may*** work, but probably you will have to format, reboot and complete first time setup, then restore whatever you need from the backups, exports & syncs you made.

See also [this page in petefoth's personal wiki](https://codeberg.org/petefoths-projects/unofficial-l4m-builds/wiki/Backup%2C-Sync%2C-Migrate)