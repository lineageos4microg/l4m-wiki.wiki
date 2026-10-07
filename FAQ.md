**Why all of this? Isn't [OpenGApps](http://opengapps.org/) free software?**

Yes and no, the name "OpenGApps" is misleading. While OpenGApps [uses free software to retrieve and bundle the GApps](https://github.com/opengapps), the apps themselves are not free software, they are in fact the same Google Apps you find on a new phone.

**Why should I use microG instead of the standard Google Play Services?**

First of all, freedom. I can't explain here why free software is so important (this is a FAQ, not a 200 pages manual), but if you're interested you can start by reading [this](https://en.wikipedia.org/wiki/Free_software).
Second, the Play Services are very expensive in terms of resources, they drain lots of battery and they use lots of space, while microG requires much less resources. To give you an idea, the smallest possible package of OpenGApps ("Pico Package") on ARM 7.1 is ~125 MB, while the full microG suite (GmsCore, GsfProxy, FakeStore, MozillaNlpBackend and NominatimNlpBackend) is ~4 MB.

**Isn't Android free software? Can't I just install LineageOS without both GApps and microG?**
Android is based on the AOSP project, which is free software. However many common features are handled by the proprietary GApps, generally by the Google Play Services. You can use LineageOS without GApps/microG, but you will probably miss something. In particular, you won't have the:
- network localization services, which means that you can only use the GPS for the positioning
- Google Cloud Messaging, so you won't receive any push notification for any app that relies on it
the Maps API, which means that any app that uses Google Maps through the Maps API will probably crash

With microG these services (and[ many others](https://github.com/microg/android_packages_apps_GmsCore/wiki/Implementation-Status)) are reimplemented.

**Is LineageOS for microG completely free software?**

Unfortunately no, like LineageOS it still has some non-free components. See the [Replicant](https://www.replicant.us/) project for more information.

**Which is the current status of microG? Which APIs are already implemented?**

See [here](https://github.com/microg/android_packages_apps_GmsCore/wiki/Implementation-Status).

**Why do we need a custom build of LineageOS to have microG? Can't I install microG on the official LineageOS?**

You _**can**_ install microG on the official LineageOS (since February 2024 when LineageOS [changed their policy on signature spoofing](https://github.com/LineageOS/lineage_wiki/commit/39db54cd996d7c9e33be3d9d82f31da940152fe8) and [changed their code to allow it](https://review.lineageos.org/q/topic:%22microg-eval%22))

When that change was implemented, we decided to continue with LineageOS for microG because LineageOS
- 'support' it only in so far as it is no longer necessary to patch the LOS ROM to install microG
- don't make builds with microG already installed, and with F-Droid installed and pre-configured to keep microG updated. 
- still refuse to provide any support - or do so reluctantly - in their irc/discord and reddit support channels for builds with microG installed, because it's 'unofficial'.

**How does LineageOS for microG compare to other 'de-Googled' ROMS such as IodéOS or /e/ OS?**

That question is beyond the scope of this FAQ. You could try reading [this wiki post](https://codeberg.org/petefoths-projects/unofficial-l4m-builds/wiki/los4microg-vs-Iod%C3%A9OS-vs-/e/OS) from one of the project maintainers for their personal view.

**Does my device need to be rooted before installing or using LineageOS for microG?**

No. 

**Will my device be rooted when I have installed microG?**

No.

**Can I re-lock the bootloader after installing LineageOS for microG?**

Short answer: No

Longer answer: As the [LineageOS Wiki FAQ page](https://wiki.lineageos.org/faq) says
> Few devices allow for it and even less work properly after that. Relocking can result in actual unusable devices, so be warned! 

The 'real-life' risks caused by an unlocked bootloader are - in our opinion - negligible for most phone users. An unlocked bootloader makes possible so-called 'evil maid' attacks. Most users don't have any maids, evil or otherwise. These attacks are hard to do with little benefit for the typical ransomware and general hackers of the world.

See the following links for more discussion on this: 
- Why re-locking the boot loader is not a good idea <https://www.reddit.com/r/LineageOS/comments/n7yo7u/a_discussion_about_bootloader_lockingunlocking/>
- More bootloader https://forum.fairphone.com/t/is-there-any-benefit-to-disabling-the-option-oem-unlocking-again/83703/6
- Bootloader unlocking in IodéOS documentation https://iode.tech/documentation/bootloader-relocking/


**When I look in Settings | About phone | Build number, I see that my build is called `userdebug`. Isn't this a security problem?**

Not in the opinion of this project, or of the official LineageOS project on which it is based, which also ships `userdebug` builds. If you want to find out more about why the project feels this is not a security problem, please read [this post](https://github.com/madaidans-insecurities/madaidans-insecurities.github.io/issues/1#issue-601833748) by a very experienced custom ROM developer / maintainer. If you are not convinced, then you can use [our Docker image](https://github.com/lineageos4microg/docker-lineage-cicd) to make `user` builds instead. But we don't recommend that you waste your time doing that 😉 

**Can I root my device after I have installed microG?**

It is possible, but we do not recommend it and we do not provide any help, support, or documentation on the subject. If you feel you must root your device, internet search is your friend 😄  

**Do you use test keys?**

Heck, no! We sign all our builds with our own private keys.

**Do you offer OTA updates?**

Yes. We aim to do a build run once a month, which will deliver OTA updates, as well as the ROM zip files for manual installation
NOte that the LineageOS Updater app has recently (late summer 2026) had a facelift, and it offers some new functionality, including a "View on LineageOS Downloads" choice in the 'three dots' menu, which has a hard-coded link to https://download.lineageos.org/<device-name>. ***That URL is not where we store our builds.*** It stores the official 'nightly', 'vanilla' LineageOS builds for a device. If you try and install one of those builds over one of our builds, the results may not be good. There is [an issue in our issue tracker](https://github.com/lineageos4microg/docker-lineage-cicd/issues/935) to fix this, but it won't get done any time soon (unless someone else has time to design and implement a fix), so please take care!

**Do you offer delta updates?**

No.

**My update failed to install. What should I do?**

If installing an update using the updater app fails, download the update to your computer and install it via `adb sideload` on the computer and recovery on the phone. Also, in Developer settings, check the value of the "Automatic System Updates" toggle in Developer settings: it should be enabled - if it is not, that may be the cause of the problem.

**My phone is bootlooping after installing an update. What should I do?**

See [here](https://github.com/lineageos4microg/l4m-wiki/wiki/Installation#bootloops)

**Can I install apps from the Play Store on this ROM?**

F-Droid is included in our ROM, so you can freely download all the FOSS apps on their repositories.
However, if you need apps which are available **only** on the Play Store, you can use a Play Store client, like[ Aurora Store](https://f-droid.org/packages/com.aurora.store/).

**Can you add support for my device? It is officially supported by LineageOS**

We already build LineageOS for microG for every device supported by LineageOS. Find your device in our [Downloads page](https://download.lineage.microg.org/)!

**Is there a changelog for your builds?**

See the Lineage change logs for your device. Our build includes all changes before the date and time on which the device build was started.

**Can you add support for my device? It is not supported by LineageOS though...**

No. Unfortunately we don't have the time, resources or expertise to port LineageOS to new devices, or to test the results.

**I don't trust your build, I want to build it myself!**

No problem! Our builds are done with [this Docker image](https://github.com/lineageos4microg/docker-lineage-cicd), feel free to build it yourself.

**I am running a custom build of LineageOS, but yours is way cooler! How can I migrate to it without losing my data?**

The easiest way is to 'migrate' to the new build:
- backup your user-installed apps and data, as described in [this post](https://github.com/lineageos4microg/l4m-wiki/wiki/Backup-Migrate-Downgrade)
- perform [a clean install](https://github.com/lineageos4microg/l4m-wiki/wiki/Installation#clean-and-dirty-flashing) of LineageOS for microG
- restore your apps and data

~~You could try replacing the LineageOS official keys in our [migration ZIP](https://download.lineage.microg.org/extra) with your keys (or follow the suggestions in the[ LineageOS migration guide](https://wiki.lineageos.org/signing_builds.html#using-a-script)).~~