# Installing on Apple TV

Until Troy is on the App Store, you install it from Xcode. The Apple TV and the Mac must be on the same network.

## 1. Pair the Apple TV with Xcode

1. On the Apple TV, open **Settings → Remotes and Devices → Remote App and Devices**. Leave this screen open.
2. On the Mac, in Xcode, open **Window → Devices and Simulators**.
3. Select the Apple TV in the list and click **Pair**, then enter the code shown on the TV.

## 2. Set up signing

1. Open `Troy.xcodeproj` and select the **Troy** target.
2. Under **Signing & Capabilities**, choose your **Team**. A free Apple ID works.
3. If Xcode says the bundle identifier is taken, change `io.github.scotcw.troy` to something unique to you, such as `com.yourname.troy`.

## 3. Install

Choose your Apple TV as the run destination and press **Run** (⌘R). Troy appears on the Home Screen as **Troy**.

If the Apple TV asks you to trust or enable developer access, follow the prompt on screen.

## How long it lasts

- **Free Apple ID:** the app stops opening after **7 days**. Run it from Xcode again to renew it.
- **Paid Apple Developer Program:** the app lasts a year.

See [[Updating Troy]] to get new versions.
