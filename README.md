# Homesky

**A cleaner Android TV / Google TV, and a calm home screen for it.** In English and Malay.

- **Homesky for Windows** turns off ads, tracking and bloatware on the TV over the home network. Nothing is uninstalled; everything can be turned on again.
- **Homesky on the TV** is a launcher without ads: favourite apps, Malaysian prayer times, a sky that follows the real weather, and HDMI and settings along the top.

<img src="images/homesky.png" alt="Homesky" width="320">

![Home screen](images/tv-sunny.png)

The sky answers the remote: it drifts with the highlight, left and right send a gust of wind, and rain splashes on the glass. The movement can be turned off.

> This repository only holds the **releases**. It is an independent project, not made by or affiliated with Google or any TV maker.

## Download

1. Open **[Releases → Latest](../../releases/latest)** and download **`Homesky.exe`** (Windows 10 or 11, 64-bit; nothing to install).
2. Windows may warn that the app is not code-signed. Choose **More info → Run anyway** only if you got the file from this page.
3. On the TV: Settings → System → About, press OK on "Android TV OS build" seven times, then turn on **USB debugging** in Developer options.
4. In Homesky press **Find TV**, and choose **Allow** on the TV. The **Home screen** tab puts the launcher on it.
5. Turn debugging off again when you are done.

`homesky-tv.apk` is the launcher alone, which the TV fetches for updates. Install it with Homesky on the PC: that sets it as the home screen and can bring the original back.

## Themes and settings

![Settings](images/tv-settings.png)

## Updates

The Windows app looks here when it starts and offers a newer version at the top of its first page. The version information is signed with a key that is not on GitHub, and the download is checked with its SHA-256 before it replaces the program. (Version 0.12 and older, called TVBersih, needs one last download by hand.)

The launcher looks here once a day (this can be turned off) and shows an **Update** button when there is a newer version. Nothing is installed without your yes. From 1.6.0 on the version information must be signed here too. The file is checked with its SHA-256, and Android refuses an update that is not signed with the same key.

## Safety

- The key that lets the PC control your TV is locked by Windows to your account on that PC.
- ADB is not encrypted, so Homesky only connects inside the home network or through a private VPN, never over the open internet.

## Limits

- Needs Android 7 or newer and network debugging on port 5555. Pairing with a code (for example Chromecast with Google TV) is not supported yet. Fire TV does not accept another home screen.
- Weather comes from Open-Meteo, whose free service is for non-commercial use. Prayer times come from JAKIM e-Solat.

## Privacy

The launcher asks e-solat.gov.my (prayer zone), api.open-meteo.com (a rounded position), this page on GitHub (updates), and only with the automatic zone get.geojs.io or ipwho.is, which see the internet address. Nothing about what you watch leaves the TV.
