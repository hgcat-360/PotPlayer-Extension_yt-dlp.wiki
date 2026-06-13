If stream loading is unstable or fails, try changing the source filter used by PotPlayer.

Starting with PotPlayer version 260401, you can choose between `FFmpeg` and `Built-in`.

Some streams may work better with a different source filter depending on the website or your environment.


## Checking the current source filter

1. Open `Playback/System Information` (Ctrl+F1)

   Playback/System Information -> Playback Info -> Detail Info
   
   <img width=40% height=40% alt="2026-06-13_22h38_12" src="https://github.com/user-attachments/assets/b3202404-290d-4e71-8e48-c77ed15dd662" />

2. Check the source filter at the top of the `[Used Filter List]`

## Changing the source filter (PotPlayer version 260401 or newer)

1. Open `Preferences` (F5)

   Preferences -> Filter Control -> Source/Splitter
   
   <img width=60% height=60% alt="2026-06-13_22h14_49" src="https://github.com/user-attachments/assets/c4ff9b97-4a82-4628-9371-f950a1583431" />

2. Click the `Built-in Source/Splitter Settings` button

   Built-in Source/Splitter Configuration -> HLS/DASH -> Splitter
   
   <img width=40% height=40% alt="2026-06-13_22h17_34" src="https://github.com/user-attachments/assets/c6c3096d-e82d-4bc7-90a0-5a3134b1f53e" />

3. Choose `FFmpeg` or `Built-in`

