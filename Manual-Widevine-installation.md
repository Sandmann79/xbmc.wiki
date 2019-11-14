These instructions are not necessary and are documented purely for completeness.
## Windows
* download and install [Google Chrome portable](https://portableapps.com/apps/internet/google_chrome_portable) of the same architechture as Kodi (x86/x64)
* copy `widevine.dll` from `<Chrome path>\App\Chrome-bin\<version>\WidevineCdm\_platform_specific\win_<x86|_x64>` to `%AppData%\Kodi\cdm` (create the folder, if it doesn't exist)
## Linux
* download [Google Chrome](https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb)
* open `google-chrome-stable_current_amd64.deb` with some archive manager
* extract `./opt/google/chrome/libwidevinecdm.so` to `~/.kodi/cdm` (create the folder, if it doesn't exist)
## LibreELEC
Please use the guides provided by Milhouse at kodi.tv:
* [LibreELEC Testbuilds for RaspberryPi (Kodi 18.0)](https://forum.kodi.tv/showthread.php?tid=298461)
* [LibreELEC Testbuilds for x86_64 (Kodi 18.0)](https://forum.kodi.tv/showthread.php?tid=298462)
## OSMC
Please use the guides provided by gcm at osmc.tv:
* [OSMC Testbuilds Kodi 18 (Leia) for Raspberry Pi](https://discourse.osmc.tv/t/testing-kodi-18-leia-builds-for-raspberry-pi/20631)
* [OSMC Testbuilds Kodi 18 (Leia) for Vero 2 & 4K](https://discourse.osmc.tv/t/testing-kodi-18-leia-builds-for-vero-2-4k/23059)
## Android
Needs no Widevine library, it's already included in the firmware.