
To Do - add some introductory words on this page

## Specific Bank apps
This section documents how well (or otherwise) specific banking apps work with LineageOS for microG. Contributions are welcome

### Bank apps that work 'out of the box'...
.. i.e. install the apps from Aurora Store and they work without any other actions being necessary:

UK
- [smile - the internet bank](https://play.google.com/store/apps/details?id=com.cooperativebank.smile&hl=en-GB&pli=1)
- [Nationwide Banking App](https://play.google.com/store/apps/details?id=co.uk.Nationwide.Mobile&hl=en-GB)
- [Triodos Bank UK](https://play.google.com/store/apps/details?id=com.triodos.bankinguk&hl=en-GB)

Netherlands
- [ABN AMRO banking app](https://play.google.com/store/apps/details?id=com.abnamro.nl.mobile.payments&hl=en_)

Sweden
- [BankID security app](https://play.google.com/store/search?q=bankid&c=apps&hl=en-GB) - reported working in [this XDA Forum post](https://xdaforums.com/t/lineageos-for-microg.3700997/post-90690940)

### [BoursoBank](https://play.google.com/store/apps/details?id=com.boursorama.android.clients&hl=en-GB)
Thanks to github user [Totole](https://github.com/Totole) for this tutorial.

**🚀 Tutorial: Install BoursoBank on Samsung S20 FE (r8q) with LineageOS 23.2-microG**

This guide allows you to run the BoursoBank app (or other strict banking apps) on a de-googled device without triggering security flags, using LineageOS for microG and Shelter isolation.

**🛠️ Prerequisites**

- A Samsung S20 FE 5G (r8q model).
- A PC with Odin 3.14.4.
- The ROM file: lineage-23.2-XXXXXXXX-microG-r8q.zip.
- A reliable USB cable.

**Step 1: Prepare the "Home-made" Recovery**

The secret to avoiding "downgrade" or signature errors is using the recovery included within the ROM itself.
- Extract the ROM .zip file on your PC.
- Locate the recovery.img file.    
- Convert it to a .tar format for Odin using the following command:
`tar --format=ustar -cvf recovery.tar recovery.img`

**Step 2: Flash the Recovery (Optimized Method)**
- Boot your S20 FE into Download Mode.
- In Odin 3.14.4:
    - Place your recovery.tar file in the AP slot.
    - Go to the Options tab and uncheck "Auto Reboot".
    - Click Start.
- Once the flash is finished, click "Reboot Download if possible" on the phone screen (or use the manual button combo to force a restart).
- The phone will boot into an intermediate menu: use the volume keys to select "Recovery Mode" and confirm with the Power button.

**Step 3: Install the ROM**

- Once in the Recovery:
    - Select Factory Reset (Format Data).
    - Go to Apply Update > Apply from ADB.
- On your PC, run the installation: `adb sideload lineage-23.2-XXXXXXXX-microG-r8q.zip`
- Once completed, restart the phone (Reboot System).

**Step 4: Environment Setup (The Secret Sauce)**

- Initial Updates:
    - Open F-Droid, update it, then install Aurora Store.
    - Crucial: In F-Droid, search for "microG Services" and perform all available updates.
- microG Configuration: Go to Settings > System > microG Settings:
    - Google Device Registration: ON (Check for "Registered" status, reboot if necessary).
    - Cloud Messaging: ON (Status: "Connected").
    - Google SafetyNet/Attestation: ON.

**Step 5: Isolation with Shelter**
- Install Shelter via F-Droid.
- Download BoursoBank via Aurora Store (do not open it yet).
- In Shelter (Main Profile tab):
    - Select BoursoBank > Clone to Shelter (Work Profile).
    - In the Shelter tab, select microG Services and choose Freeze.
- Reboot the phone.

Step 6: First Launch

- Open Shelter, launch the cloned version of BoursoBank.
- The app will request Web authentication: follow the link and log in via the browser.
- Once validated, close the browser and return to the app. Success!

