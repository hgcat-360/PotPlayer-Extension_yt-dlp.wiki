
This page describes important notes and limitations when using console log output.  

# Enabling console log output

PotPlayer’s extension can display script logs using the Windows console host (*conhost.exe*).  

To enable this feature, set the following option in the configuration file:  

> [MAINTENANCE] > console_out  
>  
> ![2026-01-09_06h48_50](https://github.com/user-attachments/assets/c9350069-adc0-46c9-b283-20c407f916af)  

After enabling this option, a console window opens when yt-dlp.exe starts running.  

![2026-01-03_22h09_07](https://github.com/user-attachments/assets/99401f40-5fde-41ad-b623-b5d3a869c33f)  

**Please note that this behavior has important limitations described below.**  

# Console window lifecycle

Once opened, the console window:  

- Remains open while PotPlayer is running  
- Does not close automatically when playback stops  
- Is closed only when PotPlayer itself exits  

This is expected behavior and not an error.  
To hide the console window temporarily, please minimize the window.  
To close it completely, set *console_out* to 0 and reopen PotPlayer.  

# Text selection pauses the extension

Please be careful when selecting text in the console.

- While text is selected inside the console window, console output is suspended  
- As a result, the extension stops or freezes  

This is a limitation of the Windows console host (*conhost.exe*).  
PotPlayer continues to use *conhost.exe* as a terminal application even on Windows 11.  
This is likely intended to allow the console window to be hidden during normal use.

There are multiple ways to select text in the console.  
One example is keyboard-based selection, such as using Shift + arrow keys.  

![2026-01-04_00h09_12](https://github.com/user-attachments/assets/43b6ae08-7621-4f64-aad9-7e0042f759b4)  

Check the "**Select**" indicator in the console title bar.   

The extension feature will resume when the selection is cleared, as described in
[Clearing the selection](#clearing-the-selection).  

## QuickEdit mode warning

The Windows console host has **QuickEdit mode**, which makes mouse operation easier.  
It is enabled on Windows 10/11 by default and the setting can be accessed in the menu:  
> Console menu > *Properties*  
> (*Defaults* command is used for general applications besides PotPlayer)  
>   
> ![2026-01-03_21h52_32](https://github.com/user-attachments/assets/c9f657b6-0582-425a-baca-272b95d527d5)  
>  
> ![2026-01-03_21h55_35](https://github.com/user-attachments/assets/279762ea-b6a3-425c-8f5d-88653e43bd54)  


**This mode easily causes problems.**  
If QuickEdit mode is enabled:  

- **Simply left-clicking inside the console window enters selection mode**  
- This may easily happen even if you do not intend to select text  

This means the extension may stop working without the user realizing it.  

Pay attention to the caret position, especially when it is not at the end of the text,
and to the “**Select**” indicator in the title bar.

![2026-01-03_22h03_01](https://github.com/user-attachments/assets/07b11e82-cae5-45cd-bf49-249868f2d3b8)  

To avoid this pause, it is safer to turn off QuickEdit mode.  
But without QuickEdit mode, the mouse wheel scrolling does not work, and copying operations also become more difficult.  

The same pause occurs temporarily when using Mark mode:  
> Console menu > *Edit* > *Mark* (Ctrl+M)  
>  
> ![2026-01-03_21h53_22](https://github.com/user-attachments/assets/581c684c-0b0b-4838-9876-5b37b4106a32)  


## Clearing the selection

If you notice the extension pause, check whether text is selected,  
If a selection is found, clear it by:  

- Right-clicking or pressing Enter inside the console window  
   (That copies the selection and exits selection mode)  

- Pressing many other keys  
  (Because PotPlayer does not support interactive editing in the console)  

These actions will resume the extension's operation.  

# Summary

Console log output is useful but has inherent limitations.  
**Text selection in the console acts as a pause mechanism.**  
This behavior is a specification of the Windows console host.  
Be careful when clicking or selecting text in the console.

