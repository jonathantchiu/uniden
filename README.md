# Uniden R7 Summit Edition (firmware 1.53)

A custom look for the Uniden R7 radar detector. It replaces the stock black screens with a landscape

**File:** `R7_v153_Summit.bin`
**Based on:** stock Uniden R7 US firmware v1.53 (`R7_v153.150.127_db261110.bin`)
**SHA-256:** `1cf06886885a70f9a7c2805abc06f62306362a3230b2e21d00d99f80a0fc7a13`

## Screenshots

| Screen | Stock 1.53 | Day | Dawn | Dusk | Night |
|---|---|---|---|---|---|
| Home | ![](images/home_stock.png) | ![](images/home_day.png) | ![](images/home_dawn.png) | ![](images/home_dusk.png) | ![](images/home_night.png) |
| Ka alert | ![](images/alert_stock.png) | ![](images/alert_day.png) | ![](images/alert_dawn.png) | ![](images/alert_dusk.png) | ![](images/alert_night.png) |
| Laser | ![](images/laser_stock.png) | ![](images/laser_day.png) | ![](images/laser_dawn.png) | ![](images/laser_dusk.png) | ![](images/laser_night.png) |
| Volume | ![](images/volume_stock.png) | ![](images/volume_day.png) | ![](images/volume_dawn.png) | ![](images/volume_dusk.png) | ![](images/volume_night.png) |
| GPS | ![](images/gps_stock.png) | ![](images/gps_day.png) | ![](images/gps_dawn.png) | ![](images/gps_dusk.png) | ![](images/gps_night.png) |
| Boot logo | ![](images/boot_stock.png) | ![](images/boot_day.png) | | | ![](images/boot_night.png) |
| Self test | ![](images/selftest_stock.png) | ![](images/selftest_day.png) | | | ![](images/selftest_night.png) |

## What it does

- **Four themes:** day, dawn, dusk and night.
- **Theme follows the time of day.**
  - At power-up, the light sensor picks day or night.
  - When GPS has a fix, the theme follows sunrise and sunset for Los Angeles. Dawn and dusk each last two hours, from one hour before to one hour after.
  - Theme time is always Pacific Standard Time. The radar's GMT setting is ignored, so daylight saving time does not move the themes.
- **New boot logo and themed self test.** The self test runs only when the **Self Test** menu setting is On, the same as stock 1.53.
- **Alerts, laser, volume, GPS and menu screens** draw on top of the landscape.

Only the screen graphics are changed. Radar and laser detection, GPS, sounds, voice and settings work the same as stock 1.53. The file is the same size as the stock file.

## Install

1. Keep a copy of the stock 1.53 file so you can go back.
2. Load `R7_v153_Summit.bin` with the Uniden firmware update tool, the same way as an official update.
3. To go back, load the stock 1.53 file the same way.

## Notes

- This is a US firmware build. It has not been tried on International units.
## Disclaimer

This is an unofficial modification and is not made or supported by Uniden. Use it at your own risk. Loading modified firmware can void your warranty.
