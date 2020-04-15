You can do this, though not through the GUI.

For example to limit the `WindowServer` process.

1. Open `~/Library/Preferences/com.definemac.AppPolice.plist` (use Xcode or PlistEdit Pro)
2. Add a new child under `APApplicationLimits`
3. Name it `WindowServer` and give it a priority (eg. 1 = 100%)

![Screen shot 2020-03-16 at 11 43 41](https://user-images.githubusercontent.com/49612/76755215-66b50880-677b-11ea-9f61-cf1b68b59a14.png)
