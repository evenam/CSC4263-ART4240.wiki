### Steps to test on Android device

1. Download Android SDK and JDK
2. Put your Android device into USB debugging mode
3. In Unity goto File -> Build Settings.  Select Android in the platform list and then select Switch Platform.
4. Edit -> Preferences -> External Tools and then add the paths to the locations of your SDK and JDK for those fields.
5. Download Unity Remote 5
6. Edit -> Project Settings -> Editor -> Device -> Any Android Device

Now any time you want to test the game, you don't have to build the game first, just press play and as long as your Android device is plugged into your computer, your device will turn into the game screen.

#### NOTE: I've found that I have to open Unity Remote on my phone first (while it is plugged in), and then open Unity on my PC, otherwise the phone screen doesn't change into the game view.