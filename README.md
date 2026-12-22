# Touchline

Install the full Steam Mac edition of **FM24** or **FM27** on your iPad over USB. Play locally, including offline. Use your Mac for setup and signing renewals.

**[Download Touchline for Mac](https://github.com/graemerycyk/touchline/releases/latest/download/Touchline.zip)** · [Release notes](https://github.com/graemerycyk/touchline/releases/latest) · [Personal use licence](LICENSE)

Free Mac preview for personal use. Signed with Developer ID and notarized by Apple. You supply the game. No Terminal commands, Homebrew or Xcode project required.

## What you need

- An Apple silicon Mac running macOS 14 or later, with full [Xcode](https://apps.apple.com/app/xcode/id497799835) and iOS support compatible with your iPad.
- An Apple Account, a USB data cable and an iPad with iPadOS 17 or later.
- Your own installed copy of a supported Steam Mac build.

| Game | Supported version | Free space on iPad |
| --- | --- | --- |
| Football Manager 2024 | 24.4.2 (2081827) | 6 GB |
| Football Manager 27 | 27.2.1 (2536568) | 10.1 GB |

Leave extra room for saves. [Free Apple Personal Team profiles](https://developer.apple.com/help/account/basics/about-your-developer-account/) expire after **seven days**. Reconnect and update with the same team to renew. Check your signing expiry before travelling.

## First install

1. Unzip **Touchline.zip**, move **Touchline** to Applications and open it. Review the licence and choose **Setup**.
2. Open Xcode once, accept its licence and install iOS support. Under **Xcode → Settings → Apple Accounts**, sign in and select your team. In **Manage Certificates**, create an **Apple Development** certificate if missing.
3. Install your game in Steam on the Mac. Open it once and quit.
4. Connect one unlocked iPad by USB and trust the Mac. Enable [Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) under **Settings → Privacy & Security**, restart and confirm. If the option is missing, pair the iPad in **Xcode → Window → Devices and Simulators** first.
5. In Touchline, choose **Check again** and **Install on iPad**. Approve signing if prompted. For an unregistered iPad, select the option to let Xcode register it with your team. Keep the iPad connected and unlocked until verification finishes.

## Saves and updates

Close the game on the iPad. Use **Saves** to back up careers to your Mac or import a local `.fm` file. To migrate FM24 into FM27, import the FM24 file on the FM27 card, then open the FM24 list in FM27. Keep the original until the converted save reloads. Steam Cloud sync is unavailable.

**Update on iPad** backs up existing careers before replacing the app. Keep an independent backup too. If a transfer stops, retry with the game closed.

## Tested setup

Tested on an 11-inch iPad Pro (2nd generation, A12Z) with iPadOS 27.2.1 and Xcode 27.2. Other iPads, older Xcode versions, fresh-account provisioning and free Personal Team signing remain unverified. Windows, Linux and iPhones are unsupported.

For older iPads, use **Low, 2D, Goals Only** in FM24 or **Very Low, 2D Classic, Comprehensive highlights and 2D replays** in FM27. Save before and after matches. If iPadOS closes the game under memory pressure, restart between matches.

## Licence and credits

Share the [official download link](https://github.com/graemerycyk/touchline/releases/latest/download/Touchline.zip). Commercial use, redistribution and reuse of original Touchline code require prior written permission under the [licence](LICENSE). The app includes readable installer scripts. Its separately licensed components keep their own terms.

- [FM24 on iPad by @graemerycyk](https://github.com/graemerycyk/fm24-ipad) and [FM27 on iPad by @graemerycyk](https://github.com/graemerycyk/fm27-ipad)
- Ross Fisher’s macos-on-ios-public and Yann Collet’s LZ4. Full notices are in **Help → Licences and Credits**.

Independent project. No affiliation with Apple, Valve, Sports Interactive or SEGA. Please keep saves, credentials and device identifiers out of public issues.
