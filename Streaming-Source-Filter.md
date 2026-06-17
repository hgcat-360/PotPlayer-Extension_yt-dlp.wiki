If stream loading is unstable or fails, try changing the source filter used by PotPlayer.

Starting with PotPlayer version 260401, you can choose between two source filter types: `FFmpeg` and `Built-in`.

Depending on the website or your environment, some streams may work better with a different source filter.  


## Checking the current source filter

1. Open `Playback/System Information` (Ctrl+F1)

   Playback/System Information -> Playback Info -> Detail Info

   ![2026-06-13_22h38_12](https://github.com/user-attachments/assets/5cbca645-83c9-44b9-8315-ddf5e6575ee5)

2. Check the source filter at the top of the `[Used Filter List]`

## Changing the source filter (PotPlayer version 260401 or newer)

1. Open `Preferences` (F5)

   Preferences -> Filter Control -> Source/Splitter

   ![2026-06-13_22h16_00](https://github.com/user-attachments/assets/9196a9ec-df6b-429c-9dd2-47cd131b00d6)

2. Click the `Built-in Source/Splitter Settings` button

   Built-in Source/Splitter Configuration -> HLS/DASH -> Splitter

   ![2026-06-13_22h17_34](https://github.com/user-attachments/assets/b8dc4966-11a7-4fc3-9804-a928cd79248d)

3. Choose `FFmpeg` or `Built-in`


>**Note**:  
Changing this setting does not always change the source filter used for playback.  
Depending on the media format, PotPlayer may use the same source filter for both FFmpeg and Built-in filter types.  
