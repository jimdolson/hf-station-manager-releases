# K8DDV's Station Manager — installers

Windows installers for **K8DDV's Station Manager**, a program for running a QRP-Labs QMX and/or a Yaesu FT-891 transceiver from the PC over CAT.  It covers radio control and setup, propagation forecasts for your own antennas, Winlink gateway ranking, US and Canadian callsign lookup, an off-grid map, and tools for optimizing your SSB signal.

**Radios:** QRP Labs QMX / QMX+ and Yaesu FT-891.
**Needs:** Windows 10 or 11, 64-bit.

This is a **beta** for a few testers.  The installers are on the [Releases](../../releases) page.  Version numbers now start with 0.9 (the earlier 9.0.x betas were renumbered); the first public release will be 1.0.0.

## How it was built

K8DDV's Station Manager was not "vibe coded": it was built over four months through an iterative process between a professional programmer and analyst (K8DDV) and Anthropic's Claude AI, with over 2,000 builds, each checked against an automated test suite, and extensive design and on-air testing sessions with real radios.

It works the way that a person would want it to work, not the way an AI thinks a person would want it to work.

## Which installer?

Click a name to download it (version 0.9.197 beta 19).  The two Setup installers install the same program and differ only in which data comes with it.  The Update file is for people who already have Station Manager installed:

| Installer | Size | Pick it if… |
|---|---|---|
| [`…_fcc-yes_tiles-yes_ants-all.exe`](https://github.com/jimdolson/hf-station-manager-releases/releases/download/v0.9.197-beta-19/K8DDVs_Station_Manager_Setup_0.9.197_fcc-yes_tiles-yes_ants-all.exe) | 1.1 GB | You want everything ready at first start, with no further downloads.  It includes the FCC and Canadian callsign database, the finished map, and the whole antenna library (6,050 patterns) for propagation forecasts. |
| [`…_fcc-no_tiles-no_ants-min.exe`](https://github.com/jimdolson/hf-station-manager-releases/releases/download/v0.9.197-beta-19/K8DDVs_Station_Manager_Setup_0.9.197_fcc-no_tiles-no_ants-min.exe) | 155 MB | You want the smallest download.  It offers the FCC/Canadian database on first run, then builds the map tiles itself, which takes a while.  It contains only dipoles and EFHW antennas at 20 ft in the antenna library. |
| [`…_Update_0.9.197.exe`](https://github.com/jimdolson/hf-station-manager-releases/releases/download/v0.9.197-beta-19/K8DDVs_Station_Manager_Update_0.9.197.exe) | 106 MB | You already have Station Manager installed and are just updating: to update the program's executable file only.  Not for new installs. |

`ants-min` means the antenna library holds six antennas: 80, 40 and 20 m dipoles and end-fed half-waves, flat at 20 ft.

## Screenshots

![OPERATE tab](screenshots/01-operate.png)

*The OPERATE tab where you'll probably spend most of your time.*

&nbsp;

![SSB CONTROLS](screenshots/02-ssb-controls.png)

*Modify SSB characteristics to best handle current band conditions.*

&nbsp;

![SWR graph for one band](screenshots/03-band-swr.png)

*Analyze your antenna by getting an SWR scan across the band.*

&nbsp;

![POTA](screenshots/04-pota.png)

*Chase POTA activations and sort by % probability of contact based on a local VOACAP forecast and locate their park on a map.*

&nbsp;

![PROPAGATION tab](screenshots/05-propagation.png)

*Propagation forecasts to stations, states, countries, grids, and ARRL sections.*

&nbsp;

![SWR CURVE tab](screenshots/06-swr-curve.png)

*Do more complete antenna analysis by stacking SWR curves for multiple bands.*

&nbsp;

![WSPR tab](screenshots/07-wspr.png)

*If you have the QRP-Labs QMX, turn your rig into a WSPR transmitter at various power levels.*

&nbsp;

![QMX CONFIG tab](screenshots/08-qmx-config.png)

*For both the QMX and the FT-891, easily read, change, backup, and restore the various menu settings.*

&nbsp;

![SETUP > OPERATOR](screenshots/09-setup-operator.png)

*Configure for multiple callsigns and/or locations for shared rigs or multiple locations.*

&nbsp;

![SETUP > TIME](screenshots/10-setup-time.png)

*Set your PC's time (and date when conditions are good) to WWV for those times when you're way in the boondocks.  Or set it to NTP, GPS, or manually.*

&nbsp;

![AM BROADCAST](screenshots/11-am-broadcast.png)

*Listen to shortwave or AM Broadcast band stations.  FEMA stations are marked for quick access.*

&nbsp;

![AUDIO RECORDINGS](screenshots/12-audio-recordings.png)

*Schedule the recording of broadcasts on any frequency so you won't miss your favorite shows, nets, or bulletins (from WWV, W1AW, TTP shows, etc).*

&nbsp;

![RF Power slider](screenshots/13-rf-power.png)

*You can directly set the output power of your QMX once you've gone through the automatic power calibration into a dummy load.*

&nbsp;

## Installing

1. Download one installer: click its name in the table above, or pick it from the [Releases](../../releases) page.
2. Run it.  The installer isn't code-signed, so Windows SmartScreen may say *"Windows protected your PC."*  Click **More info**, then **Run anyway**.
3. Start the program and follow the setup questions.

## Feedback

Please report problems and suggestions as an [Issue](../../issues) on this repository, or contact K8DDV directly.  With a problem report, please include the Debug Log from `%LOCALAPPDATA%\K8DDVs_Station_Manager\logs`.
