**:warning: Important: Requires that you are able to start SoundSwitch manually!**

If your SoundSwitch installation has problems with the Autostart, like it crash on startup, **but** you can start SoundSwitch manually just fine, use the following workaround:

1. Disable the Autostart of SoundSwitch everywhere.
2. Create a new text file somewhere, called `startSoundSwitch.bat`. ![2018-05-20 00_06_05-autostart](https://user-images.githubusercontent.com/1107939/40273527-b6c5c6a6-5bc1-11e8-90ba-c8655ab4f10e.png)
3. The content of the file should be: `start /d "C:\Program Files\SoundSwitch" SoundSwitch.exe`
4. (optional) The path must be changed if you installed SoundSwitch somewhere else.
5. Close SoundSwitch, double click onto the file, SoundSwitch must start.
6. Press `[WIN]` + `[R]`, enter `shell:startup` and press OK.
7. A directory will be opened, create a shortcut of your `startSoundSwitch.bat` file and move it to this directory.
8. Edit the properties of your shortcut and set **Run: Minimized**.
9. You're done. When your computer starts, SoundSwitch will start.

If something doesn't work, try the _"full version"_ [here](https://github.com/Belphemur/SoundSwitch/issues/240#issuecomment-365763487).