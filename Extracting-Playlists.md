
# Support for website playlists

Each website may provide its own playlist features.  
PotPlayer can extract YouTube playlists by default, and this extension provides its own playlist handling for many other sites, including YouTube.  

When you open a playlist URL, the yt-dlp extension imports its items into PotPlayer’s playlist, if yt-dlp supports that playlist.  

While website playlists vary widely, yt-dlp supports playlists only on certain websites.  
Even on supported websites, large playlists may fail to load completely even after a long wait.  

# Playlist or single video

For YouTube, some URLs contain both a single video and a playlist (e.g., https://www.youtube.com/watch?v=XXXXX&list=YYYYY) and may not appear to be playlists at first glance.  
By default, PotPlayer treats such URLs as playlists, but this extension does not.  

This YouTube playlist processing in this extension helps prevent the unintended import of a large number of videos at once.  
In that case, if you want to treat a YouTube URL as a playlist, make sure that the URL contains only a playlist ID and no video ID (e.g., https://www.youtube.com/playlist?list=YYYYY).  

For YouTube and other supported websites, playlist handling options can be configured in the [TARGET] section of the configuration file.

# External playlist albums

In PotPlayer, a playlist in its own native format is called an **album**.  
As with YouTube, this extension allows you to create an album as an "***external playlist***" from a playlist URL on non-YouTube websites.  

An "*external playlist*" album is automatically updated with the latest streaming content whenever you click its album tab to bring it into focus in the playlist panel.  


![2026-01-12_05h16_16](https://github.com/user-attachments/assets/7eeb1407-a8f9-44cf-a23e-11e68f53c6fe)

(For YouTube, external playlist albums are supported by PotPlayer’s built-in feature as well.)

