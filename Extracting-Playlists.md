
# Support for Website Playlists

Each website may provide its own playlist features.  
PotPlayer can extract YouTube playlists by default, and this extension adds support for playlists from many other sites — including YouTube.  
When you open a playlist URL, the yt-dlp extension will import its items into PotPlayer’s playlist if yt-dlp supports that playlist.  

While website playlists vary widely, yt-dlp only supports limited types.  
Moreover, small playlists may load completely, but large ones may fail to load fully even after a long wait.

# Playlist or Single Video

For YouTube, some URLs contain both a single video and a playlist (e.g., https://www.youtube.com/watch?v=XXXXX&list=YYYYY) and may not look like playlists at first glance.  
PotPlayer treats these as playlists by default, but this extension does not.  
Therefore, enabling the YouTube playlist processing in this extension helps prevent unintended imports of a large number of videos all at once.  
In that case, if you want to treat a certain YouTube URL as a playlist, make sure that the URL includes only a playlist ID without any video ID (e.g., https://www.youtube.com/playlist?list=YYYYY).  

For various websites including YouTube, you can set playlist handling (if supported) in the [TARGET] section of the configuration file.

# External Playlist Albums

In PotPlayer, a playlist in its own format is called an **album**.  
As with YouTube, this extension also allows you to create an album as an "***external playlist***" from a playlist URL on non-YouTube websites.  
An "*external playlist*" is automatically updated with the latest streaming content whenever you click its album tab to bring it into focus in the playlist panel.  

![2025-08-15\_03h58\_09](https://github.com/user-attachments/assets/27ebd5fe-de63-449a-9ca1-a5eb2aaefa5e)

(For YouTube, the yt-dlp extension is not required to use an external-playlist album.)

