# Ubuntu Touch Noble 24.04 LTS

## Version 2.1

* Introduction of on screen fingerprint support for Volla Phone Quintus, Volla Phone Plinus and Volla Phone Plinius Plus.
* Introduction of VoLTE support for Volla Phone X.
* Improving the reliability of the connection between the Volla tablet and the physical Volla keyboard.
* Fix wake up in charging mode on Volla Phone Plinius.
* Fix volume control during phone calls on Volla Phone 22.
* See also the [general release notes of UBports for Ubuntu Touch](https://ubports.com/blog/ubports-news-1/ubuntu-touch-24-04-2-1-and-24-04-1-5-release-4014).

# Ubuntu Touch Focal 20.04 LTS

## OTA-10

- Merge Aethercast fixes upstream and remove device overlay
- Add resolution above FullHD in Aethercast and libwds
- Improve compression ratio and add way to specify it

### Volla Tablet

- Fix mouse cursor orientation in landscape mode
- Fix undercharging issues
- Split build for focal and 24.04-1.x
- Displayed signal strength should be more accurate

### Volla Quintus

- Video recording in 1440p now possible
- Should no longer sometimes need more than a minute before booting
- Fix MTP broken after kernel rebase
- Fix missing camera driver for new batch


### Volla X23

- Fix fingerprint unlocking

## OTA-4

* Preparation of firmware update for Volla Phone X23
* You can now hide notifications' content while locked 
* Dark and light mode zheme switching is now built
* Each contact get its own ringtone
* For developers: connecting your phone to new a computer now asks for confirmation
* Improvements of system apps
* Several bug fixes

See also the release notes of [UBports](https://ubports.com/en/blog/ubports-news-1/post/ubuntu-touch-ota-4-focal-3912)

## OTA-3

* Fix some APNs by using LineageOS database instead of `mobile-broadband-provider-info`
* Simpler System Settings for lockscreen security (specifically for managing fingerprint unlock)
* Fix update channel switcher incorrect selections after choosing one
* Added search within conversations of Messaging app
* Morph browser improvements
   * Added toggles for mobile/desktop mode and auto-load images
   * QtWebEngine base upgraded to 5.15.15
* Fixed copying between apps and Lomiri system shell elements (like Wi-Fi password prompt)
* Bluetooth HFP devices should no longer show up as invalid SIM cards
* Location service no longer crashes randomly and co-operates with Waydroid accessing GPS hardware
* Waydroid bottom navigation bar no longer cut off by default
* Lomiri shell and system compositor processes no longer will be killed in out-of-memory situations
* Gallery app now quits immediately upon closing instead of hanging for 90 seconds each time preventing its further use
* `Other vibrations` can now be disabled again (worked previously on 16.04)
* Fixes for Volla Phone X23
   * Fix for graphics related memory leak, should improve stability
   * 3.5mm headphones now also work for media playback (on OTA-2 and previously only for call audio)

## OTA-2 (public beta)

* Fix for playing videos in browser
* Fix for providing a password protected hotspot 
* Fix for missing SIM PIN request
* Fixes for Volla Phone X23
   * Fix for recording and playing videos
   * Fix for reading and writing micro SD cards 
   * Fix for support of ADB and MTP (file transfer from and to a PC or Mac) 
   * Fix for full 48 MP camera resolution
* Fixes for Volla Phone 22
   * Fix of boot loop in charging mode

### Known issues

* In some cases you may need to reboot the device to get cellular network features.
* Location services are only working outside with an initial delay because of missing AGPS (assisted GPS).
* Charging mode is not working on Volla Phone X and X23.

## OTA-1 (public beta)

* Updated base system to Ubuntu Focal Fossa 20.04 LTS

### Known issues

* After booting Ubuntu Touch on Volla Phone 22, you may need to reboot the system to get cellular network features.
* Mobile data connection is not working with two SIM cards.
* Location services are only working outside with an initial delay because of missing AGPS (assisted GPS).
* Password protected WiFi hotspot is not working.
* Charging mode is not working on Volla Phone X and Volla Phone 22. You can charge the device with a regularly started system.