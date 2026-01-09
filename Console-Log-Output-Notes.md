
This page describes important notes and limitations when using console log output.  

# Enabling console log output

PotPlayer’s extension can display script logs using the Windows console host (*conhost.exe*).  

To enable this feature, set the following option in the configuration file:  

> [MAINTENANCE] > console_out  
>  
> ![2026-01-09_23h33_33](https://github.com/user-attachments/assets/821e93dc-a9ce-4af3-ab13-3f238afa3bed)

If this is set to 1, 2, or 3, a console window opens when yt-dlp.exe starts running.  

![2026-01-09_20h41_06](https://github.com/user-attachments/assets/7f72601d-4a1a-447f-8602-364eacb45b5f)

**Please note that this behavior has important limitations described below.**  

# Console window lifecycle

Once opened, the console window:  

- Remains open while PotPlayer is running  
- Does not close automatically when playback stops  
- Is closed only when PotPlayer itself exits  

This is expected behavior for PotPlayer and not an error.  
To hide the console window temporarily, please minimize the window.  
To close it completely, set *console_out* to 0 and reopen PotPlayer.  

# Text selection pauses the extension

Please be careful when selecting text in the console.

- While text is selected inside the console window, console output is suspended  
- As a result, the extension stops or freezes  

This is a limitation of the Windows console host (*conhost.exe*).  
PotPlayer continues to use *conhost.exe* as a terminal application even on Windows 11.  
One possible reason is that *conhost.exe* makes it easier to keep the console window hidden in normal use.

There are multiple ways to select text in the console.  
One example is keyboard-based selection, such as using Shift + arrow keys.  

![2026-01-09_20h41_54](https://github.com/user-attachments/assets/e7ef3e76-79d7-40f5-925a-d065cbc29aad)

Check the "**Select**" indicator in the console title bar.   

The extension feature will resume when the selection is cleared, as described in
[Clearing the selection](#clearing-the-selection).  

## QuickEdit mode warning

The Windows console host has **QuickEdit mode**, which makes mouse operation easier.  
It is enabled on Windows 10/11 by default and the setting can be accessed in the console menu:  
> Console menu from the title bar > *Properties*  
> (*Defaults* command is used for general applications besides PotPlayer)  
>  
> ![2026-01-09_20h55_52](https://github.com/user-attachments/assets/b3cdcb4a-7a60-4cae-8d33-f418730b8c97)
> ![2026-01-09_20h50_50](https://github.com/user-attachments/assets/299dfe11-b672-410d-a275-493118972f17)
>  
> ![2026-01-09_20h58_58](https://github.com/user-attachments/assets/d2730a86-e2f8-4e7d-a2d9-dc9e663dff05)

**This mode easily causes problems.**  
If QuickEdit mode is enabled:  

- **Simply left-clicking inside the console window enters selection mode**  
- This may easily happen even if you do not intend to select text  

This means the extension may stop working without the user realizing it.  

Pay attention to the caret position, especially when it is not at the end of the text,
and to the “**Select**” indicator in the title bar.

![2026-01-09_21h04_49](https://github.com/user-attachments/assets/9ab3ce4d-6fb5-4afe-8fd8-1885946529a0)

To avoid this pause, it is safer to turn off QuickEdit mode.  
But without QuickEdit mode, the mouse wheel scrolling does not work, and copying operations also become more difficult.  

The same pause occurs temporarily when using Mark mode:  
> Console menu > *Edit* > *Mark* (Ctrl+M)  
>  
> ![2026-01-09_20h52_07](https://github.com/user-attachments/assets/71af89eb-3ddd-4508-ad74-f0280cec3865)

## Clearing the selection

If you notice the extension pause, check whether text is selected,  
If a selection is found, clear it by:  

- Right-clicking or pressing Enter inside the console window  
   (That copies the selection and exits selection mode)  

- Pressing many other keys  
  (Keys are not used for interactive text input in PotPlayer's console)

These actions will resume the extension's operation.  

# Summary

Console log output is useful but has inherent limitations.  
**Text selection in the console acts as a pause mechanism.**  
This behavior is a specification of the Windows console host.  
Be careful when clicking or selecting text in the console.

