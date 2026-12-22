# Touchline

Install your Steam Mac copy of **FM24, FM26 or FM27** on iPad over USB or Wi-Fi. The game runs locally. Use your Mac for setup, backups and signing renewals.

**[Download Touchline for Mac](https://github.com/graemerycyk/touchline/releases/latest/download/Touchline.zip)** · [Release notes](https://github.com/graemerycyk/touchline/releases/latest) · [Personal use licence](LICENSE)

**0.8.1 (build 14)** · Free for personal use. Signed with Developer ID and notarised by Apple. You supply the game. Touchline handles the build and installation without Terminal, Homebrew or an Xcode project.

## What you need

- An Apple silicon Mac running macOS 14 or later, with full [Xcode](https://apps.apple.com/app/xcode/id497799835) and iOS support compatible with your iPad.
- An Apple Account, a USB data cable and an iPad with iPadOS 17 or later.
- Your own unmodified Steam Mac installation of a supported build.

| Game | Supported version | Free space on iPad |
| --- | --- | --- |
| Football Manager 2024 | 24.4.2 (2081827) | 6 GB |
| Football Manager 26 | 26.3.2 (2329565) | 8.8 GB |
| Football Manager 27 | 27.2.1 (2536568) | 10.1 GB |

Leave extra room for saves. [Free Apple Personal Team profiles](https://developer.apple.com/help/account/basics/about-your-developer-account/) expire after **seven days**. Reconnect and update with the same team to renew. Check signing before travelling.

## First install

1. Unzip **Touchline.zip**, move **Touchline** to Applications and open it. Review the licence and choose **Setup**.
2. Open Xcode once, accept its licence and install iOS support. Under **Xcode → Settings → Apple Accounts**, sign in and select your team. In **Manage Certificates**, create an **Apple Development** certificate if missing.
3. Install the game in Steam on the Mac, open it once and quit.
4. Connect one unlocked iPad by USB, trust the Mac and pair it in **Xcode → Window → Devices and Simulators**. Enable [Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) under **Settings → Privacy & Security**, restart and confirm.
5. In Touchline, choose **Check again**, then **Install on iPad**. Review the selected saves under **Choose**. Select all, some or none.
6. Approve signing if prompted. For a new iPad, allow Xcode to register it with your team. Keep the iPad connected and unlocked until verification finishes.

After pairing, you can put both devices on the same trusted Wi-Fi network. **USB is faster and more reliable for checking free space.** If Touchline can’t read it over Wi-Fi, check **Settings → General → iPad Storage** before confirming. If a transfer stops, reconnect the same iPad and retry with the game closed.

## Saves and updates

A fresh install selects active saves from the latest completed Touchline backup for that game, compatible local Mac saves and that edition’s cached Steam Cloud files. Use **Choose** to include backups and cached saves from earlier editions. If a save is missing, use **Save Game As** on the Mac to create a local copy.

Save your progress and close the game in the iPad app switcher before copying or updating. **Update on iPad** backs up local iPad saves to the Mac before updating the app. There’s no live sync with the Mac or Steam Cloud.

- **Back up** at any time with **Saves → Back up saves to Mac**. Check the dated folder under **Backups** before deleting a game.
- **Optional iCloud Drive copies** go to a folder you choose in **Setup → Also copy backups to iCloud Drive**. Touchline keeps the Mac backup too. Check upload status in Finder.
- Choose **Saves → Restore from backup** on the matching game and select a `.fm` file to restore as a new copy. For iCloud Drive, download the whole dated folder in Finder first, then choose **Restore from iCloud Drive**.
- **Saves → Copy saves to iPad…** adds files without reinstalling. Touchline verifies the copies and keeps your originals.
- FM26 lists FM24 and FM26 saves. FM27 lists FM24, FM26 and FM27 saves. Select the original edition in **Load Game** on iPad and keep your original until the conversion reloads. FM26 conversion in FM27 is unverified.

## Tested setup

Tested on an 11-inch iPad Pro (2nd generation, A12Z) with iPadOS 27.2.1 and Xcode 27.2. Other iPads, older Xcode versions, fresh-account provisioning and free Personal Team signing remain unverified. Windows, Linux and iPhones are unsupported.

- **FM24** ran well with Low graphics, 2D match view and Goals Only replays.
- **FM26** launched and converted an FM24 career. Scrolling and typing need work. Full matches, audio, long sessions and offline restarts remain unverified. Try Very Low graphics and 2D with a copy of your career.
- **FM27** players can try Very Low graphics, 2D Classic, Comprehensive highlights and 2D replays.

Older iPads have less memory available. Save before and after matches. If iPadOS closes the game, restart between matches. Before travelling, test opening and reloading your career in Airplane Mode.

## Licence and credits

Share the [official download link](https://github.com/graemerycyk/touchline/releases/latest/download/Touchline.zip). Commercial use, redistribution and reuse of original Touchline code require prior written permission under the [licence](LICENSE). The app includes readable installer scripts. Its separately licensed components keep their own terms.

- iPad projects by @graemerycyk · [FM24](https://github.com/graemerycyk/fm24-ipad) · [FM26](https://github.com/graemerycyk/fm26-ipad) · [FM27](https://github.com/graemerycyk/fm27-ipad)
- Ross Fisher’s macos-on-ios-public and Yann Collet’s LZ4. Full notices are in **Help → Licences and Credits**.

Independent project. No affiliation with Apple, Valve, Sports Interactive or SEGA. Please keep saves, credentials and device identifiers out of public issues.
