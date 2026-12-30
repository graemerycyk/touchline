# Touchline

Play **FM24, FM26 or FM27** from your Mac’s Steam library locally on iPad. After setup you can disconnect the Mac.

**[Download Touchline for Mac](https://touchline.fm/)** · [Setup guide](https://www.touchline.fm/#setup) · [Release notes](https://github.com/graemerycyk/touchline/releases/latest)

**0.9.0 (build 23)** · Free for personal use. Signed with Developer ID and notarised by Apple. Bring your own game.

## What’s new

- Load a save or tactic without reinstalling.
- Update FM27 over USB with a verified Mac backup of your careers and tactics. Resume interrupted game transfers.
- Start FM27 with iPad match settings and get reminders before signing expires.

## Before you download

Use an Apple silicon Mac with macOS 14 or later, an iPad with iPadOS 17 or later and a USB data cable. Only the 11-inch iPad Pro (2nd generation) has been tested. Other models are unverified.

**Free Apple signing needs [Xcode](https://apps.apple.com/app/xcode/id497799835) with iOS support.** [Free profiles expire after seven days](https://developer.apple.com/help/account/basics/about-your-developer-account/). Keep Xcode installed for renewals. A real free account has yet to be tested. FM24, FM26 and Wi-Fi installation also require Xcode.

FM27 over USB can reuse a matching Apple Development certificate, private key and profile without Xcode. Check **Setup → FM27**. Renewals still need your Mac and approval.

| Steam game on Mac | Supported version | Free space on iPad |
| --- | --- | --- |
| FM27 | 27.2.1 (2536568) | 10.1 GB |
| FM26 | 26.3.2 (2329565) | 8.8 GB |
| FM24 | 24.4.2 (2081827) | 6 GB |

Leave extra room for saves. FM26 match play needs more testing. Older iPads can run out of memory. Save before and after matches.

## Get started

1. Unzip **Touchline.zip** and move **Touchline** to Applications. Install your game in Steam, open it once and quit.
2. Open **Setup** in Touchline. For free signing, sign in under **Xcode → Settings → Apple Accounts**. Allow any prompts to set up signing.
3. Connect one unlocked iPad by USB, trust the Mac and enable [Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) when prompted.
4. Save and close the game on your iPad. Choose **Install on iPad** or **Update on iPad**. Keep the device unlocked and connected until verification finishes.
5. Open the game online for any first-launch checks. Before travelling, try loading your career offline.

## Keep playing

- **Load** copies a local `.fm` save or `.fmf` tactic. Close the game first. Keep an independent backup. There’s no live Steam Cloud sync.
- **FM27 over USB** keeps backups on the Mac. A fresh install can restore the latest compatible backup. If an update stops, keep the existing game installed and reconnect the same iPad.
- **Match settings** reset on each FM27 USB install or update. Graphics start at Very Low, the live camera uses 2D Classic at zoom 0 and audio is off. Change these in Preferences. Renewal alone keeps your choices.
- **Renewal** reminders are in **Setup → FM27**. Close the game, connect the same iPad by USB and confirm **Renew on iPad** when a later signing date is available. If Steam updates beyond the supported version, keep the working iPad copy.

## Licence and credits

Share the [official download link](https://touchline.fm/). Commercial use, redistribution and reuse of original Touchline code require prior written permission under the [licence](LICENSE). The app includes readable installer scripts. Its separately licensed components keep their own terms.

- iPad projects by @graemerycyk · [FM24](https://github.com/graemerycyk/fm24-ipad) · [FM26](https://github.com/graemerycyk/fm26-ipad) · [FM27](https://github.com/graemerycyk/fm27-ipad)
- Ross Fisher’s macos-on-ios-public and Yann Collet’s LZ4. Full notices are in **Help → Licences and Credits**.

Independent project. No affiliation with Apple, Valve, Sports Interactive or SEGA. Please keep saves, credentials and device identifiers out of public issues.
