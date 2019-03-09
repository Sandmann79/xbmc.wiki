# Frequently answered questions

Legal and security:
* [Disclaimer message within the Addons](#disclaimer-message-in-the-addons)
* [Code licences](#what-are-the-code-licences-for-the-addons)
* [Can I trust this addon with the Amazon credentials?](#can-i-trust-this-addon-with-the-amazon-credentials)
* [Disabling SSL certificate validation](#i-can-see-disable-ssl-certificate-validation-inside-the-addon-settings-should-i-turn-it-on)

Subtitles:
* [Where are my subtitles?](#how-can-i-select-the-appropriate-subtitles--where-are-my-subtitles)
* [How can I select the appropriate subtitles?](#how-can-i-select-the-appropriate-subtitles--where-are-my-subtitles)

Video playback:
* [HD/4k](#how-can-i-play-movies-in-hduhd)
* [My video is choppy](#my-video-is-choppy--my-video-stutters-a-lot)
* [My video stutters a lot](#my-video-is-choppy--my-video-stutters-a-lot)
* [My video is buffering a lot](#my-video-is-buffering-a-lot--my-video-takes-a-long-time-to-start-playback-and-interrupts-every-few-seconds)
* [My video takes a long time to start playback and interrupts every few seconds](#my-video-is-buffering-a-lot--my-video-takes-a-long-time-to-start-playback-and-interrupts-every-few-seconds)
* [Why video playback doesn’t work?](#why-video-playback-doesnt-work)
* [Widevine library’s ok but videos still don’t play](#widevine-librarys-ok-but-videos-still-dont-play)

Amazon addon features:
* [Can I watch Amazon Channels?](#can-i-watch-amazon-channels)
* [Why can’t I find feature X in Amazon VOD using PrimeVideo?](#why-cant-i-find-feature-x-in-amazon-vod-using-primevideo)

Log and cache file locations:
* [Debug logging](#what-is-debug-logging--how-can-i-enable-debug-logging-in-kodi)
* [Where are Kodi’s logs?](#where-are-kodis-logs--where-are-the-addons-cache-files)
* [Where are the addon’s cache files?](#where-are-kodis-logs--where-are-the-addons-cache-files)

---

## Disclaimer message in the Addons

The disclaimer “_Some parts of this addon may not be legal in your country of residence – please check with your local laws before installing_” is just that: a simple disclaimer. The authors and contributors of the provided addons take no stance nor responsability over their legality in your country of residence.

## What are the code licences for the addons?

The license for each of the addon can be found described inside their respective `addon.xml`. Currently, both `Amazon` and `Amazon VOD` are licensed under a [GPL2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html), while the main repository is not open source.

## Can I trust this addon with the Amazon credentials?

The safety of the `Amazon` and `Amazon VOD` addons are comparable to that of a browser on an _uncompromised machine_. Unless you _specifically choose to store your credentials_ (disabled by default), once logged in they’re forgotten and only the session cookies are stored, just like any browser. If your machine _is_ compromised, then the addon is just as vulnerable as any other software running.

If you want to check for yourself, the credentials management is done within the `LogIn` function inside [common.py](https://github.com/Sandmann79/xbmc/blob/master/plugin.video.amazon/resources/lib/common.py) (`Amazon`) and [network.py](https://github.com/Sandmann79/xbmc/blob/master/plugin.video.amazon-test/resources/lib/network.py) (`Amazon VOD`).

## I can see `Disable SSL certificate validation` inside the addon settings, should I turn it on?

**No**. **Just don’t**. Disabling SSL certificate validation is a terrible and potentially disastrous security vulnerability. It is only present in the addon to help developers analyze the traffic generated and received by the addon itself. In fact, if you find various warnings and messages in [Kodi logs](#where-are-kodis-logs--where-are-the-addons-cache-files) about disabled certificate validations, find the addon culprit of this and remove it from your system altogether, if the certificate validation can't be re-enabled.

For visual reference, make sure that inside `Amazon VOD` the option is **always** turned **off**:

![SSL validation](https://user-images.githubusercontent.com/284077/50729441-d1ab8e00-1139-11e9-8e56-f87f1dd6d4e3.png)

## How can I select the appropriate subtitles? / Where are my subtitles?

Finding the appropriate settings combination between Kodi and the Amazon VOD addon, is quite an art style of its own. First of all, there are two main types of subtitles, full/regular and forced narrative: the regular are your typical subtitles for the entire duration of the video; the forced narrative are subtitles that pop up where needed, for example to provide translations when the spoken language changes within the video (as in the Mr. Robot series). Here’s a screen for the options taken from `Kodi Settings > Player > Language > Subtitles`:

![Subtitle settings](https://user-images.githubusercontent.com/284077/50727734-5f2db480-111f-11e9-90e9-0e444f42b95f.png)

Inside Kodi you will most likely want to either select your language or the `Forced only` option. The `Original language` option has been implemented in the Amazon VOD addon as “The same language selected as the `Preferred audio language`” (from within `Player > Language` Kodi settings).

Inside the Amazon VOD addon, there are also a few options to select which subtitles you want downloaded from the Amazon servers:

* None
* All
* From Kodi player language settings
* From settings, fallback to english
* From settings, fallback to all

`None` and `All` are self explanatory. `From Kodi player language settings` downloads only subtitles that match Kodi’s settings. The other two options provide a fallback when the selected language is not available. If, for example, you selected Italian as a language but no italian subtitles are available for the selected video, `Fallback to english` will try to download english subtitles, if available, while `Fallback to all` will download every single subtitle language provided by Amazon.

## How can I play movies in HD/UHD?

Due to some limitations, we/[IS.A](https://github.com/peak3d/inputstream.adaptive) are currently unable to play movies with a resolution greater than 1088x464. Series/shows have no such problem, and can play up to 1920x1080. 4k Ultra HD support is still [under investigation](https://github.com/Sandmann79/xbmc/issues/51).

## My video is choppy / My video stutters a lot

Some of the processors in RPis and similar are sometimes too weak to both decrypt the DRM encryption and decode the video at 1080p. Reducing the maximum resolution decoded by [IS.A](https://github.com/peak3d/inputstream.adaptive), or setting a maximum bandwidth, can help reduce the problem significantly. You can test the various resolutions/bandwidths by selecting manual stream selection for IS.A, and this will allow you to manually select the video and audio tracks you want to reproduce from inside the video playback. You can find all these options in the `InputStream Adaptive` general settings:

![Max resolution/bandwidth](https://user-images.githubusercontent.com/284077/50727530-76b76e00-111c-11e9-90a2-862dde869715.png)

## My video is buffering a lot / My video takes a long time to start playback and interrupts every few seconds

Amazon provides content from a wide variety of CDNs across the world, so some of them might work perfectly for you while other may just not. The addons select the first available and active CDN from the round-robin list provided by Amazon. We have, however, a manual method for the user to select their preferred CDN:

![cdn](https://user-images.githubusercontent.com/284077/50727288-1f63ce80-1119-11e9-8e8d-09b22f5bb302.png)

## Why video playback doesn’t work?

First of all: do you have Kodi 18? If so, check your log files. Do you see the following lines?

```
ERROR: AddOnLog: Adaptive InputStream: Unable to find license; hdcpEnforcementResolutionPixels in JSON string
ERROR: AddOnLog: Adaptive InputStream: License update not successful (no keys)
```

This is a common problem on many installations, and happens every time something changes in the DRMs/Widevine libraries. The Amazon addons now include `Inputstream Helper` which should fix the problem for you, but this is not always the case (OpenElec/OSMC are a few examples). You can generally find more information in the [main README](https://github.com/Sandmann79/xbmc/blob/master/README.md#inputstream).

## Widevine library’s ok but videos still don’t play

There have been a number of issues around Amazon and geo-provided content. A few questions you have to ask yourself to solve the problem quickly are:

* Is my Kodi box behind a proxy (explicit or transparent)?
* Is there a VPN inside my network?
* Is Kodi using that VPN?
* Am I sure Kodi is not using that VPN?
* Am I **really, really sure** Kodi is not using that VPN?

90% of connection issues in the past have been about Kodi using network paths it shouldn’t have used, proxy/firewall blocking, DNS lookup errors, SSL spoofing or similar issues. If there’s a mention of connection issues in the logs, you should deeply investigate your network first and foremost.

## Can I watch Amazon Channels?

The API used by the addons currently do not support Amazon Channels. Live channels can be reproduced however, and if they’re not already included in the lists can be added upon request.

## Why can’t I find feature X in Amazon VOD using PrimeVideo?

PrimeVideo support for Amazon VOD has started late after the initial development of the addon. This has resulted in a smaller set of features when using primevideo.com compared to other amazon.TLDs. Features such as video catalog export, adding and removing items from the watchlist, are still unsupported.

## What is debug logging? / How can I enable debug logging in Kodi?

Debug logging provide additional information that help developers pinpoint the problem. It is a global setting that can be toggled within Kodi, from `System settings > Logging > Debug`:

![Debug logging](https://user-images.githubusercontent.com/284077/50729397-43cfa300-1139-11e9-8c69-c730341cf6b9.png)

## Where are Kodi’s logs / Where are the addon’s cache files?

Depending on the OS you’re currently using, you can find the appropriate logs here:

```
%AppData%\Kodi\kodi.log
~/.kodi/temp/kodi.log
/storage/.kodi/temp/kodi.log
```

The addons cache/settings files can be found here:

```
%AppData%\Kodi\userdata\addon_data\<addonName>
~/.kodi/userdata/addon_data/<addonName>
/storage/.kodi/userdata/addon_data/<addonName>
```

For example, `Amazon VOD` cache files for PrimeVideo (`PVCatalog<MarkedID>.pvcp` and `PVVideoData<MarketID>.pvdp`) can be found inside `~/.kodi/userdata/addon_data/plugin.video.amazon-test/`, or the relative path appropriate to your OS.