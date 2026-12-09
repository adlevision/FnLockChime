  # FnLock Chime

(c) 2026 Neill Hadder

This is a tiny utility that plays chimes when FnLock is toggled on or off for PCs that leverage the [Windows SystemButtonEventController class](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.systembuttoneventcontroller?view=winrt-28000). AFAIK, that means Microsoft Surface Laptops. The utility is primarily intended for users of the [NVDA](http://www.nvaccess.org) screen reader, which does not report FnLock state changes.

The executable is compiled for ARM64, but an X64 build should be possible with the source code provided in the .zip file.

To use FnLock Announce:
1. Download [FnLock Chime (ARM64).zip](https://github.com/adlevision/FnLockChime/releases/download/ARM64-v1/FnLock.Chime.arm64.zip).
 2. copy the files from the .zip archive into the folder of your choice on your computer.
 3. Make it run automatically:
    - If you know how to use Task Scheduler, create a task to run it on startup or login (this is tricky); or,
    - Create a shortcut for FnLock.exe in File Explorer and place the shortcut  in the startup apps folder (%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup).

I made this utility for my own use and have no plans to develop it further. If you want to create a version with speech output, I recommend incorporating the [NVDA Controller Client](https://github.com/nvaccess/nvda/blob/master/extras/controllerClient/readme.md) dll.
