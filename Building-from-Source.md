# Building from Source

## You need

- A Mac with **Xcode 26 or later**
- The **tvOS platform** for Xcode: Xcode → Settings → Components, or run `xcodebuild -downloadPlatform tvOS` (about 3.6 GB)

Nothing else: Troy has no package managers or third-party libraries.

## Get the code

```bash
git clone https://github.com/scotCW/Project-Troy.git
cd Project-Troy
```

## Run it in the simulator

Open `Troy.xcodeproj`, choose the **Troy** scheme and an **Apple TV** simulator, and press **Run** (⌘R).

## Run the tests

```bash
xcodebuild -project Troy.xcodeproj -scheme Troy -destination 'platform=tvOS Simulator,name=Apple TV 4K (3rd generation)' test
```

To put Troy on a real Apple TV, see [[Installing on Apple TV]].
