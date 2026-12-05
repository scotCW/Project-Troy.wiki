# Installing on Apple TV

Until Troy is on the App Store, you install it from Xcode. The Apple TV and the Mac must be on the same network.

## 1. Pair the Apple TV with Xcode

1. On the Apple TV, open **Settings → Remotes and Devices → Remote App and Devices**. Leave this screen open.
2. On the Mac, in Xcode, open **Window → Devices and Simulators**.
3. Select the Apple TV in the list and click **Pair**, then enter the code shown on the TV.

## 2. Set up signing

1. Find your Team ID: in Xcode, open **Settings › Accounts**, select your Apple ID, and look at the team list. A paid developer account also shows it at [developer.apple.com/account](https://developer.apple.com/account) under Membership details.
2. In the Troy folder, create `Config/Local.xcconfig` containing one line: `DEVELOPMENT_TEAM = YOURTEAMID`. Git ignores this file, so your Team ID stays private.
   Choosing a **Team** under **Signing & Capabilities** in Xcode works too, but it writes your Team ID into `Troy.xcodeproj`, so don't commit that change.
3. If Xcode says the bundle identifier is taken, change `app.Troy-TV` to something unique to you, such as `com.yourname.troy`.

## 3. Install

Choose your Apple TV as the run destination and press **Run** (⌘R). Troy appears on the Home Screen as **Troy**.

If the Apple TV asks you to trust or enable developer access, follow the prompt on screen.

## How long it lasts

- **Free Apple ID:** the app stops opening after **7 days**. Run it from Xcode again to renew it.
- **Paid Apple Developer Program:** the app lasts a year.

See [[Updating Troy]] to get new versions.
