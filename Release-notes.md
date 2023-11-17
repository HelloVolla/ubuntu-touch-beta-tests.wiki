# Ubuntu Touch Focal Fossa 20.04 LTS

## OTA-3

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