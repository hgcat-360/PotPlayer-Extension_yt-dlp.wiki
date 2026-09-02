If stream loading is unstable or fails, try changing the source filter used by PotPlayer.

Starting with PotPlayer version 260401, you can choose between two source filter types: `FFmpeg` and `Built-in`.

Depending on the website or your environment, some streams may work better with a different source filter.  

<br>

# Checking the current source filter

1. Open `Playback/System Information` (Ctrl+F1)

   Playback/System Information -> Playback Info -> Detail Info

   ![2026-06-13_22h38_12](https://github.com/user-attachments/assets/5cbca645-83c9-44b9-8315-ddf5e6575ee5)

2. Check the source filter at the top of the `[Used Filter List]`

<br>

# Changing the source filter (PotPlayer version 260401 or newer)

1. Open `Preferences` (F5)

   Preferences -> Filter Control -> Source/Splitter

   ![2026-06-13_22h16_00](https://github.com/user-attachments/assets/9196a9ec-df6b-429c-9dd2-47cd131b00d6)

2. Click the `Built-in Source/Splitter Settings` button

   Built-in Source/Splitter Configuration -> HLS/DASH -> Splitter

   ![2026-06-13_22h17_34](https://github.com/user-attachments/assets/b8dc4966-11a7-4fc3-9804-a928cd79248d)

3. Choose `FFmpeg` or `Built-in`

<br>

>**Note**:  
Changing this setting does not always change the source filter used for playback.  
Depending on the media format, PotPlayer may use the same source filter for both FFmpeg and Built-in filter types.  

<br>

## Live streams

For standard live streams, you can choose between the following source filters.  

- `Built-in HTTP Live Streaming Source`  
  
  Setting: `FFmpeg` (Auto select)  
  When using this source filter with services such as *YouTube Live* or *Twitch Live*, you may encounter an issue where audio plays but video does not.  
  In that case, check the `H.264 MVC 3D Decoder` setting in PotPlayer's preferences and try disabling it if it is enabled.  
  
  <img width="697" height="602" alt="2026-06-30_02h25_08" src="https://github.com/user-attachments/assets/8be1b37e-447c-4d37-9bb0-e5e6d6c7fdeb" />

<br>

- `Built-in HLS Source`  
  
  Setting: `Built-in`  
  Uses the `Kakao Audio` decoder for audio playback.  
  In some environments, playback may be less smooth than with `Built-in HTTP Live Streaming Source`.  
  If you watch *Twitch Live* with the `twitch_live_vod` setting enabled in this extension, this source filter may allow you to rewind a live stream to the beginning.  

<br>

>**Note**:  
PotPlayer's built-in feature uses `Built-in HLS Source` for *YouTube Live* in version 260819.  

<br>

