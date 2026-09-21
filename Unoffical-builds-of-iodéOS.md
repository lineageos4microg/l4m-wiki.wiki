iodéOS is a privacy-respecting custom ROM built on LineageOS and microG: It [describes itself](https://iode.tech/iodeos/) as 
> an android operating system freed from Google trackers*

and is available for the devices listed [here](https://gitlab.iode.tech/ota/release)

LineageOS for microG uses spare capacity on our build servers to make unofficial builds of iodéOS for devices which are supported (officially or unofficially) by LineageOS and LineageOS for microG but ***not*** supported officially by iodéOS. These builds can be downloaded from [this directory on our download server](https://download.lineage.microg.org/IodeOS/). Note that 
- these builds have received very little or no testing, so USE THEM AT YOUR OWN RISK;
- OTA updates are available ~~not available (yet 😄)~~~ for these builds. Updates will also usually be publicised in the [Iodé Community Forums](https://community.iode.tech/latest). They can be installed 
    - by using the Updater app OR
    - manually, by booting to recovery on the device and flashing using `adb sideload` on the computer.

### Devices [that are officially supported by LineageOS](https://wiki.lineageos.org/devices/#sony)
but not supported officially by iodé.
 Manufacturer|Model | iodéOS / Android / LOS version | Notes
|:-- | :-- | :--: | --- |
|Sony |[Xperia 1 II `pdx203`](https://wiki.lineageos.org/devices/pdx203) | v6 / A15 / 22.1 | 
|Sony |[Xperia 1 III `pdx215`](https://wiki.lineageos.org/devices/pdx215) | v6 / A15 / 22.1 |
|Sony |[Xperia 1 V `pdx234`](https://wiki.lineageos.org/devices/pdx234) | v6 / A15 / 22.1 |
|Sony |[Xperia 10 `kirin`](https://wiki.lineageos.org/devices/kirin) | v6 / A15 / 22.1 |
|Sony |[Xperia 10 Plus `mermaid`](https://wiki.lineageos.org/devices/mermaid) | v6 / A15 / 22.1 |
|Sony |[Xperia 10 V `pdx235`](https://wiki.lineageos.org/devices/pdx234) | v6 / A15 / 22.1 |
|Sony |[Xperia 5 II `pdx206`](https://wiki.lineageos.org/devices/pdx206) | v6 / A15 / 22.1 |
|Sony |[Xperia 5 III `pdx214`](https://wiki.lineageos.org/devices/pdx214) | v6 / A15 / 22.1 |
|Sony |[Xperia XA2 Plus `voyager`](https://wiki.lineageos.org/devices/voyager) | v6 / A15 / 22.1 | 
|Sony |[Xperia XA2 Ultra `discovery`](https://wiki.lineageos.org/devices/discovery) | v6 / A15 / 22.1 |
|Sony |[Xperia XZ2 `akari`](https://wiki.lineageos.org/devices/akari) | v5 / A14 / 21.0 |
|Sony |[Xperia XZ2 Compact `xz2c`](https://wiki.lineageos.org/devices/xz2c) | v5 / A14 / 21.0 |
|Sony |[Xperia XZ2 Premium `aurora`](https://wiki.lineageos.org/devices/aurora) | v5 / A14 / 21.0 |
|Sony |[Xperia XZ3 `akatsuki`](https://wiki.lineageos.org/devices/akatsuki) | v5 / A14 / 21.0 |
|Google | [Pixel 3 XL `crosshatch`](https://wiki.lineageos.org/devices/crosshatch/) | v6 / A15 / 22.1 
|Google | [Pixel 3a `sargo`](https://wiki.lineageos.org/devices/sargo/) | v6 / A15 / 22.1 
|Google | [Pixel 3a XL `bonito`](https://wiki.lineageos.org/devices/bonito/)| v6 / A15 / 22.1 
|Google | [Pixel 4a `sunfish`](https://wiki.lineageos.org/devices/sunfish/) | v6 / A15 / 22.1 
|Google | [Pixel 4a 5G `bramble`](https://wiki.lineageos.org/devices/bramble/) | v6 / A15 / 22.1 
|Google | [Pixel 5a `barbet`](https://wiki.lineageos.org/devices/barbet/) | v6 / A15 / 22.1 
|Essential | [PH-1 `mata`](https://wiki.lineageos.org/devices/mata/5265) | v6 / A15 / 22.1  | Not built yet
|OnePlus | [Nord N10 5G `billie`](https://wiki.lineageos.org/devices/billie) | v5 / A14 / 21.0 | Not built yet

For these devices 
- follow the LineageOS installation instructions
- use the recovery image (and any other images required for installation) from the device-specific directory [of the download server](https://download.lineage.microg.org/IodeOS/)

### Devices that are not supported officially supported 
by either LineageOS or iodéOS

|Device | iodéOS / Android / LOS version | Recovery | Notes
|:-- | :-- | :-- | --- |
|Xperia XZ1 `poplar`* | v5 / A14 / 21.0 | [twrp-3.6.2_12-0-20221002-poplar.img](https://sourceforge.net/projects/yoshino/files/poplar/twrp/) | 
|Xperia XZ1 Dual SIM `poplar_dsds` | v5 / A14 / 21.0 | [twrp-3.6.2_12-0-20221002-poplar_dsds.img](https://sourceforge.net/projects/yoshino/files/poplar/twrp/) |
|Xperia XZ Premium `maple` | v5 / A14 / 21.0 | [twrp-3.6.2_12-0-20221002-maple_dsds.img](https://sourceforge.net/projects/yoshino/files/maple/twrp/) |
|Xperia XZ Premium Dual SIM `maple_dsds` | v5 / A14 / 21.0 | [twrp-3.6.2_12-0-20221002-maple_dsds.img](https://sourceforge.net/projects/yoshino/files/maple/twrp/) | 
|Xperia XZ1 Compact `lilac` | v5 / A14 / 21.0 | [twrp-3.6.2_12-0-20221002-lilac.img](https://sourceforge.net/projects/yoshino/files/lilac/twrp/lilac) |

For these devices
- use the device-specific build of TWRP recovery from the ['yoshino Files' sourceforge project](https://sourceforge.net/projects/yoshino/files/) (linked in the table)
- installation instructions can be found in the XDA Forum thread for the unofficial LineageOS build for the device

`*` Note that `poplar` ***is*** officially supported by iodéOS, but only at version 4. I have no idea whether the unofficial 5.1 build can be dirty flashed over the official v4 build or whether a format / factory reset is required. Feedback welcome!