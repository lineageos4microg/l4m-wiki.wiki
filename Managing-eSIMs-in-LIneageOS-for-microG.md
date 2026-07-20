(The content of this page was created in response to [a question on the microG Matrix channel](https://matrix.to/#/!gnBpADogcVZVkMBEZc:matrix.org/$ZHU0nzt-RfNm_AF_3ZspAKcWhgWLa8-48hshvtSEDDQ?via=matrix.org&via=catgirl.cloud&via=tchncs.de) about the possibility of including the OpenEUICC eSIM manager app in LineageOS for microG builds. The short answer was 'Sorry, but it won't happen!'. The longer answer is...)

In Google Android, eSIMs are managed by Google's SIM Manager app (`com.google.android.euicc`). It can be installed from the Play Store if your device supports it. And for more recent devices it ***may*** be built-in to the manufacturer's stock ROM builds.

In LineageOS (LOS), and therefore in LineageOS for microG (L4m) the app is included if / when the LOS device maintainer has extracted it from the stock ROM, stored it in `TheMuppets` repo containing the binary blobs for that device, and added it to the list of blobs to be included in the device-specific `proprietary-files.txt` file.

In iodéOS, there is device-specific code for officially supported devices which
- removes the Google app if it is present in the device's `TheMuppets` repo 
- adds OpenEUICC ***if it is supported by the device***

When I asked the iodéOS developer how he worked out whether or not a device supported OpenEUICC, their response was 'Trial and error!'.  So in my unofficial builds of iodéOS,- for around 20 devices, most made by Sony - the Google app will be present if it is present in the device's `TheMuppets` repo, and OpenEUICC is not included: I don't have the time or resources to create and maintain device-specific patches for these builds and/ or to test whether or not the device will support OpenEUICC. Exactly the same is true for the official L4M builds (and the unofficial 'vanilla' LOS builds for older devices that the L4M project makes): the Google app will be present if it is present in the device's `TheMuppets` repo, and OpenEUICC is not included. 

It would be great if L4M could follow the iodéOS model and remove the Google app and install OpenEUICC is the device supports it. But iodéOS makes official builds for around 60 devices, whereas L4M makes builds for around 300 devices. Even if our team were considerably bigger than two part-time volunteers, we would not have the resources to implement and test that change. So realistically including in EUICC in L4M builds is not going to happen - sorry!
